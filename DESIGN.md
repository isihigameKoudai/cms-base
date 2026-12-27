# cms-base — 自前 CMS システム 設計ドキュメント

> **ステータス**: 設計中（実装前） ／ **最終更新**: 2026-12-27
> **エンジン**: TanStack CMS（TanStack Start + TanStack DB）
> **公開サイト**: 疎結合ヘッドレス（Astro 静的サイト、別オリジン）
> **リポジトリ**: `cms-base`（モノレポ）

---

## 0. 確定事項（ADR サマリ）

| 項目 | 決定 | 理由 |
|---|---|---|
| エンジン | TanStack CMS を採用 | スキーマasコード・管理画面自動生成・レビューキュー・MCP を既成で得る |
| 運用モデル | 1案件＝1デプロイ（IaC テンプレ化） | 案件間の故障隔離・データ主権・請求の分離 |
| 編集者 | 非エンジニアも日常編集 | 権限・レビューキュー・UI を本気で設計 |
| 認証 | **Cloudflare Access（Zero Trust SSO）** | admin を前段遮断・無料50人・ログインUI不要・横展開 |
| コンテンツ | 汎用（ブログ/コーポレート/一覧/リッチ） | 案件依存スキーマを増やさず共通基盤に寄せる |
| 実行 | **Fly.io（Node 22.13+ / Docker）** | マネージド・fly.toml・Tokyo リージョン・sharp 可・IaC 親和 |
| DB | Neon（Postgres, serverless） | ブランチ・自動 PITR・接続プールをマネージドで |
| メディア | Cloudflare R2 + CDN | S3互換・egress 無料・CDN と同面で完結 |
| 画像変換 | sharp（有効化） | microCMS 相当の WebP/AVIF 自動配信 |
| リポジトリ | `cms-base` モノレポ（cms + web 同居）・**GitHub / public** | 共通スキーマ共有・案件独立デプロイ・資産公開 |
| 公開サイト | **Astro 7 + Cloudflare Workers（Static Assets）／純 SSG から開始** | 静的 first・ミニマル。部分更新(route caching)は後付け拡張として記録 |
| IaC | **Pulumi（TS）** | CF/Neon を管理。Fly は fly.toml+flyctl（community 回避） |

---

## 1. 目的・ゴール・非ゴール

### ゴール
1. **新規に自前ホスティングの汎用 CMS 基盤を作る**（SaaS 非依存で、運用・データを自前で握る）。
2. **堅牢**: 単一障害点を把握し、バックアップ・復旧・監視が自動化されている。
3. **安全**: 非エンジニア編集者に安心して渡せる権限・レビュー・監査。admin が公開面から漏れない。
4. **汎用**: ブログ・コーポレート・一覧系・リッチコンテンツを共通スキーマ基盤で賄う。
5. **横展開**: 案件ごとに「1サイト＝1デプロイ」を IaC と共通パッケージで少ない手間で再現。

### 非ゴール（やらないこと）
- マルチテナント（1 インスタンスで複数サイト相乗り）。
- 自作 CMS エンジン（TanStack CMS を薄く包むに留める）。
- リアルタイム共同編集・WebSocket 即時同期（SSE は使うが複数インスタンス配信は webhook 化）。
- 高トラフィック大規模（億 PV 級）前提。過剰設計しない。ただしスケールの出口は用意。

---

## 2. システム全体アーキテクチャ

```
┌─────────────── 公開面（ユーザー・静的優先） ───────────────┐
│  閲覧者 → Cloudflare CDN/WAF → Astro(Cloudflare Workers)    │
│         （静的SSG + 部分更新は route caching + cache-tag）   │
└───────────────────────────────────────────────────────────┘
                          │  build時 or on-demand に read
                          │  /api/cms/v1（型付き fetch / 匿名 read）
                          │  ← 公開時 webhook（署名付き）
┌─────────────── CMS 面（運用者） ─────────────────────────┐
│  編集者 → Cloudflare Access(SSO遮断) → Fly.io Node アプリ   │
│         TanStack Start + TanStack CMS（1コンテナ）          │
│          ├ /admin  … 管理画面（React）                      │
│          ├ /api/cms/v1 … 配信 API                          │
│          └ /api/mcp … エージェント連携                        │
│               │        │                                  │
│        Neon (Postgres)   R2 (メディア)                     │
└───────────────────────────────────────────────────────────┘
                          │
┌─────────────── 開発・運用面 ─────────────────────────────┐
│  GitHub Actions（CI/CD） ／ Pulumi（IaC）                   │
│  cms-base モノレポ: apps/<site>/{cms,web} × packages/*      │
└───────────────────────────────────────────────────────────┘
```

