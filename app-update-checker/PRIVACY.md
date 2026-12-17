# Privacy Policy - App Update Checker

Last Updated: December 17, 2026

## 1. Information Collected
App Update Checker reads only the information required to track installed Devvit apps in your subreddit:
- Your subreddit's moderator list (specifically to identify Devvit app/bot accounts) and subreddit ID/name.
- App slugs and optional version baselines configured in **Mod Tools > Installed Apps > App Update Checker**.

App Update Checker does not read or store posts, comments, private messages, or regular user activity.

## 2. External Requests (HTTP Fetch)
App Update Checker makes read-only HTTPS GET requests to `raw.githubusercontent.com` to fetch a public JSON manifest of Reddit App Directory versions (`latest_versions.json`). No subreddit names, user data, moderator lists, or credentials are sent in any external request.

## 3. Storage & Security
Tracked app slugs, baseline versions, notification state, and a 1-hour cache of the public version manifest are stored exclusively inside Reddit-provided Redis storage for your subreddit. No data is exported, shared, or sold to third parties.

## 4. Data Retention & Deletion
Cached version manifest data expires automatically after 1 hour. Moderators can clear all tracked app and cache entries at any time using **Reset App Cache** in the **App Update Checker** menu, or by uninstalling the app.

## 5. Updates to Policy
This policy may be updated periodically to reflect application enhancements.

## 6. Contact
For privacy questions or support, post in r/grantdb.
