> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/distrofeed-bot/) | **Technical Reference & Settings Spec**

# DistroFeed Bot

Category: Automation  
Version: v0.1.118  
Visibility: Unlisted  
Summary: Linux aggregator. Upgraded to Gemini 2.5 metadata extraction. Fixed network permissions.

## Overview
Linux aggregator. Upgraded to Gemini 2.5 metadata extraction. Fixed network permissions.

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)
- http: External HTTP Fetch access [Domains: generativelanguage.googleapis.com]

## Triggers and Activation
### Menu Actions
- DistroFeed Bot: Scout Linux distro feeds, review articles, and publish posts (Location: subreddit)
- DistroFeed Bot: Scout Linux distro feeds, review articles, and publish posts (Location: post)

### Custom Post Types and Entrypoints
- Features interactive custom post UI or Block views rendered natively on Reddit. (Entrypoint: src/main.ts)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> App Settings.

- gemini_api_key: Google Gemini API Key (string, default: -). Required. Get yours at aistudio.google.com. Used for all source scanning.
- include_major_releases: Include Major Releases (boolean, default: true). Include new Linux distribution version releases when scouting updates.
- include_serious_updates: Include Serious Updates (boolean, default: true). Include significant updates such as kernel releases, driver updates, and security patches.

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
- Key patterns: distrofeed:scouted_candidates, distrofeed:scout_status, distrofeed:active_edit, distrofeed:posted_urls

## Setup and Usage
- Add DistroFeed Bot to your subreddit from the Reddit App Directory.
- Open Mod Tools > Installed Apps > DistroFeed Bot and add your Google Gemini API key (from Google AI Studio).
- Open your subreddit menu (`...`) and select DistroFeed Bot whenever you want to scout or review updates.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.1.118 — 2026-12-16
- Transition to unlisted release track for future sunsetting.

0.1.117 — 2026-12-16
- Transition to unlisted release track for future sunsetting.

0.1.116 — 2026-12-16
- Transition to unlisted release track for future sunsetting.

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/distrofeed-bot/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/distrofeed-bot/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/distrofeed-bot)
- [Support](https://www.reddit.com/r/grantdb)