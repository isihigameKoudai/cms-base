# 実装着手ガイド（handoff）

> ステータス: 実装者向けガイド ／ 最終更新: 2026-12-27
> **位置づけ**: 設計ドキュメント群だけでは不足していた「ゼロから実装を始めるための具体」をこの 1 枚に集約。設計判断は DESIGN.md / docs/* を参照し、こちらは「何を・どの順で・どう検証するか」に絞る。

---

## 0. 読み順（実装者向け）

1. `README.md`（全体像）
2. `DESIGN.md`（決定事項・ADR・リスク）→ **これを実装の前提仕様とする**
3. `docs/common-schema-v1.md`（スキーマ v0.1）
4. 本ガイド（`docs/handoff.md`）→ 実装に入る
5. 必要に応じ `docs/iac-pulumi.md` / `docs/cicd.md` / `docs/astro-delivery.md`

---

## 1. Phase 0（ローカル PoC）のスコープと完了条件

**目的**: 全スタックを通す最小構成（blog）をローカルで動かし、不確定 API を確定させる。**インフラ（Fly/Neon/R2）はまだ触らない。**

### 完了条件（Done = 以下が全部 ○）

- [ ] ローカルで CMS 管理画面（`/admin`）が起動し、`page`/`post` を作成・**下書き→レビュー承認→公開**できる。
- [ ] PGlite（DB サーバー不要）で永続化される（再起動後も残る）。
- [ ] ブロック（`hero`/`richText` 等）を編集でき、`seoField()` の項目が管理画面に出る。
- [ ] `@tanstack/cms-client`（`mode:'live'`）で `/api/cms/v1` から公開済みだけが読める。
- [ ] 役割分離が動く: `author` は公開できず、`editor`/`admin` が承認できる。
- [ ] 型が `@repo/cms-schema` → `web`（Astro loader）まで通る。

### やらないこと（Phase 0）
- Cloudflare Access / Fly / Neon / R2 / Terraform 相当の IaC / GitHub Actions。→ Phase 1 以降。

---

## 2. リポジトリ Bootstrap（pnpm + Turborepo）

```yaml
# pnpm-workspace.yaml
packages:
  - 'apps/*/cms'
  - 'apps/*/web'
  - 'packages/*'
```

```jsonc
// package.json
{ "packageManager": "pnpm@9", "scripts": { "dev": "turbo dev", "build": "turbo build" } }
```

```jsonc
// turbo.json
{ "tasks": { "build": { "dependsOn": ["^build"], "outputs": ["dist/**", ".output/**"] } } }
```

---

## 3. CMS アプリの scaffold

**起点は upstream の公式スターターを使う**（ゼロから書かない）:
- `TanStack/cms` リポジトリの `starters/`（例: `starters/headless-api`）を流用。
- 参考実装は `examples/blog`（管理画面＋ブロック＋SEO のフル例）。

最小の足場:

```ts
// apps/<site>/cms/src/cms.definition.ts  ← packages/cms-schema を re-export
export { definition, blockTypes } from '@repo/cms-schema'
```

```ts
// apps/<site>/cms/src/cms.config.ts
import { defineCms } from '@tanstack/cms-core'
import { createPgliteStorage } from '@tanstack/cms-store-postgres/pglite' // dev
import { definition, blockTypes } from './cms.definition'

export const cms = defineCms(definition, {
  storage: createPgliteStorage,        // Phase 1 で createPostgresStorage へ差し替え
  blockTypes,
  i18n: { locales: [{ code: 'ja', label: '日本語' }] },
  publishing: livePublishing(),        // @tanstack/cms-core
  auth: { getUser },                    // §5 参照
})
```

- **mount は `createRoutes(definition, { public: false })`**（admin + API のみ、公開ページなし）。`vite.config.ts` に `tanstackCms()` / `tanstackStart()` を追加（README の example 参照）。
- マイグレーション/seed は `tanstack-cms migrate` / `seed`。

### 検証要（PoC で確定）
- `createPgliteStorage` は factory 参照で渡す（`createPgliteStorage`）。`createPostgresStorage({ connectionString, migrationConnectionString })` の正確な引数名。
- `vite.config.ts` の正確なプラグイン構成（`tanstackCms` / `createRoutes` の import 元）。

---

## 4. Dockerfile（Phase 1 / Fly 向け・sharp 固定）

```dockerfile
# Dockerfile（multi-stage）
FROM node:22-slim AS build
RUN corepack enable
WORKDIR /app
COPY . .
RUN pnpm install --frozen-lockfile
RUN pnpm --filter acme-cms build        # vite build → .output

FROM node:22-slim AS run
ENV NODE_ENV=production
WORKDIR /app
COPY --from=build /app/apps/acme-cms/.output ./.output
# sharp のネイティブバイナリを確実に含める（pnpm deploy 等で本番依存のみ抽出）
CMD ["node", ".output/server/index.mjs"]
```

- **sharp を含める方法（`pnpm deploy` / `--prod` でネイティブバイナリを保持）は PoC で確定**（ここを間違えると本番で画像変換が落ちる）。

---

## 5. Cloudflare Access の `auth.getUser` 実装ガイド ★最難関

TanStack CMS は自前で認証 UI を持たない。`auth.getUser({ request })` が **`{ id, name, role } | null`** を返す（検証済み）。Cloudflare Access は SSO 後、各リクエストに **`Cf-Access-Jwt-Assertion`** ヘッダー（JWT）を注入する。これを検証して role を導く。

```ts
// apps/<site>/cms/src/auth.ts
import * as jose from 'jose'

