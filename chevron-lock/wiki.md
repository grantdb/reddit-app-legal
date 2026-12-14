> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/chevron-lock/) | **Technical Reference & Settings Spec**

# Chevron Lock

Category: Interactive  
Version: v0.0.19  
Visibility: Unlisted  
Summary: Stargate-inspired 7-chevron dialing console puzzle game.

## Overview
Stargate-inspired 7-chevron dialing console puzzle game.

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
- Key patterns: node:http, chevlock:daily

## Setup and Usage
- Install: Add Chevron Lock to your subreddit via the Reddit App Directory.
- Create Post: Open the subreddit Moderator Menu (`...`) and select Create Chevron Lock Post.
- Play & Compete: Community members launch the dialing console directly from the post Feed Card.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.19 — 2026-12-14
- Audit fixes: lock down /api/run-state (owner check + strip correctSequence), replace wildcard postMessage('*') with official exitExpandedMode, eliminate unsanitized innerHTML, isolate anonymous runs from leaderboard writes, fix Expanded Mode scroll CSS, batch leaderboard Redis lookups with Promise.all, target node22+treeShaking, rewrite wrong TERMS/PRIVACY, and upgrade README to 3-Tier standard.

0.0.18 — 2026-11-09
- Devvit SDK v0.15.2 baseline and minor/patch dependency maintenance update.

0.0.17 — 2026-10-27
- Standard fleet synchronization and maintenance.

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/chevron-lock/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/chevron-lock/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/chevron-lock)
- [Support](https://www.reddit.com/r/grantdb)