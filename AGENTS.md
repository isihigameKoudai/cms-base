# AGENTS.md — リポジトリ運用ガイド（AI / 開発者 共通）

このリポジトリは **AI エージェントが安全にコードを書けること**を前提に構造化されています。作業前にこのファイル（と `docs/structure.md`）を読んでください。

## 原則

1. **ロックイン回避は境界で担保**。`@tanstack/*` は `adapters/`（CMS）と Web の adapter 1 ファイルにのみ閉じ込める。
2. **Web は engine 非依存**。`packages/cms-contract` の port にのみ依存する。
3. **境界は CI で強制**（dependency-cruiser / eslint no-restricted-imports）。文書の注意書きではなく機械ルールが正。

## ディレクトリマップ（どこに何を置くか）

| 何を書くか | 置き場所 |
|---|---|
| スキーマ（TanStack 定義） | `packages/cms-schema/` |
| 中立契約（port + DTO 型） | `packages/cms-contract/` |
| 共通リント/tsconfig | `packages/config/` |
| 案件固有 collection | `apps/<site>/cms/src/domain/collections/` |
| ドメインルール・認可述語 | `apps/<site>/cms/src/domain/rules/` |
| カスタム operation | `apps/<site>/cms/src/operations/` |
| 認証（Cloudflare Access） | `apps/<site>/cms/src/adapters/auth/` |
| storage/media 生成 | `apps/<site>/cms/src/adapters/{storage,media}/` |
| TanStack との結線 | `apps/<site>/cms/src/adapters/engine/` + `cms.config.ts` |
| Web の機能 | `apps/<site>/web/src/features/<name>/` |
| Web の横断共通 | `apps/<site>/web/src/shared/` |
| Web のルート | `apps/<site>/web/src/pages/`（薄く保つ） |

## 禁止事項（違反は CI が落とす）

- ❌ `apps/*/web/src` から `@tanstack/*` を直接 import する（→ `shared/lib/cms.ts` の adapter 経由のみ）。
- ❌ `packages/cms-contract` が `@tanstack/*` に依存する。
- ❌ `apps/*/cms/src/{domain,operations}` が engine に依存する。
- ❌ feature 同士を直接 import する（依存は `shared/` 経由、または対象の `index.ts` 経由）。
- ❌ `src/` 直下に新しいトップレベルディレクトリを作る（web は pages/features/shared、cms は domain/operations/adapters/routes）。

## 作業手順（レシピ）

### feature を追加する（Web）
1. `src/features/<name>/` を作成（固定スケルトン: `index.ts` / 表示 `.astro` / `components/` / `lib/`）。
2. `index.ts` で公開 API を絞る（外部へは index 経由のみ）。
3. `src/pages/` に薄いエントリを追加して feature を呼ぶ。
4. 2 feature 以上で使う共通部が出たら `src/shared/` へ引き上げる。

### collection を追加する（CMS）
1. 共通なら `packages/cms-schema`、案件固有なら `apps/<site>/cms/src/domain/collections/` に `defineCollection` を追加。
2. `cms.definition.ts` で merge。
3. `seoField()` を公開コレクションに装着。

### operation / ルールを追加する（CMS）
1. framework 非依存の pure 関数として `domain/rules/` or `operations/` に書く。
2. `@tanstack/*` を import しないこと（engine は adapters/ の責務）。

## 検証

- `pnpm turbo test` … 単体 + contract test
- `pnpm turbo lint` / `typecheck` … ガードレール
- dependency-cruiser が境界違反を検出（CI）

> 詳細は `docs/structure.md`、設計判断は `docs/../DESIGN.md` を参照。
