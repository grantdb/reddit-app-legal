> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/suspended-remove)

# Suspended Remove

> Clean mod queue backlogs from suspended and shadowbanned accounts automatically.

Suspended Remove clears content left behind by suspended, deleted, or shadowbanned accounts. With a configurable multi-stage verification window, customizable waiting actions (Filter & Hide, Filter & Keep Public, or Temp Remove), and automatic recovery for restored accounts, it keeps your queues clean without risking false removals.

---

## At a Glance

- **Multi-Stage Verification**: Holds suspected items across configurable hourly (`1h`, `4h`, `12h`) or daily (`1d`–`4d`) rechecks before taking final action, with a 14-day retention cap.
- **Three Waiting-Period Modes**: Choose between **Filter & Hide** (moves to Needs Review), **Filter & Keep Public** (tracks in Needs Review while keeping public), or **Temp Remove** (moves to Removed while checks run).
- **Automatic Account Recovery**: Restores and approves items held only by Suspended Remove if an account becomes accessible again, while leaving prior-filtered items' original reasons intact and never touching Reddit admin/legal takedowns.
- **Background Queue Scanning & Opt-In Live Checks**: Continuously scans your modqueue and spam queue every 5 minutes (with self-healing scheduler checks), with optional live checks on new posts and comments (both start OFF by default).
- **Waiting Queue & On-Demand Scan Menu**: Open **Suspended Remove: Waiting Queue & Scan** from the subreddit menu (`...`) to inspect items currently waiting for recheck (stage, check progress, and time remaining) or trigger an immediate scan.
- **Historical Post Cleanup**: Optionally searches past subreddit posts to remove (and optionally lock) older submissions from confirmed suspended authors.
- **Source-Aware Queue Removal Reasons & Mod Notes**: Creates concise source-aware Removal Reasons in **Mod Tools > Saved Responses > Removal Reasons** (such as `Suspended Remove (Spam)` or `Suspended Remove (AutoMod)` — roughly 4–6 entries created lazily only for sources encountered) so Removed Queue cards clearly display both Suspended Remove and the original source, alongside customizable mod notes and optional post/comment locking or removal comments.

---

## How It Works

### 1. Scan Queues & Optional New Submissions
- Scans posts and comments in your subreddit's modqueue and spam queue on a background schedule.
- When enabled in settings, also checks newly submitted posts or comments immediately on submit.

### 2. Verify Author Accessibility
- Checks whether each author's Reddit profile is accessible, distinguishing between suspended/shadowbanned accounts and temporary network errors.

### 3. Hold During the Verification Window
- When multiple confirmation checks are enabled, applies your chosen waiting action (**Filter & Hide**, **Filter & Keep Public**, or **Temp Remove**) and optionally attaches a `[WAITING]` mod note so teammates know the item is already being tracked.

### 4. Enforce, Clean Up, or Recover
- If the account remains inaccessible after all required checks, runs your configured final action along with optional removal reason comment, independent post/comment locking, and historical post cleanup (preserving `[Orig: ...]` attribution for items originally filtered by Reddit, AutoModerator, or another moderator/app).
- If the account recovers, items held solely by Suspended Remove are automatically approved (or returned to Needs Review with `[CHECK COMPLETE] Ready for Review` if auto-approve is off).

---

## Quick Setup

1. Add **Suspended Remove** to your subreddit from the Reddit App Directory.
2. Open **Mod Tools > Installed Apps > Suspended Remove**.
3. Choose your preferred waiting mode (**Filter & Hide** recommended), recheck interval, and optional historical cleanup or locking settings, then save — background scanning starts automatically.

---

## Support

Need help, found a bug, or have a feature request? Post in [r/grantdb](https://www.reddit.com/r/grantdb) with the app name (`suspended-remove`), what you expected, what happened, and any error details or screenshots.

---

## Documentation

- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/suspended-remove/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/suspended-remove/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/suspended-remove/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/suspended-remove/PRIVACY.md)

*Built for Reddit's moderator community.*
