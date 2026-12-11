# Privacy Policy — Sub Signals

**Effective Date:** 2026-12-11

Sub Signals processes only the minimal Reddit moderation log, post, comment-count, and queue metadata required to display read-only moderator analytics inside the installing subreddit.

## 1. Data Collected

When Sub Signals is installed on a subreddit, it stores the following operational aggregates inside Reddit's Devvit Redis storage scoped exclusively to that subreddit:

- Daily moderation action counts (total actions, removals, approvals, bans, approximate reports handled, action-type counts, and top removal reason labels)
- Daily moderator activity counts and target-author moderation counts derived from the subreddit moderation log
- Daily post metadata aggregates (post type counts, normalized flair counts, posting hour UTC buckets, linked domain hostnames, author post counts, and top post metadata snapshots)
- Daily passive comment counts and author comment counts from `onCommentSubmit` / `onCommentCreate` events
- Queue backlog count snapshots and collector status timestamps/error strings

Sub Signals does **not** store post bodies, comment bodies, private messages, or external user profiles.

## 2. Data Retention

- Deduplication seen-ID hashes and raw daily aggregate hashes are retained for 45 days and pruned automatically by the daily UTC cleanup job.
- Compact daily rollup hashes are retained for 90 days and pruned automatically by the daily UTC cleanup job.
- No data is exported to external databases, third-party APIs, or external HTTP endpoints.

## 3. Access Control

All analytics API endpoints verify moderator status on the installing subreddit server-side and return HTTP 403 for non-moderators.

## 4. Contact & Support

For privacy inquiries, contact the developer via [r/grantdb](https://www.reddit.com/r/grantdb).
