> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/ultimate-wwe/) | **Technical Reference & Settings Spec**

# Ultimate WWE Hub

Category: Interactive  
Version: v0.0.58  
Visibility: Unlisted  
Summary: Interactive WWE live event mega-thread engine with match cards, pick 'em prediction game, and dual leaderboards.

## Overview
Interactive WWE live event mega-thread engine with match cards, pick 'em prediction game, and dual leaderboards.

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)

## Triggers and Activation
### Menu Actions
- AppInstall: Delivered by Reddit event router to endpoint /internal/on-app-install.
- AppUpgrade: Delivered by Reddit event router to endpoint /internal/on-app-install.
- PostDelete: Delivered by Reddit event router to endpoint /internal/on-post-delete.
- CommentCreate: Delivered by Reddit event router to endpoint /internal/on-comment-create.
- CommentDelete: Delivered by Reddit event router to endpoint /internal/on-comment-delete.

### Custom Post Types and Entrypoints
- Features interactive custom post UI or Block views rendered natively on Reddit. (Entrypoint: src/main.ts)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> App Settings.

- No custom app settings.

## Automation Capabilities
- Submits Automated Comments: Yes — Posts automated comments on target submissions.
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
- Key patterns: node:http, wwe:hub:sub_123, wwe:show:raw-101, wwe:show:raw-101:matches, wwe:show:raw-101:match:m-1, wwe:show:show-1:predictions:wrestlingfan:m-1

## Setup and Usage
- Install: Add Ultimate WWE Hub to your subreddit via the Reddit Developer portal.
- Launch Anchor Hub: From your subreddit menu (`...`), select Create WWE Belts & Stats Hub Post and pin it as a community anchor.
- Deploy Live Megathread: On broadcast night, select Create Monday Night Raw Live Megathread or Create Friday Night SmackDown Live Megathread, then run the show from the Moderator Console.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.58 — 2026-12-01
- Condense expanded top header into a single compact bar + slim ticker; enlarge match tabs and add GPU-safe flashing LIVE match tab highlight; cap expanded chat log to 4 latest comments with View all in Live Chat button; make Moderator Controls collapsible in expanded mode

0.0.57 — 2026-11-29
- Fix browser freeze by removing 18 heavy non-composited box-shadow/filter animations on preview card and stopping 404 deleted-post hub polling fallback; add optional Sticky/Pin Preview Post (Slot 1/2) toggle in Mod Preview tray; enlarge preview card marquee, stats, and match row typography for prominence; restore visible Full Arena expand button for all users

0.0.56 — 2026-11-28
- Prevent deleting a preview_summary post from wiping the active/completed live show state and resetting final results to upcoming; return 404 on tombstoned posts in GET /api/live/show; stop polling once show is completed (15s fallback + debounced focus refresh); parallelize per-match Redis reads and quiet routine poll logs

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/ultimate-wwe/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/ultimate-wwe/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/ultimate-wwe)
- [Support](https://www.reddit.com/r/grantdb)