# Mistress Raina

Raina_Project_12132026_Build_2145

A second Discord bot for Bound Desires, separate from Vex.

- **Flash cleaner:** deletes every message in 🔞┇nsfw-flash 7 minutes after it is posted.
- **Voice, photos and GIFs:** speaks in voice channels, shares her own photos (you supply them), and posts GIFs.
- **Roleplay:** chats and runs scenes in the roleplay channel as a softer, warmer dominant. Statuesque blonde, 5'8", blue eyes, ponytail, gloves and choker, stilettos, loves white and pink.

## Folder map

| Path | What it is |
| --- | --- |
| `bot/` | The bot: `bot.py`, `db.py`, `gifsources.py`, `mediacheck.py`, `rainapics.py`, `pics/`, `persona.txt`, `requirements.txt`, `.env.example`, start and auto-start files |
| `docs/` | `Mistress Raina Guide` (setup, operation, troubleshooting), plus `Raina Bot Terms of Service` and `Raina Bot Privacy Policy` for the Discord Developer Portal (md and docx) |

## Things to remember

- She needs her **own** Discord application and token. Never reuse Vex's.
- Set `DB_PATH` in her `.env` to Vex's `vex.db` (full path) so opt-ins are shared.
- Give her Manage Messages, View Channel and Read Message History in the flash channel.
- Her personality lives in `persona.txt`. Edit it and restart her.
- Update by replacing `bot.py`, `db.py` and `persona.txt` (keep `.env`). The login line shows the build name.
