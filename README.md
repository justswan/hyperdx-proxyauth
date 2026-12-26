# hyperdx-proxyauth

A patch for [HyperDX](https://github.com/hyperdxio/hyperdx) that trusts an email header set by an
authenticating reverse proxy (Cloudflare Access, authentik) instead of HyperDX's own login.

- `AUTH_PROXY_EMAIL_HEADERS` — comma-separated header names; the first non-empty one is the user's email.
  A request to the MCP endpoint (`/api/mcp`) with this header is that user; a request without it authenticates with an access key.
- `AUTH_PROXY_TEAM_NAME` — team (by name) the user is created in; unset → the single existing team.
- `AUTH_PROXY_CLICKHOUSE_USER_SETTING` — ClickHouse custom setting (e.g. `hyperdx_user`) set to the user's email on
  every query made for a request: UI queries via `/clickhouse-proxy`, API routes, MCP, External API, and HyperDX's
  own probes during that request (`version()`, Cloud detection). Alerts and other background tasks have no user.
  Read it as `Settings['hyperdx_user']` in `system.query_log`. MCP queries also carry the client from the request's
  User-Agent under the same prefix, e.g. `Settings['hyperdx_client']` = `cloudflare-mcp-portal` or `claude-code`.
  ClickHouse rejects unknown custom settings, so add the prefix (`<custom_settings_prefixes>hyperdx_</custom_settings_prefixes>`)
  to the ClickHouse config **before** setting this. Leave the connection's own "setting prefix" field empty.

The same queries always carry the user's email as `quota_key` too, with no config: it shows up unquoted in
`system.query_log.quota_key` and `system.processes`, and allows per-user quotas (`KEYED BY client_key`).
Upstream's `log_comment` tells the channel: `surface` is `mcp` (with the tool as `label`), `cli`, or a UI page (`search`, …).

Only run HyperDX behind a proxy that sets **and overwrites** that header.

## Releases

`release.yml` runs daily: it applies `proxy-auth.patch` to the latest upstream `@hyperdx/app@X`,
builds the `prod` image, pushes it as `ghcr.io/justswan/hyperdx:X-proxyauth` (amd64) and publishes release `X`
with the patch attached. Use that image or build your own from the release.

A release is published once per version: a changed patch for an already released `X` is not republished.
Delete the release (`gh release delete X --cleanup-tag -y`) and run `release` manually.

## When the patch stops applying

```sh
git clone https://github.com/hyperdxio/hyperdx && cd hyperdx
git switch -c proxyauth '@hyperdx/app@X'
git am -3 ../hyperdx-proxyauth/proxy-auth.patch   # resolve conflicts, git am --continue
git format-patch -1 --stdout > ../hyperdx-proxyauth/proxy-auth.patch
```

Commit the new patch, then run `release` manually. A failed run opens a `broken` issue, which pauses the
daily schedule; a successful manual run closes it and the schedule resumes.
