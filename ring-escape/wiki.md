> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/ring-escape/) | **Technical Reference & Settings Spec**

# Ring Escape: Serpent Flagship

Category: Interactive  
Version: v0.0.77  
Visibility: Unlisted  
Summary: Stealth infiltration game. Sabotage four systems aboard a Serpent Empire warship and escape through the rings.

## Overview
Stealth infiltration game. Sabotage four systems aboard a Serpent Empire warship and escape through the rings.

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
- Key patterns: node:http

## Setup and Usage
- Add Ring Escape to your subreddit from the Reddit App Directory.
- Open your subreddit menu (`...`) and select Create Ring Escape Post.
- Tap Play Mission on the new post to start playing and climb the leaderboard.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.77 — 2026-12-16
- Remove wildcard postMessage('*') exitExpandedModeDirect() and popstate listeners from webviews/game.html and webviews/leaderboard.html, and derive userId/subredditId exclusively from server-verified Devvit context/headers in src/server/routes/scores.ts.

0.0.76 — 2026-12-16
- Remove wildcard postMessage('*') exitExpandedModeDirect() and popstate listeners from webviews/game.html and webviews/leaderboard.html, and derive userId/subredditId exclusively from server-verified Devvit context/headers in src/server/routes/scores.ts.

0.0.75 — 2026-12-14
- Address Devvit review findings: remove wildcard postMessage('*') exitExpandedModeDirect() and popstate listeners from webviews/game.html and webviews/leaderboard.html (rely solely on official exitExpandedMode from @devvit/web/client), and derive userId/subredditId exclusively from server-verified Devvit context/headers in src/server/routes/scores.ts (fail closed 401 when missing).

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/ring-escape/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/ring-escape/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/ring-escape)
- [Support](https://www.reddit.com/r/grantdb)