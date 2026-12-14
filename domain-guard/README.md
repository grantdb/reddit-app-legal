> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/domain-guard)

# DomainGuard

> **High-precision URL and domain moderation engine with rule-based filtering, post-edit auto-recheck, and moderator queue protection.**

DomainGuard inspects links and domain mentions across submissions and comments, enforces allowlist or blocklist policies with Test Mode (Log Only) simulation support, supports an optional delayed post check so AutoModerator and other bots run first, and tracks held posts for automatic re-approval when authors remove restricted URLs.

---

## At a Glance

- **Allowlist, Required Link & Blocklist Rule Engine**: Match domains across post URLs, body links, or both with subdomain controls, risk-score thresholds, moderator exemptions, and optional **Required Link** enforcement on allowlist rules (requiring at least one approved/store link on submissions while blocking non-whitelisted links on both posts and comments, with optional post-flair exemptions).
- **Auto-Recheck & Clean Auto-Approval**: Track filtered submissions and automatically re-evaluate on post edits or scheduled rechecks, approving and unlocking clean posts while permanently protecting approved items from being marked as spam.
- **Dashboard & Test Mode (Log Only)**: Manage rules, inspect activity logs, view live check timing and recheck health on the Status Overview, test payloads in the Test Console, and simulate actions safely via throttled Modmail alerts before switching to Live Mode.
- **Delayed Post Check & Bot Compatibility**: Optionally wait 15–300 seconds before checking new posts so AutoModerator and companion bots run first; posts already removed or approved during the delay are skipped cleanly.
- **Idempotent & Moderator-Safe**: Deduplicates concurrent create/submit triggers and tracks moderator approvals in Redis so approved posts are never re-filtered or marked as spam.

---

## How It Works: The 4-Step Operational Pipeline

### 01 · Configure Rules & Mode

> **Launch the DomainGuard Dashboard**
> - Moderators open **DomainGuard Dashboard** from the subreddit menu (`...`) to create prioritized allowlist or blocklist rules.
> - Start in **Test Mode (Log Only)** to log matches and send throttled Modmail previews, or switch to **Live Mode** for active moderation.
> - Optionally configure a **Delayed Post Check** (0–300 seconds) in Settings so AutoModerator and other bots run first on new submissions.

---

### 02 · Inspect Submissions & Comments

> **Tiered Domain Extraction, Optional Pre-Check Delay & Delta Baseline**
> - On `onPostCreate`, `onPostSubmit`, `onCommentCreate`, and `onCommentSubmit`, DomainGuard extracts explicit URLs and naked domains while skipping exempt domains.
> - When a post check delay is enabled, new submissions are queued via a one-shot scheduler job and re-fetched after the delay; if AutoModerator or another bot already removed or approved the post, DomainGuard skips it cleanly.
> - Previously approved items use a stored domain baseline so edits are only checked against newly introduced domains, and approved posts are never marked as spam.

---

### 03 · Enforce & Track Filtered Posts

> **Filter, Silent Temp Remove & Queue for Auto-Recheck**
> - Matching items execute the configured rule action (`filter`, `temp_remove`, `remove`, `spam`, `report`, or `log`), optionally post a removal notice, and record a ModNote.
> - `filter` and `temp_remove` (Silent Temp Remove) submissions are queued in the Control Center with a configurable grace period for author edits.

---

### 04 · Auto-Recheck & Moderator Review

> **Clean Recovery, Needs Review Routing & Permanent Spam Protection**
> - When an author edits a filtered or temp-removed post to remove the restricted URL (`onPostUpdate` or scheduled recheck), DomainGuard applies your configured clean-recheck policy: route to Reddit's Needs Review queue as `"Restricted link removed - needs review"` with a ModNote, flag in the Dashboard Needs Review tab only, or auto-approve.
> - Unedited submissions that still contain restricted links after the grace period expires are automatically removed with an attributed removal note and untracked.
> - Manual approvals via Reddit or the Dashboard immediately clear the queue entry and protect the post against future spam marking.

---

## Quick Setup

1. **Install**: Add **DomainGuard** to your subreddit via the Reddit Developer portal.
2. **Open Dashboard**: From your subreddit menu (`...`), select **DomainGuard Dashboard** and add your allowlist/blocklist rules.
3. **Verify & Go Live**: Test rules in the built-in Test Console or Test Mode (Log Only), optionally set a post check delay if you run AutoModerator or companion bots, then switch to **Live Mode**.

---

## Support

> **Need help, found a bug, or have a feature request?**
> Post in **[https://www.reddit.com/r/grantdb](https://www.reddit.com/r/grantdb)** with the app name (`domain-guard`), what you expected, what happened, and any error text or screenshots.
>
> - **Full User Guide**: [https://www.reddit.com/r/grantdb/wiki/domain-guard/](https://www.reddit.com/r/grantdb/wiki/domain-guard/)
> - **Technical Reference & Settings Spec**: [https://www.reddit.com/r/grantdb/wiki/index/all-apps/domain-guard/](https://www.reddit.com/r/grantdb/wiki/index/all-apps/domain-guard/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/domain-guard/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/domain-guard/PRIVACY.md)

---
*Built for Reddit's moderator community. Part of the GuardHub family.*