- **CMS アプリ**（Fly.io 上の TanStack Start）と**公開サイト**（Astro on Cloudflare Workers）は別オリジン。公開サイトは `@tanstack/cms-client` で `/api/cms/v1` を読む（匿名 read は公開済みのみ）。
- 管理画面は `createRoutes(definition, { public: false })` で admin + API のみ mount（公開ページは CMS 側に持たせない）。

---

## 3. インフラ設計

### 3.1 実行ホスト: Fly.io（確定）

- **Fly.io（Tokyo リージョン）**。理由: マネージド（OS/パッチ不要）、`fly.toml` で宣言的、Pulumi の Fly provider で IaC 化、Docker ビルド前提で **sharp が確実に動く**、零コストでも auto-heal／スケールアウト（マシン増設）の出口がある。
- 1案件＝1 Fly app。メモリ・リージョンは環境変数でパラメータ化。
- 単一リージョンで十分（国内クライアント想定）。可用性を上げるなら `fly scale count 2` + 共有レートリミットストアへ。

### 3.2 Neon（Postgres）

- アプリは **pooled**（`pgbouncer=true`）、マイグレーションは **direct**（`DIRECT_DATABASE_URL`）。`createPostgresStorage({ connectionString, migrationConnectionString })` に分けて渡す（advisory lock / pg_trgm のため）。
- 案件 × 環境（dev/staging/prod）を Neon branch で分離。プレビューはブランチから即作成。
- リージョン `ap-northeast-1`。PITR 有効化（RPO 数分）。

### 3.3 R2 + Cloudflare CDN

- `createS3Media({ bucket, endpoint: 'https://<account-id>.r2.cloudflarestorage.com', publicUrl })`。
- `publicUrl` に Cloudflare custom domain（`media.example.com`）。`/api/media/<id>` が CDN へリダイレクト → long-cache 配信。
- egress 無料（S3 に対する決定的優位）。公開サイトが直接読む場合の CORS を R2 側で設定。

### 3.4 sharp（画像変換）

- `sharp` を有効化し `/api/media/<id>?w=800&format=auto` で WebP/AVIF 自動生成。幅は `IMAGE_WIDTHS` にスナップ。
- ネイティブモジュールなので **Docker イメージ内で固定**（multi-stage、`node:22-slim`）。ホスト差を排除。

### 3.5 ネットワークトポロジ（要点）

- **公開面**: Astro（Workers）と media は Cloudflare CDN。オリジンへは Cloudflare IP のみ許可。
- **CMS 面**: `/admin` 非公開。公開は `/api/cms/v1`（匿名 read）と `/api/media` のみ。
- **TLS**: Cloudflare ↔ オリジン Full (strict)。

### 3.6 Cloudflare 課金の発生タイミング（ほぼ無料で回す）

| サービス | 無料枠 | 課金開始の閾値 |
|---|---|---|
| Workers Static Assets（静的配信） | **無料・無制限**（保存も無料） | 実質なし（20,000 assets / 25MiB 制限内） |
| Workers リクエスト（SSR/on-demand 時） | 100,000回/日・10ms CPU | 超過 → Workers Paid $5/月（10M req 込み） |
| R2 ストレージ | 10 GB/月 | 超 → $0.0185/GB-month（2027/1 値上げ） |
| R2 オペレーション | Class A 100万・Class B 1000万/月 | 超 → $4.50/M・$0.36/M |
| R2 エグレス | **無料（無制限）** | なし |
| Cloudflare Access（SSO） | 50 ユーザー | 超過 |

