@AGENTS.md

# Podcast site: درشان (Darshan)

Persian (RTL) podcast + personal-brand site at https://darshan.ir. Next.js 16, React 19, Prisma 7 (SQLite), Tailwind 4, Zod 4.

## Docs: read only the one your task touches

After changing an area, update its file in the same commit.

- `docs/agents/production.md`: read before any deploy, server, env, backup or directory (Castbox, Apple) task, or when the live site misbehaves.
- `docs/agents/inquiries.md`: read when you touch the collaboration form, the inquiry notices (email, Bale bot, webhook) or the bot buttons.
- `docs/agents/promo.md`: read when you record a promo video or need the site with demo content.
- `README.md`: the public description of the repo, for people. Update it when a feature it names changes.

## What the site may say (owner, 2026-10-14)

- **No copy about the podcast.** The owner will write it later; until then the site is only an archive of episodes.
  - Add no text about what Darshan is about, its mission, approach or topics (work, society…), anywhere:
    home hero, page leads, section descriptions, footer, about, collaborate, meta descriptions, OG images.
  - Only show names, titles, the episodes' own data and plain UI labels.
  - The feed's description is the owner's text, edited in the admin (`/admin/podcast`).
- Background for decisions, not written on the site: Darshan helps people find their *own* problem and frame a vague situation
  («یک چیزی درست نیست») as a clear problem they can act on and follow up, at work or anywhere else in life.
- It is **not** a workplace or organisational podcast: no copy aimed at managers, teams at work or companies.
- Episodes are one numbered list; there are **no seasons** (the column was dropped).
- The offer (`src/config/services.ts`) is individual and group conversations, a workshop and talks: names only.

## Running: Docker only

Never run `npm run dev` / `next start` on the host.

- Start / apply code changes: `docker compose up -d --build` → http://localhost:8006
- Logs: `docker compose logs -f web`
- One-off commands: `docker compose run --rm web <cmd>`, e.g. `npm run lint`, `sh -c "npx next typegen && npx tsc --noEmit"`, `npx prisma db seed`
- New migration (bind-mount `prisma/` so the migration file lands in the repo):
  `docker compose run --rm -v ./prisma:/app/prisma web npx prisma migrate dev --name <name>`
  Prisma 7's `migrate dev` does **not** regenerate the client: rebuild the image afterwards.
- All persistent state is `./data` (SQLite + uploads). Compose overrides `DATABASE_URL`, `UPLOAD_DIR` and `NEXT_PUBLIC_SITE_URL` from `.env`.
- `NEXT_PUBLIC_SITE_URL` is inlined into the client bundle by `next build`, so it is a **build argument** as well as a runtime variable.
  Change it in both places (`docker-compose.yml` → `build.args` and `environment`), or the client bundle and the canonical URLs disagree.
- The admin user is created/repaired from `ADMIN_*` in `.env` on every start (`src/server/bootstrap.ts`).
  With `ADMIN_SYNC_PASSWORD` not `"false"`, passwords changed in the panel revert on restart.

## Rendering

- `next build` runs in the image, against a throwaway migrated database: the real one is on a mounted disk and only exists at run time.
  A page prerendered at build time would be a snapshot of an empty database.
- `docker/start.sh` then only runs `migrate deploy` and `next start`, so the container answers in under a second.
- Public pages that read the DB on a **static** route are `export const dynamic = "force-dynamic"`:
  `/`, `/categories`, `/feed.xml`, `/sitemap.xml`. Add that line to any new one.
- Detail routes (`/episodes/[slug]`, `/categories/[slug]`, `/tags/[slug]` and the episode OG image) keep `generateStaticParams`.
  It returns nothing at build time, so each page is generated on first request and cached; `revalidatePublicContent()` refreshes it.
- Config-only pages (`/about`, icons, `robots.txt`, the site OG image) stay fully static.

## Architecture rules

- Only `src/server/*` (all `server-only`) touches Prisma. Pages and server actions call it.
- Zod schemas in `src/lib/validation` are shared by client and server.
- Status-like columns are strings (SQLite has no enums); allowed values live in `src/lib/enums.ts`.
- Brand, links and the service offering come from `src/config/`: never hardcode them.
- The default `Show` row is the RSS channel.
  - Its identity (title, author, owner, category…) is re-synced from `siteConfig` on every start
    (`ensureDefaultShow` in `src/server/bootstrap.ts`), so edit that in config.
  - Its description and cover are edited in the admin (`/admin/podcast`) and are not synced.
- Covers (`src/lib/cover.ts`): show and episode each have two.
  - `coverImage`: square JPG/PNG, what podcast apps get through `itunes:image`.
  - `coverVideo`, optional: MP4/WebM/GIF, e.g. a Canva export. The site plays it, the feed never carries it.
  - An episode without its own image uses the show's cover; a show without one uses the generated `/podcast-artwork.png`.
  - Always resolve with `showCover()`/`episodeCover()` (server: `getShowCover()`), never read the columns directly.
  - Publishing an episode without a cover asks for a second click in the form.
- Admin mutations call `revalidatePublicContent()` (`src/server/revalidate.ts`).
- Public page metadata is built with `pageMetadata()` (`src/lib/seo.ts`). Next replaces `openGraph`, `twitter` and `alternates` whole
  instead of merging them, so a hand-written object drops the share image, site name and RSS link.
- Site URLs go through `absoluteUrl()` so Persian slugs are percent-encoded.
- SEO of `/episodes`: `?page=N` is indexed with its own canonical; search, filter and sort variants are `noindex, follow`.
- `src/proxy.ts` (Next 16's renamed middleware) only checks that a cookie exists.
  Real auth is `requireUser()` in the `(panel)` layout and in every server action/route handler.
- Route handlers must also check `Origin` (no built-in CSRF like server actions).

## Gotchas

- A `loading.tsx` above a page that calls `notFound()` makes it return 200 instead of 404: that's why the archive lives in `episodes/(archive)/`.
- Admin forms submit via `useFormAction` (`components/admin/form-parts.tsx`), not `<form action>`, or React 19 wipes fields after a validation error.
- Uploads are served by `src/app/uploads/[...path]/route.ts` (Range support); Next doesn't serve files added to `public/` after build.
- `?download=<name>` on an upload adds a `Content-Disposition`, so the download button saves «درشان - اپیزود ۱ - عنوان.mp3»,
  not the random upload name. Build the link with `episodeDownload()` (`src/lib/download.ts`).
- Persian text in `next/og` images must go through `RtlText` in `src/lib/og.tsx` (Satori has no bidi).
- User-facing numbers go through `toFaDigits`; `.nums` must not force LTR (breaks «اپیزود ۱»).
- Admin pages have a logout `<form>` in the sidebar before `<main>`: scope DOM queries to `main form` in tests.

## Conventions

- UI copy in Persian; code, comments and commits in English.
- Commit messages: short, lowercase, human style, no AI co-author trailer.
- Before committing code: lint and typecheck (via Docker) must pass with zero warnings.
- word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word word 
