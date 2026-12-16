> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/post-title-check)

# Post Title Check

> Enforce title standards, require bracket tags, and guide authors to fix and resubmit automatically.

Post Title Check keeps your subreddit feed readable and consistent by checking new post titles against word counts, bracket tags, banned phrases, and character rules — with optional body checks, flexible exemptions, and clear feedback so authors can fix their post and resubmit.

---

## At a Glance

- **Title Rules**: Enforce minimum word counts (default 3 words), required bracket tags (such as `[News]`, `[OC]`, or `[Guide]`), banned phrases (whole-word matching for single words, substring matching for multi-word phrases), and English/ASCII character checks.
- **Optional Body Checks**: Optionally check minimum body character count, minimum body word count, and banned phrases on text posts or all posts.
- **Flexible Exemptions**: Exempt subreddit moderators, approved users, specific user flair template IDs, or specific post flair template IDs.
- **Custom Removal Comments & Locking**: Customize the global preamble, comment template, and per-rule removal reasons, with independent toggles to lock removed posts and/or lock the distinguished sticky removal comment.
- **Configurable Copy & Resubmit**: Choose how authors receive their original text to resubmit (`Public comment + PM`, `Author PM only`, `Public comment only`, or `Off`), with options to include or omit original body/link URLs or hide original text on Banned Phrase removals.

---

## How It Works

### 1. Detect New Submissions
- Listens for new posts submitted to your subreddit with deduplicated locking so each post is checked once.

### 2. Check Exemptions & Rules
- Checks exemptions first (moderators, approved users, exempt user flairs, and exempt post flairs).
- Evaluates the title and any enabled body rules in order.

### 3. Remove & Notify Clearly
- When a rule is violated, removes the post with an attributed queue removal note, posts your distinguished sticky removal comment explaining the exact rule, and applies any configured post or comment locks.

### 4. Help the Author Resubmit
- Delivers the author's original text according to your **Copy & Resubmit** setting so they can adjust the title and repost without starting from scratch.

---

## Quick Setup

1. Add **Post Title Check** to your subreddit from the Reddit App Directory.
2. Open **Mod Tools > Installed Apps > Post Title Check** to set your minimum word count, required bracket tags, banned phrases, optional body checks, exemptions, and locking preferences.
3. Save your settings — automated title checking starts immediately on new submissions.

---

## Support

Need help, found a bug, or have a feature request? Post in [r/grantdb](https://www.reddit.com/r/grantdb) with the app name (`post-title-check`), what you expected, what happened, and any error details or screenshots.

---

## Documentation

- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/post-title-check/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/post-title-check/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/post-title-check/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/post-title-check/PRIVACY.md)

*Built for Reddit's moderator community.*
