> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/queueclue/) | **Technical Reference & Settings Spec**

# QueueClue

Category: Utility  
Version: v0.0.28  
Visibility: Public  
Summary: Find the available source and reason behind a queue item.

## Overview
- A read-only modal displays the detected filtering source, removal category, timeline in your community time zone, mod notes, and author context.
- Close the modal to continue moderating from the same spot.

---

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)

## Triggers and Activation
### Menu Actions
- QueueClue: Why filtered?: Find the available source and reason behind a queue item (Location: post)
- QueueClue: Why filtered?: Find the available source and reason behind a queue item (Location: comment)

### Custom Post Types and Entrypoints
- Features interactive custom post UI or Block views rendered natively on Reddit. (Entrypoint: src/main.ts)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> App Settings.

- SETTING_ENABLE_POSTS: Enable for posts (boolean, default: true). Allow moderators to open QueueClue on posts.
- SETTING_ENABLE_COMMENTS: Enable for comments (boolean, default: true). Allow moderators to open QueueClue on comments.
- SETTING_SHOW_AUTHOR_CONTEXT: Show author signals and recent mod notes (boolean, default: true). Display author account age, karma, and recent user mod notes during inspection.
- SETTING_SHOW_AUTHOR_HISTORY: Show author's previous posts & comments in this community (boolean, default: true). On-demand lookup of the author’s recent posts and comments in this subreddit (never stored in Redis).
- SETTING_MODLOG_SCAN_LIMIT: Moderation Log Scan Depth (select, default: 50). How many recent moderation log entries to scan on-demand (higher depth helps busier communities).
- SETTING_TIMEZONE: Community Time Zone (select, default: UTC). Select your community’s primary time zone to display local dates and times alongside UTC.
- SETTING_CUSTOM_TIMEZONE: Custom IANA Time Zone Identifier (string, default: ). Only used if Community Time Zone is set to "Custom". Enter any valid IANA identifier (e.g. America/Sao_Paulo).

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

## Setup and Usage
- Add QueueClue to your subreddit from the Reddit App Directory.
- Open your subreddit's Needs Review queue, open the moderator menu on a post or comment, and select QueueClue: Why filtered?**.
- Optional: Open Mod Tools > Installed Apps > QueueClue to enable or disable posts/comments, toggle author context and community history, set Moderation Log Scan Depth (`50` or `100`), or choose your Community Time Zone.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.28 — 2026-12-17
- Devvit SDK baseline upgrade to v0.15.8 + code-driven compact README.

0.0.27 — 2026-12-10
- Restore strictly read-only modal (remove Quick Add User Mod Note / addModNote write action) and document v0.0.26 read-only features & settings in README for Devvit App Review

0.0.26 — 2026-12-09
- Phases 1-3: display 5 most recent user mod notes (text/label/mod/time), on-demand author previous posts & comments in subreddit (with removed/live status & toggle), parallelized fetchAuthorContext, configurable mod log scan depth (50/100), plain-English Review Summary label, and optional Quick Add User Mod Note in modal

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/queueclue/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/queueclue/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/queueclue)
- [Support](https://www.reddit.com/r/grantdb)