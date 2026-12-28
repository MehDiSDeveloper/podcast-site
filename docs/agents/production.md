# Production: where and how darshan.ir is live

What: server, deploy, production env, logs, backups, what is special on the live site, podcast directories.
Read when: you deploy, change env or the server, restore data, or the live site misbehaves.
Not here: server-wide facts (`G:\Repos\devops\RUNBOOK.md`; update it after any server change); running locally (`CLAUDE.md`).

## Where

| | |
|---|---|
| URL | https://darshan.ir (`www.` and `http://` redirect here) |
| Server | VPS `91.207.18.218` (Webdade, Ubuntu 24.04). From Windows: `ssh vps` → user `deploy` (key login, passwordless sudo, in the `docker` group) |
| App dir | `/srv/podcast-site/`: code (replaced on every deploy), `.env` (production secrets, only on the server), `data/` (the volume; deploy never touches it) |
| Container | published on `127.0.0.1:8006` → 3000. Only Caddy is public (ports 80/443) |
| Reverse proxy | Caddy on the host, automatic Let's Encrypt HTTPS. Source: `G:\Repos\devops\server\caddy\Caddyfile`, applied with `bash /g/Repos/devops/caddy-apply.sh` |
| Source code | GitHub `MehDiSDeveloper/podcast-site` (**public** repo). A deploy uploads the local working copy, not git |

## Deploy

From PowerShell, with everything committed:

```
G:\Repos\devops\safe-deploy.ps1 podcast-site
```

- It needs no question to the owner. It takes a snapshot, uploads, rebuilds, checks health and rolls back by itself;
  steps and exit codes: `G:\Repos\devops\RUNBOOK.md` → "Deploy an update". Never call `deploy.sh` or `deploy.ps1` directly.
- `next build` runs on the server and peaks at about 1.4 GB (4 GB RAM + 4 GB swap there): about 2 minutes per deploy.
- Health check: 200 on `http://127.0.0.1:8006/robots.txt`.
- Migrations run in the container's start script, so there is no manual step. Never run `migrate dev` against production.
- After a change to rendering, slugs or the site URL, also check on the live site: `/feed.xml` has real `<item>` entries,
  `/episodes/no-such` answers 404, `/sitemap.xml` has `https://darshan.ir` addresses (not `localhost`).

## Compose on the server

- The server `.env` sets `COMPOSE_FILE=docker-compose.yml:docker-compose.prod.yml`.
- `docker-compose.prod.yml` is not in this repo: it lives in `G:\Repos\devops\server\podcast-site\` and is shipped by the deploy.
  It publishes the port on `127.0.0.1:8006` only, and sets `NEXT_PUBLIC_SITE_URL=https://darshan.ir` as **both** build arg and runtime env.
- `docker-compose.yml` keeps `http://localhost:8006` for local work: don't change it there for production.
- A changed service name, container port or published port must be changed in `G:\Repos\devops\` too
  (`deploy.sh`, `server/podcast-site/`, the Caddyfile), in the same change, or the live site breaks.

## Production environment

- Lives only in `/srv/podcast-site/.env` (mode 600). A new variable the code needs must be added there too, not only to `.env.example`.
- Change a key without opening the file (it backs up `.env` and re-creates the container):
  `printf 'KEY=value\n' | bash /g/Repos/devops/env-set.sh podcast-site`. Never print, copy into chat or commit its values.
- The admin is re-applied from `ADMIN_*` on every start (`ADMIN_SYNC_PASSWORD=true`): change the admin password there, not in the panel.
- `APP_SECRET` salts the hashed visitor IPs used for rate limiting; the app throws in production without it.

## Look at the live app

```
ssh vps "cd /srv/podcast-site && docker compose ps && docker compose logs --tail 100"
ssh vps "cd /srv/podcast-site && docker compose exec -T web <cmd>"
```

- A healthy start logs `No pending migrations to apply.`, then `✓ Ready in …ms`, then the `[mail]` and `[messenger]` lines.

## Backups

- `data/` is backed up every night (03:30) to `/var/backups/apps/` on the server and pulled daily to `G:\apps backup` on Windows.
  14 days are kept in each place. Restore: `G:\Repos\devops\RUNBOOK.md` → "Backups".

## Gotchas

- **Never run `prisma db seed` on the server**: it adds demo episodes. The live database started empty on 2026-09-30.
- Admin login works only over HTTPS: the session cookie is `Secure` and `__Host-` prefixed.
- An upload that fails with 403 means `Origin` and `Host` differ (`src/app/api/admin/uploads/route.ts`): look at the reverse proxy first.
- `SQLITE_BUSY` or "database is locked": suspect a second writer on `data/podcast.db`. The app is meant to be the only one.
- The image is large (about 1.7 GB) because it keeps the full `node_modules`: `prisma migrate deploy` runs at start.
  `output: "standalone"` would shrink it, but the Prisma CLI and the better-sqlite3 binary must then be traced in by hand.

## Podcast directories

- Feed for Castbox, Apple and others: `https://darshan.ir/feed.xml`. They need at least one published episode with audio before they accept it.
- Live on Castbox since 2026-10 (channel `id7455741`).
- Each directory's page goes in `siteConfig.listenOn` (`src/config/site.ts`) and shows up as a button on the subscribe strip.
