# Podman Container Setup

Initial setup and diagnostics for SearXNG and Camofox containers.
Containers are started on demand — no autostart or systemd configuration is required.

## Prerequisites

```bash
podman --version
podman compose version
```

## Initial Setup

```bash
# SearXNG (via podman compose)
# Follow: https://docs.searxng.org/admin/installation.html
# In searxng/.env set SEARXNG_HOST=127.0.0.1 so :8080 is not exposed on 0.0.0.0
cd <searxng-directory> && podman compose up -d

# Camofox (official GHCR image)
# ⚠️  SECURITY: Use --env-file for API keys (never pass on command line)
# Create .env file: echo "CAMOFOX_API_KEY=your-key" > .env
podman start camofox-browser 2>/dev/null || podman run -d \
  --name camofox-browser \
  --tmpfs /tmp \
  --tmpfs /home/camofox/.cache \
  --memory 2g \
  --cpus 2 \
  --pids-limit 200 \
  --security-opt no-new-privileges \
  -p 127.0.0.1:9377:9377 \
  --env-file .env \
  ghcr.io/jo-inc/camofox-browser:latest
```

## Bringing services up

If a container is stopped or missing, bring it up before reporting failure:

```bash
# SearXNG (existing container or compose service)
podman start searxng 2>/dev/null || (cd <searxng-directory> && podman compose up -d)

# Camofox (existing container or fresh run)
podman start camofox-browser 2>/dev/null || podman run -d \
  --name camofox-browser \
  --tmpfs /tmp \
  --tmpfs /home/camofox/.cache \
  --memory 2g \
  --cpus 2 \
  --pids-limit 200 \
  --security-opt no-new-privileges \
  -p 127.0.0.1:9377:9377 \
  --env-file .env \
  ghcr.io/jo-inc/camofox-browser:latest
```

## Security Notes

- **Port binding:** Always use `127.0.0.1:` prefix to bind to localhost only. Never expose to `0.0.0.0`.
- **API keys:** Use `--env-file .env` instead of `-e` on command line. Keys in command line appear in `ps aux` and shell history.
- **Resource limits:** `--memory`, `--cpus`, and `--pids-limit` prevent container runaway.
- **Writable dirs:** `--tmpfs /tmp` and `--tmpfs /home/camofox/.cache` provide writable temp/cache for browser profiles. `--read-only` is intentionally omitted as Camofox needs writable profile storage.
- **No new privileges:** `--security-opt no-new-privileges` prevents privilege escalation.
- **Rootless Podman:** Running as a regular user is recommended. Podman does not require a daemon.

## Diagnostics

```bash
# Check running containers
podman ps | grep -E 'searxng|camofox'

# Check all containers (including stopped)
podman ps -a | grep -E 'searxng|camofox'

# Logs
podman logs camofox-browser

# Individual health checks
curl -s http://localhost:9377/health   # Camofox
curl -s http://localhost:8080/health   # SearXNG
```
