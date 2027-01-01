> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/domain-guard/) | **Technical Reference & Settings Spec**

# DomainGuard

Category: Security  
Version: v0.0.190  
Visibility: Unlisted  
Summary: Professional URL and domain moderation engine with singleton architecture and hardened API gates.

## Overview
Technical specification for DomainGuard covering declared permissions (reddit, redis), 9 event trigger(s), 1 menu action(s), 2 scheduler task(s), an interactive custom-post UI, configuration surface, data storage, and release history. See the Full User Guide linked in the header and Links section for setup walkthroughs, examples, and troubleshooting.

## Key Features
- See the Full User Guide (linked in the header and Links section) for a full overview of features and workflows.

## Permissions Used
- reddit: Reddit API access (declared in devvit.json; source uses Reddit read and moderation/write methods; see Automation Capabilities)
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

- In-App Dashboard Settings (in-app dashboard, default: managed in dashboard UI). Configured inside DomainGuard Dashboard (subreddit menu) rather than native Devvit Mod Tools app settings. See the Full User Guide for all configurable options and defaults.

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
- See the Full User Guide (linked in the header and Links section) for complete setup, configuration, and usage instructions.

## Troubleshooting
- Full Guide: See the Full User Guide (linked in the header and Links section) for troubleshooting and practical examples.

## Version History
0.0.190 — 2027-01-01
- Updated expired Silent Temp Remove posts to replace the temporary queue note with a final Grace period expired note and user ModNote while keeping the specific Removal Reason category and avoiding duplicate removals.; Skipped author-deleted posts during delayed post checks so deleted submissions no longer receive bot replies or enter the Filtered Queue.; Used standard removal wording instead of Temp-removed on removed comments (since comments are not auto-rechecked) and updated the Activity Log Dry Run badge to Test Mode.

0.0.189 — 2026-12-31
- Attached real subreddit Removal Reasons (such as DomainGuard: Missing Link and DomainGuard: Restricted Link) alongside plain-English mod notes and post-linked user ModNotes so Reddit desktop and mobile no longer show a bare Add removal reason button.; Eliminated duplicate removals and redundant Action History entries when temp-removed posts expire or when posts are deleted or approved, preserving the original specific violation reason.; Automatically stripped external domain endings (.com, .app, .link, .co.uk, etc.) from all DomainGuard reply comments and author Modmail notices so Reddit's URL filter does not remove bot notifications, while preserving full hostnames in moderator logs.; Extended submission deduplication locking to stop duplicate delayed post checks arriving 3 minutes apart, skipped deleted legacy post edits on PostUpdate, improved Activity Log reason display, and updated documentation.

0.0.188 — 2026-12-25
- Fixed temporary removals being untracked before grace-period expiration when Reddit sends a removal delete event.; Automatically clears posts deleted by their authors from the Filtered Queue during rechecks.; Shortened final removal notes to clearly show "Removed after recheck (2h)" / "Removed by moderator" and added matching Activity Log entries.; Improved queue removal note reliability with a deferred re-attach check and better error logging.; Dashboard launcher now automatically creates a fresh Control Center post when the old one is removed, deleted, or uses an outdated title.; Fixed line wrapping on the TEMP REMOVE badge in the Activity Log.

## Links
- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/domain-guard/)
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/domain-guard/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/domain-guard/PRIVACY.md)
- [Support](https://www.reddit.com/r/grantdb)