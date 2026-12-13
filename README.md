# kera XCANX

A self-hostable Python bot hosting control panel starter.

## Stack
- FastAPI backend + SQLAlchemy
- PostgreSQL
- Browser editor (Monaco via CDN)
- Isolated runner service using Docker containers
- Docker Compose deployment

## Quick start
1. Create `/opt/kera-xcanx/data/bots` on the VPS (or set `BOT_HOST_PATH` to another absolute host path), copy `.env.example` to `.env`, and set strong secrets.
2. Run `docker compose up --build`.
3. Open http://localhost:8000
4. Register the first account.

## Important security notes
This is a functional starter, not a security certification. Public multi-tenant code execution needs a hardened worker host, patched Docker/kernel, strict egress policy, resource quotas, abuse monitoring, backups, TLS, and an operator-controlled signup policy. Never expose the Docker socket or runner API to the public internet. Do not put bot tokens in source files; use per-bot environment variables/secrets.

## Deployment ("Other")
Deploy on any Linux VPS/dedicated host that supports Docker Compose. Point a domain to the host, enable HTTPS with a reverse proxy (Caddy/Nginx), configure persistent PostgreSQL storage, and back up the database and `./data` directory. For production, put the runner on a separate machine/network.
