> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/sgteam-dispatch/) | **Technical Reference & Settings Spec**

# SG Team Dispatch

Category: Interactive  
Version: v0.0.13  
Visibility: Unlisted  
Summary: Replayable Stargate SG-1 inspired tactical mission command game.

## Overview
Replayable Stargate SG-1 inspired tactical mission command game.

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
- Hashes (structured records & alias indices)
- Sorted Sets (time-series audit logs)
- Key patterns: node:http, sgtd:daily

## Setup and Usage
- Add SG Team Dispatch to your subreddit from the Reddit App Directory.
- Open your subreddit menu (`...`) and select Create SG Team Dispatch Post.
- Launch a mission directly from the new post's Feed Card.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.13 — 2026-12-16
- Implemented direct platform exit fallback dispatch (exitExpandedModeDirect), header, outcome, and leaderboard exit buttons, and browser back popstate coordinator to ensure pressing browser back returns cleanly to feed from expanded game and leaderboard screens; verified and passed live user playtest on r/word_guard_dev.

0.0.12 — 2026-12-16
- Implemented direct platform exit fallback dispatch (exitExpandedModeDirect), header, outcome, and leaderboard exit buttons, and browser back popstate coordinator to ensure pressing browser back returns cleanly to feed from expanded game and leaderboard screens; verified and passed live user playtest on r/word_guard_dev.

0.0.11 — 2026-12-14
- Audit fixes: enforce terminal-state & idempotency checks on /api/complete-mission, replace wildcard postMessage('*') with official exitExpandedMode, eliminate unsanitized innerHTML in leaderboard, isolate anonymous runs from leaderboard writes, add subreddit fallback on post-create, fix Expanded Mode scroll CSS, batch leaderboard Redis lookups with Promise.all, target node22+treeShaking, fix role SVGs, and upgrade README to 3-Tier standard.

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/sgteam-dispatch/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/sgteam-dispatch/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/sgteam-dispatch)
- [Support](https://www.reddit.com/r/grantdb)