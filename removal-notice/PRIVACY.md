# Privacy Policy - Removal Notice

Last Updated: January 1, 2027

## 1. Information Collected
When triggered by post deletion events, post-level moderation actions, or AutoModerator post filter events in a subreddit where Removal Notice is installed, the application reads only minimal operational metadata:
- Subreddit ID/name and post ID (`t3_*`).
- Normalized deletion event source and reason categories (such as user, moderator, admin, spam, legal, explicit content, other, or unknown) and timestamps.
- Normalized post-level moderation action types (removal, spam marking, approval, or attached removal reason), verified account type category (user, app, or platform system account), and timestamps.
- On candidate Reddit-originated removals only, current non-content post moderation flags (removed, spam, approved, locked, archived, removal category, and removal/approval timestamps) and up to 25 recent moderation log entries to check for conflicting moderator actions.

Removal Notice never collects, logs, or stores post titles, post bodies, comment text, embedded URLs, author IDs, usernames, modmail content, or raw event payloads.

## 2. Storage & Security
Removal Notice stores only minimal, bounded, non-content correlation metadata in Reddit-provided Redis storage:
- **Post moderation action history**: Up to 8 recent normalized post-level action records (action type, normalized actor category, verified account type, and timestamps, with zero usernames), expiring automatically after 24 hours.
- **AutoModerator filter marker**: Timestamp-only marker indicating a post was filtered by AutoModerator (no rule text, no content, no author), expiring automatically after 24 hours.
- **Diagnostic deduplication signature**: Normalized classification/decision fingerprint used to identify exact duplicate events, expiring automatically after 24 hours.
- **Author-deletion cleanup marker**: Minimal non-content marker stored for 15 minutes after an author self-deletion to prevent delayed trigger events from recreating cleared records.

Removal Notice makes no external HTTP requests and never transmits, shares, or sells data to third parties.

## 3. Data Retention & Deletion
- All per-post correlation and diagnostic records expire automatically after 24 hours.
- When an author deletes their own post (`onPostDelete` with `source = USER`), Removal Notice immediately deletes all temporary correlation and diagnostic records for that post from Redis without fetching the deleted post.
- Removal Notice performs zero user profiling and retains no cross-post author history.

## 4. Updates to Policy
This policy may be updated periodically to reflect application enhancements or Reddit platform policy updates.

## 5. Contact
For privacy questions or support, post in r/grantdb.