- 純 SSG の公開サイトは Static Assets = 無料＆無制限（リクエスト量で課金されない）。
- **課金の本命は「on-demand SSR / route caching を有効化した時」**。Worker が毎リクエスト invoke され、100k req/day 超で Paid へ。route caching は CPU を減らすだけで**リクエスト課金は減らない**（キャッシュヒットも同額）。
- R2 はメディア容量 10GB 超が最初の実課金ポイント（画像が多いほど早い）。
- Workers Logs/Observability は 2026/12 から従量（取り込み・保存の無料枠を共有）。
- **別請求（Cloudflare 外）**: Fly.io（CMS、実務数$/月）／ Neon（DB、無料枠超で従量）。こちらが実質先に動く。
- **課金事故を防ぐ手段**: 最強策は「**クレジットカードを登録しない（Free のまま）**」— 上限超過は 429/停止で止まり請求されない。従量に進む時（Workers Paid $5 等）に初めてカード登録し、**Workers / Durable Objects の Spending Limit**（account-wide、閾値で新 invoke をブロック）を設定する。ただし **R2 等の他の従量製品には spending limit が無い**ため、free tier 内に留める or budget alert で検知する。spending limit も厳密な上限ではない（報告遅延で僅かに超過し得る）。

---

## 4. セキュリティ設計

### 4.1 認証（編集者）（確定: Cloudflare Access）

TanStack CMS は `auth.getUser({ request })` で IdP を持ち込む。admin（管理画面）だけを守ればよく、公開 API は匿名 read で成立する。

**メリット/デメリット比較**

| 方式 | メリット | デメリット | コスト |
|---|---|---|---|
| **Cloudflare Access（採用）** | 無料50人・ログインUIを作らない・adminが公開面から物理的に消える・per-clientでIdP差し替え可・Cloudflare前提で追加費ほぼ0 | `auth.getUser` で Access JWT（`Cf-Access-Jwt-Assertion`）を自前検証・ロールはアプリ側でマッピング | 無料（50人） |
| **Clerk** | 最小コードでフル機能（UI/SSO/MFA/セッション/org）・UX 最良 | 有料（MAU課金）・ベンダーロック | 無料枠→従量 |
| **Kinde** | 無料枠が太い（約7,500 MAU 無期限）・SSO/MFA/org | エコ/SDK 成熟度は Clerk よりやや下 | 無料枠大 |
| **Auth.js（自前）** | 完全無料・ベンダー非依存・データ完全自前 | セッション/CSRF/リフレッシュ/MFA/UI を全部保守・Start との adapter が非公式気味 | 無料（開発コスト） |

**決定**: Cloudflare Access。横展開（1クライアント＝1 Access アプリ）・非エンジニア・Cloudflare 前提の三拍子。唯一の手間は「Access JWT 検証」で、薄いヘルパーで共通化する。

### 4.2 認可・ロール

- クライアント担当者 → `author`（下書きのみ → レビューキューへ）。自社/エンジニア → `admin`/`editor`。
- コレクション単位・フィールド単位のアクセス制御。エージェント書き込みは常にレビューキュー経由。

### 4.3 API キー

- サーバー間（ビルド時 read 等）で必要な場合のみ scoped key（`Bearer tscms_…`）。ブラウザバンドルに含めない。

### 4.4 公開 API・CORS

- 匿名 read は `get/list/resolveRedirect/getAuthSession` のみ（公開済みのみ返る）。
- `security.allowedOrigins` に公開サイト origin。読みは `mode: 'live'`。

### 4.5 CSRF・レートリミット・アップロード

- CSRF 標準有効化。レートリミットは単一インスタンスなら in-memory、スケールアウト時は `security.rateLimitStore` を Redis 共有。
- アップロード上限・マジックバイト・SVG サニタイズ。

### 4.6 シークレット管理

- `cms.config.ts` は client/server 両バンドルに含まれるため**秘密は module レベルで読まず関数内で lazy に**。
- 秘密は環境変数で注入。pulumi `config --secret` 出力 or 外部ストア（Doppler/sops）から。`.env` はコミットしない。

