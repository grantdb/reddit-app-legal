> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/archive-all-mm)

# Archive All Modmail

> Clear large Modmail backlogs in the background with a single click.

Archive All Modmail clears overgrown subreddit Modmail folders without browser freezes or timeouts. Running paced background batches across your chosen queues, it archives thousands of old conversations while automatically skipping internal moderator discussions that Reddit restricts from archiving.

---

## At a Glance

- **One-Click Background Archiving**: Open **Archive All Modmail** from the subreddit or post menu (`...`) and select **Start Background Archive** — runs in the background so you can close your tab and keep moderating.
- **Configurable Target Queues**: Choose which of the 7 Modmail folders to archive (defaults to **New**, **In Progress**, **Join Requests**, **Notifications**, and **Appeals**; optionally include **Highlighted** or **Mod Discussions**) in **Mod Tools > Installed Apps > Archive All Modmail**.
- **Single-Session Protection & Rate-Limit Pacing**: Uses a session lock to prevent duplicate overlapping runs, fetches 100 conversations per page, archives in 10-item chunks with adaptive rate-limit backoff, and automatically chains follow-up background batches until your selected queues are clear.
- **Built-In Safety & Progress Tracking**: Automatically skips Reddit-restricted internal moderator discussions and lets you check live progress or final archived/skipped counts anytime via **Check Archive Status**.

---

## How It Works

### 1. Start from the Moderator Menu
- Open your subreddit or post menu (`...`), select **Archive All Modmail**, and choose **Start Background Archive**.

### 2. Lock the Session
- Acquires an active session lock so overlapping archive runs cannot collide on the same subreddit.

### 3. Archive in Paced Background Batches
- Queries each selected Modmail folder in 100-item pages and archives threads in throttled 10-item chunks, pausing briefly if Reddit rate limits occur and skipping restricted internal moderator discussions cleanly.
- Automatically schedules continuation batches for queues with more than 100 conversations.

### 4. Track Progress & Finish
- Records running and final archived/skipped counts for 7 days so moderators can open **Archive All Modmail > Check Archive Status** anytime.

---

## Quick Setup

1. Add **Archive All Modmail** to your subreddit from the Reddit App Directory.
2. Open **Mod Tools > Installed Apps > Archive All Modmail** to choose which Modmail queues to include.
3. Open the subreddit or post menu (`...`), select **Archive All Modmail**, and run **Start Background Archive** (use **Check Archive Status** anytime to view progress).

---

## Support

Need help, found a bug, or have a feature request? Post in [r/grantdb](https://www.reddit.com/r/grantdb) with the app name (`archive-all-mm`), what you expected, what happened, and any error details or screenshots.

---

## Documentation

- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/archive-all-mm/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/archive-all-mm/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/archive-all-mm/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/archive-all-mm/PRIVACY.md)

*Built for Reddit's moderator community.*
