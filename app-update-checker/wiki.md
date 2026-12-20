> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/app-update-checker/) | **Technical Reference & Settings Spec**

# App Update Checker

Category: Utility  
Version: v0.0.92  
Visibility: Unlisted  
Summary: Automated version tracking and release notification engine for Reddit Devvit apps. Daily silent audits and modmail alerts.

## Overview
Automated version tracking and release notification engine for Reddit Devvit apps. Daily silent audits and modmail alerts.

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)

## Triggers and Activation
### Menu Actions
- App Update Checker (Retired): View retirement notice and clear remaining local data before uninstalling (Location: subreddit)

### Custom Post Types and Entrypoints
- Features interactive custom post UI or Block views rendered natively on Reddit. (Entrypoint: src/main.ts)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> App Settings.

- action: Cleanup Action (select, default: [cleanup]). Cleanup Action

## Automation Capabilities
- Submits Automated Comments: No — Does not submit automated comments.
- Attaches Removal Notes: No — Does not attach removal notes.
- Approves Content: No — Does not approve content.
- Removes or Filters Content: No — Does not remove or filter content.
- Dispatches Modmail Alerts: Yes — Sends modmail notifications.
- Updates User or Post Flair: No — Does not update flair.

## Data Storage
This app utilizes Reddit Redis storage for state management, caching, and rate limiting.

- Key-Value Strings (deduplication & cooldown markers)

## Setup and Usage
- Install: Add app via Reddit App Directory.
- Configure: Open Mod Tools -> App Settings in your subreddit to configure options.
- Launch: Use mod menu or triggers as configured.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.92 — 2026-12-20
- Final sunset release: remove HTTP fetch permissions and scraper files, cancel scheduled daily checks, clear legacy Redis cache, and deliver one-time retirement notice.

0.0.91 — 2026-12-17
- Devvit SDK baseline upgrade to v0.15.8 + code-driven compact README.

0.0.87 — 2026-11-09
- Devvit SDK v0.15.2 baseline and minor/patch dependency maintenance update.

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/app-update-checker/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/app-update-checker/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/app-update-checker)
- [Support](https://www.reddit.com/r/grantdb)