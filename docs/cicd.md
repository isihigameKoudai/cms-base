# CI/CD パイプライン設計

> ステータス: 設計（実装前） ／ 最終更新: 2026-12-27
> 前提: モノレポ（pnpm + Turborepo）、CMS は Fly.io、Web は Cloudflare Workers、IaC は Pulumi。

---

## 1. ワークフロー構成

| workflow | トリガー | 内容 |
|---|---|---|
| `quality.yml` | 全 PR | lint / typecheck / test（Turborepo 差分のみ） |
| `cms-deploy.yml`（reusable） | merge → main（path filter） | CMS を Fly へデプロイ（migrate→deploy→smoke→rollback） |
| `web-deploy.yml` | merge → main（path filter） | Astro build → wrangler deploy（Workers） |
| `infra.yml`（Pulumi） | infra/ の変更 | pulumi preview（PR）/ pulumi up（merge） |

- **差分デプロイ**: `dorny/paths-filter` で「どの `apps/<site>` に変更があったか」を検知し、該当案件だけ deploy（matrix）。
- Turborepo で `--filter=...[origin/main]` により変更依存のタスクだけ実行。

---

## 2. CMS デプロイ（Fly）ステップ詳細

重要な順序: **マイグレーションを新インスタンス起動より前に**（advisory lock / スキーマ整合のため）。

```
1. setup          node 22 + pnpm + deps
2. quality        turbo lint/type/test --filter=<site>-cms
3. build          docker build（node:22-slim + sharp 固定）
4. migrate        pnpm --filter <site>-cms migrate（DIRECT_DATABASE_URL で実行）
5. deploy         flyctl deploy --app cms-<site>
6. smoke          curl /api/cms/v1/health == 200（5xx なら失敗）
7. rollback       失敗時 fly releases rollback / 前イメージへ
```

- **migrate は CI 内で DIRECT_DATABASE_URL に対して実行**（Neon の direct 接続）。アプリは pooled 接続。
- **rollback**: Fly はリリース単位で前バージョンへ戻せる。migrate が破壊的な場合はロールバック手順を playbook に明記（Phase 0 で確定）。

### cms-deploy.yml（reusable スケルトン）

```yaml
name: CMS deploy (reusable)
on:
  workflow_call:
    inputs:
      site: { required: true, type: string }
      env:  { required: true, type: string }   # prd | stg
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm turbo lint typecheck test --filter=${{ inputs.site }}-cms
      - run: pnpm --filter ${{ inputs.site }}-cms migrate
        env:
          DIRECT_DATABASE_URL: ${{ secrets[format('{0}_DIRECT_DB_URL', inputs.env)] }}
      - uses: superfly/flyctl-actions/setup-flyctl@master
      - run: flyctl deploy --app cms-${{ inputs.site }}
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
      - name: Smoke
        run: curl --fail https://cms.${{ inputs.site }}.example.com/api/cms/v1/health
```

---

## 3. Web デプロイ（Astro → Workers）

```
1. setup   node 22 + pnpm + deps
2. build   turbo build --filter=<site>-web（astro build / output=static）
3. deploy  wrangler deploy（Static Assets として Workers へ）
```

```yaml
steps:
  - run: pnpm turbo build --filter=${{ inputs.site }}-web
    env:
      CMS_URL: ${{ secrets.CMS_URL }}        # ビルド時に CMS を read するため必要
      CMS_API_KEY: ${{ secrets.CMS_API_KEY }} # 非公開 read が必要な場合のみ
  - uses: cloudflare/wrangler-action@v3
    with:
      apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
      command: deploy
      workingDirectory: apps/${{ inputs.site }}/web
```

- **ビルド時に CMS を read**（SSG）するため、CMS の origin と（必要なら）read 用 API key を secret で渡す。

---

## 4. IaC（Pulumi）パイプライン

```yaml
# PR: preview で差分レビュー
- run: pulumi preview
  env: { PULUMI_ACCESS_TOKEN: ${{ secrets.PULUMI_ACCESS_TOKEN }} }

# merge: apply
- run: pulumi up --yes
```

- 対象 stack は `<site>-prd` / `<site>-stg`。`infra/` 配下の変更で発火。

---

## 5. Secrets / 認証

| 秘密 | 用途 | 注入 |
|---|---|---|
| `FLY_API_TOKEN` | Fly デプロイ | GitHub Secret（or Fly OIDC） |
| `CLOUDFLARE_API_TOKEN` | R2/WAF/Wrangler | GitHub Secret |
| `PULUMI_ACCESS_TOKEN` | Pulumi up | GitHub Secret |
| `*_DIRECT_DB_URL` | マイグレーション | GitHub Secret（環境別） |
| `CMS_URL` / `CMS_API_KEY` | Astro ビルド時 read | GitHub Secret / env |

- 可能なら **OIDC**（GitHub → Cloudflare/Fly/Neon）にして長命トークンを排除（Phase 0 で可否確認）。

---

## 6. 環境分離とガード

- `main` 保護ブランチ。deploy は merge 後に限定。
- `-stg` は preview 環境、`-prd` は手動 approve（`environment: prd` で approval gate）を推奨。
- デプロイ前 smoke、失敗時は通知（Slack/メール）+ 自動 rollback。

---

## 7. PoC で確認・確定

1. Fly の blue-green と `migrate` の順序（破壊的 migration 時の安全化）。
2. `fly releases rollback` の実挙動。
3. GitHub ↔ Cloudflare/Fly/Neon の OIDC 可否。
4. Turborepo `--filter` と paths-filter の組み合わせで「差分だけ走る」ことの確認。
