# Changelog

Notable deployment, configuration, and documentation changes to XRP Homelab are recorded here. Minor editorial fixes do not require a changelog entry.

## 2026-12-05

### Changed

- Updated the repository's Home Assistant Compose image reference to `ghcr.io/home-assistant/home-assistant:2026.12.0`, matching the previously verified running release.

### Documentation

- Documented the completed Home Assistant `2026.9.3` to `2026.12.0` upgrade and its built-in Marketplace, which replaces standalone HACS.
- Documented Open Green Button integration with El Paso Electric and historical grid-consumption imports through the `Electricity Forward` statistic.
- Documented verified remote iPhone Companion App access over Tailscale.

## 2026-11-25

### Added

- Added the Home Assistant Docker Compose stack under `stacks/home-automation/home-assistant`.
- Documented the verified Home Assistant Container `2026.9.3` deployment using the pinned image `ghcr.io/home-assistant/home-assistant:2026.9.3`.
- Added persistent Home Assistant state under `/srv/docker/home-assistant`.
- Documented local Bluetooth through the Raspberry Pi adapter and M5Stack Atom Lite ESPHome Bluetooth proxy.
- Documented the SONOFF Dongle Max as the network-attached ZHA Zigbee coordinator.
- Documented Ecobee through HomeKit Device as a representative local end-device integration.
- Added Home Assistant to the repository's current infrastructure list.

### Documentation

- Added reproducible initial deployment, validation, persistence, Portainer, backup, restore, update, security, and troubleshooting procedures.
- Documented host networking and the restricted `NET_ADMIN` / `NET_RAW` Bluetooth capability model.
- Documented ZHA coordinator backup and recovery considerations and the external ESPHome Bluetooth proxy dependency.
- Kept the service documentation focused on the Home Assistant platform and integration framework rather than the household device inventory.

## 2026-11-20

### Added

- Added the Calibre-Web-Automated Docker Compose stack under `stacks/media/calibre-web-automated`.
- Documented the verified Calibre-Web Automated `v4.0.8` deployment using the pinned image `ghcr.io/crocodilestick/calibre-web-automated:v4.0.8`.
- Added persistent CWA application state under `/srv/docker/calibre-web-automated/config`.
- Added NFS-backed ebook ingest at `/mnt/unas-media/downloads/cwa-ingest` and the managed Calibre library at `/mnt/unas-media/books-cwa`.
- Configured CWA to run as `PUID=1000` and `PGID=988` with `NETWORK_SHARE_MODE=true`.
- Configured automatic conversion to EPUB, the Kindle EPUB fixer, metadata processing, and processed-book backups.
- Kept Auto-Send to eReader disabled so ebook delivery remains a manual action.

### Documentation

- Added the reproducible Calibre-Web-Automated initial deployment, NFS permission checks, verification, backup, restore, update, security, and Portainer procedures.
- Documented the separation between the temporary ingest directory and the CWA-managed Calibre library.
- Documented the current NFS group-permission model using `PGID=988`.
- Documented recovery for NFS ownership errors, local `processed_books` permissions, slow first startup, and a stuck PDF conversion.

## 2026-11-19

### Added

- Added the Seerr Docker Compose stack under `stacks/media/seerr`.
- Documented the verified Seerr `3.5.0` deployment using the pinned image `ghcr.io/seerr-team/seerr:v3.5.0`.
- Added persistent Seerr application data under `/srv/docker/seerr` with the web interface on host port `5055`.
- Added Seerr to the repository's current infrastructure list.

### Documentation

- Added the Seerr deployment and operations guide.
- Documented Jellyfin, Radarr, and Sonarr integration, restart persistence, Portainer verification, backup, restore, update, security, and troubleshooting procedures.
- Documented the verified end-to-end request path from Seerr through Radarr/Sonarr and qBittorrent to Jellyfin.

## 2026-10-29

### Added

