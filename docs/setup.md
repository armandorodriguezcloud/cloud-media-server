# Setup

## Prerequisites
- Docker + Docker Compose on a Linux host
- A GPU exposed at `/dev/dri` for hardware transcoding (Intel Quick Sync / AMD VAAPI)
- Media organized under `/srv/media/{movies,tv}`
- A Cloudflare account with the domain onboarded

## 1. Hardware transcoding
Confirm the render device and group on the host:
```bash
ls -l /dev/dri
getent group render   # note the GID, set it under group_add in docker-compose.yml
```

## 2. Cloudflare Tunnel (secure remote access, no open ports)
1. Cloudflare Zero Trust → **Networks → Tunnels → Create a tunnel**.
2. Copy the connector **token** into `.env` as `CLOUDFLARE_TUNNEL_TOKEN`.
3. Add a **public hostname**: `media.armandorodriguez.cloud` → `http://jellyfin:8096`.

## 3. Run
```bash
cp .env.example .env   # fill in the token
docker compose up -d
```
Then finish the Jellyfin first-run wizard at `http://<host>:8096` and add the
`/media/movies` and `/media/tv` libraries.

## Hardening notes
- Jellyfin runs as a non-root user with read-only media mounts.
- No inbound ports are exposed publicly; all external traffic arrives via the
  Cloudflare Tunnel. Add Cloudflare Access policies to require authentication.
