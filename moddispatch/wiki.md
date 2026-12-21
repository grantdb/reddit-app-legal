> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/moddispatch/) | **Technical Reference & Settings Spec**

# Mod Dispatch

Category: Moderation  
Version: v0.0.10  
Visibility: Unlisted  
Summary: Mod Dispatch adds shared ownership, live coordination, suggestions, and handoffs to the Reddit mod queue.

## Overview
Mod Dispatch adds shared ownership, live coordination, suggestions, and handoffs to the Reddit mod queue.

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)
- http: External HTTP Fetch access [Domains: discord.com, hooks.slack.com]

## Triggers and Activation
### Menu Actions
- ModAction: Delivered by Reddit event router to endpoint /internal/on-mod-action.
- PostDelete: Delivered by Reddit event router to endpoint /internal/on-post-delete.
- CommentDelete: Delivered by Reddit event router to endpoint /internal/on-comment-delete.
- AppInstall: Delivered by Reddit event router to endpoint /internal/on-app-install.
- AppUpgrade: Delivered by Reddit event router to endpoint /internal/on-app-install.

### Custom Post Types and Entrypoints
- Features interactive custom post UI or Block views rendered natively on Reddit. (Entrypoint: src/main.ts)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> App Settings.

- Subreddit: Choose Action (select, default: -). Choose Action

## Automation Capabilities
- Submits Automated Comments: No — Does not submit automated comments.
- Attaches Removal Notes: No — Does not attach removal notes.
- Approves Content: Yes — Approves content.
- Removes or Filters Content: Yes — Removes or filters non-compliant submissions.
- Dispatches Modmail Alerts: No — Does not send modmail notifications.
- Updates User or Post Flair: No — Does not update flair.

## Data Storage
This app utilizes Reddit Redis storage for state management, caching, and rate limiting.

- Key-Value Strings (deduplication & cooldown markers)
- Sorted Sets (time-series audit logs)
- Key patterns: ModDispatch:AlertSystem, ModDispatch:Sweeper, node:http

## Setup and Usage
- Add Mod Dispatch to your subreddit from the Reddit App Directory.
- Open your subreddit menu (`...`) and select Mod Dispatch: Dashboard.
- Open the dashboard Settings tab to configure your claim timeout, senior moderators, retention period, and optional webhook alerts.
- Open any post or comment menu (`...`) and select Mod Dispatch to start coordinating cases.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.10 — 2026-12-21
- Remove remaining @devvit/public-api type import from tests/mockRedis.ts (use local @devvit/web/server RedisClient type).

0.0.9 — 2026-12-16
- Standard fleet synchronization and maintenance.

0.0.6 — 2026-11-16
- Replace unsupported Redis Set/List calls with Sorted Sets, add scheduler crons, fix ModAction IDs, filter queue leaks, add Slack alerts, and align README

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/moddispatch/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/moddispatch/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/moddispatch)
- [Support](https://www.reddit.com/r/grantdb)