> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/gimmecode-guard/) | **Technical Reference & Settings Spec**

# GimmeCode Guard

Category: Moderation  
Version: v0.0.55  
Visibility: Unlisted  
Summary: Detects low-effort give me code requests

## Overview
Detects low-effort give me code requests

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)

## Triggers and Activation
### Menu Actions
- CommentSubmit: Delivered by Reddit event router to endpoint /internal/trigger/comment-submit.
- CommentDelete: Delivered by Reddit event router to endpoint /internal/trigger/comment-delete.

### Custom Post Types and Entrypoints
- Features interactive custom post UI or Block views rendered natively on Reddit. (Entrypoint: src/main.ts)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> App Settings.

- No custom app settings.

## Automation Capabilities
- Submits Automated Comments: Yes — Posts automated comments on target submissions.
- Attaches Removal Notes: Yes — Attaches removal notes.
- Approves Content: No — Does not approve content.
- Removes or Filters Content: Yes — Removes or filters non-compliant submissions.
- Dispatches Modmail Alerts: Yes — Sends modmail notifications.
- Updates User or Post Flair: No — Does not update flair.

## Data Storage
This app utilizes Reddit Redis storage for state management, caching, and rate limiting.

- Key-Value Strings (deduplication & cooldown markers)
- Hashes (structured records & alias indices)
- Sorted Sets (time-series audit logs)
- Key patterns: node:http, gimmecode_guard:dashboard_post_id, gimmecode_guard:creation_lock

## Setup and Usage
- Install: Add GimmeCode Guard to your subreddit via the Reddit App Directory.
- Configure Thresholds: Open Mod Tools > App Settings > GimmeCode Guard (or the Control Center) to tune scoring thresholds, exemptions, and cooldowns.
- Verify: Monitor initial evaluations in the dashboard and adjust thresholds to fit your community's norms.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.55 — 2026-12-04
- Queue Attribution Standard: attach visible GimmeCode Guard removal notes (addRemovalNote) on Tier 3 comment removals and unlisted dashboard post

0.0.54 — 2026-11-24
- Replace broken Collapse button with working Exit button (fix stale isDraggingRef guard, preserve trusted click gesture for exitExpandedMode, remove premature unmount, add html mode classes and viewport zoom compliance)

0.0.53 — 2026-11-18
- Add single retry for transient gRPC 500 errors during OP post fetch

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/gimmecode-guard/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/gimmecode-guard/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/gimmecode-guard)
- [Support](https://www.reddit.com/r/grantdb)