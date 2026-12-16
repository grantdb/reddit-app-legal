> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/ultimate-wwe/) | **Technical Reference & Settings Spec**

# Ultimate WWE Hub

Category: Interactive  
Version: v0.0.67  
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
- Add Ultimate WWE Hub to your subreddit from the Reddit App Directory.
- Open your subreddit menu (`...`) and select Create WWE Belts & Stats Hub Post, then pin it as your community anchor.
- On show night, select Create Monday Night Raw Live Megathread or Create Friday Night SmackDown Live Megathread and manage the broadcast from Moderator Controls.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.67 — 2026-12-16
- Move active LIVE match/segment tab first in Expanded & Inline views, auto-select live match on load, suppress duplicate realtime self-echo chant bursts, stop background tab/chat refreshes from scrolling page to top, add [ END SHOW & RECAP ] button in Moderator Controls, expand roster to 101 contenders and 18 WWE championships, and unify all datalist/select pickers into one compact searchable picker.

0.0.66 — 2026-12-15
- Move the active LIVE match/segment tab first, auto-select live match on load, suppress duplicate realtime self-echo chant bursts, stop background tab/chat refreshes from scrolling the page to top, add [ END SHOW & RECAP ] button in Moderator Controls, expand roster to 101 contenders and 18 WWE championships, and replace all native datalist/select pickers with one unified compact searchable picker.

0.0.65 — 2026-12-14
- Zero Wildcard postMessage('*') compliance: remove exitExpandedModeDirect() fallback from src/client/main.ts and migrate src/client/realtime.ts from raw postMessage('*') to official connectRealtime from @devvit/web/client.

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/ultimate-wwe/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/ultimate-wwe/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/ultimate-wwe)
- [Support](https://www.reddit.com/r/grantdb)