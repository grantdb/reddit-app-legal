> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/user-board/) | **Technical Reference & Settings Spec**

# User Board

Category: Utility  
Version: v0.0.56  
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
- Key patterns: node:http, ub:lock:snapshot:t5_test:tf7

## Setup and Usage
- Add User Board to your subreddit from the Reddit App Directory.
- Open your subreddit menu (`...`) and select Create Subreddit User Board.
- Optional: Click Settings in the board header to pick a scoring preset, timeframe, refresh interval, accent color, or excluded users list, then pin the post to highlight top contributors.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.56 — 2026-12-21
- Add Cache-Control: no-store, no-cache, must-revalidate and Pragma: no-cache headers to /api/* Hono middleware and writeJSON responses for Android/tablet WebView freshness.

0.0.55 — 2026-12-17
- Devvit SDK baseline upgrade to v0.15.8 + code-driven compact README.

0.0.54 — 2026-12-14
- Address Devvit review finding: remove wildcard postMessage('*') exitExpandedModeDirect() fallback and popstate listener from webviews/leaderboard.html (rely solely on official exitExpandedMode from @devvit/web/client) and rebuild webroot.

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/user-board/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/user-board/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/user-board)
- [Support](https://www.reddit.com/r/grantdb)