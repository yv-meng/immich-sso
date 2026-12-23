# Immich Photo Hub (immich-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for Immich.

## Integration points

- **TOS authentication**: requests require platform `Cookie` + `X-Csrf-Token` headers (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/status` probes the configured upstream Immich
  `/api/server-info/ping` endpoint (default `http://127.0.0.1:2283`).
- **Webhook bridge**: `POST /v2/proxy/immich-sso/api/webhook` normalizes Immich event payloads
  (`type`/`action` or `event` strings, with `data`/`asset`/`share`/`album`/`user` blocks) into
  Notify Hub events:
  - assets: `asset-uploaded` (low), `asset-updated` (low), `asset-favorited` (low),
    `asset-restored` (medium), `asset-deleted` (high)
  - sharing: `share-created` (medium), `share-updated` (medium), `share-deleted` (high)
  - albums: `album-created`/`album-updated` (low), `album-deleted` (high)
  - users / auth: `user-created` (medium), `user-updated` (medium), `user-deleted` (high),
    `login-failed` (high), `login-success` (low), `password-changed` (high)
  - backup / jobs: `backup-completed` (low), `backup-failed` (high), `job-completed` (low),
    `job-failed` (high)
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=immich-sso --name="Immich Photo Hub" \
  --adapter=immich --upstream=http://127.0.0.1:2283 \
  --repo=https://github.com/yv-meng/immich-sso --version=1.0.0
python3 test_deb_local.py immich-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/immich-sso.sock` | TOS platform proxy |
| `/usr/local/immich-sso/data`, `logs` | config + audit logs |
| system user/group `immich-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
