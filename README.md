![DMM Logo](./dmm-logo.svg)

# Debrid Media Manager — self-hosting fork

A self-hosting-focused fork of [Debrid Media Manager](https://github.com/debridmediamanager/debrid-media-manager) (DMM) — the free, open-source web app for building a movie/TV library on a Debrid service (Real-Debrid, AllDebrid, TorBox) with effectively unlimited storage.

Upstream is built for a multi-node **Docker Swarm** deployment with an **external database** and the maintainer's **hosted helper services**. This fork makes DMM run as a **single, self-contained stack on one box** (it runs on a Raspberry Pi 5 / arm64). For the full feature tour and project background, see the [upstream README](https://github.com/debridmediamanager/debrid-media-manager) and [debridmediamanager.com](https://debridmediamanager.com/).

## What this fork changes (and why)

| Change | Why |
|---|---|
| **Bundled MariaDB** in `docker-compose.yml` (service `db`, on a `db_data` volume); `web` gets `DATABASE_URL` pointed at it | Self-contained single-node install — no external database to provision. Prisma's `mysql` provider drives MariaDB unchanged, fulltext/`SOUNDEX` and all. |
| **Plain `docker compose`** instead of `docker stack deploy`; `web` trimmed **4 → 1 replica** and gated on the DB being healthy | Swarm's multi-replica model is overkill for one user. One replica + health-gated startup is simpler and boots cleanly the first time. |
| **Login proxy routed through the app's own `/api/anticors`** (`next.config.js`, overridable via `RD_PROXY` / `RD_AUTH_PROXY`) | Upstream sends Real-Debrid/AllDebrid/TorBox auth through a hosted CORS proxy that only allow-lists `localhost` and `debridmediamanager.com`. Served from any other origin, the browser blocks it and **the login page renders blank**. Pointing at the same-origin `/api/anticors` removes the CORS check entirely. |
| **DB published on `127.0.0.1:3306`** (loopback only) | Run `prisma db push` and inspect the DB from the host without exposing it to the network. |
| **Optional [Zurg](https://github.com/debridmediamanager/zurg-testing) sidecar** (`zurg/`) serving your RD library as **WebDAV** on `127.0.0.1:9999` | Play your library in [Infuse](https://firecore.com/infuse) / Plex / Jellyfin. Localhost-bound by design — add auth + TLS before exposing it. |

## Quick start (single node)

Requires Docker + the Compose plugin.

```bash
cp .env.example .env.local          # set DMM_ORIGIN, salts, optional API keys
# DATABASE_URL is injected by docker-compose (points at the bundled db) — leave it.

# Build the app image (BuildKit required: the Dockerfile uses cache mounts)
DOCKER_BUILDKIT=1 docker build -t dmm-prod:latest .

# Start db + redis + tor + web
docker compose up -d
```

Then provision the schema (below) and open `http://localhost:3000`. Put a reverse proxy (e.g. Caddy) in front for a domain + HTTPS.

### Provisioning the database — use `db push`, not `migrate deploy`

The Prisma migrations in `prisma/migrations/` are **incremental-only**: they assume the base tables already exist, so `prisma migrate deploy` fails on a fresh database. Create the full schema in one shot instead:

```bash
npm install                          # needs Node 18+
DATABASE_URL='mysql://dmm:dmm@127.0.0.1:3306/dmm' npx prisma db push
```

> The `imdb_*` tables are large external IMDB dumps not created by migrations — title search falls back to TMDB/OMDB/MDBList (set those keys in `.env.local`) until they're loaded.

## Optional: Zurg → WebDAV for Infuse

[Zurg](https://github.com/debridmediamanager/zurg-testing) presents your Real-Debrid library as a WebDAV share that Infuse (and Plex/Jellyfin) can read.

1. Put your **private** RD API token (from <https://real-debrid.com/apitoken>) into `zurg/config.yml` — that file is gitignored, so the token is never committed.
2. `docker compose up -d --build zurg`
3. Point your player at the WebDAV endpoint. Zurg serves `/dav/` and an Infuse-optimized `/infuse/`.

Zurg is bound to `127.0.0.1:9999`. To reach it from another device, front it with a reverse proxy that adds **auth + TLS** (or enable Zurg's built-in `username`/`password` in `zurg/config.yml`). Don't expose an unauthenticated WebDAV of your whole library.

## Security

This stack assumes you terminate access behind a reverse proxy. Bind service ports to `127.0.0.1` and put authenticated TLS in front before anything is reachable off-box. The bundled DB password (`dmm`/`dmm`) is a local default — change it (and `DATABASE_URL`) if the host isn't trusted.

## Upstream & license

Fork of [debridmediamanager/debrid-media-manager](https://github.com/debridmediamanager/debrid-media-manager). All credit for DMM goes to the upstream authors, and to the [Real-Debrid](https://real-debrid.com/), [AllDebrid](https://alldebrid.com/), and [TorBox](https://torbox.app/) services it builds on.

Licensed under [AGPL-3.0](LICENSE), same as upstream. Per the AGPL's network clause: if you run a modified version as a network service, you must make your source available to its users.
