# DuffPlex Personal Media Server Stack

A complete, **VPN-tunnelled media server** in one repo: request, download (through WireGuard), organize, extract, and stream — Plex, Radarr, Sonarr, Seerr, qBittorrent, SABnzbd, Prowlarr, and more, all in containers, started with a single `docker compose up`.

## Why This Stack

Battle-tested on a Raspberry Pi 5 and designed around a few deliberate principles:

- **VPN-first by default** — qBittorrent and SABnzbd run inside Gluetun's WireGuard (Mullvad) network namespace, so torrent and Usenet traffic is always tunneled — no leaks to your home IP — with a continuous healthcheck on the tunnel itself.
- **Works out of the box** — static API keys in `.env` pre-wire Radarr, Sonarr, and Unpackerr to each other, and Homepage ships with a ready-made `services.yaml` including live service healthchecks. No copy-pasting API keys between web UIs.
- **One request → watched movie** — Seerr requests flow automatically through Radarr/Sonarr → Prowlarr → qBittorrent/SABnzbd → Unpackerr (auto-extraction) → Plex. The whole chain runs with zero manual steps.
- **Honest about the Pi** — built explicitly for a Pi 5 with no GPU: no fake transcoding flags, documented software-transcoding caveats, and a service lineup sized for 4–8 GB of RAM (lightweight Glances metrics instead of a heavy monitoring stack, log rotation on the busiest services).
- **Everything in one `.env`** — secrets, user IDs, timezone, media paths, VPN keys, and API keys live in a single git-ignored file, with a fully commented `.env.example` template.
- **External-storage friendly** — media and download paths are host variables, so it's designed for SSD/NVMe/mergerfs mounts from day one, not for stuffing media onto the boot drive.
- **Painless updates** — `git pull && docker compose up -d` is the entire upgrade procedure; `restart: unless-stopped` on every service.

