# Promo copy: the site with demo content, for videos

What: a separate local copy of the site for recording promo videos, and how to start and remove it.
Read when: you record a promo video, or need the site filled with episodes.
Not here: capture rules (`G:\Repos\promo\SPEC.md`) and the videos themselves (`G:\Repos\promo\darshan\`).

- Create / start: `bash promo/up.sh` → http://localhost:8018 (`--fresh` restores and seeds again)
- Remove everything (container, image, `data/promo/`): `bash promo/down.sh`
- It is the compose project `podcast-promo`, with its own data in `data/promo/`. It gets no `.env`, so it never sends notices.
  Production, `data/podcast.db` and the dev site on 8006 are never touched.
- It starts from the newest production backup (`G:\apps backup\<date>\podcast-site.tar.gz`), so the show, its description and covers are real.
- `promo/seed.ts` adds demo categories, lenses, 10 episodes (silent MP3s) and 6 inquiries, because production had none.
  It also writes an admin session token to `data/promo/admin-session.txt`, so the capture needs no password.
