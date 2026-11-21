# AGENTS.md

## Commands

パッケージマネージャーは pnpm。`pnpm install --frozen-lockfile` で入れる（lockfile は変えない）。pnpm のストアはワークスペースの外にあるため、インストールはサンドボックスの外で実行する必要がある。

- 型チェック: `pnpm check`（`wrangler types` → `astro check` → `tsc --noEmit`）
- ビルド: `pnpm build`
- 開発サーバー: `pnpm dev`（ローカル管理画面 `/admin` もここでだけ動く）
- D1 マイグレーション（ローカル）: `pnpm db:migrate:local`

テスト、リンター、フォーマッターは導入していない。

## Done

`pnpm check` と `pnpm build` が両方通れば完了とする。

## Don't

- `pnpm deploy` と `pnpm db:migrate:remote` は本番に反映されるため、ユーザーに頼まれたときだけ実行する。どちらも `env -u CLOUDFLARE_API_TOKEN` で他アカウントのトークンを外し、`wrangler.jsonc` の `account_id` に固定している。この指定は消さない。
- `worker-configuration.d.ts` は `wrangler types` の生成物なので手で編集しない。バインディングや vars を足すときは `wrangler.jsonc` を直して `pnpm types` を実行する。
- `Astro.locals.runtime` は @astrojs/cloudflare v13 で廃止されたので使わない。Cloudflare のバインディングや環境変数は `src/lib/env.ts` の `env` から取り出す。
- 管理画面（`src/admin/`、`integrations/local-admin.mjs`）は `astro dev` のときだけルートが追加される。ページや API から import して本番ビルドに含めない。
- `docs/` と `ref/` は公開しない作業メモで、gitignore 済み。コミットに含めない。

## Pitfalls

- `pnpm check` は `.dev.vars` に `TURNSTILE_SECRET` が無いと `src/lib/turnstile.ts` で型エラーになる。`wrangler types` が `.dev.vars` からシークレットの型を作るため、新しいワークツリーではこの理由で失敗する。
- 本番の動画は必ず `/video/<file>` ルート（`src/lib/media.ts` が URL を切り替える）を通す。静的アセットは Range に 206 を返さず、Safari で再生できなくなる。
- 作品のスキーマは `src/content/work-schema.mjs` を `content.config.ts` と `local-admin.mjs` で共有している。zod は呼び出し側から渡す（Astro 側は `astro/zod`、Node 側は `zod`）。項目を足したら `local-admin.mjs` の `FIELD_ORDER` も更新する。
- 静的アセットは 1 ファイル 25MB まで。動画やポスターはこれを超えないようにする。
- CSP は `astro.config.mjs` の `security.csp`（`<meta>` で出力）と `src/middleware.ts`・`public/_headers`（レスポンスヘッダー）に分かれている。外部のオリジンを足すときは両方を見直す。
