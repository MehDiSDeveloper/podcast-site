@AGENTS.md

# Podcast site: درشان (Darshan)

The podcast and site are named **درشان / Darshan**, same as the domain https://darshan.ir (the old placeholder name «زاویه» is gone).
Persian (RTL) podcast + personal-brand site. Next.js 16, React 19, Prisma 7 (SQLite), Tailwind 4, Zod 4.

**Message (background for decisions; not written on the site, see below):** Darshan helps people find their *own* problem and frame a vague situation
(«یک چیزی درست نیست») as a clear problem they can act on and follow up, at work or anywhere else in life.
It is **not** a workplace/organisational podcast: no copy aimed at managers, teams-at-work or companies.
Episodes are one numbered list; there are **no seasons** (the column was dropped).
The offer (`src/config/services.ts`) is individual and group conversations, a workshop and talks (names only); the inquiry form lives only on `/collaborate#invite` (`/contact` redirects there) and asks no company/role/team-size (those columns stay only for old inquiries).

**No copy about the podcast (decided 2026-10-14).** The owner will write it later; until then the site is only an archive of episodes.
Don't add text about what Darshan is about, its mission, its approach or its topics (work, society…) anywhere: home hero, page leads,
section descriptions, footer, about, collaborate, meta descriptions, OG images. Show names, titles, the episodes' own data and plain
UI labels only. The feed's description is the owner's text, edited in the admin (`/admin/podcast`).

## Running — Docker only

Never run `npm run dev` / `next start` on the host.

- Start / apply code changes: `docker compose up -d --build` → http://localhost:8006
- Logs: `docker compose logs -f web`
- One-off commands: `docker compose run --rm web <cmd>`, e.g. `npm run lint`, `sh -c "npx next typegen && npx tsc --noEmit"`, `npx prisma db seed`
- New migration (bind-mount `prisma/` so the migration file lands in the repo):
  `docker compose run --rm -v ./prisma:/app/prisma web npx prisma migrate dev --name <name>`
  Prisma 7's `migrate dev` does **not** regenerate the client — rebuild the image afterwards.

`next build` runs in the image, against a throwaway migrated database, so nothing public is prerendered from real content — see *Rendering* below. `docker/start.sh` then only runs `migrate deploy` and `next start`, and the container is answering in under a second. All persistent state is `./data` (SQLite + uploads); compose overrides `DATABASE_URL`, `UPLOAD_DIR`, `NEXT_PUBLIC_SITE_URL` from `.env`.

`NEXT_PUBLIC_SITE_URL` is inlined into the client bundle by `next build`, so it is a **build argument** as well as a runtime variable (`docker-compose.yml` → `build.args`, `liara.json` → `build.args`). Change it in both places or the client bundle and the canonical URLs will disagree.

The admin user is created/repaired from `ADMIN_*` in `.env` on every start (`src/server/bootstrap.ts`). With `ADMIN_SYNC_PASSWORD` not `"false"`, passwords changed in the panel revert on restart.

## Promo copy (demo for Instagram videos)

