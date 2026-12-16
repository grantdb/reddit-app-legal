> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/wiki-sync-bot/) | **Technical Reference & Settings Spec**

# WikiSync Bot

Category: Utility  
Version: v0.0.36  
Visibility: Unlisted  
Summary: Subreddit wiki synchronization engine for Reddit communities.

## Overview
Subreddit wiki synchronization engine for Reddit communities.

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)
- http: External HTTP Fetch access [Domains: raw.githubusercontent.com]

## Triggers and Activation
### Menu Actions
- WikiSync Bot: Manage wiki documentation synchronization and schemas (Location: subreddit)

### Custom Post Types and Entrypoints
- Features interactive custom post UI or Block views rendered natively on Reddit. (Entrypoint: src/main.ts)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> App Settings.

- enable_release_announcements: Enable App Release Announcements (boolean, default: true). Automatically post release notes and changelog announcements to r/grantdb when a public app is updated.

## Automation Capabilities
- Submits Automated Comments: No — Does not submit automated comments.
- Attaches Removal Notes: No — Does not attach removal notes.
- Approves Content: No — Does not approve content.
- Removes or Filters Content: Yes — Removes or filters non-compliant submissions.
- Dispatches Modmail Alerts: No — Does not send modmail notifications.
- Updates User or Post Flair: No — Does not update flair.

## Data Storage
This app utilizes Reddit Redis storage for state management, caching, and rate limiting.

- Key-Value Strings (deduplication & cooldown markers)
- Key patterns: announcement:posted:, announcement:lock:, wikisync:hash:, wikisync:run:lock, wikisync:bot_knowledge:last_enforced

## Setup and Usage
- Add WikiSync Bot to your subreddit from the Reddit App Directory.
- Open Mod Tools > Installed Apps > WikiSync Bot to toggle Enable App Release Announcements (enabled by default).
- Open your subreddit menu (`...`) and select WikiSync Bot whenever you want to run an on-demand sync, update a single app page, lock `bot_knowledge` to moderators, or broadcast a release announcement.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.36 — 2026-12-16
- No pending release queued

0.0.35 — 2026-12-09
- Option A reliability & noise overhaul: chunked 20s time-budgeted Force Sync All with cursor continuation, transient gRPC 13 retry + strict v2 hash gating, dedicated staggered Release Announcements scheduler job, 24h-throttled bot_knowledge privacy check, redis.mGet batching, quiet idle ticks, and zero-PII menu logs

0.0.34 — 2026-11-16
- Enforce mods-only (permLevel: 2, listed: false) on bot_knowledge wiki and stop fetching from public reddit-app-legal repo

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/wiki-sync-bot/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/wiki-sync-bot/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/wiki-sync-bot)
- [Support](https://www.reddit.com/r/grantdb)