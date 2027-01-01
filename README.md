# moriq-site

Static Moriq homepage for Cloudflare Pages (`moriq.tkit.fyi`).

Multi-page layout (rebuild following Pickle's skill handoff in Pachat seq227):

- `/` + `/en/` — top: hero, highlights, 3 steps (16-genre list is not on the top page)
- `/features/` + `/en/features/` — all 16 genres as accordions
- `/guide/` + `/en/guide/` — setup, permissions, safety/privacy, FAQ, support contacts

Facts (do not change without re-checking the bot):

- Invite `permissions=1409571876086` (no Administrator): DiscordBot `web/helpers.py` `INVITE_PERMISSIONS` (17) + `move_members`, `create_public_threads`, `send_messages_in_threads` (Shiro, Pachat seq218)
- Prefix is `.!` (`.!help` / `/help`); `/suggest` is slash-only, poster name not shown in anonymous mode but user ID is stored in bot data
- Bot and dashboard are Japanese only at present (stated on the English pages)
- Support: GitHub (`yuushi-labs`) and `bot@tkit.fyi`
