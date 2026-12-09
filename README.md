# Self-hosted LiveSync — Docker Setup

A fully self-hosted CouchDB stack for the [obsidian-livesync](https://github.com/vrtmrz/obsidian-livesync) plugin.  
**No fly.io. No IBM Cloudant. No cloud accounts required for basic use.**

## Tested on

| | |
|---|---|
| Docker Desktop for Windows | 29.2 |
| Docker Compose | v5 |
| Backend | WSL2 |

Verified: full init, CORS, auth, and idempotent restart.

## Architecture

```
Obsidian (desktop / iOS / Android)
        │  CouchDB Replication Protocol (HTTPS)
        ▼
[ Reverse Proxy / Tunnel ]  ◄── Choose ONE profile
        │
        ▼
[ Gateway : nginx ]  ◄── Always on. Requires LIVESYNC_PATH_PREFIX,
        │                 strips it, 404 for everything else.
        ▼
[ CouchDB container ]  ◄── The only required database service
        │  configured by couchdb-init on setup and subsequent starts
        ▼
[ Named Docker Volume ]  ◄── All vault data stored here
```

### The secret path prefix

Every client uses a URL with one extra leading segment:

```
https://<tunnel-host>/<LIVESYNC_PATH_PREFIX>
```

The gateway accepts requests only under that prefix and strips it before
proxying to CouchDB (`/<prefix>/obsidian/_changes` → `/obsidian/_changes`).
Anything else gets a bare `404` from nginx and never reaches CouchDB.

**Why a path and not a custom header.** A custom header would have to be
whitelisted in CouchDB's `[cors] headers`, otherwise the browser's preflight
`OPTIONS` request is answered with `401` and the plugin fails with
`TypeError: Failed to fetch`. The prefix keeps every request a plain CORS
request, so nothing has to be whitelisted and no client setting is needed
beyond the URL itself.

The prefix is obscurity, not authentication: CouchDB still requires its own
credentials, and requests that know the prefix still need them. Pick a long
random value (`openssl rand -hex 24`), keep it secret, and treat leaking it
as lowering the shield — not as exposing the data.

Allowed values: one path segment using `A-Z a-z 0-9 _ -` only. The value is
substituted into nginx regex locations, so a slash or a dot will break the
rendered config.

## Quick Start

### 1. Prerequisites

- [Docker Desktop](https://docs.docker.com/desktop/) (Windows/Mac/Linux) or Docker Engine + Compose plugin
- A machine that Obsidian devices can reach over HTTPS

### 2. Configure

```bash
cp .env.example .env
# Edit .env — at minimum set:
#   COUCHDB_USER, a strong COUCHDB_PASSWORD
#   LIVESYNC_PATH_PREFIX  (openssl rand -hex 24)
```

`.env` is git-ignored; see [`.gitignore`](.gitignore). Never commit real credentials.

### 3. Launch

```bash
docker compose up -d
```

Add `--profile <name>` to put a reverse proxy or tunnel in front — see [Profiles](#profiles).

### 4. Verify

```bash
# Should return {"status":"ok"}
curl -u '<COUCHDB_USER>:<COUCHDB_PASSWORD>' http://localhost:5984/_up

# Through the gateway, with the prefix:
curl -u '<COUCHDB_USER>:<COUCHDB_PASSWORD>' \
     "http://localhost:8080/<LIVESYNC_PATH_PREFIX>/_up"

# Without the prefix the gateway must answer 404:
curl -o /dev/null -w '%{http_code}\n' http://localhost:8080/_up

# Check CORS headers
curl -v -H "Origin: app://obsidian.md" \
     -u '<COUCHDB_USER>:<COUCHDB_PASSWORD>' \
     http://localhost:5984/
```

### 5. Connect Obsidian

In the Obsidian plugin settings (**Self-hosted LiveSync**):

| Field | Value |
|---|---|
| URI | `https://<tunnel-host>/<LIVESYNC_PATH_PREFIX>` for a tunnel profile; `http://localhost:8080/<LIVESYNC_PATH_PREFIX>` on the LAN; `http://localhost:5984` only for local testing that bypasses the gateway |
| Username | value of `COUCHDB_USER` |
| Password | value of `COUCHDB_PASSWORD` |
| Database name | value of `COUCHDB_DATABASE` (default: `obsidiannotes`) |
| End-to-end passphrase | *your own chosen passphrase — never stored server-side* |

Leave the plugin's custom-header field empty. The prefix already gates access,
and any extra header would reintroduce the CORS preflight problem.

## Profiles

| Profile | What it adds |
|---|---|
| *(none)* | CouchDB + gateway — host port 5984 (raw) and 8080 (prefix), no TLS |
| `caddy` | Caddy reverse proxy with automatic Let's Encrypt TLS |
| `tailscale` | Tailscale sidecar — `.ts.net` HTTPS, no domain needed |
| `cloudflare` | cloudflared tunnel — free public HTTPS via Cloudflare |
| `cloudpub` | CloudPub agent — public HTTPS without a public IP |

Every profile proxies to the `gateway` service, never to CouchDB directly, so
`LIVESYNC_PATH_PREFIX` applies uniformly. If you publish through a tunnel,
consider removing the CouchDB host port mapping (or binding it to
`127.0.0.1:5984`) so raw CouchDB stays off the LAN.
