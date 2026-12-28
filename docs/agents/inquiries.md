# Inquiries: the form, the notices and the bot buttons

What: where a collaboration inquiry comes in, who is told about it and how, and what the buttons under the Bale notice do.
Read when: you touch `/collaborate`, `src/server/inquiries.ts`, `inquiry-notifications.ts`, `inquiry-bot.ts`, `messenger.ts` or `mail.ts`.
Not here: production keys and how to change them (`docs/agents/production.md`).

## The form

- It lives only on `/collaborate#invite`; `/contact` redirects there (`next.config.ts`). `?type=WORKSHOP` preselects a service.
- It asks no company, role or team size (`CLAUDE.md` says why). Those columns stay only for old inquiries.

## Notices: each one is on only when its variables are set

- Email: `SMTP_*`, sent to `INQUIRY_NOTIFY_EMAIL` or else `ADMIN_EMAIL`; replying answers the sender.
- Bale or Telegram bot: `NOTIFY_BOT_API` picks the service, `NOTIFY_BOT_TOKEN` and `NOTIFY_BOT_CHAT_ID` the bot and the owner's chat.
- JSON to `INQUIRY_WEBHOOK_URL` (Slack, Discord, n8n).
- The mail and bot logins are checked at startup: look for `[mail]` and `[messenger]` in the logs.

## The buttons under the Bale notice

- Read/unread, star, reject and archive, each with its way back. They write the same fields as the admin panel.
- The buttons are drawn from the inquiry's current state (`inquiryKeyboard`), and each press sets a state instead of toggling it,
  so an old or double press does no harm. Presses from any chat but the owner's are refused.
- Rule for changing them: `G:\Repos\_rules\bot-buttons.md` (edit the same card, state the result, idempotent handler).
- The app reads presses by long polling (`getUpdates`), so **one token may run in one place only**. Production uses `@workinvtbot`:
  never put that token in a local `.env`, or the local copy takes the presses and looks for them in the wrong database.
  For local tests make a separate bot, or leave `NOTIFY_BOT_*` empty.
