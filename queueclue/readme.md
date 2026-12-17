> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/queueclue)

# QueueClue

> **See why a post or comment was filtered or removed — right from your queue.**

QueueClue gives moderators a plain-language, read-only summary explaining why a post or comment landed in your subreddit's **Needs Review** queue. Open it from any post or comment moderator menu to inspect AutoModerator rule reasons, recent moderation actions, removal notices, and author context without leaving the queue or changing any moderation state.

---

## At a Glance

- **Strictly Read-Only**: Inspects moderation evidence without approving, removing, editing, or writing mod notes.
- **Multi-Source Diagnosis**: Combines captured AutoModerator filter reasons, recent moderation action history, on-demand moderation log scans (`50` or `100` recent entries), native removal reasons, and correlated removal comments into one view.
- **Author Context & Community History**: Shows account age, karma, recent community mod notes, and optional on-demand previous posts and comments in the current subreddit, while clearly reporting deleted, suspended, or unavailable accounts.
- **Moderator-Only & Subreddit-Scoped**: Verifies moderator permissions and confirms the target post or comment belongs to the current subreddit before loading any details.
- **Preserves Queue Position**: Opens a native read-only modal that closes right back to your place in the queue.

---

## How It Works

### 1. Capture Filter & Moderation Events

- When AutoModerator filters a post or comment, QueueClue records the rule reason so it stays available when a moderator reviews the item later.
- Recent item-level removals, spam markings, and approvals are also tracked in short-term history to build an accurate timeline.

### 2. Inspect on Demand

- Open the moderator action menu on any post or comment and select **QueueClue: Why filtered?**.
- QueueClue checks that you are a moderator of the subreddit, gathers stored evidence alongside a live moderation log scan, and looks up author context and correlated removal notices.

### 3. Review Summary

- A read-only modal displays the detected filtering source, removal category, timeline in your community time zone, mod notes, and author context.
- Close the modal to continue moderating from the same spot.

---

## Quick Setup

1. Add **QueueClue** to your subreddit from the Reddit App Directory.
2. Open your subreddit's **Needs Review** queue, open the moderator menu on a post or comment, and select **QueueClue: Why filtered?**.
3. Optional: Open **Mod Tools > Installed Apps > QueueClue** to enable or disable posts/comments, toggle author context and community history, set **Moderation Log Scan Depth** (`50` or `100`), or choose your **Community Time Zone**.

---

## Support

Need help, found a bug, or have a feature request? Post in [r/grantdb](https://www.reddit.com/r/grantdb) with the app name (`queueclue`), what you expected, what happened, and any error details or screenshots.

---

## Documentation

- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/queueclue/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/queueclue/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/queueclue/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/queueclue/PRIVACY.md)

*Built for Reddit's moderator community.*
