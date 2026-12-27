# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A single Docker Compose stack (no application code, build, or tests) that is deployed on multiple hosts: Portainer CE for container management, plus Autoheal to restart unhealthy containers. README and comments are written in Brazilian Portuguese; keep that language when editing them.

## Commands

```bash
docker network create frontend   # once per host, if the network doesn't exist
cp .env_example .env             # then set SERVICE, SUBDOMAIN, DOMAIN
docker compose config            # validate changes and check variable interpolation
docker compose up -d
docker compose ps
docker compose logs -f app       # or: autoheal
```

After the first start, the Portainer `admin` user must be created within 5 minutes.

## Architecture

- **Per-host config lives in `.env`** (gitignored). `SERVICE` is the container name, hostname, and Traefik router/service name; the public URL is `https://${SERVICE}-${SUBDOMAIN}.${DOMAIN}`.
- **Traefik is not part of this repo.** It reaches Portainer (port 9000, no published ports) over the external `frontend` network. The router uses the `web` entrypoint and the `ssl-header` middleware, both of which must be defined on the Traefik side.
- **Both services mount the Docker socket.** History has switched between the rootful path (`/var/run/docker.sock`) and the rootless one (`/run/user/1000/docker.sock`). The host side of the mount must match the host's Docker mode, and both services must be changed together.
- **Autoheal** runs with `network_mode: none` and only talks to the socket.
- **Autoheal is opt-in**: `AUTOHEAL_CONTAINER_LABEL=autoheal` means it only restarts unhealthy containers labelled `autoheal=true`. A container also needs a `healthcheck` for this to have any effect.
