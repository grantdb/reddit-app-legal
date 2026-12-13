> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/sub-signals/) | **Technical Reference & Settings Spec**

# Sub Signals

Category: Moderation  
Version: v0.0.4  
Visibility: Unlisted  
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
- Key patterns: sub-signals:dashboard-post:v1:, ss:index:action-days, ss:index:content-days, ss:index:comment-days, ss:index:queue-days, ss:index:rollup-days

## Setup and Usage
- Install: Add Sub Signals to your subreddit from the Reddit Developer Portal.
- Open Dashboard: Select Open Sub Signals from the subreddit moderator menu to create or open the dashboard post.
- Capture Initial Snapshot: Open Status and click Sync Now to populate your initial metrics immediately, then let the hourly UTC collectors build 7-day and 30-day history automatically.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.4 — 2026-12-13
- Phase 4A hardening: daily-partitioned seen-ID Redis hashes, onPostDelete Top Posts scrubbing, onAppInstall/onAppUpgrade bootstrap, zero-PII cron logs, 90s fail-closed mod auth cache, and React.lazy tab code-splitting with ErrorBoundary.

0.0.3 — 2026-12-11
- Update README.md to exact fleet standard template (Support blockquote and Legal links pointing to https://github.com/grantdb/reddit-app-legal/blob/main/sub-signals/TERMS.md and PRIVACY.md).

0.0.2 — 2026-12-11
- Phase 1 + Phase 2: Devvit Web moderator dashboard with hourly mod/content snapshot collectors, Redis aggregates, daily rollup/cleanup, 24h/7d/30d insights endpoints, and live Content & Users tabs.

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/sub-signals/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/sub-signals/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/sub-signals)
- [Support](https://www.reddit.com/r/grantdb)