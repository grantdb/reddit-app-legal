> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/sub-setup/) | **Technical Reference & Settings Spec**

# Sub Setup

Category: Moderation  
Version: v0.0.22  
Visibility: Unlisted  
Summary: Comprehensive subreddit setup guide and configuration auditor.

## Overview
Comprehensive subreddit setup guide and configuration auditor.

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)

## Triggers and Activation
### Menu Actions
- Not documented yet.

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
- Dispatches Modmail Alerts: Yes — Sends modmail notifications.
- Updates User or Post Flair: No — Does not update flair.

## Data Storage
This app utilizes Reddit Redis storage for state management, caching, and rate limiting.

- Key-Value Strings (deduplication & cooldown markers)
- Key patterns: node:http, sub-setup:theme, sub-setup:toast

## Setup and Usage
- Open your subreddit menu (`...`) and select Run Subreddit Setup Audit to open or create your private moderator-only setup post.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.22 — 2026-12-16
- Adopted full-width sleek slider navigation tab bar with active tab auto-scroll-into-view; eliminated circular flanking arrows (nav-scroll-btn) and floating vertical page scroll controls (ScrollSidebar); implemented fleet standard browser history coordinator (pushState and popstate) with direct platform modal exit dispatch (exitExpandedModeDirect) to prevent accidental webview closure and placeholder flashing inside expanded modal; eliminated 250ms polling loop that caused premature inline lock; verified and passed live user playtest on r/word_guard_dev.

0.0.21 — 2026-12-16
- Adopted full-width sleek slider navigation tab bar with active tab auto-scroll-into-view; eliminated circular flanking arrows (nav-scroll-btn) and floating vertical page scroll controls (ScrollSidebar); implemented fleet standard browser history coordinator (pushState and popstate) with direct platform modal exit dispatch (exitExpandedModeDirect) to prevent accidental webview closure and placeholder flashing inside expanded modal; eliminated 250ms polling loop that caused premature inline lock; verified and passed live user playtest on r/word_guard_dev.

0.0.20 — 2026-12-16
- Adopted full-width sleek slider navigation tab bar with active tab auto-scroll-into-view; eliminated circular flanking arrows (nav-scroll-btn) and floating vertical page scroll controls (ScrollSidebar); implemented fleet standard browser history coordinator (pushState and popstate) with direct platform modal exit dispatch (exitExpandedModeDirect) to prevent accidental webview closure and placeholder flashing inside expanded modal; eliminated 250ms polling loop that caused premature inline lock; verified and passed live user playtest on r/word_guard_dev.

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/sub-setup/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/sub-setup/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/sub-setup)
- [Support](https://www.reddit.com/r/grantdb)