## Quick Navigation
- [Quick Start](#quick-start)
- [Detailed Setup Guide](#detailed-setup-guide)
- [Configuration](#configuration)
- [Service Setup](#service-configuration-guide)
- [Port Reference](#port-reference)
- [Troubleshooting](#troubleshooting)

## Table of Contents

- [Why This Stack](#why-this-stack)
- [What is Docker?](#what-is-docker)
- [Quick Start](#quick-start)
- [Architecture Overview](#architecture-overview)
  - [Core Components](#core-components)
    - [Media Management Layer](#media-management-layer)
    - [Request & Discovery System](#request--discovery-system)
    - [Automated Media Acquisition](#automated-media-acquisition)
    - [Download Management](#download-management)
    - [Search & Indexing](#search--indexing)
  - [Monitoring & Management](#monitoring--management)
  - [Data Flow](#data-flow)
  - [Security Considerations](#security-considerations)
  - [Integration Points](#integration-points)
- [Detailed Setup Guide](#detailed-setup-guide)
  - [Prerequisites](#prerequisites)
  - [VPN Setup](#vpn-setup)
  - [Configuration](#configuration)
- [Service Configuration Guide](#service-configuration-guide)
  - [qBittorrent](#qbittorrent-port-8080)
  - [Plex](#plex-port-32400)
  - [Radarr](#radarr-port-7878)
  - [Sonarr](#sonarr-port-8989)
  - [Seerr](#seerr-port-5055)
  - [Prowlarr](#prowlarr-port-9696)
  - [SABnzbd](#sabnzbd-port-8081)
  - [Tautulli](#tautulli-port-8181)
  - [Homepage](#homepage-port-3002)
  - [Glances](#glances-port-61208)
  - [Unpackerr](#unpackerr)
- [How Everything Works Together](#how-everything-works-together)
- [Port Reference](#port-reference)
- [Updating](#updating)
- [Notes](#notes)
- [Troubleshooting](#troubleshooting)

## What is Docker?

Docker is a platform that makes it easy to run applications in isolated containers - lightweight, standalone packages that include everything needed to run a piece of software. This stack uses Docker Compose, a tool that helps you run multiple Docker containers together.

Key benefits of using Docker for this media server stack:
- **Easy Setup**: No need to manually install each application
- **No Conflicts**: Each service runs in its own container, preventing conflicts
- **Simple Updates**: Update any service with just two commands
- **Consistent Environment**: Works the same way on any computer or OS
- **Resource Efficient**: Uses fewer resources than running everything directly on your system
- **Easy Backup**: All configurations are in one place
- **Quick Recovery**: If something breaks, just restart the container

Instead of managing each service separately, you can start/stop/update everything with single commands.

---

## Quick Start

1. Install Docker and Docker Compose:
   - [Docker Desktop for Windows](https://docs.docker.com/desktop/windows/install/)
   - [Docker Desktop for macOS](https://docs.docker.com/desktop/mac/install/)
   - [Docker Engine for Linux](https://docs.docker.com/engine/install/)
   - Docker Compose is included in Docker Desktop, or for Linux see the [installation guide](https://docs.docker.com/compose/install/)

2. Clone this repository:
   ```bash
   git clone https://github.com/adm7373/MediaServerCompose.git
   cd MediaServerCompose
   ```
3. Copy `.env.example` to `.env` and fill in your settings:
   ```bash
   cp .env.example .env
   ```
   Edit `.env` with your user IDs, timezone, media paths, and Mullvad VPN keys (see [Configuration](#configuration)).
4. Create the required directories:
   ```bash
   mkdir -p {plex,radarr,sonarr,seerr,tautulli,prowlarr,sabnzbd,qbt,unpackerr}/config backup
   ```
5. Start everything:
   ```bash
   docker-compose up -d
   ```

That's it! Your media server is now running. Continue reading for detailed setup and configuration instructions.

## Architecture Overview

The media server stack is built with a microservices architecture where each component runs in its own Docker container, working together to provide a complete media management and streaming solution. Here's how everything fits together:

### Core Components

#### Media Management Layer
- **Plex Media Server**: The central media streaming service
  - Handles transcoding and streaming to various devices
  - Manages media libraries and metadata
  - Supports multiple users with different permissions
  - Note: This stack targets Raspberry Pi 5, which has no supported hardware
    transcoding path for Plex, so transcoding runs in software on the CPU.
    Prefer Direct Play/Direct Stream on clients where possible.

#### Request & Discovery System
- **Seerr**: Front-end request management system (merged successor to Overseerr and Jellyseerr)
  - Provides user-friendly interface for media requests
  - Integrates with Plex for library awareness
  - Forwards requests to appropriate services (Radarr/Sonarr)
  - Manages user permissions and request quotas

#### Automated Media Acquisition
- **Radarr** (Movies) & **Sonarr** (TV Shows): Automated media managers
  - Monitor for wanted media
  - Handle quality profiles and upgrades
  - Manage media organization and naming
  - Integrate with download clients and indexers

#### Download Management
- **Gluetun**: VPN Gateway
  - Routes specified container traffic through VPN
  - Provides secure connection via WireGuard
  - Enables port forwarding for better connectivity
  - Protects privacy for downloading operations

- **qBittorrent**: Torrent download manager
  - Runs through VPN tunnel (Gluetun)
  - Handles torrent downloads with encryption
  - Manages download queues and priorities

- **Unpackerr**: Automatic extraction service
  - Monitors download directories
  - Extracts completed archives
  - Integrates with Radarr/Sonarr
  - Cleans up after extraction

- **SABnzbd**: Usenet downloader
  - Handles Usenet binary downloads
  - Automated file repair and extraction
  - SSL encryption for secure downloads
  - Bandwidth scheduling and management

#### Search & Indexing
- **Prowlarr**: Indexer manager and proxy
  - Unifies multiple torrent sites
  - Provides standardized search API
  - Manages tracker credentials
  - Converts searches to site-specific formats

### Monitoring & Management

#### System Monitoring
- **Homepage**: Service dashboard with live container status (via Docker API) and healthchecks

- **Glances**: Lightweight system & container metrics dashboard
  - Real-time performance monitoring
  - Resource usage tracking
  - Network statistics
  - Historical data analysis

#### Media Analytics
- **Tautulli**: Plex usage statistics
  - Tracks media plays and user activity
  - Generates viewing statistics
  - Monitors transcoding sessions
  - Provides notification system

#### Service Organization
- **Homepage**: Unified web interface
  - Live container status via Docker API
  - Healthchecks and custom bookmarks
  - Widget pages (CPU/RAM usage, media stats)
  - Service iframe integration
  - Access management

### Data Flow

1. **Media Request Flow**:
   ```
   User → Seerr → Radarr/Sonarr → Prowlarr → Download Clients → Media Library → Plex
   ```

2. **Download Security Flow**:
   ```
   Internet ↔ Gluetun (VPN) ↔ qBittorrent ↔ Local Storage
   ```

3. **Streaming Flow**:
   ```
   Media Files → Plex → Transcoding (if needed) → User Devices
   ```

### Security Considerations

- All torrent traffic is routed through VPN (Gluetun)
- Services can be exposed securely via Cloudflare Tunnels
- Internal services are not directly exposed to the internet
- Each service runs with specific user permissions
- Container isolation prevents service interference

### Integration Points
- All services share a common Docker network
- Consistent UID/GID across containers
- Shared storage volumes for media
- Standardized timezone settings
- Unified monitoring and logging

[🔝 Back to top](#table-of-contents)

---

## Detailed Setup Guide

### Prerequisites

1. **Install Docker**
   - [Windows](https://docs.docker.com/desktop/windows/install/)
   - [macOS](https://docs.docker.com/desktop/mac/install/)
   - [Linux](https://docs.docker.com/engine/install/)

   Note: This stack targets Raspberry Pi 5 (ARM64):
   - All images used in this stack are multi-arch and have been verified to run on ARM64/Raspberry Pi
   - Plex has no supported hardware transcoding path on Pi 5; all transcoding runs in software on the CPU
   - If running from a microSD card, consider booting from NVMe/SSD (supported natively on Pi 5) to reduce
     write wear from the frequent small writes made by the *arr apps, qBittorrent, and Plex's database

2. **Install Docker Compose**
   - Usually included with Docker Desktop (Windows/macOS)
   - [Linux installation](https://docs.docker.com/compose/install/)

### VPN Setup (Optional but Highly Recommended)

This stack can optionally use Mullvad VPN to protect your privacy when downloading. While not strictly required for the stack to function, using a VPN is highly recommended for privacy and security when using torrents. Here's how to set it up:

1. Sign up at [Mullvad VPN](https://mullvad.net)

2. Generate a WireGuard configuration:
   - Go to [Mullvad Account](https://mullvad.net/en/account/wireguard-config)
   - Select "Linux" as your platform
   - Generate a new key
   - Download the configuration file

3. From the configuration file, you'll need:
   - `PrivateKey` from the [Interface] section
   - `Address` from the [Interface] section (e.g., 10.x.x.x/32)

If you choose not to use VPN:
1. In docker-compose.yml:
   - Remove or comment out the entire `gluetun` service block
   - In the qBittorrent service:
     - Remove the `network_mode: "service:gluetun"` line
     - Uncomment the `ports` section
2. Note: Running torrents without VPN may expose your IP address to other peers

### Configuration

1. **Copy the example environment file**:
   ```bash
   cp .env.example .env
   ```
   All secrets, IDs, timezone, and storage paths are managed in `.env`. The file is ignored by git so your credentials and paths are never committed.

2. **Find your user/group IDs**:
   ```bash
   # Run these commands to get your user and group IDs:
   echo "PUID=$(id -u)"
   echo "PGID=$(id -g)"
   ```
   Set `PUID` and `PGID` in your `.env` file to match. These IDs ensure containers have the proper permissions to read/write media files and configuration directories.

3. **Set your timezone**:
   - Find your timezone from the [TZ database](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) (e.g., `America/New_York`, `Europe/London`)
   - Set `TZ` in your `.env` file

4. **Set your storage paths in `.env`**:
   ```bash
   MOVIES_PATH=/path/to/media/movies     # Where you want to store movies
   TV_PATH=/path/to/media/tv            # Where you want to store TV shows
   DOWNLOADS_PATH=/path/to/downloads    # Where downloads are stored
   ```

5. **Add your Mullvad VPN credentials in `.env`**:
   ```bash
   WIREGUARD_PRIVATE_KEY=your_private_key_here
   WIREGUARD_ADDRESSES=your_wireguard_address_here
   SERVER_CITIES=Ashburn VA             # E.g. "Ashburn VA", "London", "Tokyo"
   ```

### Launch and Initial Setup

1. **Start the Stack**:
   ```bash
   # Create required directories
   mkdir -p {plex,radarr,sonarr,seerr,tautulli,prowlarr,sabnzbd,qbt,unpackerr}/config backup/config

   # Start all services
   docker-compose up -d
   ```

2. **Verify Services**:
   ```bash
   # Check if all containers are running
   docker-compose ps

   # View logs for any issues
   docker-compose logs
   ```

   Verify each service is accessible:
   - Plex: http://localhost:32400/web
   - Radarr: http://localhost:7878
   - Sonarr: http://localhost:8989
   - Seerr: http://localhost:5055
   - Tautulli: http://localhost:8181
   - Prowlarr: http://localhost:9696
   - SABnzbd: http://localhost:8081
   - qBittorrent: http://localhost:8080 (or via VPN: http://localhost:8888/qbittorrent)
   - Homepage: http://localhost:3002

   Note: If any service is not accessible, check its logs:
   ```bash
   docker-compose logs service_name
   ```

3. **Initial Security Setup**:
   - Get qBittorrent's temporary password:
     ```bash
     docker-compose logs qbittorrent
     ```
   - Set secure passwords for all services
   - Configure authentication for Radarr, Sonarr, and other services

4. **Post-Launch Configuration**:
   - Configure Plex libraries and media paths
   - Set up Radarr/Sonarr quality profiles
   - Configure Prowlarr indexers
   - Test VPN connectivity through Gluetun
   - Configure service interconnections:
     1. Add Plex to Seerr (Settings → Plex → Add Server)
     2. Add Radarr/Sonarr to Seerr (Settings → Radarr/Sonarr → Add Server)
     3. Connect Prowlarr to Radarr/Sonarr using Prowlarr's Apps settings
     4. Add download clients to Radarr/Sonarr:
        - qBittorrent via Gluetun (host: gluetun, port: 8080)
        - SABnzbd (host: sabnzbd, port: 8080)

5. **Backup Configuration**:
   ```bash
   # Create backup directory
   sudo mkdir -p backup
   ```

   ```bash
   # Backup all config directories, excluding Plex cache/transcoding data
   sudo tar -czf backup/config_backup_$(date +%Y%m%d).tar.gz \
     --exclude='plex/config/Library/Application Support/Plex Media Server/Media' \
     --exclude='plex/config/Library/Application Support/Plex Media Server/Cache' \
     --exclude='plex/config/Library/Application Support/Plex Media Server/Metadata' \
     */config 2>/dev/null
   ```

   Note: If you want to see progress during backup, you can install and use pv:
   - Ubuntu/Debian: `sudo apt-get install pv`
   - CentOS/RHEL: `sudo yum install pv`
   - macOS: `brew install pv`

   Then use this alternative command with progress bar showing total size and time remaining:
   ```bash
   sudo tar -czf - --exclude='plex/config/Library/Application Support/Plex Media Server/Media' --exclude='plex/config/Library/Application Support/Plex Media Server/Cache' --exclude='plex/config/Library/Application Support/Plex Media Server/Metadata' */config 2>/dev/null | pv -s $(tar -cf - --exclude='plex/config/Library/Application Support/Plex Media Server/Media' --exclude='plex/config/Library/Application Support/Plex Media Server/Cache' --exclude='plex/config/Library/Application Support/Plex Media Server/Metadata' */config 2>/dev/null | wc -c) > backup/config_backup_$(date +%Y%m%d).tar.gz
   ```

6. **Restore Configuration**:

   To restore from a backup:
   ```bash
   # Stop all services first
   docker-compose down

   # Remove existing config directories (optional, but prevents conflicts)
   sudo rm -rf */config

   # Restore from backup (with progress bar)
   sudo pv backup/config_backup_YYYYMMDD.tar.gz | sudo tar -xzvf - -C .
   ```
   
   Or without progress bar:
   ```bash
   sudo tar -xzf backup/config_backup_YYYYMMDD.tar.gz -C .
   ```

   After restoring:
   ```bash
   # Fix permissions if needed
   sudo chown -R $PUID:$PGID */config

   # Start all services
   docker-compose up -d
   ```

   Note: Replace YYYYMMDD with your backup file's date.

[🔝 Back to top](#table-of-contents)

---

## Service Configuration Guide

### qBittorrent (Port 8080)

1. Access qBittorrent at `http://localhost:8080`
2. Get the temporary password:
   ```bash
   docker-compose logs qbittorrent
   ```
3. Login with:
   - Username: `admin`
   - Password: (use the temporary password from logs)
4. Set a new secure password immediately
5. Configure download paths:
   - Downloads: `/downloads`
   - Completed: `/downloads/complete`
6. Enable automatic torrent management

### Plex (Port 32400)

1. Access Plex at `http://localhost:32400/web`
2. Create or sign in to your Plex account
3. Add libraries:
   - Movies: `/movies`
   - TV Shows: `/tv`
4. Configure transcoding settings
5. Set up remote access (optional)

### Radarr (Port 7878)

1. Access Radarr at `http://localhost:7878`
2. Set your password
3. Add root folder: `/movies`
4. Configure quality profiles
5. Add indexers (via Prowlarr)
6. Connect download clients:
   - qBittorrent via Gluetun proxy (use the password you set in qBittorrent)
   - SABnzbd for Usenet

### Sonarr (Port 8989)

1. Access Sonarr at `http://localhost:8989`
2. Set your password
3. Add root folder: `/tv`
4. Configure quality profiles
5. Add indexers (via Prowlarr)
6. Connect download clients:
   - qBittorrent via Gluetun proxy (use the password you set in qBittorrent)
   - SABnzbd for Usenet

### Seerr (Port 5055)

1. Access Seerr at `http://localhost:5055`
2. Connect to Plex server
3. Link Radarr/Sonarr instances
4. Configure user access
5. Set up request limits

### Prowlarr (Port 9696)

1. Access Prowlarr at `http://localhost:9696`
2. Add indexers and connect your Radarr/Sonarr applications
3. Note the API key
4. Configure FlareSolverr if needed:
   - FlareSolverr API URL: `http://flaresolverr:8191`
   - Max Timeout: `60000` (ms)
5. Add to Radarr/Sonarr

### SABnzbd (Port 8081)

1. Access SABnzbd at `http://localhost:8081`
2. Complete initial setup
3. Configure download paths:
   - Temporary: `/downloads/incomplete`
   - Completed: `/downloads/complete`
4. Add news servers
5. Set up categories for Radarr/Sonarr

### Tautulli (Port 8181)

1. Access Tautulli at `http://localhost:8181`
2. Connect to your Plex server
3. Configure notification agents (optional)
4. Set up monitoring preferences
5. Enable statistics collection

### Homepage (Port 3002)

1. Access Homepage at `http://localhost:3002`
2. The starter `homepage/services.yaml` already lists the main services with
   healthchecks — replace the `nas.local` placeholder in the `href:` values
   with your Pi's LAN IP/hostname (the healthchecks themselves use container
   names and need no changes).
3. `services.yaml` deliberately uses two URLs per service:
   - `href:` — opened by **your browser**, so it keeps the friendly `nas.local`
     hostname.
   - `siteMonitor:` — fetched by **Homepage from inside its own container**, so
     it uses the container name and the *internal* port (e.g.
     `http://radarr:7878/ping`, `http://homepage:3000`). This avoids depending on
     mDNS resolving inside the container and checks the container directly
     rather than a published port mapping.

   Two services cannot be addressed by container name and fall back to the LAN
   address for their monitor: **qBittorrent** (`network_mode: service:gluetun`)
   and **Glances** (`network_mode: host`). qBittorrent and SABnzbd also need API
   credentials, so they show live container status via the Docker socket instead
   of an HTTP monitor until you uncomment the example in `services.yaml`.
4. Manage everything in `homepage/services.yaml` (edit → save → instant reload),
   or via the UI under Settings
5. Live container status: Homepage reads `/var/run/docker.sock`, so containers
   that are up/down show automatically in the built-in Docker section
6. Add pages, widgets, and dark/light themes under Settings → Pages
6. **If you see `{"error":"Host validation failed..."}`** when opening the
   dashboard: Homepage blocks any Host header not in `HOMEPAGE_ALLOWED_HOSTS`
   (a DNS-rebinding protection added in v1.0.0). Set it in `.env` to the exact
   `host:port` you use — e.g. `HOMEPAGE_ALLOWED_HOSTS=nas.local:3002`
   (comma-separated if several, no spaces) — then `docker compose up -d homepage`

### Glances (Port 61208)

1. Access Glances at `http://localhost:61208`
2. View real-time metrics for the Pi and every container:
   - CPU / memory per process and per container (Docker tab)
   - Disk I/O and filesystem free/used space
   - Network traffic
3. No configuration required (no auth — keep it LAN-only)

### Unpackerr
Unpackerr automatically extracts downloaded RAR/ZIP archives and notifies Sonarr/Radarr when complete.

Because static API keys are defined in `.env` and injected into `radarr` and `sonarr` via environment variables (`RADARR__AUTH__APIKEY` and `SONARR__AUTH__APIKEY`), **Unpackerr works immediately on first startup** without needing manual API key copying.

- Logs can be viewed at `${DOWNLOADS_PATH}/unpackerr.log` or via `docker-compose logs -f unpackerr`.
- Default pre-configured API keys can be changed anytime in `.env`.

## Port Reference

| Service           | Port  | Notes                               |
|-------------------|-------|-------------------------------------|
| Plex              | 32400 | Media streaming                     |
| Unpackerr         | -     | Automatic extraction service        |
| Radarr            | 7878  | Movie management                    |
| Sonarr            | 8989  | TV show management                  |
| Seerr             | 5055  | Request management (Overseerr/Jellyseerr) |
| Tautulli          | 8181  | Plex statistics                     |
| Prowlarr          | 9696  | Indexer manager and proxy           |
| FlareSolverr      | 8191  | Cloudflare bypass proxy for indexers |
| SABnzbd           | 8081  | Usenet downloader                   |
| qBittorrent       | 8080  | Torrent client (via VPN)            |
| Homepage          | 3002  | Service dashboard                   |
| Glances           | 61208 | System/container metrics            |
| Gluetun           | 8888  | VPN gateway                         |

## Updating

To update all containers:

```bash
docker-compose pull
docker-compose up -d
```

To update a specific service:

```bash
docker-compose pull service_name
docker-compose up -d service_name
```

## Notes

- All services use the same PUID/PGID for consistent file permissions
- Media paths are consistent across all services
- VPN is optional but highly recommended for torrent traffic
- Backup your configurations regularly

## Troubleshooting

### Common Issues

1. **Permission Errors**
   - Verify PUID/PGID settings
   - Check directory permissions
   - Ensure consistent ownership

2. **Network Issues**
   - Confirm ports are not in use
   - Check VPN connectivity
   - Verify Docker network settings

3. **Container Startup Failures**
   - Check logs: `docker-compose logs service_name`
   - Verify configuration files
   - Ensure required volumes exist

4. **Media Not Showing**
   - Verify file permissions
   - Check path mappings
   - Scan libraries in Plex

### Getting Help

1. Check container logs:
   ```bash
   docker-compose logs -f service_name
   ```

2. View all container status:
   ```bash
   docker-compose ps
   ```

3. Restart a service:
   ```bash
   docker-compose restart service_name
   ```

4. Full stack restart:
   ```bash
   docker-compose down
   docker-compose up -d
   ```

[🔝 Back to top](#table-of-contents)
