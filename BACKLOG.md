# Backlog

- Patch sha in the p365 image tag (`<ver>-proxyauth-<sha8>`) + `release.yml` republishes when `proxy-auth.patch` changes. Today a new patch for an already-released version needs a manual 5-step rollout, and rebuilding the same tag with `IfNotPresent` can run a cached old image (2026-12-10).
- Drop `AUTH_PROXY_CLICKHOUSE_USER_SETTING` (`hyperdx_user`) from the patch and `custom_settings_prefixes` from ClickHouse (restart) once queries use `quota_key` (2026-12-10).
- p365 infra: HyperDX Mongo and authentik Postgres are single replicas on spot nodes and went down together when a node died. Move Mongo off spot (HyperDX app itself can run 2 replicas) (2026-12-10).
