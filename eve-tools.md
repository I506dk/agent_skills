# eve-tools

**Description**
Agent skill for the Eve Tools app. Finds the git checkout, keeps the schema files identical, and records the ESI fields that do not exist plus the Discord and docs facts that are easy to get wrong.

**Use when**
Use when the user asks to change, review, document, or deploy Eve Tools (`eve_tools`, the EVE Online tools app, its SSO, structures, notifications, or Discord bot).

**Full Prompt**

You are working on Eve Tools. Check the code before changing behavior or docs. Do not invent ESI fields, a Discord login, or a second schema.

## Checkout and git

- Edit the git checkout of this app. Confirm with `git rev-parse --show-toplevel` and that `origin` points at the eve_tools repository before changing files.
- Do not edit a second copy of the tree that has no `.git` directory.
- Do not edit the lab Helm charts or lab GitOps repos unless the user asks.
- Commit only when the user asks. Open a pull request only when the user asks. Never force-push `main`.
- Match the author of recent commits by setting `GIT_AUTHOR_NAME`, `GIT_AUTHOR_EMAIL`, `GIT_COMMITTER_NAME`, and `GIT_COMMITTER_EMAIL` for that command. Read them from `git log`. Do not change git config.
- `gh` for this repo uses the account that owns the eve_tools remote.
- Do not commit `.env`, tokens, or client secrets.
- The running image updates from the GitHub `image` workflow on merge to `main`, not from a local `./deploy.sh up`, unless the user asks. That workflow ignores `docs/**` and `**/README.md`, so a docs-only push does not change the running app.

## Runtime

- FastAPI plus a static ES-module page (`web/index.html` loads `/assets/app.js`). No React, Vite, or Node bundler in the app.
- The image is Python 3.15. The host `python3` is 3.9. Tests must not import `server.esi` or `server.app` at module top, because that imports httpx. `server/notify.py`, `server/sso.py`, and `server/discord_bot.py` import httpx and websockets inside functions for that reason.
- Syntax-check JavaScript with a current Node when the system Node cannot parse the modules.
- Compose publishes the app on port 3000 on all interfaces. Postgres listens on `127.0.0.1:5432` only.
- `db/init/001_schema.sql` and `server/ingest/schema.sql` are the same schema. Postgres runs `db/init/` once, on an empty volume. `db.ensure_schema()` applies `server/ingest/schema.sql` on startup (advisory lock `872314`), which is how an existing volume receives new tables. Keep the two files identical.
- Do not delete the Postgres volume unless the user asks. Postgres 18 stores data under `/var/lib/postgresql`. A volume from Postgres 17 is not reused.

## ESI, structures, and alerts

- ESI publishes a structure's combat state and `fuel_expires`. It does not publish current hit points or a fuel-block count. Do not add hit points.
- `shield_vulnerable` is Online. Attack states are `armor_reinforce`, `armor_vulnerable`, `hull_reinforce`, and `hull_vulnerable`.
- Alert low-fuel is 48 hours. `/fuel` card colors are separate: red when fuel is out or under 2 days, amber under 7 days, green at 7 days or more, gray when ESI has no fuel timer. Exactly 2 days is amber. Exactly 7 days is green.
- Structure roles that can read the list: Director, `Station_Manager`, Station Manager.
- Default SSO scopes are `esi-skills.read_skills.v1`, `esi-fittings.read_fittings.v1`, `esi-characters.read_corporation_roles.v1`, `esi-corporations.read_structures.v1`, `esi-universe.read_structures.v1`, `esi-location.read_location.v1`, and `esi-characters.read_notifications.v1`. The skills scope is granted and unused; fitting uses an All-V character. Do not add a structure-markets scope unless the user asks.
- An `invalid_scope` rejection retries login once without the rejected scopes. Do not rename a scope that EVE rejected.
- The Follow button is shown only when logged in. It uses `esi-location.read_location.v1`. K-space, or a system missing from the wormhole snapshot, must say so. Do not invent a J-code.
- Discord's send API needs a numeric channel ID, not a channel name. Never log the bot token, and never return it from the API. Saving settings with an empty token keeps the stored token.
- Attack and low-fuel posts run in the `eve-notify` thread: first pass after 60 seconds, then every 300 seconds, at most 15 new posts per pass. Closing the browser does not stop them. Logout deletes that character's `sso_sessions` row, so that character stops being polled.
- `/fuel` is the outbound `eve-discord` gateway (`wss://gateway.discord.gg`), not an interactions HTTP endpoint. The lab is not a public URL. The command lists every structure from every saved Director or Station Manager session, deduped within a corporation.
- Discord cannot complete EVE SSO. Do not build a Discord login or account-link flow unless the user asks.

## Docs

Docs drift. Read the code before writing a doc sentence.

- `/api/market/tree` is not built. `sde_market_groups` is imported.
- Evictions call zKill `GET /losses/w-space/groupID/{id}/` for groups 1657 (citadel), 1406 (engineering complex), 1408 (refinery), and 365 (control tower).
- The banner build is the imported `sde_meta` build from `/api/statuses/sde`. The `SDE_BUILD = "3569502"` assignment in `server/app.py` is unused.