### 4.7 WAF / DDoS

- Cloudflare（無料枠）全面。WAF・レート制限・DDoS・ボット対策。オリジンは Cloudflare IP のみ許可。

---

## 5. データモデル（汎用スキーマ）

> 初版の具体的なスコープ（コレクション・フィールド・ブロック・範囲外・versioning）は **`docs/common-schema-v1.md`** に定義。以下は設計方針のみ。

### 5.1 コアコレクション

| collection | 用途 |
|---|---|
| `page` | 固定ページ |
| `post` | 記事/ブログ/ニュース |
| `category` | 分類 |
| `author` | 執筆者 |
| `navigation` | ナビ/メニュー |
| `setting` | サイト全体設定（1件） |

### 5.2 フィールド設計

- `slug`（`unique:true`）＋ `path: (doc,id) => /post/${id}` で公開 URL。
- リッチテキストは**ブロックエディタ**（非エンジニア向け）。共通ブロック = text/image/quote/embed/table/code/callout/columns。`defineRenderers` で公開側と同一見た目。
- SEO 共通フィールド + `seo.siteUrl` + sitemap/robots/JSON-LD。
- リレーション（author↔post, category↔post, page↔blocks）。検索用 `index:true` / 一意 `unique:true`。フルテキストは `pg_trgm`。

### 5.3 locale / i18n

- 既定 `ja`。将来 `en` 追加前提。翻訳は publication と独立管理。

### 5.4 ワークフロー

- 下書き → レビューキュー → 公開。リビジョン復元・予約公開（`publishAt`/`unpublishAt`）・楽観的並行制御（`expectedRevision`）・参照整合。

---

## 6. コンテンツ配信フロー（公開サイト・疎結合・静的優先）

### 6.1 公開サイト = Astro（最小構成）

> 配信の詳細（クライアント生成・loader・型共有・webhook 拡張点）は **docs/astro-delivery.md** を参照。

- **Astro 7 + Cloudflare Workers**（`@astrojs/cloudflare`）。注意: Astro は **Cloudflare Pages サポートを廃止**し Workers に一本化（2026時点）。Pages 製品自体は残るが本設計では Workers を採用。
- デフォルトは**完全静的（SSG）**。JS は React/Vue 島だけ必要な箇所に配信。
- コンテンツは TanStack CMS API を読む。SSG は build 時に `@tanstack/cms-client`（`mode:'live'`）で取得し `getStaticPaths` を生成。または Astro のカスタム loader で CMS から取り込む。

### 6.2 部分生成（「更新したものだけ」）

**確定: 段階 A（純 SSG）から開始**。段階 B（route caching）は「コメントとして設定スニペットを埋めておく」形で残すが、**「アンコメントだけで有効化」はできない**点に注意（`output:'server'` + `@astrojs/cloudflare` アダプタ + cache プロバイダ + `cache.invalidate` を呼ぶ `/api/revalidate` endpoint の追加が必要）。

3 段階:

| 段階 | 方式 | 特徴 |
|---|---|---|
| **A（最初）** | 純 SSG + 再デプロイ | TanStack CMS の webhook → Workers 再デプロイ。数十〜数百ページなら数十秒で済む。最シンプル |
| **B（部分更新）** | on-demand + エッジキャッシュ + cache-tag | Astro 7 route caching。`cache.invalidate({ tags:['post:slug'] })` で当該ページだけ無効化 → 次アクセスで再 render。フルリビルド不要 |
| **C（粒度）** | server islands | ページの dinamik 部分だけ defer。個人化・最新コンテンツ向け |

**webhook の流れ（B）**:
```
TanStack CMS(公開/更新/削除) → 署名付き webhook → Astro /api/revalidate
  → cache.invalidate({ tags: ['post:slug-123', 'post-index'] })
  → 該当ページのみキャッシュ消去 → 次アクセスで再 render + 再キャッシュ
```
- 一覧系・ナビ・タグといった集約ページは `post-index` のように共通タグでまとめて無効化する（単体ページだけ消して一覧を古くしない設計）。
- webhook は TanStack CMS 標準の outbox + リトライ + at-least-once。Astro 側ハンドラは冪等に。

