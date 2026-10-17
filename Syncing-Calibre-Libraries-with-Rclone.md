# Syncing Calibre Libraries with Rclone in Docker

If you store your Calibre ebook library on cloud storage (such as Google Drive, OneDrive, Dropbox, Nextcloud, or S3/WebDAV) and want to serve it using COPS in Docker, you can automate synchronization using **[Rclone](https://rclone.org/)**.

This guide outlines two proven ways to set this up:
* **Option 1 (Recommended): Dedicated Sidecar Container** — Runs Rclone in an isolated container sharing a volume with COPS.
* **Option 2: Embedded Sync via LinuxServer Customizations** — Uses LinuxServer.io's built-in universal mod and custom scripts to install and run Rclone directly inside the COPS container.

---

## Comparison: Which Option Should You Choose?

| Feature | Option 1: Sidecar Container (Recommended) | Option 2: Embedded Customization |
| :--- | :--- | :--- |
| **Philosophy** | Docker best-practice (one process per container) | Single-container simplicity |
| **Complexity** | Low — standard Docker Compose services | Moderate — requires creating scripts on host |
| **Container Upgrades** | Completely independent updates | Re-installs Rclone on container recreation |
| **Failure Isolation** | A crash or network issue in Rclone does not affect COPS | Rclone shares container lifecycle with COPS |
| **Best For** | Most production and home server deployments | Environments with rigid single-container constraints |

---

## Prerequisites: Generating `rclone.conf`

Before configuring either option, you must configure Rclone to connect to your cloud provider:

1. **Install Rclone on your local machine / host** (or run `docker run -it --rm -v ~/.config/rclone:/config/rclone rclone/rclone config`).
2. Run the interactive setup:
   ```bash
   rclone config
   ```
3. Follow the prompts for your provider (e.g. Google Drive, OneDrive, Dropbox). Give your remote a clear name, such as `myremote`.
4. Locate your generated `rclone.conf` file (typically at `~/.config/rclone/rclone.conf` on Linux/macOS).
5. Verify your remote by listing your Calibre directory:
   ```bash
   rclone lsd myremote:CalibreLibrary
   ```

---

## Option 1: Dedicated Sidecar Container (Recommended)

In this setup, a lightweight official `rclone/rclone` container mounts the same ebook directory as COPS and synchronizes files on a schedule.

```mermaid
flowchart LR
    Cloud[Cloud Storage\ne.g. OneDrive, Dropbox] -->|rclone sync| Sidecar[rclone Container]
    Sidecar -->|writes to| Vol[(Shared Volume\n/books)]
    Vol -->|reads from| COPS[COPS Web Container]
    COPS --> Browser[User / E-Reader Browser]
```

### 1. Project Directory Layout
Create a folder structure on your Docker host:
```text
cops-stack/
├── docker-compose.yml
├── rclone/
│   └── rclone.conf
└── data/
    ├── config/     # COPS web configuration & cache
    └── books/      # Synced Calibre library (metadata.db, book files)
```

### 2. `docker-compose.yml`
Save the following configuration:

```yaml
services:
  cops:
    image: lscr.io/linuxserver/cops:latest
    container_name: cops
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Etc/UTC
    volumes:
      - ./data/config:/config
      - ./data/books:/books:ro  # Read-only mount for COPS ensures safety
    ports:
      - "80:80"
    restart: unless-stopped

  rclone-sync:
    image: rclone/rclone:latest
    container_name: cops-rclone-sync
    environment:
      - PUID=1000
      - PGID=1000
    volumes:
      - ./rclone/rclone.conf:/config/rclone/rclone.conf:ro
      - ./data/books:/data
    # Syncs every 30 minutes (1800 seconds)
    entrypoint: ["/bin/sh", "-c"]
    command: >
      "while true; do
         echo '[rclone-sync] Starting sync at $$(date)...';
         rclone sync myremote:CalibreLibrary /data \
           --config /config/rclone/rclone.conf \
           --fast-list \
           --links \
           --update \
           --verbose;
         echo '[rclone-sync] Sync completed. Sleeping for 30 minutes...';
         sleep 1800;
       done"
    restart: unless-stopped
```

> [!IMPORTANT]
> Replace `myremote:CalibreLibrary` with your actual remote name and path. Ensure `PUID` and `PGID` match the ownership of your host directories.

### 3. Launching
```bash
docker compose up -d
docker compose logs -f rclone-sync
```

---

## Option 2: Embedded Sync via LinuxServer Customizations

LinuxServer images allow dynamic runtime package installation via the **Universal Package Install Mod** and custom boot hooks via `custom-cont-init.d` or `custom-services.d`.

### 1. Project Directory Layout
```text
cops-stack/
├── docker-compose.yml
└── config/
    ├── rclone.conf
    ├── custom-cont-init.d/       # (For Option 2A: Sync on boot)
    │   └── 10-sync-books.sh
    └── custom-services.d/        # (For Option 2B: Background daemon)
        └── rclone-sync/
            └── run
```

### 2. `docker-compose.yml`
```yaml
services:
  cops:
    image: lscr.io/linuxserver/cops:latest
    container_name: cops
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Etc/UTC
      # Install rclone during container boot
      - DOCKER_MODS=linuxserver/mods:universal-package-install
      - INSTALL_PACKAGES=rclone
      # Define your remote for use in scripts
      - RCLONE_REMOTE=myremote:CalibreLibrary
    volumes:
      - ./config:/config
      - ./books:/books
    ports:
      - "80:80"
    restart: unless-stopped
```

Copy your `rclone.conf` into `./config/rclone.conf`.

---

### Choose an Execution Strategy for Option 2:

#### Strategy 2A: One-Time Sync on Container Boot (`custom-cont-init.d`)
Use this if your library changes infrequently and you only want to sync when the container starts or restarts.

1. Create the script `config/custom-cont-init.d/10-sync-books.sh`:
   ```bash
   #!/usr/bin/with-contenv bash
   # shellcheck shell=bash

   echo "[custom-init] Starting Rclone sync..."

   if [[ -f "/config/rclone.conf" ]]; then
       # Run as the unprivileged abc user to preserve file permissions
       s6-setuidgid abc rclone sync \
           --config /config/rclone.conf \
           "${RCLONE_REMOTE:-myremote:CalibreLibrary}" \
           /books \
           --fast-list \
           --update
       echo "[custom-init] Rclone sync finished."
   else
       echo "[custom-init] /config/rclone.conf not found! Skipping sync."
   fi
   ```
2. Make it executable:
   ```bash
   chmod +x config/custom-cont-init.d/10-sync-books.sh
   ```

---

#### Strategy 2B: Periodic Background Sync Service (`custom-services.d`)
Use this to keep Rclone running alongside COPS as a supervised daemon that syncs periodically.

1. Create the service runner directory:
   ```bash
   mkdir -p config/custom-services.d/rclone-sync
   ```
2. Create `config/custom-services.d/rclone-sync/run` *(must be named `run`)*:
   ```bash
   #!/usr/bin/with-contenv bash
   # shellcheck shell=bash

   echo "[custom-service] Initializing Rclone periodic sync daemon..."

   if [[ ! -f "/config/rclone.conf" ]]; then
       echo "[custom-service] Missing /config/rclone.conf. Exiting service."
       exit 1
   fi

   while true; do
       echo "[custom-service] Starting scheduled sync at $(date)..."
       s6-setuidgid abc rclone sync \
           --config /config/rclone.conf \
           "${RCLONE_REMOTE:-myremote:CalibreLibrary}" \
           /books \
           --fast-list \
           --update
       echo "[custom-service] Sync complete. Next run in 30 minutes."
       sleep 1800
   done
   ```
3. Make the runner executable:
   ```bash
   chmod +x config/custom-services.d/rclone-sync/run
   ```

4. Start the container:
   ```bash
   docker compose up -d
   docker compose logs -f cops
   ```

---

## Critical Tips for Calibre Libraries with Rclone

1. **Use One-Way Sync (`rclone sync` or `rclone copy`)**:
   * Always sync **from cloud to local** (`rclone sync remote:Library /local/books`).
   * Do not run bidirectional sync or sync from local to cloud on the COPS server. COPS only needs read access.
2. **Protecting `metadata.db`**:
   * Calibre keeps all metadata and tags in `metadata.db` (SQLite).
   * If you are editing metadata in Calibre desktop while Rclone is syncing, an incomplete copy of `metadata.db` could cause temporary errors in COPS.
   * To minimize disruption, use the `--update` flag so Rclone only copies newer files, and optionally `--exclude "metadata_db_prefs_backup.json"` if not needed.
3. **Calibre Database Locking & Permissions**:
   * COPS generates temporary cache and needs read access to `metadata.db`.
   * When using Option 2, always wrap the command with `s6-setuidgid abc` so downloaded files are owned by the container user (`PUID:PGID`) and not `root`.
4. **Cloud API Limits & Throttling**:
   * For cloud drives with strict rate limits (e.g., Google Drive or OneDrive), add:
     ```bash
     --tpslimit 10 --transfers 4
     ```
   * `--fast-list` is recommended to reduce API calls when scanning folders.

---

## Troubleshooting

### Q: COPS shows "Database error" or cannot open `metadata.db`
* Ensure the sync has completed at least once and `metadata.db` exists at `/books/metadata.db` (or your configured path in `config_local.php`).
* Check file permissions on the host:
  ```bash
  ls -la ./data/books/metadata.db
  ```
  Ensure it is readable by the `PUID`/`PGID` assigned to the container (default `1000:1000`).

### Q: `[custom-init]` or `[custom-service]` script does not run
* Ensure the script is marked executable:
  ```bash
  chmod +x config/custom-cont-init.d/10-sync-books.sh
  chmod +x config/custom-services.d/rclone-sync/run
  ```
* Verify line endings are LF (`\n`), not CRLF (`\r\n`), if edited on Windows.
