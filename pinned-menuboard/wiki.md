> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/pinned-menuboard/) | **Technical Reference & Settings Spec**

# Pinned Menuboard

Category: Moderation  
Version: v0.0.95  
Visibility: Public  
Summary: Centralized interactive showcase for featured community posts, threads, and resources with custom thumbnails and themes.

## Overview
Centralized interactive showcase for featured community posts, threads, and resources with custom thumbnails and themes.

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

- createMenuboardForm: Reddit Post Title (string, default: -). Reddit Post Title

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
- Key patterns: node:http

## Setup and Usage
- Install: Add Pinned Menuboard to your subreddit through the Reddit App Directory.
- Generate Board: Select Generate Pinned Menuboard from Subreddit Mod Tools.
- Feature Threads: Open any post menu (`...`) and click Toggle on Menuboard, or use the in-webview Customize panel.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.95 — 2026-12-12
- Fix two UI bugs: (1) ensure Menuboard Settings never appears in inline mode when exiting Expanded View (JS mode-listener hide + CSS inline guard), and (2) add global .hidden CSS rule + inline display:none so the native file input no longer shows beside Upload Image.

0.0.94 — 2026-12-12
- Expanded Mode Full View for Customize/Manage Posts, direct Upload Image hosting to i.redd.it (/api/upload-thumbnail), Reddit-only image URL validation with reddit.com/media unwrapping, live thumbnail preview, optional generic vector icons, and Generate Pinned Menuboard post title form.

0.0.93 — 2026-12-11
- Move Active Featured Posts to top of Manage Posts tab and collapse Browse Recent Posts picker by default with lazy-load on expand.

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/pinned-menuboard/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/pinned-menuboard/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/pinned-menuboard)
- [Support](https://www.reddit.com/r/grantdb)