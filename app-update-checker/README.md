> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/app-update-checker)

# App Update Checker

> **Track installed Reddit apps and get archivable Modmail alerts when updates are released.**

App Update Checker monitors the Devvit apps installed in your subreddit against a public Reddit App Directory version manifest and sends a Modmail alert when an author publishes a new release. Run manual scans, sync your installed baselines, or reset the version cache directly from the subreddit or post moderator menu.

---

## At a Glance

- **Automatic App Discovery**: Detects installed Devvit apps from your subreddit's moderator bot list and any optional custom slugs configured in settings.
- **Silent Daily Audits**: Runs an automated check daily at 12:00 UTC and sends Modmail only when a new update is available.
- **Moderator Controls Menu**: Open **App Update Checker** from the subreddit header (`...`) or post menu to run a manual update check, lock in your current baselines, or reset the cached manifest.
- **Configurable Modmail Delivery**: Sends formatted update summaries to your **Modmail Inbox** (archivable, recommended), **Mod Discussions**, or **Mod Notifications**.
- **Unlisted Bot Visibility**: Optionally lists detected moderator bots that are not in the public directory as informational entries in manual reports.

---

## How It Works

### 1. Discover Installed Apps

- Scans your subreddit's moderator list for Devvit app accounts and merges any extra slugs listed in **Extra App Slugs to Track**.

### 2. Establish Your Baseline

- Update your apps in **Mod Tools > Installed Apps**, then open **App Update Checker** and choose **Sync All Apps as Updated** to record your current installed versions.

### 3. Check for Updates

- Runs automatically once per day at 12:00 UTC (or immediately on demand) by comparing your tracked apps against the public version manifest.

### 4. Deliver Modmail Alerts

- Sends a Modmail summary only when a newer version is published (or immediately after a manual scan), and records notified versions so the same release is not re-alerted.

---

## Quick Setup

1. Add **App Update Checker** to your subreddit from the Reddit App Directory.
2. Open **Mod Tools > Installed Apps** and update any outdated apps.
3. Open the subreddit menu (`...`), select **App Update Checker**, and run **Sync All Apps as Updated** to lock in your starting baseline.
4. Optional: Open **Mod Tools > Installed Apps > App Update Checker** to toggle daily checks, include unlisted bots in manual reports, add extra app slugs, or choose your Modmail delivery destination.

---

## Fetch Domains

- `raw.githubusercontent.com` — Used exclusively for read-only HTTPS GET requests to fetch the public Reddit App Directory version manifest (`latest_versions.json`), cached locally for 1 hour. No subreddit data, user data, or credentials are sent externally.

---

## Support

Need help, found a bug, or have a feature request? Post in [r/grantdb](https://www.reddit.com/r/grantdb) with the app name (`app-update-checker`), what you expected, what happened, and any error details or screenshots.

---

## Documentation

- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/app-update-checker/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/app-update-checker/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/app-update-checker/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/app-update-checker/PRIVACY.md)

*Built for Reddit's moderator community.*
