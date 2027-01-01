# moriq-site

Static Moriq homepage for Cloudflare Pages. `moriq.tkit.fyi`

- `/` Japanese, `/en/` English
- Invite URL: owner chose narrowed permissions (Pachat seq211). `permissions=1100317453558` is `INVITE_PERMISSIONS` from `yuushi-labs/DiscordBot` `web/helpers.py` (`build_invite_url`, Administrator not requested), with the owner-posted client_id / scope. Set in `id="invite"` in `index.html` and `en/index.html`.
- Copy folded in from Instinct (Pachat seq203-204), facts checked by Shiro against `yuushi-labs/DiscordBot` main `8495ec9` (seq198)
- Bot/dashboard UI is Japanese only at present; do not claim complete anonymity for `/suggest` (poster name is not shown in anonymous mode, but the user ID is stored in bot data)
