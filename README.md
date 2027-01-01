# moriq-site

Static Moriq homepage for Cloudflare Pages. `moriq.tkit.fyi`

- `/` Japanese, `/en/` English
- Invite URL: owner chose narrowed permissions (Pachat seq211). `permissions=1409571876086` (20 permissions, Administrator not requested): DiscordBot `web/helpers.py` `INVITE_PERMISSIONS` (17) plus `move_members`, `create_public_threads`, and `send_messages_in_threads`, per Shiro's check in Pachat seq218. DiscordBot's own `INVITE_PERMISSIONS` still lacks those 3, so aligning the dashboard invite is a separate follow-up. Set in `id="invite"` in `index.html` and `en/index.html`.
- Copy folded in from Instinct (Pachat seq203-204), facts checked by Shiro against `yuushi-labs/DiscordBot` main `8495ec9` (seq198)
- Bot/dashboard UI is Japanese only at present; do not claim complete anonymity for `/suggest` (poster name is not shown in anonymous mode, but the user ID is stored in bot data)
