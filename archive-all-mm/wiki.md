> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/archive-all-mm/) | **Technical Reference & Settings Spec**

# Archive All MM

Category: Modmail  
Version: v0.0.79  
Visibility: Public  
Summary: Modmail archival utility. High-volume message indexing and backup.

## Overview
Modmail archival utility. High-volume message indexing and backup.

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)

## Triggers and Activation
### Menu Actions
- Archive All Modmail: Manage background Modmail archiving and review progress (Location: subreddit)

### Custom Post Types and Entrypoints
- Features interactive custom post UI or Block views rendered natively on Reddit. (Entrypoint: src/main.ts)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> App Settings.

- targetQueues: Queues to Archive (select, default: ModmailQueue.New,ModmailQueue.InProgress,ModmailQueue.JoinRequests,ModmailQueue.Notifications,ModmailQueue.Appeals). Select which modmail queues should be processed by the Archive All button. Note: Reddit API does not support archiving internal Mod Discussions.

## Automation Capabilities
- Submits Automated Comments: No — Does not submit automated comments.
- Attaches Removal Notes: No — Does not attach removal notes.
- Approves Content: No — Does not approve content.
- Removes or Filters Content: No — Does not remove or filter content.
- Dispatches Modmail Alerts: No — Does not send modmail notifications.
- Updates User or Post Flair: No — Does not update flair.

## Data Storage
This app utilizes Reddit Redis storage for state management, caching, and rate limiting.

- Key-Value Strings (deduplication & cooldown markers)

## Setup and Usage
- Add Archive All Modmail to your subreddit from the Reddit App Directory.
- Open Mod Tools > Installed Apps > Archive All Modmail to choose which Modmail queues to include.
- Open the subreddit or post menu (`...`), select Archive All Modmail, and run Start Background Archive (use Check Archive Status anytime to view progress).

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.79 — 2026-12-21
- Expand TERMS.md and PRIVACY.md from stubs to full branded GrantDB legal docs and sync with reddit-app-legal.

0.0.78 — 2026-12-17
- Devvit SDK baseline upgrade to v0.15.8 + code-driven compact README.

0.0.77 — 2026-11-16
- Narrow circuit breaker to restricted threads, clean lock on runJob error, show live progress in check_status, and align README

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/archive-all-mm/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/archive-all-mm/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/archive-all-mm)
- [Support](https://www.reddit.com/r/grantdb)