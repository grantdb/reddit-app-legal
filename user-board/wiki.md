> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/user-board/) | **Technical Reference & Settings Spec**

# User Board

Category: Utility  
Version: v0.0.54  
Visibility: Public  
Summary: Interactive subreddit contributor leaderboard and gamification dashboard.

## Overview
Interactive subreddit contributor leaderboard and gamification dashboard.

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)

## Triggers and Activation
### Menu Actions
- AppInstall: Delivered by Reddit event router to endpoint /internal/on-app-install.
- AppUpgrade: Delivered by Reddit event router to endpoint /internal/on-app-install.

### Custom Post Types and Entrypoints
- Features interactive custom post UI or Block views rendered natively on Reddit. (Entrypoint: src/main.ts)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> App Settings.

- No custom app settings.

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
- Key patterns: node:http

## Setup and Usage
- Install: Add User Board to your subreddit through the Reddit App Directory.
- Create Board: Select Create Subreddit User Board from Subreddit Mod Tools.
- Customize (Optional)**: Click Settings in the board header to pick a scoring preset, accent color, timeframe, or excluded bots list.
- Pin: Sticky the generated post to showcase your top community contributors.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.54 — 2026-12-14
- Address Devvit review finding: remove wildcard postMessage('*') exitExpandedModeDirect() fallback and popstate listener from webviews/leaderboard.html (rely solely on official exitExpandedMode from @devvit/web/client) and rebuild webroot.

0.0.53 — 2026-12-13
- Remove external Google Fonts links from webviews/settings.html for Zero External Webview Assets compliance.

0.0.52 — 2026-12-04
- Option A UI overhaul (Top-3 Podium + modern list with score bars, Full Board button for everyone, Expanded Dashboard with live username search, fixed Trends sort, contributor drawer with View Profile, 1-click scoring presets, 5 Accent Color presets, custom excluded users/bots list); fix Devvit Web scheduler endpoint & onAppUpgrade, fix post.numberOfComments bug, quiet PII mod auth logs, and upgrade README to 3-Tier standard
- Option A UI overhaul: Top-3 Podium + modern contributor rows with relative score bars, trend pills, skeleton shimmer loader, Full Board button for everyone, Expanded Dashboard with live username search, fixed Trends rank-gain sort, contributor detail drawer with View Profile button, 1-click scoring presets, 5 Accent Color presets, and custom excluded users/bots list
- Fix Devvit Web scheduler wiring (`scheduler.tasks.recomputeLeaderboardJob` + `/internal/scheduler/recompute` + `onAppUpgrade` trigger) and remove legacy `@devvit/public-api` scheduler registration
- Fix `post.numberOfComments` aggregation bug (was reading undefined `post.numComments`), clamp inline `usersToShow` to 3–6 to prevent clipping, quiet PII-heavy mod auth logs, and upgrade README to 3-Tier Native Markdown standard

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/user-board/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/user-board/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/user-board)
- [Support](https://www.reddit.com/r/grantdb)