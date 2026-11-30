# Home Server

Infrastructure-as-code for a personal media server running on an HP Mini PC.

Docker Compose runs Jellyfin, Sonarr, Radarr, qBittorrent, Forgejo, Beszel and a small Homer dashboard. Caddy exposes Jellyfin over HTTPS and hosts WebKitty for PlayStation 4 homebrew.

The repository also contains lightweight Bash automation for backups, dynamic DNS and service health checks. Persistent data and secrets are intentionally excluded from Git.
