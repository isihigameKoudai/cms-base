# ディレクトリ構造（最終）

> ステータス: 設計 ／ 最終更新: 2026-12-27
> 方針: (1) Web は `src` 直下を features/shared に絞る (2) CMS は「ベンダーロックイン回避」を ports&adapters で担保 (3) リポジトリは AI ネイティブ（境界を機械で強制）。

---

## 0. 3 つの原則

1. **ロックイン回避は「境界」で担保**する。CMS エンジン／ストレージ／メディア／認証／フレームワーク毎に依存を閉じ込め、差し替え可能にする。
2. **Web は engine 非依存**。`@tanstack/*` を直接 import せず、中立契約（`packages/cms-contract`）の port にだけ依存する。
3. **境界はルール化して CI で強制**する（dependency-cruiser / eslint）。「書くな」と文書で言うだけでなく機械でブロックするのが AI ネイティブの要。

---

## 1. 全体（モノレポ）

```
cms-base/
├─ AGENTS.md                    # ★AI 向けリポジトリ指示（どこに何を置くか・禁止事項）
├─ docs/                        # 設計一式
├─ apps/
│  └─ <site>/
│     ├─ cms/                   # TanStack Start + CMS → Fly.io
│     └─ web/                   # Astro → Cloudflare Workers
├─ packages/
│  ├─ cms-contract/             # ★中立契約（port + DTO 型）。framework 非依存
│  ├─ cms-schema/               # TanStack の defineCollection/defineBlock（engine 側）
│  └─ config/                   # eslint / tsconfig / prettier
├─ infra/                       # Pulumi
└─ scripts/                     # scaffold / deploy / backup
```

- `cms-contract` と `cms-schema` の分離がロックイン回避の要（§4 参照）。
- `cms-ops` / `ui` は共有が実際に生まれてから作る（Premature を避ける）。

---

## 2. Web（`apps/<site>/web`）— features + shared

`src/` 直下は **pages（Astro 必須）／ features／shared の 3 つのみ**。これ以外のトップレベルディレクトリを作らない。

```
src/
├─ pages/                     # ★Astro file-routing。薄いエントリ（feature を呼ぶだけ）
│  ├─ index.astro
│  └─ post/[id].astro
├─ features/                  # 機能単位。実体はここ
│  ├─ post/
│  │  ├─ index.ts             #   この feature の公開出口（外部へは index 経由のみ）
│  │  ├─ PostList.astro
│  │  ├─ PostCard.astro
│  │  ├─ formatDate.ts
│  │  └─ components/
│  ├─ page/
│  ├─ navigation/
│  └─ sitemap/
└─ shared/                    # 横断共通（ここが唯一の共有場所）
   ├─ components/             #   UI プリミティブ（Button 等）
   ├─ layouts/                #   BaseLayout
   ├─ lib/                    #   cms クライアント（contract の adapter）、util
   ├─ content/                #   content.config.ts + loader
   └─ styles/
```

**ルール（ガードレール）**
- feature 相互の直接 import 禁止（依存は `shared/` 経由、または `index.ts` 経由）。→ dependency-cruiser で強制。
- 「1 feature でしか使わない → feature 内に」「2 feature 以上で使う → shared へ」。
- インタラクティブ部品は `features/*/components/*.tsx` に置き、`.astro` から island として読み込み。

---

## 3. CMS（`apps/<site>/cms`）— ports & adapters（ロックイン回避）

オニオン層ではなく、**「差し替えたいもの＝adapter」で区切る**。vendor 固有コードは `adapters/` に閉じ込め、それ以外は `@tanstack/*` を import しない。

```
apps/<site>/cms/
├─ cms.config.ts              # composition root（結線のみ）
├─ cms.definition.ts
├─ vite.config.ts
├─ Dockerfile
└─ src/
   ├─ domain/                 # 案件固有のドメイン（framework 非依存・pure）
   │  ├─ collections/         #   案件固有 collection（※共通は @repo/cms-schema）
   │  ├─ rules/               #   バリデーション・認可述語
   │  └─ types/
   ├─ operations/             # ユースケース（カスタム operation）
   ├─ adapters/               # ★差し替え境界（vendor 依存は全部ここ）
   │  ├─ engine/              #   TanStack への変換（defineCollection/defineCms）
   │  ├─ auth/                #   Cloudflare Access → getUser（port 実装）
   │  ├─ storage/             #   Postgres / PGlite
   │  ├─ media/               #   S3 / R2
   │  └─ webhooks/            #   webhook ハンドラ（署名検証）
   └─ routes/                 # Start ルート（createRoutes mount / カスタム）
```

**ロックイン境界（差し替え元 → 差し替え先）**

