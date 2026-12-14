> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/automod-easy/) | **Technical Reference & Settings Spec**

# AutoMod Easy

Category: Moderation  
Version: v0.0.158  
Visibility: Public  
Summary: No-code visual rule builder and testing studio for AutoModerator.

## Overview
No-code visual rule builder and testing studio for AutoModerator.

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
- Key patterns: node:http, automod_easy:meta

## Setup and Usage
- Install: Add AutoMod Easy to your subreddit from the Reddit App Directory.
- Open Studio: Launch AutoMod Easy from your subreddit moderation menu.
- Audit & Test: Review your health scorecard, test new rules in the Sandbox, and deploy safely with automatic snapshot backups.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.158 — 2026-12-14
- Zero Wildcard postMessage('*') compliance: remove exitExpandedModeDirect() fallback from src/client/App.tsx and rely solely on official exitExpandedMode(event).

0.0.157 — 2026-12-13
- Remove external Google Fonts links from index.html and rebuild webroot for Zero External Webview Assets compliance.

0.0.156 — 2026-11-11
- Devvit SDK v0.15.2 baseline and minor/patch dependency maintenance update.

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/automod-easy/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/automod-easy/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/automod-easy)
- [Support](https://www.reddit.com/r/grantdb)