- Added the FlareSolverr Docker Compose stack under `stacks/media/flaresolverr`.
- Documented the running FlareSolverr `v3.5.2` deployment with a local GOST `2.12.0` SOCKS5 relay.
- Added sanitized `.env.example` values for NordVPN SOCKS5 host, port, username, and password placeholders.
- Added the Radarr Docker Compose stack under `stacks/media/radarr`.
- Documented the running Radarr `v6.4.4.10685` deployment using the pinned LinuxServer image `lscr.io/linuxserver/radarr:6.4.4`.
- Added persistent Radarr application data under `/srv/docker/radarr`.
- Added NFS-backed media access through `/mnt/unas-media:/data`.
- Configured the Radarr movie root at `/data/movies`.
- Added qBittorrent integration with a Remote Path Mapping from `/downloads` to `/data/downloads`.
- Added Prowlarr integration using Full Sync.
- Added the Sonarr Docker Compose stack under `stacks/media/sonarr`.
- Documented the running Sonarr `v4.0.20.3014` deployment using the pinned LinuxServer image `lscr.io/linuxserver/sonarr:4.0.20`.
- Added persistent Sonarr application data under `/srv/docker/sonarr`.
- Added NFS-backed media access through `/mnt/unas-media:/data`.
- Configured TV library roots at `/data/tv` and `/data/kids-tv`.
- Added qBittorrent integration with a Remote Path Mapping from `/downloads` to `/data/downloads`.
- Added Prowlarr integration using Full Sync.

### Documentation

- Added the FlareSolverr deployment, verification, backup, restore, security, and troubleshooting procedures.
- Documented the GOST relay used to bridge FlareSolverr to authenticated NordVPN SOCKS5 egress.
- Documented the direct Chromium SOCKS5 authentication failure and the verified local relay workaround.
- Documented the Prowlarr-to-FlareSolverr integration and the use of the `flaresolverr` tag.
- Added a roadmap to replace application-level SOCKS5 routing with dedicated VPN-based egress and fail-closed behavior.
- Added the reproducible Radarr initial deployment, validation, verification, backup, restore, update, security, and Portainer procedures.
- Documented the qBittorrent container-path mismatch and required Remote Path Mapping for completed-download imports.
- Documented the verified Radarr hardlink import behavior on the NFS-backed media layout.
- Documented troubleshooting for import failures, media-path permissions, hardlink verification, and Jellyfin library visibility.
- Added the reproducible Sonarr initial deployment, validation, verification, backup, restore, update, security, and Portainer procedures.
- Documented the NFS group-permission model using `PGID=988` for Sonarr and Radarr media write access.
- Documented the qBittorrent Remote Path Mapping required for Sonarr completed-download imports.
- Documented troubleshooting for Sonarr import failures, media-path permissions, and Jellyfin library visibility.

## 2026-10-26

### Added

- Added the Prowlarr Docker Compose stack under `stacks/media/prowlarr`.
- Documented the running Prowlarr `v2.6.5.5623` deployment using the pinned LinuxServer image `lscr.io/linuxserver/prowlarr:2.6.5`.
- Added persistent Prowlarr application data under `/srv/docker/prowlarr`.
- Added Sonarr and Radarr application integrations using Full Sync.
- Added tag-scoped NordVPN SOCKS5 proxying for selected indexer traffic.
- Added FlareSolverr integration using a dedicated `flaresolverr` tag.

### Documentation

- Added the reproducible Prowlarr initial deployment, verification, backup, restore, update, security, and troubleshooting procedures.
- Documented the corrected `Allowed Hosts` configuration after resolving the HTTP `400 Invalid Hostname` issue.
- Documented the move away from Prowlarr's global proxy after it interfered with local Sonarr, Radarr, and FlareSolverr communication.
- Added `NORDVPN-SOCKS5.md` with sanitized NordVPN SOCKS5 configuration, verification, credential-handling, and troubleshooting procedures.
- Documented the use of separate `nord` and `flaresolverr` tags for proxy egress and challenge handling.
- Added a roadmap to replace application-level SOCKS5 proxying with dedicated VPN-based egress and fail-closed routing.

