> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/testrank/) | **Technical Reference & Settings Spec**

# TestRank

Category: Utility  
Version: v0.0.51  
Visibility: Unlisted  
Summary: Automated community tester recognition, reputation, and leaderboard engine for beta testing subreddits.

## Overview
Automated community tester recognition, reputation, and leaderboard engine for beta testing subreddits.

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)

## Triggers and Activation
### Menu Actions
- AppInstall: Delivered by Reddit event router to endpoint /internal/on-app-install.
- AppUpgrade: Delivered by Reddit event router to endpoint /internal/on-app-install.
- PostSubmit: Delivered by Reddit event router to endpoint /internal/on-post-submit.
- PostCreate: Delivered by Reddit event router to endpoint /internal/on-post-submit.
- CommentCreate: Delivered by Reddit event router to endpoint /internal/on-comment-create.
- CommentSubmit: Delivered by Reddit event router to endpoint /internal/on-comment-create.

### Custom Post Types and Entrypoints
- Features interactive custom post UI or Block views rendered natively on Reddit. (Entrypoint: src/main.ts)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> App Settings.

- onboardingDeliveryMethod: OP Onboarding Delivery Method (select, default: comment). OP Onboarding Delivery Method
- requirePostFlair: Require Testing Post Flair for Onboarding (boolean, default: true). Require Testing Post Flair for Onboarding
- enableOpOnboardingModmail: Enable Onboarding Guidance (boolean, default: true). Enable Onboarding Guidance

## Automation Capabilities
- Submits Automated Comments: Yes — Posts automated comments on target submissions.
- Attaches Removal Notes: No — Does not attach removal notes.
- Approves Content: No — Does not approve content.
- Removes or Filters Content: Yes — Removes or filters non-compliant submissions.
- Dispatches Modmail Alerts: No — Does not send modmail notifications.
- Updates User or Post Flair: Yes — Updates post or user flair based on rules.

## Data Storage
This app utilizes Reddit Redis storage for state management, caching, and rate limiting.

- Key-Value Strings (deduplication & cooldown markers)
- Sorted Sets (time-series audit logs)
- Key patterns: node:http, tr:dashboard_post_url:global, tr:leaderboard_post_url:global

## Setup and Usage
- Add TestRank to your subreddit from the Reddit App Directory.
- Open your subreddit menu (`...`) and select Create TestRank Leaderboard Post to create the pinned community leaderboard.
- Configure onboarding delivery and flair rules in Mod Tools > Installed Apps > TestRank.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.51 — 2026-12-16
- Zero Wildcard postMessage('*') compliance: remove exitExpandedModeDirect() fallback from src/client/index.ts and rely solely on official exitExpandedMode(event).

0.0.50 — 2026-12-16
- Remove unused legacy @devvit/public-api import/Devvit.addSettings block from src/server/index.ts and package.json (settings already declared natively in devvit.json).

0.0.49 — 2026-12-16
- Zero Wildcard postMessage('*') compliance: remove exitExpandedModeDirect() fallback from src/client/index.ts and rely solely on official exitExpandedMode(event).

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/testrank/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/testrank/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/testrank)
- [Support](https://www.reddit.com/r/grantdb)