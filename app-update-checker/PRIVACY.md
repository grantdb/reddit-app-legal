# Privacy Policy - App Update Checker

Last Updated: December 20, 2026

**Status: Retired / Sunset** — App Update Checker has been permanently discontinued.

## 1. Information Collected
As of the final retirement release (`v0.0.92`), App Update Checker does not collect, monitor, or store subreddit app inventories, posts, comments, or user activity. On upgrade, it reads the subreddit name once solely to deliver a one-time retirement notice to Modmail Inbox and checks moderator status if a moderator opens the retirement menu dialog.

## 2. External Requests (HTTP Fetch)
App Update Checker makes **zero external HTTP requests**. All external network permissions have been removed.

## 3. Storage & Deletion
On upgrade or via the **App Update Checker (Retired)** subreddit menu, the app automatically cancels all scheduled jobs and deletes legacy cached keys (`tracked_devvit_apps` and `latest_versions_cache`) from Reddit-provided Redis storage. A single timestamp sentinel (`retirement_notice_sent_v1`) prevents duplicate retirement notices and is deleted automatically when you uninstall the app via **Mod Tools > Installed Apps**.

## 4. Contact
For privacy questions or support, post in r/grantdb.
