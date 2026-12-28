# Backlog

Requested work not done yet: bugs, changes, features. Rules: `CLAUDE.md` → "Backlog".
One line per item: `- [ ] YYYY-MM-DD · bug|change|feature · short description`

## Open

- [ ] 2026-12-28 · change · Bale inquiry card: a press changes only the buttons and shows a toast; the card's text should also state the result
  (`G:\Repos\_rules\bot-buttons.md` rule 1; `src/server/inquiry-bot.ts`, `replaceKeyboard` in `messenger.ts`).
- [ ] 2026-12-28 · change · Question for the owner: delete the unused Liara files (`liara.json`, `.liaraignore`, the mention in `.env.example`)?
- [ ] 2026-12-28 · bug · Question for the owner: does the local `.env` hold the token of `@workinvtbot`? If so, empty `NOTIFY_BOT_TOKEN` there:
  a running local copy takes the button presses of the live site (`docs/agents/inquiries.md`).
