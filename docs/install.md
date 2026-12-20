# Install

immich-flows sits between clients and Immich and forwards everything. Clients (web, mobile, CLI) keep using the same URL.

```
client → immich-flows :2283 → [other proxies] → immich-server :2283
```

## Compose

Add to Immich's `docker-compose.yml` and remove `ports` from `immich-server`, so all traffic goes through immich-flows:

```yaml
services:
  immich-flows:
    image: ghcr.io/serraniel/immich-flows:latest
    ports:
      - "2283:2283"
    environment:
      IMMICH_FLOWS_UPSTREAM_URL: http://immich-server:2283
    volumes:
      - ./immich-flows:/data
    depends_on:
      - immich-server
    restart: always
```

```sh
mkdir -p immich-flows/flows && sudo chown -R 65532:65532 immich-flows   # container runs as UID 65532
docker compose up -d
```

Then open `https://<your-immich>/_flows/`, click **Connect** and add flows (UI or `immich-flows/flows/*.yaml`).

## With an upload converter

immich-flows must be first in the chain to hash the bytes the client sent. Set `IMMICH_FLOWS_IMMICH_URL` so API calls skip the converter: [examples/compose.yaml](../examples/compose.yaml).

## Behind a reverse proxy

Point the reverse proxy at immich-flows instead of `immich-server`. Same requirements as Immich: large uploads, WebSocket, long timeouts.

Caddy:

```
photos.example.com {
	reverse_proxy immich-flows:2283
}
```

nginx (see also [Immich's guide](https://docs.immich.app/administration/reverse-proxy/)):

```nginx
location / {
    proxy_pass http://immich-flows:2283;
    proxy_http_version 1.1;
    proxy_set_header Host $http_host;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header X-Forwarded-Proto $scheme;
    client_max_body_size 50000M;
    proxy_read_timeout 600s;
    proxy_send_timeout 600s;
}
```

The reverse proxy must pass the original `Host` including the port; otherwise Immich ≥ v4 rejects web requests with `403 Cross-origin request blocked`. immich-flows passes `Host` through and sets `X-Forwarded-*`. Uploads and downloads are streamed, not buffered.

## Assets added outside immich-flows

External libraries, server-side imports and clients that talk to Immich directly bypass the proxy. To run `asset.uploaded` flows for them, each user creates an Immich workflow (Immich ≥ v3) with trigger `AssetCreate` and the built-in step **Trigger Webhook**:

| Setting | Value |
| --- | --- |
| URL | `http://immich-flows:2283/_flows/api/webhook` (as Immich reaches immich-flows) |
| Header name | `X-Immich-Flows-Token` |
| Header value | the user's token, shown at `/_flows/` |

- The token is per user; events are accepted only for that user's assets.
- Webhook events are processed after 30 s; uploads that went through immich-flows are not reported twice.
- These events have `trigger.data.source: webhook` and no original hashes (`hash` with `source: original` fails).



Environment variables: [README](../README.md#configuration).

`/data` contains:

| Path | |
| --- | --- |
| `immich-flows.db` | SQLite: job queue, run log, connections |
| `secret.key` | encrypts stored Immich API keys (unless `IMMICH_FLOWS_SECRET` is set) |
| `flows/` | flow files |
| `backups/` | copies of a corrupt database taken before automatic repair (newest 3) |

Back up `/data` together. Without the secret, stored API keys cannot be decrypted: users must connect again.

Keep the database on a local filesystem with free space. SQLite on network shares (SMB/CIFS, NFS) or full disks can corrupt it.

## Database corruption

With `IMMICH_FLOWS_DB_REPAIR=true` (default):

- At start, `PRAGMA quick_check` runs on the database. If it fails, the database files are copied to `/data/backups/<time>/`, then repaired: indexes are rebuilt (no data loss) or, if that is not enough, every readable row is copied into a new database. Unreadable rows (usually run history) are lost; orphaned rows are removed. The log lists rows copied per table. If `connections` lost rows, those users must connect again.
- At runtime, a corruption error writes `immich-flows.db.corrupt` and stops the service. On the next start (Docker restart policy), a full `PRAGMA integrity_check` runs instead.
- If repair fails, the service does not start and writes `immich-flows.db.repair-failed`. It is not retried until that file is removed.

Manual repair (service stopped, in the data directory):

```sh
docker run --rm -v "$PWD:/data" alpine sh -c '
  apk add -q sqlite && cd /data &&
  sqlite3 immich-flows.db ".recover" | sqlite3 recovered.db &&
  sqlite3 recovered.db "DROP TABLE IF EXISTS lost_and_found; PRAGMA integrity_check;"'
```

If it prints `ok`: move `immich-flows.db`, `immich-flows.db-wal`, `immich-flows.db-shm` and `immich-flows.db.repair-failed` away, rename `recovered.db` to `immich-flows.db` and give it to UID 65532.

## Upgrades

- immich-flows supports only the latest Immich major. A new Immich major is supported by a new immich-flows release; until then, stay on the previous Immich major.
- Within a major, read the immich-flows release notes before updating Immich.
- Tags: `latest`, `X.Y.Z`, `X.Y`, `edge` (main branch, unstable). Pin `X.Y` to get only fixes.
- Database migrations run at start. No downgrades: back up `/data` before upgrading.
- Breaking changes are listed in the [release notes](https://github.com/serraniel/immich-flows/releases).

## Uninstall

Point clients (or the reverse proxy) back to `immich-server` and remove the service. In Immich, delete the `immich-flows` API keys (Account settings → API keys). Tags and metadata written by flows stay.
