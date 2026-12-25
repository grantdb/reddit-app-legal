> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/stargate-trivia/) | **Technical Reference & Settings Spec**

# Stargate Trivia

Category: Interactive  
Version: v0.0.139  
Visibility: Public  
Summary: Interactive trivia engine with rich UI and global leaderboards.

## Overview
Interactive trivia engine with rich UI and global leaderboards.

## Key Features
- Curated Stargate Question Pool: Randomized 10-question rounds drawn from a franchise trivia library for both casual viewers and deep lore fans.
- Persistent Post Leaderboards: Tracks personal bests and top community scores per trivia post with paginated rankings.
- Feed Card to Full View: Clean non-scrolling Feed Card launches directly into full-screen gameplay on desktop and mobile.
- Zero Ongoing Upkeep: Sessions, answer feedback, score validation, and leaderboard updates run automatically once the post is launched.

## Permissions Used
- reddit: Reddit API access (declared in devvit.json; source verified as read-only Reddit lookups with no automated moderation writes)
- redis: Reddit Redis storage (declared in devvit.json and verified in source; see Data Storage for categories and retention)

## Triggers and Activation
### Event Triggers
- AppInstall: Routed via devvit.json triggers to /internal/on-app-install.

### Menu Actions
- Create Stargate Trivia Post: Launch a new Stargate Trivia challenge post (Location: subreddit)

### Custom Post Types and Entrypoints
- Features interactive custom post UI rendered natively on Reddit. (Entrypoint: inline.html)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> Installed Apps.

- No custom app settings.

## Automation Capabilities
- Submits Automated Comments: No — Does not submit automated comments.
- Attaches Removal Notes: No — Does not attach removal notes.
- Approves Content: No — Does not approve content.
- Removes or Filters Content: No — Does not remove or filter content.
- Dispatches Modmail Alerts: No — Does not send modmail notifications.
- Updates User or Post Flair: No — Does not update flair.

## Data Storage
This app declares Reddit Redis storage.

- Storage category: Subreddit-scoped key-value records (get/set operations)
- Storage category: Time- or score-indexed sorted sets (zAdd/zRange operations)
- Retention: Automatic Redis key expiration (expire/TTL) verified in source (see Privacy Policy for exact retention durations).
- Deletion behavior: Verified Redis key deletion/pruning operations (del/hDel/zRem) in source.

## Setup and Usage
- Add Stargate Trivia to your subreddit from the Reddit App Directory.
- Open the subreddit menu (`...`) and select Create Stargate Trivia Post.
- Players can tap the post right away to play and compete on the leaderboard.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.139 — 2026-12-24
- Return structured HTTP 400 (SESSION_EXPIRED) and HTTP 409 (SESSION_ALREADY_USED) responses with console.warn logging instead of throwing uncaught errors on invalid or duplicate score submissions, consume session tokens only after score validation, refresh session tokens on Play Again, guard against double submissions, and fix mobile Leaderboard bottom controls clipping out of view across Feed Card and Full View.

0.0.138 — 2026-12-21
- Consume one-time session token via redis.del upon score submission.

0.0.137 — 2026-12-21
- Add Cache-Control: no-store, no-cache, must-revalidate and Pragma: no-cache headers to writeJSON responses for Android/tablet WebView freshness.

## Links
- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/stargate-trivia/)
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/stargate-trivia/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/stargate-trivia/PRIVACY.md)
- [Support](https://www.reddit.com/r/grantdb)