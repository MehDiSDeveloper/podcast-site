<!-- Moved out of CLAUDE.md so it loads only when needed. Keep it current. -->

## Production: where and how this site is live

> A deploy changes the **live** site. Ask the user before deploying.

| | |
|---|---|
| URL | https://darshan.ir (`www.` and `http://` redirect here) |
| Server | VPS `91.207.18.218` (Webdade, Ubuntu 24.04). From Windows: `ssh vps` → user `deploy` (key login, passwordless sudo, in the `docker` group) |
| App dir | `/srv/podcast-site/`: code (replaced on every deploy), `.env` (production secrets, only on the server), `data/` (the volume; deploy never touches it) |
| Container | published on `127.0.0.1:8006` → 3000. Only Caddy is public (ports 80/443) |
| Reverse proxy | Caddy on the host, automatic Let's Encrypt HTTPS. Config source `G:\Repos\devops\server\caddy\Caddyfile`, applied with `bash /g/Repos/devops/caddy-apply.sh` |
| Runbook | `G:\Repos\devops\RUNBOOK.md` (server layout, logs, restart, backups, DNS). Keep it updated after any server change |
| Source code | GitHub `MehDiSDeveloper/podcast-site` (public). Only a backup/history: deploy uploads the local working copy, not git |

**Deploy** (Windows PowerShell; takes the **local working copy**, uncommitted changes included, git is not involved):

```
G:\Repos\devops\deploy.ps1 podcast-site
```

It uploads the repo without `.git`, `.venv`, `node_modules`, `.next`, `.env*`, `data/` and the dev-only compose file,
strips CRLF from `*.sh`, rsyncs into `/srv/podcast-site/` (keeping `.env` and `data/`), runs `docker compose up -d --build`
and waits for a 200 on `http://127.0.0.1:8006/robots.txt`. Migrations run in the container's start script, so there is no manual step.

**Compose on the server.** The server `.env` sets `COMPOSE_FILE=docker-compose.yml:docker-compose.prod.yml`. `docker-compose.prod.yml` is not in this repo; it lives in `G:\Repos\devops\server\podcast-site\` and is shipped by `deploy.sh`. It replaces the port with `127.0.0.1:8006` and sets the production site URL (see below).
If you change the service name, the container port or the published port here, update `G:\Repos\devops\`
(`deploy.sh`, `server/podcast-site/`, the Caddyfile) in the same change, or the live site breaks.

**Production environment** lives only in `/srv/podcast-site/.env` (mode 600). A new variable the code needs must be added there too,
not only to `.env.example`. Change a key without opening the file (it backs up `.env` and re-creates the container):
`printf 'KEY=value\n' | bash /g/Repos/devops/env-set.sh podcast-site`. Never print, copy into chat or commit its values.

**Look at the live app:**

```
ssh vps "cd /srv/podcast-site && docker compose ps && docker compose logs --tail 100"
```

**Backups:** `data/` is backed up every night (03:30) to `/var/backups/apps/` on the server and pulled daily to `G:\apps backup` on Windows; 14 days are kept in each place. How to restore: RUNBOOK → Backups.

**Specific to this app:**

- `NEXT_PUBLIC_SITE_URL=https://darshan.ir` is set in `docker-compose.prod.yml` as **both** a build arg and a runtime env.
  `docker-compose.yml` keeps `http://localhost:8006` for local work, so don't change it there for production.
- `next build` runs on the server (4 GB RAM + 4 GB swap), about 2 minutes per deploy.
- The admin is re-applied from `ADMIN_*` in the server `.env` on every start (`ADMIN_SYNC_PASSWORD=true`):
  change the admin password in that `.env`, not in the panel.
- `@workinvtbot` (`NOTIFY_BOT_*`) only sends notifications and receives nothing, so the same token may also be used locally.
- The live database started empty on 2026-09-30 and was **not** seeded. **Never run `prisma db seed` on the server**:
  it adds demo episodes.
- Liara is no longer used. `liara.json` and `docs/deploy-liara.md` are legacy.
- One-off commands: `ssh vps "cd /srv/podcast-site && docker compose exec -T web <cmd>"`.
- RSS feed for directories (Castbox, Apple…): `https://darshan.ir/feed.xml`. Directories need at least one published episode with audio before they accept it.
  Live on Castbox since 2026-10 (channel `id7455741`); each directory's page goes in `siteConfig.listenOn` and shows up as a button on the subscribe strip.
