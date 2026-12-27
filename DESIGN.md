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
| コンテンツ | 汎用（ブログ/コーポレート/一覧/リッチ） | 案件依存スキーマを増やさず共通基盤に寄せる |
| 実行 | **Fly.io（Node 22.13+ / Docker）** | マネージド・fly.toml・Tokyo リージョン・sharp 可・IaC 親和 |
| DB | Neon（Postgres, serverless） | ブランチ・自動 PITR・接続プールをマネージドで |
| メディア | Cloudflare R2 + CDN | S3互換・egress 無料・CDN と同面で完結 |
| 画像変換 | sharp（有効化） | microCMS 相当の WebP/AVIF 自動配信 |
| リポジトリ | `cms-base` モノレポ（cms + web 同居） | 共通スキーマを共有しつつ案件は独立デプロイ |
| 公開サイト | **Astro 7 + Cloudflare Workers** | 静的 first・ミニマル・route caching で部分更新 |
| IaC | **Terraform** | 宣言的リソース群・エコ最大・採用実績重視 |

---

## 1. 目的・ゴール・非ゴール

### ゴール
1. **microCMS を自前ホスティング CMS で置き換える**（SaaS 依存をやめ、運用・データを自前で握る）。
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
│  GitHub Actions（CI/CD） ／ Terraform（IaC）               │
│  cms-base モノレポ: apps/<site>/{cms,web} × packages/*      │
└───────────────────────────────────────────────────────────┘
```

- **CMS アプリ**（Fly.io 上の TanStack Start）と**公開サイト**（Astro on Cloudflare Workers）は別オリジン。公開サイトは `@tanstack/cms-client` で `/api/cms/v1` を読む（匿名 read は公開済みのみ）。
- 管理画面は `createRoutes(definition, { public: false })` で admin + API のみ mount（公開ページは CMS 側に持たせない）。

---

## 3. インフラ設計

### 3.1 実行ホスト: Fly.io（確定）

- **Fly.io（Tokyo リージョン）**。理由: マネージド（OS/パッチ不要）、`fly.toml` で宣言的、Terraform の Fly provider で IaC 化、Docker ビルド前提で **sharp が確実に動く**、零コストでも auto-heal／スケールアウト（マシン増設）の出口がある。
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

---

## 4. セキュリティ設計

### 4.1 認証（編集者）★未確定

TanStack CMS は `auth.getUser({ request })` で IdP を持ち込み。候補:

| 方式 | 長所 | 短所 | 推奨度 |
|---|---|---|---|
| **Cloudflare Access（Zero Trust）を /admin の手前に** | 無料50人・ログインUI不要・admin隔離・per-client入れ替え可 | Access JWT（`Cf-Access-Jwt-Assertion`）を auth.getUser で検証する実装 | ★横展開に最適 |
| **Clerk** | 最小コード・UX最良・org対応 | 有料（MAU課金）・ベンダー | 予算あれば最速 |
| **Kinde / Auth.js** | 無料 or 自前・柔軟 | 統合・保守を自前 | コスト最優先 |

**推奨（仮）**: Cloudflare Access（SSO＋ゼロトラスト）で admin を前段遮断＋ `auth.getUser` で email→ロールをマッピング。すでに Cloudflare を使う前提で追加コストほぼ無し、横展開に強い。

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
- 秘密は環境変数で注入。Terraform の sensitive 出力 or 外部ストア（Doppler/sops）から。`.env` はコミットしない。

### 4.7 WAF / DDoS

- Cloudflare（無料枠）全面。WAF・レート制限・DDoS・ボット対策。オリジンは Cloudflare IP のみ許可。

---

## 5. データモデル（汎用スキーマ）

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

- **Astro 7 + Cloudflare Workers**（`@astrojs/cloudflare`）。注意: Astro は **Cloudflare Pages サポートを廃止**し Workers に一本化（2026時点）。Pages 製品自体は残るが本設計では Workers を採用。
- デフォルトは**完全静的（SSG）**。JS は React/Vue 島だけ必要な箇所に配信。
- コンテンツは TanStack CMS API を読む。SSG は build 時に `@tanstack/cms-client`（`mode:'live'`）で取得し `getStaticPaths` を生成。または Astro のカスタム loader で CMS から取り込む。

### 6.2 部分生成（「更新したものだけ」）

3 段階で選べる（まずは A から始めるのが綺麗）:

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
| サーバー | Fly は再デプロイ可 + Terraform 再適用 | — | `fly deploy` |

- cattle not pets: Fly アプリはステートレス（Postgres=R2 外部）で再構築復旧。DR 手順は Terraform + playbook。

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
├─ apps/
│  └─ <site-a>/
│     ├─ cms/            # TanStack Start（admin+API）→ Fly.io
│     └─ web/            # 公開サイト（Astro）→ Cloudflare Workers
├─ packages/
│  ├─ cms-schema/        # 共通コレクション・ブロック・renderers（semver）
│  ├─ cms-ops/           # 独自 operation / 認可述語
│  ├─ ui/                # 共通コンポーネント
│  └─ config/            # ESLint/TS/Prettier
├─ infra/                # Terraform（案件別 workspace）
└─ scripts/              # scaffold / deploy / backup
```

- 共通スキーマは `packages/cms-schema` を semver 共有。各案件はピン留めしてアップグレード PR で追随。
- **cms と web を同じリポに同居**し、共通スキーマの型を両者が参照（契約が 1 箇所）。

### 8.2 IaC = Terraform（確定）

- Terraform で管理する対象: **Fly（アプリ）／ Neon（DB・ブランチ・接続）／ Cloudflare（R2・ゾーン・DNS・WAF・Access ポリシー・Workers）**。いずれも公式/準公式 provider あり。
- workspace を案件・環境（`<site>-prod` / `<site>-staging`）で分離。
- （比較: Pulumi は TS 等の実言語で書く IaC。ループ・抽象化・型・単体テストが楽なのが利点だが、今回は宣言的リソース群なので HCL の Terraform で十分。ADR-0005 参照。）

### 8.3 シークレット注入

- Terraform `sensitive` 出力 or Doppler/sops → デプロイ先環境変数へ（`DATABASE_URL`/`DIRECT_DATABASE_URL`/`S3_*`/IdP）。

### 8.4 CI/CD（GitHub Actions）

- **差分デプロイ**: Turborepo 変更検知で `apps/<site>` 単位の pipeline（matrix）。
- CMS（Fly）: lint/type/test → `fly deploy` → migrate → `/health` 200 smoke → 失敗 rollback。
- Web（Workers）: build → `wrangler deploy`。
- webhook 再検証系は web 側に `/api/revalidate` route を持たせる。

### 8.5 新案件追加プレイブック

```bash
pnpm scaffold ./apps/next-client      # テンプレ生成
terraform workspace new next-client    # Fly/Neon/R2/DNS/WAF 一括生成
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
| microCMS からの移行 | コンテンツ・リッチテキスト変換 | 公式マイグレーションスキルは microCMS 対象外→自前で変換レイヤー（★要計画） |

---

## 10. 意思決定ログ（ADR）

- [ADR-0001] エンジンに TanStack CMS 採用（自作せず薄く包む）
- [ADR-0002] 1案件＝1デプロイ（マルチテナントは採らない）
- [ADR-0003] 実行は Node（Workers は sharp/SSE で不採択）→ **Fly.io**
- [ADR-0004] 配信は疎結合ヘッドレス（`public:false` で admin+API のみ）
- [ADR-0005] IaC は **Terraform**（Pulumi の実言語優位は今回不要と判断）
- [ADR-0006] 公開サイトは **Astro + Cloudflare Workers**（Pages は Astro 側で廃止、静的 first + route caching）

---

## 11. 未確定事項（次に詰める）

1. **認証方式**（Cloudflare Access vs Clerk vs Kinde/Auth.js）… 権限/ワークフロー設計に直結
2. **microCMS からのコンテンツ移行**（スキーマ対応表 + リッチテキスト変換レイヤー）
3. **公開サイトの初期方式**（純 SSG＝段階A から始めるか、いきなり route caching＝段階B か）
4. **共通スキーマ `packages/cms-schema` の初版 scope**（まずどのコレクションを共通化するか）

---

## 12. ロードマップ（実装はこの後）

- **Phase 0**: ローカル PoC（PGlite で blog を動かし、スキーマ・ブロック・権限を検証）
- **Phase 1**: 単一サイト本番化（Fly + Neon + R2 + sharp、監視・バックアップまで）
- **Phase 2**: モノレポ化＋共通 `cms-schema` 抽出＋Terraform テンプレ化
- **Phase 3**: 2〜3 案件で横展開（CI/CD matrix・新案件プレイブック・SLO 運用の型）
