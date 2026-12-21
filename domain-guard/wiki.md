> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/domain-guard/) | **Technical Reference & Settings Spec**

# DomainGuard

Category: Security  
Version: v0.0.185  
Visibility: Unlisted  
Summary: Professional URL and domain moderation engine with singleton architecture and hardened API gates.

## Overview
Professional URL and domain moderation engine with singleton architecture and hardened API gates.

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)

## Triggers and Activation
### Menu Actions
- PostCreate: Delivered by Reddit event router to endpoint /internal/trigger/post.
- PostSubmit: Delivered by Reddit event router to endpoint /internal/trigger/post.
- PostUpdate: Delivered by Reddit event router to endpoint /internal/trigger/post-update.
- PostDelete: Delivered by Reddit event router to endpoint /internal/trigger/post-delete.
- CommentCreate: Delivered by Reddit event router to endpoint /internal/trigger/comment.
- CommentSubmit: Delivered by Reddit event router to endpoint /internal/trigger/comment.
- ModAction: Delivered by Reddit event router to endpoint /internal/trigger/modaction.
- AppInstall: Delivered by Reddit event router to endpoint /internal/on-app-install.
- AppUpgrade: Delivered by Reddit event router to endpoint /internal/on-app-install.

### Custom Post Types and Entrypoints
- Features interactive custom post UI or Block views rendered natively on Reddit. (Entrypoint: src/main.ts)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> App Settings.

- droidappshowcase: Paused (success, default: -). Paused

## Automation Capabilities
- Submits Automated Comments: Yes — Posts automated comments on target submissions.
- Attaches Removal Notes: Yes — Attaches removal notes.
- Approves Content: Yes — Approves content.
- Removes or Filters Content: Yes — Removes or filters non-compliant submissions.
- Dispatches Modmail Alerts: Yes — Sends modmail notifications.
- Updates User or Post Flair: No — Does not update flair.

## Data Storage
This app utilizes Reddit Redis storage for state management, caching, and rate limiting.

- Key-Value Strings (deduplication & cooldown markers)
- Hashes (structured records & alias indices)
- Sorted Sets (time-series audit logs)
- Key patterns: t3_post1:edit:1, t1_comment1:create:1, t3_dm_blocked:create:1, t3_quiet_remove:create:1, t3_temp_post:create:1, t3_dryrun_rule:create:1

## Setup and Usage
- Add DomainGuard to your subreddit from the Reddit App Directory.
- Open your subreddit menu (`...`) and select DomainGuard Dashboard to create your allowlist or blocklist rules and adjust settings.
- Test your rules in the built-in Test Console or Test Mode (Log Only)**, then switch to Live Mode.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.185 — 2026-12-19
- Guard admin takedowns (removedByCategory pre-check + 7 PERMISSION_DENIED [ADMIN_TAKEDOWN_SKIP] handler in executeAction/recheck), trim per-request/dedup/debug/0-post recheck log spam (>90% reduction), and remove raw u/usernames from routine logs.

0.0.184 — 2026-12-16
- Add configurable minutes/hours Time Between Checks with Devvit Web scheduler task registration, ignore self-triggered filter spamlink modactions, add subreddit modmail fallback for DM-restricted users, omit SPAM_WARNING label on non-spam removals, and fix deleteRule resurrection bug.

0.0.183 — 2026-12-16
- Add configurable minutes/hours Time Between Checks with Devvit Web scheduler task registration, ignore self-triggered filter spamlink modactions, add subreddit modmail fallback for DM-restricted users, omit SPAM_WARNING label on non-spam removals, and fix deleteRule resurrection bug.

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/domain-guard/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/domain-guard/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/domain-guard)
- [Support](https://www.reddit.com/r/grantdb)