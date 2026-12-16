> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/domain-guard)

# DomainGuard
> **URL and domain moderation with allowlist/blocklist rules, Test Mode, delayed post checks, and automatic post-edit rechecking.**

DomainGuard inspects links and domain mentions across posts and comments, enforces allowlist or blocklist policies with **Test Mode (Log Only)** simulation, supports an optional delayed post check so AutoModerator and companion bots run first, and tracks held posts so they can be routed for review or auto-approved when authors remove restricted links.

---

## At a Glance
- **Allowlist, Required Link & Blocklist Rules**: Match domains across post URLs, body links, or both with subdomain controls, risk-score thresholds, moderator exemptions, and optional **Required Link** enforcement on allowlist rules (requiring at least one approved link on submissions while blocking non-whitelisted links on posts and comments, with optional post-flair exemptions).
- **Auto-Recheck & Clean Recovery**: Tracks filtered or temp-removed posts and re-evaluates them automatically on post edits or scheduled rechecks, routing clean posts to Needs Review or auto-approving them while protecting approved posts from being marked as spam.
- **DomainGuard Dashboard & Test Mode (Log Only)**: Manage rules, inspect activity logs, view check timing and recheck health, test sample links in the Test Console, and preview matches safely in Test Mode before switching to Live Mode.
- **Delayed Post Check & Bot Compatibility**: Optionally wait 15–300 seconds before checking new posts so AutoModerator and companion bots run first; posts already removed or approved during the delay are skipped cleanly.
- **Moderator-Safe**: Tracks moderator approvals so approved posts are never re-filtered or marked as spam, and only checks newly added domains on later edits.

---

## How It Works
### 1. Configure Rules & Mode
- Open **DomainGuard Dashboard** from your subreddit menu (`...`) to create prioritized allowlist or blocklist rules.
- Start in **Test Mode (Log Only)** to log matches and send throttled Modmail previews, or switch to **Live Mode** for active moderation.
- Optionally set a **Delayed Post Check** (0–300 seconds) in the dashboard Settings tab so AutoModerator and other bots run first on new posts.

### 2. Inspect Posts & Comments
- When posts or comments are submitted, DomainGuard extracts explicit URLs and bare web domains while skipping exempt domains.
- Previously approved items use a stored domain baseline so later edits are only checked against newly added domains.

### 3. Enforce & Track Held Posts
- Matching items run the rule's configured action (`filter`, `temp_remove`, `remove`, `spam`, `report`, or `log`), optionally post a removal notice or subreddit Modmail notice, and attach a ModNote.
- `filter` and `temp_remove` posts are tracked in the dashboard with a configurable grace period for author edits.

### 4. Auto-Recheck & Moderator Review
- When an author edits a held post to fix the links, DomainGuard applies your configured clean-recheck policy: route to Reddit's Needs Review queue as `"Restricted link removed - needs review"`, flag in the dashboard Needs Review tab only, or auto-approve.
- Unedited posts that still violate rules after the grace period expires are automatically removed with an attributed removal note.

---

## Quick Setup
1. Add **DomainGuard** to your subreddit from the Reddit App Directory.
2. Open your subreddit menu (`...`) and select **DomainGuard Dashboard** to create your allowlist or blocklist rules and adjust settings.
3. Test your rules in the built-in **Test Console** or **Test Mode (Log Only)**, then switch to **Live Mode**.

---

## Support
Need help, found a bug, or have a feature request? Post in **[r/grantdb](https://www.reddit.com/r/grantdb)** with the app name (`domain-guard`), what you expected, what happened, and any error details or screenshots.

---

## Documentation
- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/domain-guard/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/domain-guard/)

---

## Legal
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/domain-guard/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/domain-guard/PRIVACY.md)

*Built for Reddit's moderator community.*