const ACCESS_TEAM = process.env.CF_ACCESS_TEAM!          // 例: example.cloudflareaccess.com
const ACCESS_AUD  = process.env.CF_ACCESS_AUD!           // Access app の AUD（一致必須）
const JWKS_URL = `https://${ACCESS_TEAM}/cdn-cgi/access/certs`

// email → role のマッピング（案件ごとに設定。Phase 0 では静的マップで良い）
const ROLE_MAP: Record<string, 'admin' | 'editor' | 'author'> = {
  'you@example.com': 'admin',
  'client@client.co.jp': 'author',
}

export async function getUser({ request }: { request: Request }) {
  const token = request.headers.get('cf-access-jwt-assertion')
  if (!token) return null
  try {
    const { payload } = await jose.jwtVerify(token, jose.createRemoteJWKSet(new URL(JWKS_URL)), {
      audience: ACCESS_AUD,
      issuer: `https://${ACCESS_TEAM}`,
    })
    const email = Array.isArray(payload.email) ? payload.email[0] : String(payload.email ?? '')
    const role = ROLE_MAP[email] ?? 'author'              // 未登録は最低権限へ落とす
    return { id: email, name: email, role }               // ← 返り値は { id, name, role }
  } catch {
    return null                                           // 検証失敗 = 未認証
  }
}
```

- `jose` の `createRemoteJWKSet` が Access の JWKS をキャッシュ付きで取得・検証（署名・`aud`・`exp`・`iss`）。
- **`aud` が Access アプリの AUD と一致**しないと検証失敗（物理的に到達できないので、これが「admin が公開面に漏れない」根拠）。
- 役割は built-in `viewer`/`author`/`editor`/`admin`。author は下書きのみ → レビューキュー（CMS 標準）。

### 検証要（PoC）
- `createRemoteJWKSet` が Workers/Node で動くか（本設計は Node/Fly なので問題なしの見込み）。
- Access の `iss` 形式・`email` クレームの実際（配列か string か）。

---

## 6. fly.toml（Phase 1 / Fly 向け）

```toml
# fly.toml
app = "cms-acme"
primary_region = "nrt"

[build]
  dockerfile = "Dockerfile"

[env]
  NODE_ENV = "production"

[http_service]
  internal_port = 3000          # ★TanStack Start(Nitro) のポート（PoC で確定）
  force_https = true
```

- シークレットは `fly secrets set DATABASE_URL=...`（`DIRECT_DATABASE_URL` 等を Phase 1 で）。

---

## 7. Astro（web）側の起点

- `docs/astro-delivery.md` の loader 構成（`defineCollection({ loader })` + `createCmsClient({ mode:'live' })`）をそのまま実装。
- 純 SSG は adapter 不要。Cloudflare Workers（Static Assets）への公開は `docs/cicd.md` の `wrangler deploy` 参照。

---

## 8. 統合「API 不確定事項」チェックリスト（各 doc の PoC 確認を集約）

| # | 確認項目 | 期待される結果 | 出典 |
|---|---|---|---|
| 1 | `auth.getUser` の返り値 | `{ id, name, role } \| null`（検証済み） | 本稿 §5 |
| 2 | `createRoutes(definition, { public:false })` の mount | admin+API のみ、公開ページなし | DESIGN §6 |
| 3 | `createPostgresStorage` の引数 | `connectionString` / `migrationConnectionString` | DESIGN §3.2 |
| 4 | `slug` の `unique`/`index` | 一意制約が効くか | common-schema §7 |
| 5 | `relation` 単数（`many` 省略） | 1 対 1 参照 | common-schema §7 |
| 6 | `seoField()` の実フィールド構成 | title/description/OG の実名 | common-schema §7 |
| 7 | `navigation` を `array`/`group` で構造化 | 可能なら v0.2 で置換 | common-schema §7 |
| 8 | `list({ limit })` のページング | 100 件超の取り方 | astro-delivery §9 |
| 9 | `@pulumi/neon` の resource/field 名 | Project/Branch/Database・接続文字列 | iac-pulumi §7 |
| 10 | Cloudflare `AccessApplication`/`AccessPolicy` | exact field | iac-pulumi §7 |
| 11 | Nitro の listen port | fly.toml internal_port | 本稿 §6 |
| 12 | sharp の本番依存抽出 | `pnpm deploy`/`--prod` でバイナリ保持 | 本稿 §4 |

> 各項目は「Phase 0/1 のどの時点で確定させるか」を完了条件に紐づけて進める（checklist を PoC の issue に落とす）。

---

## 9. フェーズごとの Done 定義（要約）

- **Phase 0（本番インフラ無し）**: ローカルで blog が公開まで動き、チェックリスト 1–8 が確定。
- **Phase 1（単一サイト本番）**: Fly + Neon + R2 + sharp + Cloudflare Access で公開。監視・バックアップ・ロールバック手順も文書化。チェックリスト 9–12 が確定。
- **Phase 2（モノレポ共通化）**: `packages/cms-schema` 抽出済み・2 案件目で差分デプロイ。
- **Phase 3（横展開）**: 新案件プレイブックが機能（scaffold → Pulumi → deploy が半自動）。
