# 🛠️ Setup Bot

A Discord bot that builds a **complete server structure with one command**: roles with tuned permissions, categories and channels, server settings, native AutoMod rules and the rules embed. It supports **presets**, so the same engine can build different servers.

## Commands

| Command | Description |
|---|---|
| `/setup <preset>` | Builds the full server for that preset |
| `/setup bot` | What is left to cover with your own bots |
| `/server` | Server info: members, permissions, top role, applied preset |

Commands are limited to the users in `OWNER_IDS` and reply privately.
Options: `reset: True` wipes channels and roles first (with a confirmation button), `rename: True` also sets the server name and description.
Running a setup again is **safe**: it finds what already exists by name and only updates permissions, without duplicates.

## What a setup creates

1. **Roles** with calibrated permissions, already ordered (staff, team, community, Member, Muted)
2. **Self-assignable roles** with no permissions, ready for role panels
3. **Categories and channels** with topics, slowmode and permission overwrites (read-only until verified, staff-only and team-only areas)
4. **Server settings**: verification level, content filter, AFK channel, mention-only notifications
5. **Discord AutoMod**: blocked words, suspicious links and invites, mention spam with timeout, spam; staff exempt; alerts in the mod-log
6. **Rules** published as an embed and pinned
7. Gives itself the bot role and gives the owner the top role

Included presets: a gaming/chill community (35 channels) and a game studio server (51 channels, in English).

## Tech

Node.js · discord.js v14 · Discord AutoMod API

## Source code

The source code is private. This page shows what the project does.
Want something like this for your server or project? I build custom ones on commission: [pattideveloping.web.app](https://pattideveloping.web.app)

---

Made by **Stefano Patti** · Commissions open: [pattideveloping.web.app](https://pattideveloping.web.app)
