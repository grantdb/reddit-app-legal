> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/wiki-sync-bot)

# WikiSync Bot

> Automated subreddit wiki synchronization, `bot_knowledge` schema management, and public release announcements for `r/grantdb`.

WikiSync Bot keeps subreddit wiki documentation, moderator-only support schemas, and public app release announcements up to date automatically. It writes to both modern and legacy Reddit wiki stores on a 15-minute schedule and provides a single consolidated moderator control menu for on-demand operations.

---

## At a Glance

- **Automated 15-Minute Wiki Sync**: Checks the documentation manifest every 15 minutes, compares content hashes in Redis, and updates only modified wiki pages in bounded batches.
- **Dual-Store Wiki Writes**: Synchronizes app documentation pages to both modern and legacy Reddit wiki stores with an active run lock to prevent overlapping syncs.
- **Automated Release Announcements**: Checks for newly published public app releases every 15 minutes (staggered 2 minutes after wiki sync) and posts formatted release announcements when enabled in settings, with Redis deduplication so versions are never double-posted.
- **Consolidated Moderator Controls**: Open **WikiSync Bot** from the subreddit menu (`...`) to run an incremental sync, sync a single app page, force-sync all pages, enforce mods-only privacy on `bot_knowledge`, or manually broadcast an app release announcement.

---

## How It Works

### 1. Schedule on Install & Upgrade
- When installed or upgraded, cancels any previous background jobs and schedules a recurring 15-minute wiki sync job plus a staggered 15-minute release announcement job (along with an initial startup run).

### 2. Fetch Public Documentation & Release Manifests
- Makes read-only HTTPS requests to `raw.githubusercontent.com` with bounded timeouts and strict app-slug validation to check `wiki-manifest.json` and `releases/manifest.json`.

### 3. Publish Wiki Pages & Release Posts
- Writes updated app documentation pages to both modern and legacy Reddit wiki stores in time-bounded batches.
- When **Enable App Release Announcements** is enabled, posts formatted changelog threads for newly shipped public apps.

### 4. Verify & Deduplicate
- Records updated manifest hashes in Redis only after writes succeed, verifies single-app syncs via live read-back, and tracks announced release versions in Redis to prevent duplicates.

---

## Quick Setup

1. Add **WikiSync Bot** to your subreddit from the Reddit App Directory.
2. Open **Mod Tools > Installed Apps > WikiSync Bot** to toggle **Enable App Release Announcements** (enabled by default).
3. Open your subreddit menu (`...`) and select **WikiSync Bot** whenever you want to run an on-demand sync, update a single app page, lock `bot_knowledge` to moderators, or broadcast a release announcement.

---

## Fetch Domains

- `raw.githubusercontent.com` — Read-only HTTPS requests to fetch public app documentation manifests, wiki snapshots, `fleet-knowledge.bot.json`, and public release announcement payloads.

---

## Support

Need help, found a bug, or have a feature request? Post in [r/grantdb](https://www.reddit.com/r/grantdb) with the app name (`wiki-sync-bot`), what you expected, what happened, and any error details or screenshots.

---

## Documentation

- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/wiki-sync-bot/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/wiki-sync-bot/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/wiki-sync-bot/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/wiki-sync-bot/PRIVACY.md)

*Built for Reddit's moderator community.*
