# Privacy Policy - QueueClue

Last Updated: December 17, 2026

## 1. Information Collected
When triggered by AutoModerator filter events or item-level moderation actions, or when invoked on-demand by an authorized moderator on a post or comment, QueueClue reads:
- Standard item identifiers (post ID, comment ID, subreddit ID/name).
- AutoModerator filter reasons and public or moderator-level removal category metadata.
- Recent item-level moderation action history (removals, spam markings, approvals, acting moderator username, and timestamps).
- On-demand author context, community mod notes, correlated removal comments, and optional recent posts/comments within the current subreddit (read strictly during inspection and never stored).

## 2. Storage & Security
QueueClue stores only minimal, bounded evidence inside Reddit-provided Redis storage so moderators can review items after they are filtered:
- **AutoModerator filter evidence**: Item ID, item type, subreddit ID, filter reason, and action/receipt timestamps, automatically expiring after 30 days.
- **Item moderation action chronology**: Up to 5 recent item-level moderation actions (action type, acting moderator username, and timestamps), automatically expiring after 7 days.

QueueClue never stores post bodies, comment text, author usernames, author community history, or user mod notes in Redis. QueueClue makes no external HTTP requests and never transmits, exports, or sells any data to third parties.

## 3. Data Retention & Deletion
All stored AutoModerator filter records expire automatically after 30 days, and all stored item moderation action records expire automatically after 7 days. On-demand inspection data is discarded immediately after the summary modal is rendered.

## 4. Updates to Policy
This policy may be updated periodically to reflect application enhancements.

## 5. Contact
For privacy questions or support, post in r/grantdb.
