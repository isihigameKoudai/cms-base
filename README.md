# cms-base

自前ホスティングの汎用 CMS 基盤。TanStack CMS をエンジンに、Fly.io + Neon + Cloudflare（R2/CDN）+ Astro の構成で、**1案件＝1デプロイの横展開可能**な設計。

> **ステータス**: 設計中（実装前）

## スタック

| 層 | 採用 |
|---|---|
| CMS | TanStack CMS（TanStack Start + TanStack DB）→ Fly.io（Node 22） |
| DB | Neon（Postgres, serverless） |
| メディア | Cloudflare R2 + CDN（sharp で WebP/AVIF 変換） |
| 公開サイト | Astro 7 + Cloudflare Workers（Static Assets、純 SSG 開始） |
| IaC | Pulumi（TS） |
| CI/CD | GitHub Actions（Turbo 差分デプロイ） |
| 認証 | Cloudflare Access（Zero Trust SSO） |
| コンテンツ | 非エンジニア編集者想定（ブロックエディタ＋レビューキュー） |

## 設計ドキュメント

- [DESIGN.md](DESIGN.md) — 全体設計・ADR・確定事項・リスク
- [docs/common-schema-v1.md](docs/common-schema-v1.md) — 共通スキーマ初版（コレクション/ブロック）
- [docs/iac-pulumi.md](docs/iac-pulumi.md) — IaC 設計
- [docs/cicd.md](docs/cicd.md) — CI/CD 設計
- [docs/astro-delivery.md](docs/astro-delivery.md) — 公開サイト配信設計
- [docs/handoff.md](docs/handoff.md) — 実装着手ガイド（bootstrap・認証実装・PoC 確認チェックリスト）
- [docs/structure.md](docs/structure.md) — ディレクトリ構造（features/shared・ports&adapters・AI 境界）
- [AGENTS.md](AGENTS.md) — AI/開発者向けリポジトリ運用ガイド
- [architecture.html](architecture.html) — アーキテクチャ図

## リポジトリ構成（予定）

```
apps/<site>/{cms,web}   # 案件ごと（CMS = TanStack Start / 公開 = Astro）
packages/cms-schema     # 共通スキーマ / ブロック（semver 共有）
infra/                  # Pulumi（案件・環境別 stack）
scripts/                # scaffold / deploy / backup
```
