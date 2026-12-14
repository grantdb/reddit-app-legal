> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/sgteam-dispatch/) | **Technical Reference & Settings Spec**

# SG Team Dispatch

Category: Interactive  
Version: v0.0.11  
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
- Install: Add SG Team Dispatch to your subreddit via the Reddit App Directory.
- Create Post: Open the subreddit Moderator Menu (`...`) and select Create SG Team Dispatch Post.
- Deploy & Compete: Community members assemble squads and launch missions directly from the post Feed Card.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.11 — 2026-12-14
- Audit fixes: enforce terminal-state & idempotency checks on /api/complete-mission, replace wildcard postMessage('*') with official exitExpandedMode, eliminate unsanitized innerHTML in leaderboard, isolate anonymous runs from leaderboard writes, add subreddit fallback on post-create, fix Expanded Mode scroll CSS, batch leaderboard Redis lookups with Promise.all, target node22+treeShaking, fix role SVGs, and upgrade README to 3-Tier standard.

0.0.10 — 2026-11-09
- Devvit SDK v0.15.2 baseline and minor/patch dependency maintenance update.

0.0.9 — 2026-10-27
- Standard fleet synchronization and maintenance.

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/sgteam-dispatch/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/sgteam-dispatch/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/sgteam-dispatch)
- [Support](https://www.reddit.com/r/grantdb)