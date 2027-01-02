# The full Debian image, not -slim: it already has git, python3, curl and a C toolchain.
FROM node:24-trixie

# Add the tools and languages your projects need here. The running container has a read-only
# root filesystem and no root access, so the agent cannot install system packages itself.
RUN apt-get update \
 && apt-get install -y --no-install-recommends ripgrep jq python3-venv \
 && rm -rf /var/lib/apt/lists/*

# @opencode/cli is version 2; the older opencode-ai package is version 1.
# Pinned on purpose. To update, change the version and run: docker compose up -d --build
ARG OPENCODE_VERSION=2.7.0
RUN npm install -g "@opencode/cli@${OPENCODE_VERSION}"

# /etc/opencode is OpenCode's managed config: an opencode.json inside a project can't override it.
COPY opencode.json /etc/opencode/opencode.json

RUN mkdir /workspace && chown node:node /workspace
USER node
WORKDIR /workspace
CMD ["opencode", "serve", "--hostname", "0.0.0.0", "--port", "4096"]