## 2026-10-15

### Added

- Added the qBittorrent Docker Compose stack under `stacks/media/qbittorrent`.
- Documented the running qBittorrent `v5.2.3` deployment using the pinned official image `qbittorrentofficial/qbittorrent-nox:5.2.3-1`.
- Added persistent qBittorrent configuration under `/srv/docker/qbittorrent/config`.
- Added NFS-backed download storage from `/mnt/unas-media/downloads`.
- Configured separate incomplete and complete download paths.
- Configured authenticated NordVPN SOCKS5 proxying for BitTorrent traffic.

### Documentation

- Added the reproducible qBittorrent initial deployment, verification, backup, restore, update, security, and troubleshooting procedures.
- Documented torrent-address and proxy-failure verification of the SOCKS5 configuration.
- Documented the observed UDP tracker limitation through the current SOCKS5 configuration.
- Documented defensive file-type exclusions for executable and script content.
- Documented the expected NFS ownership warning and verified download-directory write behavior.

## 2026-10-08

### Added

- Added the Homarr Docker Compose stack under `stacks/management/homarr`.
- Documented the running Homarr `v1.77.2` deployment on host port `7575`.
- Added persistent Homarr application data under `/srv/docker/homarr`.
- Added a restricted LinuxServer Docker socket proxy for container discovery, logs, and start/stop/restart controls.
- Added `.env.example` for the required Homarr encryption key.

### Documentation

- Added the reproducible Homarr initial deployment and verification procedure.
- Documented the private `docker-api` network and restricted socket-proxy permissions.
- Documented the observed Redis `vm.overcommit_memory` startup warning without changing the host sysctl setting.

## 2026-10-05

### Documentation

- Added the Mealie migration procedure.
- Documented the TrueNAS PostgreSQL to Raspberry Pi SQLite migration workflow.

## 2026-10-04

### Added

- Added the Mealie Docker Compose stack under `stacks/productivity/mealie`.
- Deployed Mealie `v3.28.0` using the pinned official image `ghcr.io/mealie-recipes/mealie:v3.28.0`.
- Added persistent Mealie application data under `/srv/docker/mealie/data`.
- Configured Mealie to use SQLite with host port `9925`.

### Documentation

- Added the Mealie deployment and operations guide.
- Documented initial deployment, verification, backup, restore, update, rollback, security, and troubleshooting procedures.

## 2026-09-21

### Documentation

- Added the Jellyfin deployment and operations guide.
- Documented initial deployment, verification, backup, restore, update, security, and troubleshooting procedures.
- Added the Jellyfin architecture diagram and storage layout.

## 2026-09-20

### Added

- Deployed Jellyfin 12.0.0 using the pinned official image `jellyfin/jellyfin:12.0.20260908-012347`.
- Added the Jellyfin Docker Compose definition under `stacks/media/jellyfin`.
- Added persistent Jellyfin configuration under `/srv/docker/jellyfin/config` and cache storage under `/srv/docker/jellyfin/cache`.
- Added NFS-backed media mounts for movies, TV shows, kids shows, and locally stored YouTube media.
- Added Jellyfin to the repository's current infrastructure list.

## 2026-09-13

### Documentation

- Added the Tracktor deployment procedure.

## 2026-09-06

### Added

- Added the Tracktor Docker Compose stack under `stacks/productivity/tracktor`.

### Documentation

- Added Tracktor deployment documentation.
- Updated repository documentation.

## 2026-07-22

### Documentation

- Updated repository documentation.

## 2026-02-05

### Changed

- Updated the Speedtest Tracker Docker Compose configuration.

### Documentation

- Updated repository documentation.

## 2026-02-03

### Added

- Added the sanitized Speedtest Tracker Docker Compose configuration under `stacks/monitoring/speedtest-tracker`.
- Added README documentation for Speedtest Tracker and the repository.

### Documentation

- Expanded the Speedtest Tracker README with deployment notes and lessons learned.
