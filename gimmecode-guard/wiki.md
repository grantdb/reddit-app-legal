> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/gimmecode-guard/) | **Technical Reference & Settings Spec**

# GimmeCode Guard

Category: Moderation  
Version: v0.0.58  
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
- Key patterns: node:http, gimmecode_guard:dashboard_post_id, gimmecode_guard:creation_lock, node:fs, node:path

## Setup and Usage
- Add GimmeCode Guard to your subreddit from the Reddit App Directory.
- Open your subreddit menu (`...`) and select GimmeCode Guard Dashboard.
- Review your thresholds, phrases, and exemptions in the dashboard, and test sample comments in the built-in Simulator.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.58 — 2026-12-19
- Remove routine per-comment/OP-exempt/score-0 chatter and raw u/usernames from console logs (>95% log reduction, Zero-PII compliance) and guard Tier 3 comment removal against admin takedown PERMISSION_DENIED.

0.0.57 — 2026-12-16
- Adopted full-width sleek slider navigation tab bar with active tab auto-scroll-into-view; eliminated circular flanking arrows (nav-arrow-btn) and floating page scroll controls; implemented fleet standard browser history coordinator (pushState and popstate) with direct platform modal exit dispatch (exitExpandedModeDirect) to prevent accidental webview closure and placeholder flashing inside expanded modal; verified and passed live user playtest on r/word_guard_dev.

0.0.56 — 2026-12-16
- Adopted full-width sleek slider navigation tab bar with active tab auto-scroll-into-view; eliminated circular flanking arrows (nav-arrow-btn) and floating page scroll controls; implemented fleet standard browser history coordinator (pushState and popstate) with direct platform modal exit dispatch (exitExpandedModeDirect) to prevent accidental webview closure and placeholder flashing inside expanded modal; verified and passed live user playtest on r/word_guard_dev.

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/gimmecode-guard/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/gimmecode-guard/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/gimmecode-guard)
- [Support](https://www.reddit.com/r/grantdb)