> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/ultimate-wwe/) | **Technical Reference & Settings Spec**

# Ultimate WWE Hub

Category: Interactive  
Version: v0.0.61  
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
0.0.61 — 2026-12-12
- item live SmackDown broadcast audit & UX overhaul: eliminate all inline/Live Chat scroll traps (remove stray - button & 2-item chat slider), add M#/S# match tags on chat messages, condense bottom comments, zero initial feed load flash, No-Winner match endings & richer contender/segment editing, distinct Segment Concluded card, optional Title/Belt display, drop Preview from Match Card titles, remove RED/BLUE labels & star rating, brighter Expanded surfaces & crisp badge contrast, Inline-Expanded live pulsing & flashy winner parity (smaller WINNER eyebrow), sleeker higher-floating chants (IT'S OVER! / OH HELL YA!), Expanded mobile header/tabs fix, match-first Recap with minimized segments, and zero-PII mod action logs.

0.0.60 — 2026-12-10
- Distinct date-first post titles (remove Coming Up This Monday/Friday), remove all 'official' wording from UI/server/docs, guard finish_match against double Hub sync, quiet per-tap chant logs, and fix special-appearance rating error copy

0.0.59 — 2026-12-01
- Transform completed preview_summary cards into a Final Show Recap view with Main Event winner hero, recap stats strip, box-score results rows (NEW CHAMP / FINAL / DONE), hidden pulse dot and pre-show perks strip, and VIEW FULL SHOW RECAP & OFFICIAL RESULTS CTA

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/ultimate-wwe/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/ultimate-wwe/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/ultimate-wwe)
- [Support](https://www.reddit.com/r/grantdb)