A separate local copy for recording promo videos (`G:\Repos\promo\darshan\`, rules in `G:\Repos\promo\SPEC.md`):
compose project `podcast-promo` on http://localhost:8018 with its own data in `data/promo/`. It starts from the newest
production backup (`G:\apps backup\<date>\podcast-site.tar.gz`), so the show, its description and its covers are real;
`promo/seed.ts` adds demo categories, lenses, 10 episodes (silent MP3s) and 6 inquiries, because production has none yet,
and writes an admin session token to `data/promo/admin-session.txt` so the capture needs no password.
It gets no `.env`, so it never sends notifications. Production, `data/podcast.db` and the dev site on 8006 are never touched.

- Create / start: `bash promo/up.sh` (`--fresh` restores and seeds again)
- Remove everything (container, image, `data/promo/`): `bash promo/down.sh`

## Rendering

The image is built without the production database — it is on a mounted disk and only exists at run time — so any page prerendered at build time would be a snapshot of an empty database.

- Public pages that read the DB on a **static** route are `export const dynamic = "force-dynamic"`: `/`, `/categories`, `/feed.xml`, `/sitemap.xml`. Add that line to any new one.
- Detail routes (`/episodes/[slug]`, `/categories/[slug]`, `/tags/[slug]` and the episode OG image) keep `generateStaticParams`. It returns nothing at build time, so each page is generated on first request and then cached, and `revalidatePublicContent()` refreshes it.
- Config-only pages (`/about`, icons, `robots.txt`, the site OG image) stay fully static.

## Architecture rules

- Only `src/server/*` (all `server-only`) touches Prisma. Pages and server actions call it.
- Zod schemas in `src/lib/validation` are shared by client and server. Status-like columns are strings (SQLite has no enums); allowed values live in `src/lib/enums.ts`.
- Brand, links and the service offering come from `src/config/` — never hardcode them.
- The default `Show` row is the RSS channel. Its identity (title, author, owner, category…) is re-synced from `siteConfig` on every start (`ensureDefaultShow` in `src/server/bootstrap.ts`), so edit that in config. Its description and cover are edited in the admin (`/admin/podcast`) and are not synced.
- Covers (`src/lib/cover.ts`): show and episode each have `coverImage` (square JPG/PNG, what podcast apps get through `itunes:image`) and an optional `coverVideo` (MP4/WebM/GIF, e.g. a Canva export; the site plays it, the feed never carries it). An episode without its own image uses the show's cover; a show without one uses the generated `/podcast-artwork.png`. Always resolve with `showCover()`/`episodeCover()` (server: `getShowCover()`), never read the columns directly. Publishing an episode without a cover asks for a second click in the form.
- Admin mutations call `revalidatePublicContent()` (`src/server/revalidate.ts`).
- Public page metadata is built with `pageMetadata()` (`src/lib/seo.ts`). Next replaces `openGraph`, `twitter` and `alternates` whole instead of merging them, so a hand-written object drops the share image, site name and RSS link. Site URLs go through `absoluteUrl()` so Persian slugs are percent-encoded.
- SEO of `/episodes`: `?page=N` is indexed with its own canonical; search, filter and sort variants are `noindex, follow`.
- `src/proxy.ts` (Next 16's renamed middleware) only checks a cookie exists; real auth is `requireUser()` in the `(panel)` layout and in every server action/route handler. Route handlers must also check `Origin` (no built-in CSRF like server actions).

## Gotchas

- A `loading.tsx` above a page that calls `notFound()` makes it return 200 instead of 404 — that's why the archive lives in `episodes/(archive)/`.
- Admin forms submit via `useFormAction` (`components/admin/form-parts.tsx`), not `<form action>`, or React 19 wipes fields after a validation error.
- Uploads are served by `src/app/uploads/[...path]/route.ts` (Range support); Next doesn't serve files added to `public/` after build.
  `?download=<name>` adds a `Content-Disposition` so the episode's download button saves «درشان - اپیزود ۱ - عنوان.mp3», not the random upload name; build the link with `episodeDownload()` (`src/lib/download.ts`).
- Persian text in `next/og` images must go through `RtlText` in `src/lib/og.tsx` (Satori has no bidi).
- User-facing numbers go through `toFaDigits`; `.nums` must not force LTR (breaks «اپیزود ۱»).
- Admin pages have a logout `<form>` in the sidebar before `<main>` — scope DOM queries to `main form` in tests.

## Detailed docs (read only the one your task touches)

Details live in `docs/agents/`. Before changing an area, read its file; after changing it, update that file in the same commit.

- `docs/agents/production.md`: production: server, deploy steps, env, bots, backups, gotchas. Read before any deploy, server or env change (and ask the user first).

## Deploying

Production is the VPS described above. Liara is no longer used; `liara.json` and `docs/deploy-liara.md` are kept only as history.

## Conventions

- UI copy in Persian; code, comments and commits in English.
- Commit messages: short, lowercase, human style, no AI co-author trailer.
- Before committing: lint and typecheck (via Docker) must pass with zero warnings.