| 境界 | 閉じ込め場所 | 差し替え先の例 |
|---|---|---|
| CMS エンジン | `adapters/engine/` | Payload / 自作 |
| ストレージ | `adapters/storage/` | 別 DB（標準 Postgres なので移行可） |
| メディア | `adapters/media/` | 別 S3 互換 |
| 認証 | `adapters/auth/` | Clerk / Auth.js（`getUser` の port を満たせば交換） |
| コンテンツ配信 | `packages/cms-contract` の port | 別エンジンの実装に差し替え |

**保証の根拠**: TanStack CMS は MIT・自己ホストで、データは標準 Postgres、`tanstack-cms export` でポータブル。加えて上記境界で port を満たす限り engine 交換が可能。＝「ロックイン」の懸念点を boundary で封じる。

---

## 4. 中立契約（`packages/cms-contract`）— ロックイン回避の中核

Web が engine に依存しないための port（インターフェース）＋中立 DTO 型。

```ts
// packages/cms-contract/src/index.ts
export interface ContentClient {
  list(collection: string, opts?: { limit?: number }): Promise<Document[]>
  get(collection: string, locator: string): Promise<Document | null>
}
export interface Document {
  id: string
  [key: string]: unknown   // 中立 DTO。コレクション毎の型は別途生成 or 手動定義
}
export interface ContentContract {
  createClient(baseUrl: string, opts?: { mode?: 'live' | 'preview' }): ContentClient
}
```

- **Web は `cms-contract` にのみ依存**し、`@tanstack/cms-client` はアダプタに閉じ込める:

```ts
// apps/<site>/web/src/shared/lib/cms.ts（＝ TanStack アダプタ。唯一 @tanstack/cms-client を import する場所）
import { createCmsClient } from '@tanstack/cms-client'   // ← ここだけ
import type { ContentClient } from '@repo/cms-contract'

export const cms: ContentClient = createCmsClient({
  baseUrl: import.meta.env.CMS_URL, mode: 'live',
})   // 構造が port と整合（contract test で担保）
```

- エンジン交換時はこの `cms.ts` の実装だけ差し替え、Web の他ファイルは無変更。
- **型の整合は contract test で担保**（adapters が port を実装できているかを検証）。v0.1 は中立 DTO 型を手動で合わせ、乖離を type check で検知。

---

## 5. AI ネイティブ（ハーネス / ガードレール / 書き散らし防止）

### 5.1 `AGENTS.md`（リポジトリ直下）
AI（および人）向けの「どこに何を置くか」指示書。ディレクトリマップ・禁止事項・「feature 追加」「collection 追加」「operation 追加」の手順を記述。

### 5.2 境界の機械強制（dependency-cruiser + eslint）

```js
// .dependency-cruiser.js（抜粋・意図）
forbidden: [
  // Web は @tanstack/cms-client を直接 import しない（port 経由）
  { from: { path: 'apps/*/web/src' }, to: { path: '@tanstack/' } },
  // 中立契約は framework 非依存
  { from: { path: 'packages/cms-contract' }, to: { path: '@tanstack' } },
  // CMS の domain/operations は engine に依存しない
  { from: { path: 'apps/*/cms/src/(domain|operations)' }, to: { path: '@tanstack' } },
  // feature 相互 import 禁止（依存は shared 経由 or 自 feature 内）
  { from: { path: 'apps/*/web/src/features/([^/]+)' }, to: { path: 'apps/*/web/src/features/' } },
]
```

+ `eslint no-restricted-imports` で `@tanstack/*` を adapters / adapter 1 ファイル以外に禁止。

### 5.3 書き散らし防止
- `src/` 直下のディレクトリは web は 3 種・cms は 4 種に固定（新設は要レビュー）。
- feature は `index.ts` 公開出口の固定スケルトン（`index.ts` / `*.astro` / `components/` / `lib/`）。
- 「1 箇所で使う＝同居、2 箇所以上＝shared へ」の colocation 規則。

### 5.4 テストハーネス
- **vitest**: `domain/rules`・`operations` の単体テスト（framework 非依存なので書きやすい）。
- **contract test**: adapter が `ContentClient` を正しく実装するか（HTTP 層を mock）。
- **型テスト**: 中立 DTO と `cms-schema` の乖離を CI で検知（type-level assertion）。
- **Playwright**: 管理画面（Phase 0/1）。
- これらを `turbo test` で一括、`quality.yml`（PR で typecheck/test/lint/dependency-cruiser）でゲート。

### 5.5 ガードレール（CI gates）
- PR ごと: typecheck / test / lint / dependency-cruiser / （変更分のみ）turbo filter。
- `--frozen-lockfile`、strict TS（`noUncheckedIndexedAccess` 等）。
- pre-commit: lint + format。

---

## 6. 検証要（PoC）
1. dependency-cruiser の `features 相互 import 禁止` ルール（正規表現での「自 feature 除外」）。
2. `ContentClient` port と `@tanstack/cms-client` の型の整合（手動 DTO でなく生成にできるか）。
3. `tanstack-cms export` で全コンテンツ（メディア含む）が取り出せるか（ロックイン回避の実地確認）。
