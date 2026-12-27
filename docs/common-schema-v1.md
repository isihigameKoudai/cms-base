# 共通スキーマ初版（packages/cms-schema v0.1）スコープ仕様

> ステータス: 設計（実装前） ／ 最終更新: 2026-12-27
> API は公式 `examples/blog` の実装（`defineCollection` / `defineBlock` / `seoField` / `redirectsCollection`）を検証済み。
> 汎用CMS基盤「cms-base」の複数案件で共有する最小・共通のコレクションとブロックの定義。

---

## 0. スコープの方針（Premature abstraction を避ける）

- 初版は「どの案件でもまず要る」最小セットだけ共通化する。
- 案件固有（商品・料金・FAQ・求人・実績・独自ブロック）は各案件の `apps/<site>/cms` に上乗せし、**共通パッケージには入れない**。
- ブロックは公式例で実績のある 7 種に絞り、table/embed/columns 等は必要になった案件（or v0.2）で追加する。

---

## 1. コレクション（6 + redirects）

| name | label | 用途 | 特記事項 |
|---|---|---|---|
| `page` | 固定ページ | 会社概要・採用・LP 等 | `blocks` 本文、ルートは `/` |
| `post` | 記事 | ブログ/ニュース | `markdown` 本文 |
| `category` | カテゴリ | 記事の分類（編集者が管理） | relation で参照 |
| `author` | 執筆者 | 著者プロフィール | relation で参照 |
| `navigation` | ナビゲーション | メニュー定義 | v0.1 は json 仮実装 |
| `setting` | サイト設定 | サイト名・説明・OGP（1件） | シングルトン運用 |
| `redirect` | リダイレクト | slug 変更時の 301 | `redirectsCollection()` |

---

## 2. フィールド定義（コード）

```ts
// packages/cms-schema/src/index.ts
import {
  defineCmsDefinition,
  defineCollection,
  redirectsCollection,
  seoField,
} from '@tanstack/cms-core/definition'
import { defineBlock } from '@tanstack/cms-core'

// ---- 共通ブロック（blockTypes）----
export const blockTypes = [
  defineBlock({ type: 'hero', label: 'ヒーロー', fields: [
    { name: 'heading', label: '見出し', type: 'text' },
    { name: 'subheading', label: '補足', type: 'text' },
    { name: 'image', label: '背景画像', type: 'image' },
  ] }),
  defineBlock({ type: 'richText', label: 'リッチテキスト', fields: [
    { name: 'markdown', label: '本文 (markdown)', type: 'markdown' },
  ] }),
  defineBlock({ type: 'image', label: '画像', fields: [
    { name: 'image', label: '画像', type: 'image' },
    { name: 'caption', label: 'キャプション', type: 'text' },
  ] }),
  defineBlock({ type: 'cta', label: 'CTA', fields: [
    { name: 'heading', label: '見出し', type: 'text' },
    { name: 'label', label: 'ボタン文言', type: 'text' },
    { name: 'href', label: 'リンク', type: 'text' },
  ] }),
  defineBlock({ type: 'callout', label: '強調', fields: [
    { name: 'tone', label: 'トーン', type: 'select', options: ['note', 'tip', 'important', 'warning', 'caution'] },
    { name: 'title', label: 'タイトル', type: 'text' },
    { name: 'markdown', label: '本文 (markdown)', type: 'markdown' },
  ] }),
  defineBlock({ type: 'code', label: 'コード', fields: [
    { name: 'language', label: '言語', type: 'text' },
    { name: 'filename', label: 'ファイル名', type: 'text' },
    { name: 'code', label: 'コード', type: 'textarea' },
  ] }),
  defineBlock({ type: 'quote', label: '引用', fields: [
    { name: 'text', label: '引用', type: 'textarea' },
    { name: 'attribution', label: '出典', type: 'text' },
  ] }),
]

// ---- コレクション ----
const category = defineCollection({
  name: 'category', label: 'カテゴリ', titleField: 'name',
  fields: [
    { name: 'name', label: '名前', type: 'text', required: true },
    { name: 'slug', label: 'スラッグ', type: 'slug', from: 'name' },
    { name: 'description', label: '説明', type: 'textarea' },
  ],
})

const author = defineCollection({
  name: 'author', label: '執筆者', titleField: 'name',
  fields: [
    { name: 'name', label: '名前', type: 'text', required: true },
    { name: 'slug', label: 'スラッグ', type: 'slug', from: 'name' },
    { name: 'avatar', label: 'アバター', type: 'image' },
    { name: 'bio', label: 'プロフィール', type: 'markdown' },
  ],
})

const page = defineCollection({
  name: 'page', label: '固定ページ', titleField: 'title', imageField: 'hero',
  path: (doc, id) => (doc.slug === '/' ? '/' : `/p/${id}`),
  fields: [
    { name: 'title', label: 'タイトル', type: 'text', required: true },
    { name: 'slug', label: 'スラッグ', type: 'slug', from: 'title' },
    { name: 'hero', label: 'ヒーロー画像', type: 'image' },
    { name: 'blocks', label: '本文', type: 'blocks' },
    { name: 'published', label: '公開', type: 'boolean' },
    seoField(),
  ],
})

const post = defineCollection({
  name: 'post', label: '記事', titleField: 'title', bodyField: 'body',
  summaryField: 'excerpt', bylineField: 'author', dateField: 'publishedDate',
  schemaType: 'BlogPosting',
  path: (_doc, id) => `/post/${id}`,
  admin: { columns: ['author', 'category'] },
  fields: [
    { name: 'title', label: 'タイトル', type: 'text', required: true },
    { name: 'author', label: '執筆者', type: 'relation', collection: 'author' },
    { name: 'category', label: 'カテゴリ', type: 'relation', collection: 'category' },
    { name: 'tags', label: 'タグ', type: 'multiselect', options: ['tech', 'news', 'design', 'business'] },
    { name: 'publishedDate', label: '公開日', type: 'date' },
    { name: 'hero', label: 'アイキャッチ', type: 'image' },
    { name: 'excerpt', label: '抜粋', type: 'textarea' },
    { name: 'body', label: '本文', type: 'markdown' },
    { name: 'published', label: '公開', type: 'boolean' },
    seoField(),
  ],
})

const navigation = defineCollection({
  name: 'navigation', label: 'ナビゲーション', titleField: 'name',
  fields: [
    { name: 'name', label: '名前', type: 'text', required: true },
    // v0.1: [{ label, href }, …] を json で仮実装。構造化（array/group）は PoC で API 確認後に v0.2 へ。
    { name: 'items', label: '項目', type: 'json' },
  ],
})

const setting = defineCollection({
  name: 'setting', label: 'サイト設定', titleField: 'siteName',
  fields: [
    { name: 'siteName', label: 'サイト名', type: 'text', required: true },
    { name: 'description', label: '説明', type: 'textarea' },
    { name: 'ogImage', label: 'OGP画像', type: 'image' },
  ],
})

export const definition = defineCmsDefinition({
  collections: [category, author, page, post, navigation, setting, redirectsCollection()],
})
```

