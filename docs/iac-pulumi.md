# IaC（Pulumi）設計

> ステータス: 設計（実装前） ／ 最終更新: 2026-12-27
> 決定: IaC = Pulumi（TS）。Cloudflare は公式 provider、Neon/Fly は community（pin）のため管理範囲を分ける。

---

## 1. 管理範囲の切り分け（重要）

community provider の破損リスクを避けるため、**Fly は Pulumi に入れない**。

| 対象 | 管理手段 | 理由 |
|---|---|---|
| Cloudflare（R2 / DNS / WAF / Access / Workers） | **Pulumi（`@pulumi/cloudflare` 公式）** | 公式 provider で安定 |
| Neon（project / branch / database） | **Pulumi（`@pulumi/neon` community）** | DB 接続は IaC で一括管理したい。pin して使う |
| Fly（app / machine / secret） | **`fly.toml`（リポジトリにコミット）+ `flyctl`（CI 内）** | community provider を避け、宣言は fly.toml で十分 |

- Fly は `fly.toml` + `fly deploy` が実質 IaC（宣言的・再現可能）なので、provider 不要でも横展開は成立する。
- 将来 `@pulumi/fly` が安定したら Pulumi へ寄せてもよい（その時は app のみで secret は config）。

---

## 2. ディレクトリ構成

```
infra/
├─ Pulumi.yaml                      # name: cms-base
├─ Pulumi.<site>-prd.yaml           # stack ごとの config（secret 含む）
├─ Pulumi.<site>-stg.yaml
├─ tsconfig.json
└─ src/
   ├─ index.ts                      # エントリ（stack 名で分岐 or stack ごと）
   ├─ cloudflare.ts                 # R2 / DNS / WAF / Access
   ├─ neon.ts                       # project / branch / database / role
   └─ secrets.ts                    # config --secret の参照・出力
```

---

## 3. プロバイダ

| provider | パッケージ | 種別 | 注意 |
|---|---|---|---|
| Cloudflare | `@pulumi/cloudflare` | 公式 | v6.x。`CLOUDFLARE_API_TOKEN` |
| Neon | `@pulumi/neon`（`kislerdm/neon` 由来） | community | **pin が必須**。Neon 公式 provider（`neondatabase/neon`）移行中 |
| Fly | （不使用） | — | `fly.toml` + `flyctl` |

---

## 4. index.ts（wiring のスケルトン）

```ts
// infra/src/index.ts
import * as pulumi from '@pulumi/pulumi'
import * as cloudflare from '@pulumi/cloudflare'
import * as neon from '@pulumi/neon'
import { config } from './secrets'

const stack = pulumi.getStack()          // e.g. "acme-prd"
const site = stack.split('-')[0]         // "acme"
const env = stack.split('-')[1]          // "prd"

// ---- Cloudflare ----
const bucket = new cloudflare.R2Bucket(`${site}-media`, {
  accountId: config.cloudflareAccountId,
  name: `cms-media-${site}`,
}, { protect: true })                    // 誤削除ガード

const record = new cloudflare.Record(`${site}-media-cname`, {
  zoneId: config.zoneId,
  name: `media.${site}`,
  type: 'CNAME',
  value: '…',                            // R2 public domain or custom
  proxied: true,
})

const accessApp = new cloudflare.AccessApplication(`${site}-admin`, {
  accountId: config.cloudflareAccountId,
  name: `${site}-cms-admin`,
  domain: `cms.${site}.example.com`,      // /admin へのアクセスを遮断
  // session_duration etc. は PoC で確定
})

// ---- Neon ----
const project = new neon.Project(`${site}-db`, {
  name: `cms-${site}`,
  regionId: 'aws-ap-northeast-1',
  // community 由来なので resource/field 名は PoC で確定
})

// 接続文字列は Pulumi Output（secret）として公開サイト/CI へ渡す
export const databaseUrl = project.connectionString!
export const directUrl = project.connectionStringUnpooled!
export const r2PublicUrl = config.r2PublicUrl
export const cmsDomain = accessApp.domain
```

> **注**: Neon/Fly 系は community provider 由来のため、上記の resource 名・field 名は「意図」であり、**PoC（Phase 0）で実在の型を確認して fix** する。Cloudflare の `R2Bucket` / `Record` / `AccessApplication` は安定している。

---

## 5. シークレット管理

- 秘密は `pulumi config set --secret <stack>:dbUrl`（= 暗号化して stack に保存） or **Pulumi ESC**（env/secret 管理）へ。
- 環境変数として CMS アプリへ渡すもの: `DATABASE_URL` / `DIRECT_DATABASE_URL` / `S3_*` / `MEDIA_PUBLIC_URL` / IdP・API key。
- `.env` はコミットしない。ローカル開発は PGlite（DB 不要）＋ 必要なら `.env.local`（gitignore）。

---

## 6. 破壊防止と運用

- 永続リソース（R2 bucket / Neon project）は `protect: true` で誤削除を防ぐ。
- `pulumi preview` を CI の PR チェックで必ず回す（差分レビュー）。
- 環境分離は stack 名（`-prd` / `-stg`）で行い、同一コードで再現（横展開の要）。
- Neon の connection string は秘匿出力にし、CI/CD 側へは GitHub Secrets / OIDC 経由で注入。

---

## 7. PoC で確認・確定

1. `@pulumi/neon` の実際の resource/field 名（`Project`/`Branch`/`Database`/接続文字列の取れ方）。
2. Cloudflare `AccessApplication`/`AccessPolicy` の正確な field。
3. R2 bucket に custom domain を張る設定（`publicUrl` に渡す値の正体）。
4. Fly を `fly.toml` 管理にする際の、シークレット（`DATABASE_URL` 等）の注入方法（`fly secrets set` in CI）。
