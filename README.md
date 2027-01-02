# Homeserver Docker Compose Setup

A collection of self-hosted services running via Docker Compose, configured with Tailscale for secure remote access.

## Services

| Service | Purpose | Details |
|---------|---------|---------|
| **Actual Budget** | Personal finance management | Budget tracking and account management |
| **Immich** | Photo/video backup | Self-hosted photo library with ML features. Share links are public via Tailscale Funnel ([setup and threat model](immich/README.md)) |
| **Nextcloud AIO** | File sync & collaboration | All-in-one cloud storage, contacts, calendar |
| **Mealie** | Recipe management | Recipe storage and meal planning |
| **Ollama** | Local LLM server | GPU-accelerated (Vulkan) models, used by Open WebUI, OpenCode and Paperless over the tailnet |
| **Open WebUI** | LLM chat interface | Uses the Ollama stack, which can run on another host ([details](#open-webui-and-ollama)) |
| **OpenCode** | Coding agent | Sandboxed agent with a web UI, uses the Ollama stack ([setup and threat model](opencode/README.md)) |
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
├── ollama/              # Local LLM server
├── opencode/            # Sandboxed coding agent using Ollama
├── openwebui/           # Chat interface for Ollama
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
- No exposed ports to public internet. The one exception is Immich's share links, served by a separate proxy through Tailscale Funnel (see [immich/README.md](immich/README.md))
- End-to-end encryption
- Easy remote access from any device

Configure per-service in:
- `tailscale/config/serve.json` — Which container and port the sidecar forwards to
- `.env` — Tailscale credentials

### How a sidecar reaches its app

Sidecar and app are separate containers on a shared Docker network, and `serve.json` names the target container. Apps don't use `network_mode: service:tailscale`, so each container has only the networks it needs.

- **Without Caddy** (Actual, Beszel, Immich, Mealie, Ollama, Open WebUI, Paperless): Tailscale Serve terminates HTTPS and proxies to `http://<app>:<port>`. OpenCode works the same way, but with a Caddy gateway (plain HTTP) between sidecar and app, see [opencode/README.md](opencode/README.md).
- **With Caddy** (Nextcloud, which is also called by its public name from inside Docker, and Paperless-GPT, which needs a password prompt): the sidecar passes TCP through (`TCPForward`), and Caddy terminates HTTPS. A port that isn't in `serve.json` isn't reachable. Only TCP is forwarded, so HTTP/3 is off in the Caddyfiles.
- **Exception:** Tapo Controller shares its sidecar's network, because it opens SSH connections to tailnet machines itself (see the comment in its `compose.yaml`).

### Open WebUI and Ollama

The two stacks run on different hosts. Open WebUI calls Ollama at `https://<CONF_OLLAMA_HOST>`. In the `openwebui` stack, the `ollama-fwd` container answers to that name and forwards through the sidecar to port 443 of the Ollama node. The tailnet policy must allow Open WebUI's tag to reach Ollama's tag on `tcp:443`.

Open WebUI saves the Ollama URL in its database, where it overrides `OLLAMA_BASE_URL`. If the hostname changes, also update it under Admin Panel > Settings > Connections.

## Containers and the host's network access

A container on a Docker bridge network can reach other tailnet machines through the host's own Tailscale connection, and it can reach anything on the home LAN. Tailscale sees the first kind of traffic as coming from the host, so a compromised container would inherit everything the host is allowed to reach. Each service therefore gets its own Tailscale sidecar, and the host blocks containers from using its tailnet connection or reaching the LAN. A third, optional block keeps containers from connecting to the host itself.

The first two blocks are rules in Docker's `DOCKER-USER` chain, the third is in the host's `INPUT` chain. None of them survives a reboot, so each is re-added by a small systemd unit after Docker starts. Set up at least the first two on every host that runs Docker containers.

On Fedora, install `iptables-nft` if it is missing and check that `sudo iptables -L DOCKER-USER -n` finds the chain before enabling any of the units.

### 1. Block the host's tailnet connection

Create `/etc/systemd/system/docker-no-tailnet.service`:

```ini
[Unit]
Description=Block Docker containers from the host's tailnet connection
After=docker.service
Requires=docker.service
PartOf=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=-/usr/sbin/iptables -D DOCKER-USER -o tailscale0 -j DROP
ExecStart=-/usr/sbin/iptables -D DOCKER-USER -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
ExecStart=/usr/sbin/iptables -I DOCKER-USER 1 -o tailscale0 -j DROP
ExecStart=/usr/sbin/iptables -I DOCKER-USER 1 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
ExecStop=-/usr/sbin/iptables -D DOCKER-USER -o tailscale0 -j DROP
ExecStop=-/usr/sbin/iptables -D DOCKER-USER -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

[Install]
WantedBy=multi-user.target
```

Then run `sudo systemctl daemon-reload && sudo systemctl enable --now docker-no-tailnet.service`.

Check it: `sudo iptables -L DOCKER-USER -n -v --line-numbers` shows the ESTABLISHED,RELATED `ACCEPT` as rule 1 and a `DROP` with `out tailscale0` (rule 2, or rule 3 once the LAN unit below is installed).

To test, pick a tailnet address that the host itself is allowed to reach and confirm `nc -w3 -zv <IP> <port>` says `open` from the host. The same command through `docker run --rm busybox` must then time out, also after a reboot. If it times out on the host too, the test proves nothing.

### 2. Keep containers off the home LAN

A second unit drops forwarded container traffic to the LAN. Replies to LAN clients of published ports still work, because the first rule accepts established traffic. It depends on the first unit, because it inserts its rule at position 2. Create `/etc/systemd/system/docker-no-lan.service`:

```ini
[Unit]
Description=Block Docker containers from the home LAN
After=docker.service docker-no-tailnet.service
Requires=docker.service docker-no-tailnet.service
PartOf=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=-/usr/sbin/iptables -D DOCKER-USER -d 192.168.1.0/24 -j DROP
ExecStart=/usr/sbin/iptables -I DOCKER-USER 2 -d 192.168.1.0/24 -j DROP
# DNS on the router, placed before the DROP. Image builds and plain `docker run` need it.
ExecStart=-/usr/sbin/iptables -D DOCKER-USER -d 192.168.1.1 -p udp --dport 53 -j ACCEPT
ExecStart=-/usr/sbin/iptables -D DOCKER-USER -d 192.168.1.1 -p tcp --dport 53 -j ACCEPT
ExecStart=/usr/sbin/iptables -I DOCKER-USER 2 -d 192.168.1.1 -p udp --dport 53 -j ACCEPT
ExecStart=/usr/sbin/iptables -I DOCKER-USER 2 -d 192.168.1.1 -p tcp --dport 53 -j ACCEPT
ExecStop=-/usr/sbin/iptables -D DOCKER-USER -d 192.168.1.1 -p udp --dport 53 -j ACCEPT
ExecStop=-/usr/sbin/iptables -D DOCKER-USER -d 192.168.1.1 -p tcp --dport 53 -j ACCEPT
# Exemption for one container network (fixed subnet), placed before the DROP:
# ExecStart=-/usr/sbin/iptables -D DOCKER-USER -s 172.30.0.0/24 -d 192.168.1.0/24 -j ACCEPT
# ExecStart=/usr/sbin/iptables -I DOCKER-USER 2 -s 172.30.0.0/24 -d 192.168.1.0/24 -j ACCEPT
# ExecStop=-/usr/sbin/iptables -D DOCKER-USER -s 172.30.0.0/24 -d 192.168.1.0/24 -j ACCEPT
ExecStop=-/usr/sbin/iptables -D DOCKER-USER -d 192.168.1.0/24 -j DROP

[Install]
WantedBy=multi-user.target
```

Then run `sudo systemctl daemon-reload && sudo systemctl enable --now docker-no-lan.service`.

`sudo iptables -L DOCKER-USER -n -v --line-numbers` must show ACCEPT established first, then the DNS rules and any exemptions, before the DROP to `192.168.1.0/24`. The order of the two DROPs does not matter. `docker run --rm busybox nc -w3 -zv 192.168.1.1 80` must time out, and `docker run --rm busybox nslookup deb.debian.org` must work.

The DNS rules are for hosts whose DNS server is the router (`resolvectl status` shows it). Containers on the default bridge, which includes image builds, ask that server directly. Containers on Compose networks usually go through the host's resolver and work without them.

A container that legitimately needs the LAN gets a fixed subnet in its compose network (`ipam: config: - subnet: 172.30.0.0/24`) and the three exemption lines uncommented with that subnet. Traffic to the host's own LAN address is not covered by this rule, but by the next one.

### 3. Keep containers off the host itself (optional)

The rules above only cover traffic that passes *through* the host. A container can still connect to services on the host, such as SSH. They should all require a login anyway, so this is an extra layer. Networks with `gateway_mode_ipv4: isolated` don't need it.

Create `/etc/systemd/system/docker-no-host.service`:

```ini
[Unit]
Description=Block Docker containers from opening connections to the host
After=docker.service
Requires=docker.service
PartOf=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=-/usr/sbin/iptables -D INPUT -i br-+ -m conntrack --ctstate NEW -j DROP
ExecStart=/usr/sbin/iptables -I INPUT 1 -i br-+ -m conntrack --ctstate NEW -j DROP
ExecStop=-/usr/sbin/iptables -D INPUT -i br-+ -m conntrack --ctstate NEW -j DROP

[Install]
WantedBy=multi-user.target
```

Then run `sudo systemctl daemon-reload && sudo systemctl enable --now docker-no-host.service`.

Keep `--ctstate NEW`. Without it, replies to the host are dropped too, and the host can no longer reach published container ports (the Beszel agent needs one).

To test, confirm that `nc -w3 -zv <host LAN IP> 22` says `open` from another machine. The same command must time out from a container on a Compose network:

```bash
docker network create test-no-host
docker run --rm --network test-no-host busybox nc -w3 -zv <host LAN IP> 22
docker network rm test-no-host
```

Things to know:

- `br-+` matches every interface whose name starts with `br-`. Compose networks do, but check with `ip link` that no other bridge does.
- Containers started with plain `docker run` use `docker0` and are not covered.
- Tapo Controller can no longer shut down the machine it runs on through that machine's LAN address.

### What this changes for services

An app that needs a tailnet service must reach it through its own sidecar, so the traffic leaves under the app's tag and only that tag's grants apply.

- **Apps that honour proxy settings:** set `TS_OUTBOUND_HTTP_PROXY_LISTEN=:1055` on the sidecar and point the app's `HTTPS_PROXY` at `http://<sidecar>:1055`. Add the other containers it talks to (for example its own webserver) to `NO_PROXY`.
- **Apps that ignore proxy settings** (Paperless-ngx resolves the hostname itself and rejects tailnet addresses): add a forwarder container (`alpine/socat`) that connects through the sidecar's proxy, attach it to a private `internal: true` network with the tailnet name as an alias, and set `PAPERLESS_AI_LLM_ALLOW_INTERNAL_ENDPOINTS=true`.
- **Apps that call their own public tailnet name** (Nextcloud AIO: Collabora calls Nextcloud): give Caddy that name as a network alias on the shared network, so Docker's DNS resolves it to Caddy and the traffic stays inside Docker:

  ```yaml
  caddy:
    networks:
      nextcloud-aio:
        aliases:
          - ${CONF_DOMAIN}
  ```

  Caddy must listen on all interfaces (no `bind` line in the Caddyfile).
- **Backends that need no network:** put databases, caches and workers on an `internal: true` network, and attach only the app to both a front network and the internal one. Also set the driver option `com.docker.network.bridge.gateway_mode_ipv4: isolated` (Docker 28+), or containers on it can still reach ports on the host itself. An internal network has no route to the internet, the LAN or the tailnet, and a container only on it cannot publish ports.

Host-network containers (such as the Beszel agents) use the host's identity directly and are affected by none of these blocks.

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
