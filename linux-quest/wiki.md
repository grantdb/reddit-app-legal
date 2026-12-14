> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/linux-quest/) | **Technical Reference & Settings Spec**

# Linux Quest

Category: Community  
Version: v0.0.137  
Visibility: Public  
Summary: Industrial OS simulator. Refactored architecture for direct webview rendering. Hardened state machine.

## Overview
Industrial OS simulator. Refactored architecture for direct webview rendering. Hardened state machine.

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)

## Triggers and Activation
### Menu Actions
- AppInstall: Delivered by Reddit event router to endpoint /internal/on-app-install.

### Custom Post Types and Entrypoints
- Features interactive custom post UI or Block views rendered natively on Reddit. (Entrypoint: src/main.ts)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> App Settings.

- No custom app settings.

## Automation Capabilities
- Submits Automated Comments: No — Does not submit automated comments.
- Attaches Removal Notes: No — Does not attach removal notes.
- Approves Content: No — Does not approve content.
- Removes or Filters Content: No — Does not remove or filter content.
- Dispatches Modmail Alerts: No — Does not send modmail notifications.
- Updates User or Post Flair: No — Does not update flair.

## Data Storage
This app utilizes Reddit Redis storage for state management, caching, and rate limiting.

- Key-Value Strings (deduplication & cooldown markers)
- Sorted Sets (time-series audit logs)
- Key patterns: node:test, leaderboard:t3_1, node:http

## Setup and Usage
- Install: Add Linux Quest to your subreddit from the Reddit App Directory.
- Create a Post: Open your subreddit's moderator menu and click Create Linux Quest Post.
- Share with Members: Pin the post or link to it in your subreddit sidebar, rules, or help wiki so new users can practice before opening a support thread.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.137 — 2026-12-14
- Address Devvit review findings: remove wildcard postMessage('*') from ErrorBoundary.handleReset in webviews/src/App.tsx, replace nested overflowY:auto scroll container in webviews/src/components/PartitionCheck.tsx with minHeight:140px (12px font), and rebuild webroot.

0.0.136 — 2026-12-13
- Remove external Google Fonts links from webviews HTML templates and rebuild webroot for Zero External Webview Assets compliance.

0.0.135 — 2026-11-21
- Add top-bar Rankings button to view live post leaderboard at any time, move Leaderboard prominently above Support Brief on BootResult and always render it, and always refresh leaderboard on completion

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/linux-quest/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/linux-quest/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/linux-quest)
- [Support](https://www.reddit.com/r/grantdb)