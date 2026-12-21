> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/sub-signals/) | **Technical Reference & Settings Spec**

# Sub Signals

Category: Moderation  
Version: v0.0.8  
Visibility: Public  
Summary: Strictly read-only moderator analytics dashboard tracking live moderation activity, queue health, content trends, and contributor insights.

## Overview
Strictly read-only moderator analytics dashboard tracking live moderation activity, queue health, content trends, and contributor insights.

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)

## Triggers and Activation
### Menu Actions
- AppInstall: Delivered by Reddit event router to endpoint /internal/trigger/lifecycle.
- AppUpgrade: Delivered by Reddit event router to endpoint /internal/trigger/lifecycle.
- PostDelete: Delivered by Reddit event router to endpoint /internal/trigger/post-delete.
- CommentSubmit: Delivered by Reddit event router to endpoint /internal/trigger/comment.
- CommentCreate: Delivered by Reddit event router to endpoint /internal/trigger/comment.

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
- Sorted Sets (time-series audit logs)
- Key patterns: sub-signals:dashboard-post:v1:, ss:index:action-days, ss:index:content-days, ss:index:comment-days, ss:index:queue-days, ss:index:community-days

## Setup and Usage
- Add Sub Signals to your subreddit from the Reddit App Directory.
- Open your subreddit menu (`...`) and select Open Sub Signals to create or open your dashboard post.
- Click Sync Now inside the dashboard to load your first snapshot immediately, then let the hourly collectors build 7-day and 30-day history automatically.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.8 — 2026-12-21
- Add Cache-Control: no-store, no-cache, must-revalidate and Pragma: no-cache headers to /api/* Hono middleware for Android/tablet WebView freshness.

0.0.7 — 2026-12-19
- Replace eager 1,000-item .all() pagination in hourly content/mod snapshots with lazy for-await iteration and 25-item consecutive-seen early-exit in mod-snapshot to cut hourly runtime from ~10-15s to ~1-2s.

0.0.6 — 2026-12-16
- Devvit SDK baseline upgrade to v0.15.8 + code-driven compact README.

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/sub-signals/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/sub-signals/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/sub-signals)
- [Support](https://www.reddit.com/r/grantdb)