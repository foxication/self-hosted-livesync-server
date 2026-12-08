# Self-hosted LiveSync — Docker Setup

A fully self-hosted CouchDB stack for the [obsidian-livesync](https://github.com/vrtmrz/obsidian-livesync) plugin.  
**No fly.io. No IBM Cloudant. No cloud accounts required for basic use.**

The optional [Coturn Compose starter](coturn/README.md) is a separate Linux-only service for P2P connectivity. It is not part of the CouchDB stack below.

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
[ CouchDB container ]  ◄── The only required service
        │  configured by couchdb-init on setup and subsequent starts
        ▼
[ Named Docker Volume ]  ◄── All vault data stored here
```

## Quick Start

### 1. Prerequisites

- [Docker Desktop](https://docs.docker.com/desktop/) (Windows/Mac/Linux) or Docker Engine + Compose plugin
- A machine that Obsidian devices can reach over HTTPS

### 2. Configure

```bash
cp .env.example .env
# Edit .env — at minimum set COUCHDB_USER and a strong COUCHDB_PASSWORD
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

# Check CORS headers
curl -v -H "Origin: app://obsidian.md" \
     -u '<COUCHDB_USER>:<COUCHDB_PASSWORD>' \
     http://localhost:5984/
```

### 5. Connect Obsidian

In the Obsidian plugin settings (**Self-hosted LiveSync**):

| Field | Value |
|---|---|
| URI | `https://your-domain` for an HTTPS profile, or `http://localhost:5984` for local HTTP |
| Username | value of `COUCHDB_USER` |
| Password | value of `COUCHDB_PASSWORD` |
| Database name | value of `COUCHDB_DATABASE` (default: `obsidiannotes`) |
| End-to-end passphrase | *your own chosen passphrase — never stored server-side* |

## Profiles

| Profile | What it adds |
|---|---|
| *(none)* | CouchDB only — host HTTP port 5984, no TLS |
| `caddy` | Caddy reverse proxy with automatic Let's Encrypt TLS |
| `tailscale` | Tailscale sidecar — `.ts.net` HTTPS, no domain needed |
| `cloudflare` | cloudflared tunnel — free public HTTPS via Cloudflare |
| `cloudpub` | CloudPub agent — public HTTPS without a public IP |

The `docker-compose.yml` header documents each profile's requirements. Required
values for a profile live in [`profiles/`](profiles/); set them in `.env`.