---

## 3. 共通ブロック一覧（v0.1 = 7 種）

| type | 用途 | フィールド |
|---|---|---|
| `hero` | トップヒーロー | heading / subheading / image |
| `richText` | 本文 | markdown |
| `image` | 画像 | image / caption |
| `cta` | ボタン | heading / label / href |
| `callout` | 注意・強調 | tone(select) / title / markdown |
| `code` | コード | language / filename / code(textarea) |
| `quote` | 引用 | text / attribution |

**v0.1 に含めない（案件固有 or v0.2）**: table / embed / columns / 商品カルーセル / 地図 / サードパーティ埋め込み。

---

## 4. SEO と公開挙動

- `seoField()` を公開コレクション（`page` / `post`）に装着。title/description/OG image は一括管理。
- `redirectsCollection()` で slug 変更時に 301 を自動維持。
- 各公開コレクションに `published: boolean` を持たせ、公開/非公開を明示（チームで分かりやすくする運用上のフラグ）。
- 予約公開（`publishAt`/`unpublishAt`）・リビジョン・レビューキューは engine 標準（スキーマ外で効く）。

---

## 5. 範囲外（各案件 apps/<site>/cms に上乗せ）

- 商品・料金・FAQ・求人・イベント・実績 等のドメインコレクション。
- 案件固有ブロック、独自の operation / 認可ルール。
- `navigation.items` の構造化（array/group）は共通化してからでも良い（要 PoC 確認）。

---

## 6. versioning と消費

- semver（v0.1.0 スタート）。collection/block の**追加 = minor**、field 型変更・削除など**破壊的変更 = major**。
- 各案件は `packages/cms-schema` のバージョンを pin し、アップグレード PR で追随。
- cms 側: `import { definition, blockTypes } from '@repo/cms-schema'` → `defineCms(definition, { storage, blockTypes, … })`。
- web 側（Astro）: 同じ `definition` から型を推論して `getStaticPaths` / loader を型安全に書く。

---

## 7. PoC（Phase 0）で確認・確定すること

1. `slug` の一意制約（`unique: true`）と `index` の振る舞い。
2. `relation` 単数（`many` 省略時）の挙動。
3. `navigation.items` を `array`/`group` で構造化できるか（できれば v0.2 で置換）。
4. `seoField()` の生成するフィールド構成（title/description/OG の実名）。
5. ブロックの `_type` ディスクリミネータと公開側 `defineRenderers` の対応。
