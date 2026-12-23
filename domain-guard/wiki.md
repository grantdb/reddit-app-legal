> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/domain-guard/) | **Technical Reference & Settings Spec**

# DomainGuard

Category: Security  
Version: v0.0.187  
Visibility: Unlisted  
Summary: Professional URL and domain moderation engine with singleton architecture and hardened API gates.

## Overview
Professional URL and domain moderation engine with singleton architecture and hardened API gates. See the Full User Guide for complete installation steps, practical examples, and troubleshooting.

## Key Features
- See the Full User Guide (https://www.reddit.com/r/grantdb/wiki/domain-guard/) for a full overview of features and workflows.

## Permissions Used
- reddit: Reddit API access (declared in devvit.json; source uses Reddit read and moderation/write methods — see Automation Capabilities)
- redis: Reddit Redis storage (declared in devvit.json and verified in source; see Data Storage for categories and retention)

## Triggers and Activation
### Event Triggers
- PostCreate: Routed via devvit.json triggers to /internal/trigger/post.
- PostSubmit: Routed via devvit.json triggers to /internal/trigger/post.
- PostUpdate: Routed via devvit.json triggers to /internal/trigger/post-update.
- PostDelete: Routed via devvit.json triggers to /internal/trigger/post-delete.
- CommentCreate: Routed via devvit.json triggers to /internal/trigger/comment.
- CommentSubmit: Routed via devvit.json triggers to /internal/trigger/comment.
- ModAction: Routed via devvit.json triggers to /internal/trigger/modaction.
- AppInstall: Routed via devvit.json triggers to /internal/on-app-install.
- AppUpgrade: Routed via devvit.json triggers to /internal/on-app-install.

### Menu Actions
- DomainGuard Dashboard: Open the domain moderation dashboard. (Location: subreddit)

### Custom Post Types and Entrypoints
- Features interactive custom post UI rendered natively on Reddit. (Entrypoint: index.html)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> Installed Apps.

- No custom app settings.

## Automation Capabilities
- Submits Automated Comments: Yes — Posts automated comments on target submissions.
- Attaches Removal Notes: Yes — Attaches removal notes.
- Approves Content: Yes — Approves content.
- Removes or Filters Content: Yes — Removes or filters non-compliant submissions.
- Dispatches Modmail Alerts: Yes — Sends modmail notifications.
- Updates User or Post Flair: No — Does not update flair.

## Data Storage
This app declares Reddit Redis storage.

- Storage category: Subreddit-scoped key-value records (get/set operations)
- Storage category: Structured hash records (hGet/hSet operations)
- Storage category: Time- or score-indexed sorted sets (zAdd/zRange operations)
- Retention: Automatic Redis key expiration verified in source (7/30 day(s), 6 hour(s) TTL detected; see Privacy Policy for per-category retention).
- Deletion behavior: Verified Redis key deletion/pruning operations (del/hDel/zRem) in source.

## Setup and Usage
- See the Full User Guide (https://www.reddit.com/r/grantdb/wiki/domain-guard/) for complete setup, configuration, and usage instructions.

## Troubleshooting
- Full Guide: See the Full User Guide (https://www.reddit.com/r/grantdb/wiki/domain-guard/) for troubleshooting and practical examples.

## Version History
0.0.186 — 2026-12-21
- Bound fallback post.comments scan to 50 comments via.get(50) and add Cache-Control: no-store headers.

0.0.185 — 2026-12-19
- Guard admin takedowns (removedByCategory pre-check + 7 PERMISSION_DENIED [ADMIN_TAKEDOWN_SKIP] handler in executeAction/recheck), trim per-request/dedup/debug/0-post recheck log spam (>90% reduction), and remove raw u/usernames from routine logs.

0.0.184 — 2026-12-16
- Add configurable minutes/hours Time Between Checks with Devvit Web scheduler task registration, ignore self-triggered filter spamlink modactions, add subreddit modmail fallback for DM-restricted users, omit SPAM_WARNING label on non-spam removals, and fix deleteRule resurrection bug.

## Links
- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/domain-guard/)
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/domain-guard/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/domain-guard/PRIVACY.md)
- [Support](https://www.reddit.com/r/grantdb)