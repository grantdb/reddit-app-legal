> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/piracy-guard)

# Piracy Guard

> **Configurable piracy-content moderation filters that flag likely violations for human review.**

Piracy Guard helps moderators catch potentially piracy-related posts and comments using deterministic keyword, phrase, regex, and domain rules. Built around human-review safety, it reports or filters matching submissions into your moderation queue without ever deleting content, banning users, or messaging authors automatically.

---

## At a Glance

- **Moderator Control Center**: Manage enforcement mode (**Report Only**, **Filter to Mod Queue**, **Test Mode (Log Only)**), minimum confidence, scan scope, allowlists, category and rule overrides, custom rules, and a dry-run **Test Console** directly inside Reddit.
- **18 Built-In Presets + Custom Rules**: Covers Software, Games, Streaming & Media, Ebooks & Courses, Accounts & Credentials, and Requests & Sourcing, plus up to 50 subreddit-specific keyword, phrase, regex, or domain rules.
- **Operational Safeguards**: Includes Safe Mode (dry run), Panic Disable, automatic circuit breaker on API failures, optimistic concurrency checks, and 20-revision rollback history.
- **Review-First & Zero PII**: Never deletes posts, bans accounts, or sends DMs/Modmail. Telemetry stores zero usernames or post bodies and expires automatically after 30 days.

---

## How It Works

### 1. Evaluate New Submissions

- Newly submitted posts and comments are checked asynchronously with idempotency locking to prevent duplicate actions.
- Allowlisted domains, allowlisted users, and disabled scan scopes (titles, bodies, URLs) are skipped before rules run.

### 2. Match Presets & Custom Rules

- Normalized text and links are tested against 18 built-in presets across 6 piracy categories plus your custom rules.
- Each match receives a confidence rating (**Low**, **Medium**, **High**) compared against your configured minimum confidence threshold.

### 3. Route for Moderator Review

- Matching items are reported to your queue, filtered into **Needs Review**, or logged only based on your Control Center settings.
- Safe Mode, low-confidence matches, and tripped circuit-breaker states clamp actions to log-only without altering Reddit content.

### 4. Inspect, Tune & Roll Back

- Use **Piracy Guard: Rule details** on any post or comment to inspect matched rules, or **Piracy Guard: Mark false positive** to log false-positive feedback.
- Review 24-hour, 7-day, and 30-day rule health metrics, export or import JSON configs with diff previews, and restore any of the last 20 revisions.

---

## Quick Setup

1. Add **Piracy Guard** to your subreddit from the Reddit App Directory.
2. Open your subreddit menu (`...`) and select **Piracy Guard: Dashboard** to open the Control Center.
3. Choose your Enforcement Mode, Minimum Confidence, and categories in **Configuration** and **Preset Rules**, then test sample text in the **Test Console**.

---

## Support

Need help, found a bug, or have a feature request? Post in [r/grantdb](https://www.reddit.com/r/grantdb) with the app name (`piracy-guard`), what you expected, what happened, and any error details or screenshots.

---

## Documentation

- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/piracy-guard/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/piracy-guard/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/piracy-guard/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/piracy-guard/PRIVACY.md)

*Built for Reddit's moderator community.*
