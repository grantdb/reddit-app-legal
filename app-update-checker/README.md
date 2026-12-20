> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/app-update-checker)

# App Update Checker

> **Lifecycle Status: Sunset / Archived** — App Update Checker has been permanently retired. Please uninstall it from **Mod Tools > Installed Apps**.

App Update Checker has been discontinued and archived. This final sunset release removes all external network permissions, cancels scheduled daily checks, clears cached subreddit tracking data from Redis, and notifies installed communities so moderators can cleanly uninstall the app.

---

## At a Glance

- **Permanently Retired**: Standalone development, maintenance, and version tracking have concluded.
- **Zero External Network Access**: All HTTP fetch permissions and external manifest lookups have been removed.
- **Automatic Cleanup on Upgrade**: Cancels any active daily scheduler jobs and clears legacy Redis cache entries automatically.
- **Clean Moderator Handoff**: Delivers a one-time archivable Modmail Inbox notice and provides a subreddit menu cleanup option prior to uninstalling.

---

## How It Works

### 1. Cancel Scheduled Jobs

- On upgrade (or if a legacy job runs), the app cancels any remaining `daily_app_update_check` scheduler jobs registered for the subreddit.

### 2. Clear Stored Cache

- Deletes legacy `tracked_devvit_apps` and `latest_versions_cache` entries from Reddit-provided Redis storage.

### 3. Deliver One-Time Retirement Notice

- Sends a single archivable Modmail Inbox message letting moderators know the app is retired and how to uninstall it.

### 4. Uninstall via Mod Tools

- Moderators can optionally trigger cleanup via **Subreddit Menu (...) > App Update Checker (Retired)** and then uninstall the app from **Mod Tools > Installed Apps > App Update Checker**.

---

## Uninstall

1. Open **Mod Tools > Installed Apps** in your subreddit.
2. Select **App Update Checker**.
3. Click **Uninstall**.

---

## Support

Need help or have questions about the retirement? Post in [r/grantdb](https://www.reddit.com/r/grantdb) with the app name (`app-update-checker`).

---

## Documentation

- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/app-update-checker/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/app-update-checker/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/app-update-checker/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/app-update-checker/PRIVACY.md)

*Built for Reddit's moderator community.*
