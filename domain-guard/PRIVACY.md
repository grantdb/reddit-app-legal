# Privacy Policy - DomainGuard

Last Updated: December 31, 2026

## 1. Information Processed
When installed in a subreddit and triggered by post/comment submissions, post edits, post deletions, moderation actions, scheduled rechecks, or moderator dashboard requests, **DomainGuard** reads only the Reddit data necessary to enforce your subreddit's configured domain rules:
- Post and comment identifiers (`t3_...`, `t1_...`), subreddit ID and name, titles, URLs, body text, post flair text, and permalinks.
- Author username and, when a rule uses **Max Risk Score**, on-demand author profile signals (account age, subreddit karma, recent community mod notes, and up to 10 recent user posts) used solely to compute a numeric risk score (`0–100`).
- Subreddit moderator membership (to verify dashboard access and enforce **Moderators Exempt**).
- Moderation action metadata (`approvelink`, `approvecomment`, `removelink`, `spamlink`) to sync moderator approvals and queue state.

## 2. Storage & Security
DomainGuard stores operational state exclusively inside Reddit's subreddit-scoped Devvit Redis storage:
- **Rules & Settings**: Subreddit domain rules, allowlist/blocklist patterns, notification templates, and lifecycle settings saved by moderators.
- **Activity Log**: Up to 500 recent match entries per subreddit (content ID, content type, author username, matched rule, matched domain, violation type, action executed, timestamp, and permalink).
- **Tracked Held Posts**: Up to 500 active submissions held via `Filter` or `Silent Temp Remove` (post ID, author username, matched rule/domain, post title, permalink, notification comment ID, and grace-period timestamps).
- **Approved-Domain Baselines**: Approved item markers and normalized domain lists for moderator-approved or auto-approved items, automatically expiring after 30 days.
- **Operational Caches & Counters**: Event deduplication markers (1 hour TTL), submission trigger locks (10 minutes + optional post check delay; 60 seconds for comments), cached subreddit Removal Reason IDs (24 hours TTL), temporary deferred removal-note re-attach entries (24 hours TTL, cleared immediately on deletion, approval, or completion), moderator list cache (5 minutes TTL), numeric risk-score cache (15 minutes TTL), repeat-strike counters (7 days TTL), Test Mode Modmail throttle counters (2 hours TTL), and last scheduled recheck summary (30 days TTL).

DomainGuard makes **zero external HTTP requests** and never transmits, exports, or sells any data to third-party servers or external databases. All dashboard endpoints enforce server-side moderator verification.

## 3. Data Retention & Deletion
- Tracked held-post entries are removed automatically when a post is approved, manually removed, expires after its grace period, or is deleted (`onPostDelete`).
- All caches, approval baselines, strike counters, and deduplication markers expire automatically via Redis TTLs.
- Rules, logs, and settings are isolated per subreddit installation and are cleared by Reddit when the app is uninstalled or when subreddit data is purged.

## 4. Updates to This Policy
This Privacy Policy may be updated periodically to reflect application improvements or Reddit platform policy updates.

## 5. Contact
For privacy questions or support, post in [r/grantdb](https://www.reddit.com/r/grantdb).
