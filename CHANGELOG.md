# Changelog

## 0.2.0

Approval mode and workspaces: `posts.submit`, `posts.approve`, `posts.reject` and `workspaces.workspace_get`
(`GET /api/workspaces/current`), `approval` on posts and the `approval_status` filter on `posts.list`.

## 0.1.0

First release: every endpoint of the Ampost API (generated from `openapi.json`), `Ampost::Client` with
retries, idempotency keys, typed errors, pagination (`Ampost::Page`) and `media.upload`. Ruby 3.1+, no
runtime dependencies.
