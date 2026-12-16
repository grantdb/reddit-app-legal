> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/gate-defender/) | **Technical Reference & Settings Spec**

# Gate Defender

Category: Interactive  
Version: v0.0.110  
Visibility: Unlisted  
Summary: Arcade survival shooter for Stargate SG-1 fans. Defend the SGC wormhole from waves of Goa'uld invaders, fortify Ancient ruins, and compete on the global SGC Operatives leaderboard.

## Overview
Arcade survival shooter for Stargate SG-1 fans. Defend the SGC wormhole from waves of Goa'uld invaders, fortify Ancient ruins, and compete on the global SGC Operatives leaderboard.

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)

## Triggers and Activation
### Menu Actions
- Not documented yet.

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
- Sorted Sets (time-series audit logs)
- Key patterns: node:http, node:events

## Setup and Usage
- Install: Add Gate Defender to your subreddit from the Reddit App Directory.
- Create a Game Post: Open the subreddit menu and select Create Gate Defender Game.
- Play & Compete: Tap LAUNCH GAME on the new post to start defending the gate and climb the SGC Operatives leaderboard.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.110 — 2026-12-16
- Remove wildcard postMessage('*') exitExpandedModeDirect() and popstate listener, set overflow: hidden inline on splash.html, and bump canvas HUD text and topbar buttons to >= 12px.

0.0.109 — 2026-12-16
- Remove wildcard postMessage('*') exitExpandedModeDirect() and popstate listener, set overflow: hidden inline on splash.html, and bump canvas HUD text and topbar buttons to >= 12px.

0.0.108 — 2026-12-14
- Address Devvit review findings: remove wildcard postMessage('*') fallback exitExpandedModeDirect() and popstate listener (rely solely on official exitExpandedMode), set overflow: hidden inline on webviews/splash.html, and bump canvas HUD text (mini gauges & status line) and topbar buttons to >= 12px.

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/gate-defender/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/gate-defender/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/gate-defender)
- [Support](https://www.reddit.com/r/grantdb)