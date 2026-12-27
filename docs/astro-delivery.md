# Astro 配信設計（公開サイトが CMS を読む）

> ステータス: 設計（実装前） ／ 最終更新: 2026-12-27
> 決定: Astro 7 + Cloudflare Workers（Static Assets）、純 SSG から開始。route caching は後付け。

---

## 1. 全体像

```
@repo/cms-schema (definition 型)
        │  型を共有
        │
 apps/<site>/web (Astro)
   ├─ src/content.config.ts   … CMS を read する Content Layer loader
   ├─ src/pages/…             … getCollection / getStaticPaths で SSG
   ├─ src/lib/cms.ts          … @tanstack/cms-client の生成（mode:'live'）
   └─ src/pages/api/revalidate.ts … ★将来（コメントとして残す）
```

- ビルド時に `@tanstack/cms-client`（`mode:'live'`＝公開済みのみ）で `/api/cms/v1` を read。
- 静的優先。JS は必要な島だけ。**本番で route caching へ切り替える拡張点をコメントで残す。**

---

## 2. クライアント生成（`src/lib/cms.ts`）

```ts
import { createCmsClient } from '@tanstack/cms-client'

// mode:'live' = 公開済みのみ。下書きを絶対に配信しない。
export const cms = createCmsClient({
  baseUrl: import.meta.env.CMS_URL!,   // https://cms.<site>.example.com
  mode: 'live',
})
```

---

## 3. Content Layer loader（`src/content.config.ts`）

```ts
import { defineCollection } from 'astro:content'
import { cms } from './lib/cms'

const posts = defineCollection({
  loader: () =>
    cms.list({ collection: 'post', limit: 100 }).then((r) =>
      r.items.map((p) => ({
        id: p.id,
        ...p,   // title / slug / body / category / … 型は @repo/cms-schema から
      })),
    ),
})

const pages = defineCollection({
  loader: () =>
    cms.list({ collection: 'page' }).then((r) =>
      r.items.map((p) => ({ id: p.id, ...p })),
    ),
})

export const collections = { posts, pages }
```

- loader は dev では毎リクエスト、build では一度だけ実行（＝SSG の元）。
- ドキュメント型は `@repo/cms-schema` の `definition` から `Register` 経由で推論される（型安全）。

---

## 4. ページ生成

```astro
---
// src/pages/post/[id].astro
import { getCollection } from 'astro:content'
export async function getStaticPaths() {
  const posts = await getCollection('posts')
  return posts.map((p) => ({ params: { id: p.id }, props: { post: p } }))
}
const { post } = Astro.props
---
<h1>{post.data.title}</h1>
```

- `getStaticPaths` が全記事の静的 HTML を生成（純 SSG）。
- 一覧ページは `getCollection('posts')` をソートして描画。

---

## 5. メディア URL の解決

- CMS の image フィールドは media id を返す。配信は `/api/media/<id>`（→ CDN へリダイレクト）。
- 絶対 URL 化して `publicUrl` 基準にする:
  ```ts
  const mediaUrl = (id: string) => `${import.meta.env.MEDIA_PUBLIC_URL}/${id}`
  ```
- 画像は `<Image>` で最適化（幅・フォーマット）するか、CDN 配信をそのまま `src` に使う（sharp 側で WebP/AVIF 化済み）。

---

## 6. プレビュー（下書き確認）

- 本番サイトは `mode:'live'` 固定 → 下書きは出ない。
- 下書き確認は CMS 管理画面のプレビュー（`/preview/$collection/$id` + preview token）を使う。公開サイトに別実装を持たない。

---

## 7. 部分更新（route caching）— 将来・コメントで残す

**「アンコメントだけで有効化」はできない**（要: `output:'server'` + `@astrojs/cloudflare` + cache provider + `/api/revalidate`）。以下を拡張点としてコメントで埋める:

```ts
// ─────────────────────────────────────────────────────────────
// [将来] route caching 有効化時の骨格（Astro 7）
//   1) astro.config へ adapter + output:'server' + cache provider を追加
//   2) 頻更新ルートは on-demand にし、cache ディレクティブを付与
//   3) 下記 /api/revalidate で cache.invalidate({ tags }) を呼ぶ
//
// import { defineConfig } from 'astro/config'
// import cloudflare from '@astrojs/cloudflare'
// export default defineConfig({
//   adapter: cloudflare(),
//   output: 'server',          // 静的優先と両立させる場合は route 単位で prerender 制御
//   cache: { provider: 'cacheCloudflare' },
// })
// ─────────────────────────────────────────────────────────────
```

```ts
// src/pages/api/revalidate.ts —— 将来、CMS の webhook を受けて当該ページだけ無効化
// import type { APIRoute } from 'astro'
// export const POST: APIRoute = async ({ request, context }) => {
//   // 1) TanStack CMS の署名を検証（webhook secret）
//   // 2) ペイロードから slug/collection を特定し、tags を構築
//   //    await context.cache.invalidate({ tags: ['post:slug-123', 'post-index'] })
//   return new Response('ok', { status: 200 })
// }
```

- 集約ページ（一覧・ナビ）は `post-index` のような共通タグで一括無効化（単体だけ消して一覧を古くしない）。
- 純 SSG の間は、webhook を受ける include で **Workers の再デプロイ**をトリガー（＝段階A）。数100ページ規模なら数十秒で完了。

---

## 8. キャッシュヘッダ

- 静的アセット: Astro が hash 付与 → Workors が long-cache を既定適用。
- HTML: 純 SSG は CDN の既定（再デプロイで更新）。将来 on-demand 化時は `Cache-Control` + cache-tag。
- メディア: CMS 側で `immutable, 1y`。

---

## 9. PoC で確認・確定

1. `@tanstack/cms-client` の `list({ limit })` ページング仕様（100 件超の取り方）。
2. `import.meta.env.CMS_URL` の型・環境変数の渡し方（Astro + Cloudflare）。
3. `defineCollection({ loader })` の dev/build の挙動（メディア含む）。
4. `@repo/cms-schema` の型が Astro 側まで通るか（型共有の実際）。
