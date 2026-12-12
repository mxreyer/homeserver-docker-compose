# Homeserver Docker Compose Setup

A collection of self-hosted services running via Docker Compose, configured with Tailscale for secure remote access.

## Services

| Service | Purpose | Details |
|---------|---------|---------|
| **Actual Budget** | Personal finance management | Budget tracking and account management |
| **Immich** | Photo/video backup | Self-hosted photo library with ML features |
| **Nextcloud AIO** | File sync & collaboration | All-in-one cloud storage, contacts, calendar |
| **Mealie** | Recipe management | Recipe storage and meal planning |
| **Paperless** | Document management | OCR and document organization |
| **Beszel** | Server monitoring | System metrics and monitoring |
| **Tapo Controller** | Smart plug control | TP-Link Tapo plugs over LAN, with graceful SSH shutdown for plugs powering a server |

## Quick Start

### Prerequisites
- Docker & Docker Compose
- Tailscale account (for secure remote access)

### Setup Steps

1. **Clone and navigate to a service:**
   ```bash
   cd actual  # or immich, etc.
   ```

2. **Configure environment:**
   ```bash
   # Copy template to actual .env
   cp .env.template .env
   # Edit with your configuration
   nano .env
   ```

3. **Start services:**
   ```bash
   docker compose up -d
   ```

4. **Check status:**
   ```bash
   docker compose ps
   ```

## Configuration

Each service directory contains:
- `compose.yaml` — Docker Compose configuration
- `.env.template` — Environment variable template (copy to `.env`)
- `tailscale/` — Tailscale configuration for secure access

### Environment Variables

Services use environment variables for configuration. Templates are provided for each service:
- Copy `.env.template` to `.env`
- Update with your specific values
- `.env` files are gitignored for security

Key variables typically include:
- `CONF_HOSTNAME` — Tailscale node name
- `CONF_TS_KEY` — Tailscale OAuth client secret with `?ephemeral=false&preauthorized=true` appended (`tskey-client-...?ephemeral=false&preauthorized=true`, `auth_keys` scope, limited to this service's tag). Only needed the first time a service starts, or to re-register a deleted node; leave it empty otherwise (see below)
- `CONF_TS_TAG` — Tailscale tags for access control
- Service-specific credentials and URLs

## Tailscale auth keys

Each sidecar's `CONF_TS_KEY` is a Tailscale OAuth client secret (`tskey-client-...`) with only the `auth_keys` scope, limited to that service's tag. Always append `?ephemeral=false&preauthorized=true`. Without it the node is ephemeral: Tailscale deletes it after it has been offline for a while, and when the container starts again it has no identity left to log in with.

First start:

1. Put the secret, with the suffix, in `.env` and run `docker compose up -d`.
2. Check that the node appears in the admin console and has no "Ephemeral" badge.
3. If Tailnet Lock is on, sign the node: `tailscale lock sign nodekey:<key from tailscale lock status>`.
4. Empty the value in `.env` (keep the line) and run `docker compose up -d` again.

The sidecars set `TS_AUTH_ONCE=true`, so they reuse the identity in their `state` folder and do not log in again on every start.

If a service shows "logged out" (the node was deleted, or a `state` folder was lost): put the secret back temporarily, run `docker compose up -d`, sign the node again if Tailnet Lock lists it as locked out, then empty the value again. If a `state` folder is lost, a fresh node is created, so remove the stale one in the admin console first.

## Architecture

```
homeserver-docker-compose/
├── actual/              # Actual Budget finance app
├── immich/              # Photo library
├── mealie/              # Recipe management
├── nc-aio/              # Nextcloud all-in-one
├── paperless/           # Document management
├── beszel/              # Server monitoring
├── tapo-controller/     # Tapo smart plug control (app source in its own repo)
└── README.md
```

Each service is independent and can be started/stopped individually.

## Common Operations

### Start a service
```bash
cd <service>
docker compose up -d
```

### Stop a service
```bash
cd <service>
docker compose down
```

### View logs
```bash
cd <service>
docker compose logs -f <service-name>
```

### Rebuild after config changes
```bash
cd <service>
docker compose up -d --force-recreate
```

## Self-authored services

Most services here run an upstream image. **Tapo Controller** is the exception:
it is written in-house, so the app source lives in its own repository and this
repo carries only the deployment.

- Source and issues: https://github.com/mxreyer/tapo-controller
- Image: `ghcr.io/mxreyer/tapo-controller:latest`, built and published by CI on
  every push to that repo's `main`

`compose.yaml` here pulls that image rather than building, exactly like every
other service. To pick up a new version:

```bash
cd tapo-controller
docker compose pull && docker compose up -d
```

## Storage

Services store data in `../../docker-binds/<service>/` (outside this repo) to:
- Preserve data across container restarts
- Keep repositories lean
- Simplify backup workflows

## Tailscale Integration

Most services use Tailscale for secure, private access:
- No exposed ports to public internet
- End-to-end encryption
- Easy remote access from any device

Configure per-service in:
- `tailscale/config/serve.json` — Access rules
- `.env` — Tailscale credentials

## Selective Clone

Use git's sparse checkout feature:

```
# 1. Clone without checking out files yet (much faster for large repos)
git clone --filter=blob:none --no-checkout <repo-url> docker-compose
cd docker-compose

# 2. Enable sparse checkout in "cone" mode (simpler, faster, directory-based)
git sparse-checkout init --cone

# 3. Tell it which subfolder(s) you want
git sparse-checkout set <folder1> <folder2> ...

# 4. Actually check out the files
git checkout main   # or whatever branch you're using
```

To stay up to date:

```
git pull
```

Add more folders

```
git sparse-checkout add <folder3> <folder4> ...
```

See current paths

```
git sparse-checkout list
```

Go back to a full checkout

```
sparse-checkout disable
```

## Notes

- `.env` and `.*env` files are gitignored (sensitive data)
- Tailscale state directories are gitignored
- Services use `restart: unless-stopped` by default
- Configuration and setup scripts are provided as-is.
