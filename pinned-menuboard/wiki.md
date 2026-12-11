> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/pinned-menuboard/) | **Technical Reference & Settings Spec**

# Pinned Menuboard

Category: Moderation  
Version: v0.0.93  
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
- Key patterns: node:http

## Setup and Usage
- Install: Add Pinned Menuboard to your subreddit through the Reddit App Directory.
- Generate Board: Select Generate Pinned Menuboard from Subreddit Mod Tools.
- Feature Threads: Open any post menu (`...`) and click Toggle on Menuboard, or use the in-webview Customize panel.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.93 — 2026-12-11
- Move Active Featured Posts to top of Manage Posts tab and collapse Browse Recent Posts picker by default with lazy-load on expand.

0.0.92 — 2026-12-11
- Add mobile-friendly Recent Posts Picker (/api/recent-posts) in Manage Posts tab + fix 500 Internal server error on mobile Direct Add (/s/ share link detection, redd.it support, strict t3_ validation, safe getPostById error handling).

0.0.91 — 2026-12-04
- Upgrade automatic thumbnail resolver (Devvit 0.15 gallery array, oEmbed, bodyHtml, crosspost parent, author Snoovatar/app-icon fallback, URL sanitization), add auto/custom imageSource tracking with self-healing preview.redd.it refresh, and add 1-click Refresh Thumbnails in Manage Posts
- Upgrade automatic thumbnail extraction with an 8-tier Devvit 0.15 resolver (fixed `GalleryMedia[]` array parsing, `secureMedia.oembed.thumbnailUrl`, `bodyHtml`/`body` embedded images, 1-hop `crosspostParentId` fallback, author Snoovatar/app-icon fallback, `&amp;` decoding, and sentinel URL filtering)
- Track `imageSource: "auto" | "custom"` per featured post so 15-minute live validation auto-heals missing or expiring `preview.redd.it` URLs without ever overwriting moderator custom images, and resetting a custom image immediately re-resolves automatically
- Add a one-click Refresh Thumbnails button and `Auto`/`Custom` badges in Manage Posts

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/pinned-menuboard/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/pinned-menuboard/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/pinned-menuboard)
- [Support](https://www.reddit.com/r/grantdb)