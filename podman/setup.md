# Podman Container Setup

Initial setup and diagnostics for SearXNG and Camofox containers.
Containers are started on demand — no autostart or systemd configuration is required.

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
  --ulimit core=0 \
  --shm-size=2g \
  --log-opt max-size=10m --log-opt max-file=3 \
  -v camofox-data:/root/.camofox \
  -e CAMOFOX_CRASH_REPORT_ENABLED=false \
  -e MAX_OLD_SPACE_SIZE=512 \
  -p 127.0.0.1:9377:9377 \
  --env-file .env \
  ghcr.io/jo-inc/camofox-browser:1.19.0
```

> **Windows / Git Bash:** prefix the command with `MSYS_NO_PATHCONV=1` (`MSYS_NO_PATHCONV=1 podman run -d ...`), otherwise `/tmp` and the other container paths may be rewritten as Windows paths. Not needed on Linux/macOS or in PowerShell/WSL.

> Some kernels (e.g. Raspberry Pi OS with `cgroup_disable=memory`) have no memory cgroup: Podman then ignores `--memory` and warns "No memory limit support". That is harmless: the Camofox server also has an internal RSS threshold (1500 MB) that restarts the browser.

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
  --ulimit core=0 \
  --shm-size=2g \
  --log-opt max-size=10m --log-opt max-file=3 \
  -v camofox-data:/root/.camofox \
  -e CAMOFOX_CRASH_REPORT_ENABLED=false \
  -e MAX_OLD_SPACE_SIZE=512 \
  -p 127.0.0.1:9377:9377 \
  --env-file .env \
  ghcr.io/jo-inc/camofox-browser:1.19.0
```

## Security Notes

- **Port binding:** Always use `127.0.0.1:` prefix to bind to localhost only. Never expose to `0.0.0.0`.
- **API keys:** Use `--env-file .env` instead of `-e` on command line. Keys in command line appear in `ps aux` and shell history.
- **Resource limits:** `--memory`, `--cpus`, and `--pids-limit` prevent container runaway.
- **Writable dirs:** `--tmpfs /tmp` and `--tmpfs /home/camofox/.cache` provide writable temp/cache for browser profiles. `--read-only` is intentionally omitted as Camofox needs writable profile storage.
- **No new privileges:** `--security-opt no-new-privileges` prevents privilege escalation.
- **Core dumps disabled:** `--ulimit core=0` is essential. Firefox (Camoufox) crashes now and then and restarts by itself; without this flag every crash writes a 10 MB–1.2 GB `core.*` file in `/app` (Podman's `core_pattern=core` and `LimitCORE=infinity`), and over a few months they can fill tens of GB. With `core=0` the browser restarts as before but writes nothing.
- **Shared memory:** `--shm-size=2g` raises `/dev/shm` from the 64 MB default (2g is the value in the official jo-inc/camofox-browser Makefile); with 64 MB the Firefox renderer crashes ("page crashed") on heavy pages such as IMDb. An existing container keeps its old value until it is recreated (`bash <skill_dir>/scripts/check.sh` warns when it is below 1 GB).
- **Node heap:** `-e MAX_OLD_SPACE_SIZE=512` raises the server heap limit (image default: 128 MB). With 128 MB the server can hit `FATAL ERROR: Reached heap limit` when it recreates the session and reloads a large `storage-state.json` (several MB). On low-RAM machines 256 is enough.
- **Persisted storage:** the `camofox-data` volume holds cookies and localStorage of every visited site and grows without limit. The scripts reset it by themselves every 7 days (see `data/advanced-browsing-reference.md`, "Storage" note); no manual action needed.
- **Log rotation:** `--log-opt max-size=10m --log-opt max-file=3` caps the container logs at 30 MB.
- **`camofox-data` volume:** keeps cookies/profiles (`/root/.camofox`) when the container is recreated (e.g. for an image upgrade). The 1.19.0 release notes announce a non-root layout (`/home/camofox/.camofox`), but the published `1.19.0` image still runs as root and keeps its data in `/root/.camofox`. Before upgrading, check with `podman run --rm --entrypoint sh <image> -c 'id; echo $HOME'`: if the image runs as a non-root user, mount the volume at `<HOME>/.camofox` instead.
- **Telemetry off:** `CAMOFOX_CRASH_REPORT_ENABLED=false` stops anonymized crash reports from being sent to an external server.
- **Pinned version:** use the explicit tag (`1.19.0`), not `latest`, so upgrades are always a choice. Check the skill after every upgrade (see below).
- **No autostart:** containers are started manually/on demand. No `--restart` policy or systemd unit is configured.

## Upgrading / recreating the container

```bash
podman pull ghcr.io/jo-inc/camofox-browser:<new-version>
podman tag ghcr.io/jo-inc/camofox-browser:<current-version> camofox-browser:<current-version>-backup   # for rollback
podman stop camofox-browser && podman rm camofox-browser
# then run the podman run above again with the new tag (the camofox-data volume keeps the cookies)
```

Before `podman rm`, make sure you still have the `.env` file used by `--env-file` (it holds `CAMOFOX_API_KEY` / `CAMOFOX_ADMIN_KEY`): once the container is removed it is the only copy of the keys. On Windows / Git Bash, run the new `podman run` with `MSYS_NO_PATHCONV=1` (see the note under the command above), otherwise Camofox stays down until the command is fixed.

After the upgrade run `bash <skill_dir>/scripts/check.sh` and a test `smart-extract.mjs`. Crash diagnostics: `podman exec camofox-browser sh -c 'ls /app/core.* 2>/dev/null | wc -l'` must return `0`.

If the container has another name or Camofox listens elsewhere, set `CAMOFOX_CONTAINER` and `CAMOFOX_URL` (see `data/advanced-browsing-reference.md`).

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
