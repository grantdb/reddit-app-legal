# Removal Notice - Full User Guide

Removal Notice is a strictly read-only Phase 1 diagnostic utility for Reddit moderators. It passively observes post deletion, post moderation action, and AutoModerator post filter events in your subreddit and records sanitized diagnostic log entries classifying whether each removal originated from Reddit or from community moderation.

---

## Installation & Setup

1. Install **Removal Notice** to your subreddit (requires moderator permissions).
2. No settings or manual configuration are required in Phase 1. The app begins passive read-only observation immediately after installation.
3. To stop observation at any time, uninstall the app from **Mod Tools > Installed Apps > Removal Notice**.

---

## What Phase 1 Does (and Does Not Do)

- **Read-Only Observation**: Emits structured single-line diagnostic logs (`[RemovalNotice][DIAGNOSTIC] ... mode=READ_ONLY`) for post deletions, relevant post moderation actions, and AutoModerator post filters.
- **Zero Reddit Mutations**: Phase 1 does not post comments, add removal notes, add user mod notes, remove posts, approve posts, lock posts, or send modmail.
- **No Polling or Historical Scans**: Only live events occurring after installation are observed.

---

## How Removals Are Classified

- **Excluded (No Prospective Notification)**:
  - `AUTHOR_DELETED`: Author self-deletion (`source=USER` or `author`/`deleted` category).
  - `MODERATOR`: Human moderator removals and moderator spam actions.
  - `AUTOMODERATOR`: AutoModerator removals.
  - `FILTERED_PENDING_REVIEW`: AutoModerator filtered posts awaiting review.
  - `OTHER_APPLICATION`: Removals by another Devvit app account.
  - `RESTORED`: Posts approved by a moderator after a removal.
  - `NOT_REMOVED`: Posts whose live state shows they are not removed.
- **Reddit-Originated Classifications**:
  - `REDDIT_SPAM`: Confirmed Reddit-originated spam removal (`source=ADMIN`, `reason=SPAM`, active removed state).
  - `REDDIT_ENFORCEMENT`: Confirmed sitewide enforcement removal (`anti_evil_ops`, `community_ops`, `content_takedown`).
  - `REDDIT_OTHER`: Confirmed Reddit-originated removal without an explicit spam or sensitive reason.
  - `REDDIT_LEGAL`, `REDDIT_COPYRIGHT`, `REDDIT_EXPLICIT`: Conservatively marked `SKIP_POLICY_SENSITIVE`.
- **Fail-Closed Default**:
  - `UNKNOWN`: Used whenever attribution is incomplete, post state is unavailable, or signals conflict.

---

## Privacy & Retention

- Zero post titles, post bodies, URLs, author IDs, or usernames are logged or stored.
- Temporary per-post correlation records in Redis expire automatically after 24 hours and are deleted immediately when an author deletes their own post.
- Zero external HTTP requests are made.

---

## Support

For questions, bug reports, or feedback, post in [r/grantdb](https://www.reddit.com/r/grantdb) with the app name (`removal-notice`) and relevant details.