### 6.3 キャッシュ戦略

- media は `immutable, 1y`（CDN キャッシュ）。静的アセットは hash 付与で long-cache（Workers が既定適用）。
- コンテンツは「静的 SSG 部分（再デプロイで更新）＋ on-demand 部分（cache-tag で更新）」のハイブリッド。

### 6.4 プレビュー

- `mode: 'preview'` クライアント or `/preview/$collection/$id`（preview token）で下書き確認。

---

## 7. 運用設計（Ops）

### 7.1 バックアップ / DR

| 層 | 手段 | RPO | 復旧 |
|---|---|---|---|
| DB | Neon PITR | 数分 | ブランチ/時点復元 |
| DB（追加） | `tanstack-cms backup` → R2 cron | 日次 | `import` |
| メディア | R2 | — | 自動 |
| サーバー | Fly は再デプロイ可 + Pulumi 再適用 | — | `fly deploy` |

- cattle not pets: Fly アプリはステートレス（Postgres=R2 外部）で再構築復旧。DR 手順は Pulumi + playbook。

### 7.2 マイグレーション

- deploy 前に `tanstack-cms migrate` を実行（新インスタンス起動前）。スキーマ version は meta テーブル管理。
- コンテンツの versioned migration も collection 単位で宣言可能。

### 7.3 ログ・監視・アラート・SLO

- `defineCms({ logger })` に pino を注入し JSON で stdout。`x-request-id` 相関。Cloudflare Logs / Axiom / Loki へ。
- `/api/cms/v1/health`（稼働 200 / スキーマ未適用 503）で readiness。UptimeRobot / Better Stack で 503 通知。
- SLO: 公開 API 99.9%。アラート=503 連続・バックアップ失敗・webhook デッドレター。

### 7.4 予約公開 / 定期処理

- `runScheduledPublishing()` を cron or Nitro scheduled task で呼ぶ。バックアップ cron も同様。

---

## 8. 横展開（IaC + テンプレート）設計 ★最重要

### 8.1 リポジトリ構成（モノレポ `cms-base`）

```
cms-base/
├─ AGENTS.md             # AI/開発者向け運用ガイド（境界・レシピ）
├─ apps/
│  └─ <site-a>/
│     ├─ cms/            # TanStack Start（admin+API）→ Fly.io
│     └─ web/            # 公開サイト（Astro）→ Workers
├─ packages/
│  ├─ cms-schema/        # TanStack の collection/block 定義（semver）
│  ├─ cms-contract/      # 中立契約（port + DTO 型）★ロックイン回避の中核
│  └─ config/            # ESLint/TS/Prettier
├─ infra/                # Pulumi（案件別 stack）
├─ docs/                 # 設計ドキュメント一式
└─ scripts/              # scaffold / deploy / backup
```

- 共通スキーマは `packages/cms-schema` を semver 共有。各案件はピン留めしてアップグレード PR で追随。
- **cms と web を同じリポに同居**し、共通スキーマの型を両者が参照（契約が 1 箇所）。
- apps 内部の詳細（Web の features/shared、CMS の ports&adapters によるロックイン回避、AI ネイティブの境界強制）は **docs/structure.md** と **AGENTS.md** を参照。

### 8.2 IaC = Pulumi（確定）

> 詳細（provider の切り分け・wiring・secrets）は **docs/iac-pulumi.md** を参照。

- Pulumi（TS）で管理する対象: **Cloudflare（R2・ゾーン・DNS・WAF・Access・Workers）／ Neon（DB・ブランチ・接続）**。**Fly は Pulumi に入れず `fly.toml`（コミット）+ `flyctl deploy` で宣言管理**（community provider の不安定さ回避）。
- stack を案件・環境（`<site>-prd` / `<site>-stg`）で分離。シークレットは `pulumi config --secret` / 外部 store。
- **provider の注意**: Cloudflare は公式（`@pulumi/cloudflare`）で安定。**Neon は community（`kislerdm/neon`、Neon 公式へ移行中）** のためバージョンを pin して使う。Fly は community provider のため不採用（fly.toml + flyctl で十分）。
- （比較: Terraform は HCL のDSL・エコシステム最大。Pulumi は TS の実言語でループ・関数・型・単体テストが書ける。TS 人には Pulumi が馴染む。ADR-0005 参照。）

