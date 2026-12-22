# Privacy Policy - QueueClue

Last Updated: December 22, 2026

## 1. Information Collected
When triggered by AutoModerator filter events, item-level moderation actions, or post/comment deletion events, or when invoked on-demand by an authorized moderator on a post or comment, QueueClue reads:
- Standard item identifiers (post ID, comment ID, subreddit ID/name).
- AutoModerator filter rule reasons and public or moderator-level removal metadata.
- Recent item-level moderation action metadata (action type such as removal, spam marking, approval, attached removal reason, or Crowd Control override; acting moderator or application username; verified Reddit account type category when provided by Reddit; and timestamps).
- Non-content deletion event classifications (`onPostDelete` / `onCommentDelete` event source category such as user, admin, or moderator; deletion reason category such as spam, legal, or explicit content; and timestamps). Author fields on deletion events are immediately discarded and never stored.
- On-demand author context, community mod notes, correlated removal comments, removal reasons, moderation log entries, acting account display/admin metadata, and optional recent posts/comments within the current subreddit (read strictly during inspection and never stored).

## 2. Storage & Security
QueueClue stores only minimal, bounded, non-content operational evidence inside Reddit-provided Redis storage so moderators can review why items were filtered or removed:
- **AutoModerator filter evidence**: Item ID, item type, subreddit ID, supplied rule reason text, and action/receipt timestamps, automatically expiring after 30 days. Author identifiers are never stored.
- **Item moderation action chronology**: Up to 8 recent item-level moderation actions per item (action ID, action type, acting moderator/application username, verified account type enum when available, and timestamps), automatically expiring after 7 days.
- **Item deletion classification**: Item ID, item type, subreddit ID, deletion source category (`USER`, `ADMIN`, `MODERATOR`, `UNKNOWN`), deletion reason category (`SPAM`, `LEGAL`, `EXPLICIT_CONTENT`, `OTHER`, `UNKNOWN`, `UNSPECIFIED`), and timestamps, automatically expiring after 7 days.

QueueClue never stores post titles, post bodies, comment text, item author usernames, item author IDs, author community history, or user mod notes in Redis. QueueClue makes no external HTTP requests and never transmits, exports, or sells any data to third parties.

## 3. Data Retention & Deletion
- All stored AutoModerator filter records expire automatically after 30 days.
- When an author deletes their own post or comment (`onPostDelete` / `onCommentDelete` with `source = USER`), QueueClue proactively deletes any cached AutoModerator filter reason record for that item from Redis.
- All stored item moderation action records and deletion classification records expire automatically after 7 days.
- All on-demand inspection data (moderation logs, author context, user mod notes, removal comments, and community history) is discarded immediately after the read-only Review Summary modal is rendered.

## 4. Updates to Policy
This policy may be updated periodically to reflect application enhancements or Reddit platform policy updates.

## 5. Contact
For privacy questions or support, post in r/grantdb.
