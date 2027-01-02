# OpenCode

[OpenCode](https://opencode.ai) (version 2) is a coding agent. This stack runs it in a sandbox on the Docker host, with models from the Ollama stack on the GPU host.

```
you ── tailnet ── tailscale ── gateway ── opencode ── egress ── allowlisted hosts
                      │           │      (sandbox)
GPU host's Ollama ────┴───────────┘
```

## Threat model

The agent runs shell commands chosen by a model, and text in a repository or package can steer that model. OpenCode's permission prompts are not a security boundary, so everything in the `opencode` container counts as untrusted, and the container is the boundary.

| The agent can | The agent can't |
|---|---|
| Read, change and delete everything in `/workspace` and its home volume | See other files on the host, or the Docker socket |
| Use `/v1/chat/completions` and `/v1/models` on Ollama | Delete, replace or download Ollama models |
| Reach hosts in `egress-allowlist.txt` over HTTPS | Reach the rest of the internet, the LAN, the tailnet or the host |
| Read the web UI password | Become root or change its container's system files |

What remains:

- **Code it writes is untrusted.** Review it before you run it anywhere else.
- **The allowlist can leak data.** Anything in `/workspace` could be sent to an allowed host. Keep the list short and keep secrets out of the workspace.
- **It is still a container.** A kernel exploit could escape it. Use a VM if that matters to you.

## Setup

1. **Ollama (GPU host):** pick a model that lists `tools` under Capabilities in `docker compose exec ollama ollama show <model>`.

2. **Tailnet policy:** create a tag for this service, and add these grants (adjust the names). Give the tag no other access.

   ```json
   {"src": ["autogroup:admin"], "dst": ["tag:opencode"], "ip": ["tcp:443"]},
   {"src": ["tag:opencode"], "dst": ["tag:ollama"], "ip": ["tcp:443"]}
   ```

3. **Workspace (Docker host, in this folder):** create it before the first start, or Docker creates it owned by root. The container uses UID 1000.

   ```bash
   mkdir -p ../../docker-binds/opencode/workspace
   sudo chown 1000:1000 ../../docker-binds/opencode/workspace
   ```

4. **Configure:** fill in `.env`. For `CONF_TS_KEY`, see [Tailscale auth keys](../README.md#tailscale-auth-keys).

   ```bash
   cp .env.template .env
   nano .env
   ```

5. **Start:**

   ```bash
   docker compose up -d --build
   ```

6. **Open** `https://<CONF_HOSTNAME>.<tailnet>.ts.net` click **Use password**, keep the server address as it is, and enter `CONF_PASSWORD`. The login page itself loads without a password, but everything behind it needs one. For the terminal interface instead:

   ```bash
   docker compose exec opencode opencode --server http://localhost:4096
   ```

## Check the sandbox

```bash
docker compose exec opencode bash -c '
t() { printf "%-28s" "$1"; shift; curl -s -m 5 -o /dev/null -w "%{http_code} %{http_connect}\n" "$@"; }
t "Ollama models (200)"      http://gateway:11434/v1/models
t "Ollama admin API (403)"   http://gateway:11434/api/tags
t "npm via proxy (200 200)"  https://registry.npmjs.org/
t "other host (000 403)"     https://example.com/
t "direct internet (000)"    --noproxy "*" https://1.1.1.1/'
```

## Working with code

The container has no Git credentials, and should not get any. Put a clone in the workspace, let the agent commit there, then fetch its branch into your own clone, review it and push from there:

```bash
git clone <repo-url> ../../docker-binds/opencode/workspace/<project>
```

```bash
# in your own clone
git fetch <path to docker-binds>/opencode/workspace/<project> <branch>
git diff HEAD...FETCH_HEAD
```

Don't run Git, build tools or an editor that runs project tasks directly in the workspace folder on the host. The agent can write Git hooks and config there, and those would run as you, outside the sandbox.

## Changing things

- **Model:** edit `CONF_MODEL` and `CONF_MODEL_CONTEXT` in `.env`, then `docker compose up -d`.
- **Allowed hosts:** edit `egress-allowlist.txt`, then `docker compose restart egress`. `docker compose logs egress` shows refused hosts as `TCP_DENIED`.
- **System packages and languages:** add them to the `Dockerfile`, then `docker compose up -d --build`. Language-level installs (`npm install`, a Python venv) work inside the workspace.
- **OpenCode version:** change `OPENCODE_VERSION` in the `Dockerfile`, then rebuild. Version 1's server had remote code execution bugs, so keep it current.
- **Ask before running commands:** set `"bash": "ask"` after `"*": "allow"` in `opencode.json`, then rebuild.