### 8.3 シークレット注入

- Pulumi `config --secret` 出力 or Doppler/sops → デプロイ先環境変数へ（`DATABASE_URL`/`DIRECT_DATABASE_URL`/`S3_*`/IdP）。

### 8.4 CI/CD（GitHub Actions）

> 詳細（workflow 設計・secrets・rollback）は **docs/cicd.md** を参照。

- **差分デプロイ**: Turborepo 変更検知で `apps/<site>` 単位の pipeline（matrix）。
- CMS（Fly）: lint/type/test → `fly deploy` → migrate → `/health` 200 smoke → 失敗 rollback。
- Web（Workers）: build → `wrangler deploy`。
- webhook 再検証系は web 側に `/api/revalidate` route を持たせる。

### 8.5 新案件追加プレイブック

```bash
pnpm scaffold ./apps/next-client      # テンプレ生成
pulumi stack init next-client         # Fly/Neon/R2/DNS/WAF 一括生成
# シークレット注入 → CI で自動デプロイ → /health 確認
```

---

## 9. リスク / トレードオフ / ロックイン

| リスク | 影響 | 緩和 |
|---|---|---|
| TanStack CMS が新しく pre-1.0 気味 | API/ルート名 breaking | バージョン pin、`packages/cms-schema` で薄く包み局所化、必要時 fork/vendor |
| Neon ベンダー | — | 標準 Postgres + `StorageAdapter` 差し替え可（低ロック） |
| sharp ネイティブ依存 | ビルド差分で壊れる | Docker 内固定 |
| SSE in-process | 複数インスタンスで縮退 | webhook 化寄せ（既定） |
| Astro Workers 化（Pages 廃止） | 過去ナレッジの陳腐化 | Workers 一本で設計、route caching 前提 |
| 非エンジニアの操作事故 | 誤公開・誤削除 | レビューキュー・リビジョン・権限分離・監査ログ |

---

## 10. 意思決定ログ（ADR）

- [ADR-0001] エンジンに TanStack CMS 採用（自作せず薄く包む）
- [ADR-0002] 1案件＝1デプロイ（マルチテナントは採らない）
- [ADR-0003] 実行は Node（Workers は sharp/SSE で不採択）→ **Fly.io**
- [ADR-0004] 配信は疎結合ヘッドレス（`public:false` で admin+API のみ）
- [ADR-0005] IaC は **Pulumi（TS）**（CF+Neon を管理。Fly は fly.toml+flyctl で Pulumi に入れない＝community 回避）
- [ADR-0006] 公開サイトは **Astro + Cloudflare Workers（Static Assets）**（Pages は Astro 側で廃止。純 SSG から開始、route caching は後付け）

---

## 11. 未確定事項（次に詰める）

- 共通スキーマ初版 scope は **`docs/common-schema-v1.md` に具体化済み**（§5 参照）。
- 残る軽微な確認事項は Phase 0（ローカル PoC）で潰す: `array`/`group` の正確な API、`navigation` の構造化、`slug` の `unique`/`index` の挙動、`seoField()` の実フィールド構成。

---

## 12. ロードマップ（実装はこの後）

- **Phase 0**: ローカル PoC（PGlite で blog を動かし、スキーマ・ブロック・権限を検証）
- **Phase 1**: 単一サイト本番化（Fly + Neon + R2 + sharp、監視・バックアップまで）
- **Phase 2**: モノレポ化＋共通 `cms-schema` 抽出＋Pulumi テンプレ化
- **Phase 3**: 2〜3 案件で横展開（CI/CD matrix・新案件プレイブック・SLO 運用の型）
