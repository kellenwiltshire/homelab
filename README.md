# Homelab Infrastructure

This repository contains the Docker Compose stacks for an Unraid homelab. Each stack has its own directory and can be deployed independently.

## Architecture Overview

Most services use the external `media-centre-network` bridge. Plex and Cloudflared use host networking, and Immich uses a dedicated bridge. Cloudflared provides remote access through a Cloudflare Tunnel, and qBittorrent uses a PIA WireGuard VPN.

The outlined sections group containers by network. Arrows show selected connections and storage mounts. Cloudflared’s individual routes are configured outside these stacks.

```mermaid
flowchart LR
    tunnel["Cloudflare Tunnel"] --- cloud
    subgraph hostnet["Unraid host network"]
        cloud["Cloudflared"]
        plex["Plex"]
    end
    subgraph shared["External bridge · media-centre-network"]
        qb["qBittorrent"]
        organizers["Sonarr and Radarr"]
        books["Shelfmark, Calibre-Web Automated<br/>and Audiobookshelf"]
        apps["Seerr and ShelfBridge<br/>Maintenance and monitoring<br/>Mealie, SISH, Subsurface<br/>and Vaultwarden"]
    end
    qb -->|WireGuard| vpn["PIA"]
    qb --> downloads["/mnt/user/data/torrents"]
    organizers --> downloads
    organizers --> library["/mnt/user/data/media"]
    books --> library
    plex --> library

    subgraph photos["Dedicated bridge · Immich"]
        server["Immich server"] --> db["PostgreSQL 19"]
        server --> kv["Valkey"]
        server --> ml["Machine learning"]
    end
    server --> files["Photo library, thumbnails,<br/>encoded video and server cache"]
    db --> pgdata["Database directory"]
    ml --> models["Model cache volume"]
```

## Service Inventory

| Stack | Services |
| --- | --- |
| [Immich](immich/docker-compose.yaml) | Immich server, machine learning, Valkey, and PostgreSQL |
| [Maintenance](maintenance/docker-compose.yaml) | Cleanuparr, Houndarr, PlexCache-D, Cloudflared, FlareSolverr, Prowlarr, and Bazarr |
| [Mealie](mealie/docker-compose.yaml) | Mealie |
| [Media](media/docker-compose.yaml) | qBittorrent VPN, Seerr, SoulSync, Sonarr, Radarr, Shelfmark, Calibre-Web Automated, Audiobookshelf, and ShelfBridge |
| [Monitoring](monitoring/docker-compose.yaml) | Homepage and Tautulli |
| [Plex](plex/docker-compose.yaml) | Plex Media Server |
| [SISH](sish/docker-compose.yaml) | Development and production form mailers, a form tester, and two PostgreSQL databases |
| [Subsurface](subsurface/docker-compose.yaml) | Subsurface |
| [Vaultwarden](vaultwarden/docker-compose.yaml) | Vaultwarden |

The monitoring stack mounts Homepage's dashboard configuration from `/mnt/cache/appdata/homepage`. The repository copies of the dashboard YAML files are in [`homepage/`](homepage/).

## Configuration & Deployment

For a new deployment, copy the stack's `.env.template` to `.env` where a template is provided. Set the host paths, user and group IDs, timezone, and any credentials the stack needs. For an existing deployment, add any new variables from the template to the existing `.env`. Keep credentials in the local `.env` file, which Git ignores.

If `media-centre-network` is missing on the Unraid host, create it once before starting any stack that uses it.

```bash
docker network create media-centre-network
```

For a command-line deployment, run these commands from the stack directory on Unraid. When deploying over an existing stack, pass its current project name with `docker compose -p` so Compose finds its named volumes.

```bash
docker compose config --quiet
docker compose up -d
```

### Persistent Data

Most services bind-mount their data from `/mnt/user` or `/mnt/cache`. Immich also uses a named volume for its model cache, and SoulSync uses one for its database.

- For Immich, set `UPLOAD_LOCATION`, `THUMB_LOCATION`, `ENCODED_VIDEO_LOCATION`, and `DB_DATA_LOCATION` to the actual Unraid paths before deploying. The template uses subdirectories of `UPLOAD_LOCATION` as examples for thumbnails and encoded video.
- PlexCache-D runs in the maintenance stack. If migrating from the old standalone stack, stop and remove its container before starting the maintenance service. Its configuration is stored in `/mnt/user/appdata/plexcache`.
