# Changelog

## 0.4.1

LinkedIn is live on Ampost (personal profiles; no Company Pages or analytics). The README and the generated
descriptions follow the API; no code change.

## 0.4.0

`posts.discard` (`DELETE /api/posts/{postId}`, operation `posts_discard`, formerly `posts_delete`)
discards an unpublished post. `posts.delete` still works as a deprecated alias of it.

The API now returns the plan's post limits, and the descriptions follow it: `posts` and `scheduledPosts` from
`workspaces.workspace_get`, `scheduledPosts` from `posts.create` and `posts.validate`. Queues are on every plan.

## 0.3.0

`media.upload_direct` (`POST /api/media/uploads/direct`): an upload URL for a file you have, PUT it
yourself with no upload page. TikTok is live on Ampost; descriptions, error texts and the CSV import
(`posts.import_csv` warnings, rows and details) follow the API.

## 0.2.0

Approval mode and workspaces: `posts.submit`, `posts.approve`, `posts.reject` and `workspaces.workspace_get`
(`GET /api/workspaces/current`), `approval` on posts and the `approval_status` filter on `posts.list`.

## 0.1.0

First release: every endpoint of the Ampost API (generated from `openapi.json`), `Ampost::Client` with
retries, idempotency keys, typed errors, pagination (`Ampost::Page`) and `media.upload`. Ruby 3.1+, no
runtime dependencies.
