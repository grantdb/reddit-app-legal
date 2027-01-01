> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/domain-guard)

# DomainGuard — Full User Guide

DomainGuard is a subreddit-scoped URL and domain moderation app for Reddit moderators. It provides a moderator-only dashboard to manage prioritized allowlist, required-link, and blocklist rules, test link matching safely before going live, coordinate cleanly with AutoModerator and other bots via a delayed post check, and automatically recheck held posts when authors edit their links.

---

## Overview

Moderators use DomainGuard to control which external domains are permitted or blocked in posts and comments without manually maintaining complex regexes or trapping authors who simply forgot a required link.

Core capabilities include:

- **Allowlist & Blocklist Rules**: Match exact domains or include subdomains across post URLs, text bodies, or both.
- **Required Link Enforcement**: Require submissions to include at least one link from approved domains (for example, `play.google.com` or `github.com`) while allowing secondary links (such as `youtube.com`) and exempting specific post flairs (such as `Discussion` or `Meta`).
- **Accurate URL Extraction**: Extracts explicit URLs (`http://`, `https://`, `www.`) and bare web domains without misreading URL query parameters, paths, image filenames, emails, or Android package IDs (such as `https://play.google.com/store/apps/details?id=tv.example.app`).
- **Auto-Recheck & Clean Recovery**: Tracks filtered or silently temp-removed posts so authors have a grace period to edit their post, then automatically approves or routes cleaned posts for moderator review.
- **Moderator Approval Protection**: Learns approved domains when a moderator approves a post so routine edits do not re-filter it unless brand-new unapproved domains are added.

---

## Quick Setup

1. Install **DomainGuard** to your subreddit from the Reddit App Directory (requires moderator permissions).
2. Open your subreddit menu (`...`) and select **DomainGuard Dashboard**.
   - On first launch, DomainGuard creates a single locked, approved custom post titled **DomainGuard Control Center** for your subreddit and navigates you directly to it.
3. On the **Feed Card**, click **Open DomainGuard Dashboard** to enter Full View.
4. Go to the **Rules** tab and click **Add Rule** to configure your first rule in the 5-step Rule Editor.
5. Leave the app in **Test Mode (Log Only)** (enabled by default) or open the **Test** tab to run sample posts and comments against your rules.
6. Review your timing and recheck settings under **Settings**, then click **Switch to Live Mode** in the top header when you are ready to enforce live moderation.

---

## Dashboard Tabs

All views and API actions require moderator permissions on the current subreddit.

| Tab | What It Does |
|---|---|
| **Status** | Shows active mode (`Live Mode` or `Test Mode (Log Only)`), active rule counts, 24-hour match totals, held posts waiting for edit or review, post check timing, top matched domains (24h), last scheduled recheck summary, latest detections, and quick buttons (`Run Recheck Now`, `Add Rule`, `Test a Link`). |
| **Rules** | Lists all configured rules in priority order. Create, edit, or delete rules using the 5-step Rule Editor. |
| **Needs Review** | Lists submissions currently held via `Filter (Mod Queue)` or `Silent Temp Remove`, showing the matched domain or missing-link badge, remaining grace period, and manual buttons to **Recheck**, **Approve**, **Remove**, or **Recheck All Posts**. |
| **Test** | Built-in **Test Console** to simulate submissions or comments (with title, body text, optional post flair, author name, and regular-user vs. moderator toggle) and inspect extracted hostnames and matching rules without taking live actions. |
| **Activity Log** | Shows recent live and test-mode matches (up to 50 displayed from the last 500 recorded) with timestamp, user, matched rule, matched domain, executed action, and mode badge. |
| **Settings** | Controls Moderation Mode, Delayed Post Check, Auto-Recheck schedule, Clean-Post policy, lifecycle toggles, Filter Grace Period, Always-Allowed Exempt Domains, and JSON Rule Export/Import. |

---

## Creating and Configuring Rules

Open **Rules > Add Rule** (or edit an existing rule) to walk through the 5-step Rule Editor:

### Step 1: Identity
- **Rule Name**: Descriptive label shown in the dashboard, activity log, and notification templates.
- **Priority**: Integer evaluated in ascending order (`0` is highest priority). The first enabled rule that matches a post or comment wins.

### Step 2: Scoping
- **Content Scope**: `Submission`, `Comment`, or `Both`.
- **Link Source**:
  - `Anywhere` (`any`): Scans both the submission URL and title/body text.
  - `Post URL Only` (`post_url`): Scans only the primary link URL on submissions *(unavailable for `Comment` or `Both` scopes)*.
  - `Text Bodies Only` (`body_links`): Scans title and body/comment text while ignoring the primary submission URL.

### Step 3: Domains
- **Rule Mode**:
  - **Blocklist**: Triggers when any extracted non-exempt domain matches the list.
  - **Allowlist**: Allows domains on the list and triggers when any extracted non-exempt domain is **not** on the list.
- **Domains**: Enter one domain per line (or comma-separated). Protocols (`https://`), `www.`, paths, ports, and leading `*.` are normalized automatically.
- **Include Subdomains** *(default: On)*: Uses strict dot-boundary matching so `sub.example.com` matches `example.com`, while lookalike hosts such as `badexample.com` do not.
- **Require at least one allowed link on submissions** *(Allowlist rules only, default: Off)*:
  - Enforced on submissions only (all post types, including link, text, image, video, and gallery posts). Comments are still checked for non-allowed links.
  - **Required Domains (Optional Override)**: Leave blank to accept any domain from the rule's allowlist, or specify a stricter subset (for example, require `play.google.com` or `github.com` while still allowing `youtube.com` in the main allowlist).
  - **Exempt Post Flairs (Optional)**: Case-insensitive post flair texts (such as `Discussion` or `Meta`) that skip the required-link check. Non-allowed links are still enforced on those posts.
  - **Missing-Link Reason & Comment Template (Optional)**: Custom reason and reply text used when a submission lacks a required link.
- **Max Risk Score (Optional, `0–100`)**: When set, the rule only applies if the author's computed risk score is strictly greater than this value. Risk score considers account age, subreddit karma, recent community mod notes, and recent posts in the subreddit (cached for 15 minutes). Leave blank to apply to all authors.

### Step 4: Action & Notifications
- **Moderation Actions**:
  - `None (Do Nothing)`: Pass through without acting.
  - `Log Only`: Record matches in the **Activity Log** without moderating.
  - `Report`: Report the post or comment with an attributed `DomainGuard` reason.
  - `Filter (Mod Queue)`: Hold in Reddit's **Needs Review** queue and track for edit rechecking (submissions).
  - `Silent Temp Remove`: Quietly remove the submission with a restricted-link ModNote and track it for edit rechecking so authors can fix the link during the grace period.
  - `Remove (Quiet)`: Permanently remove without tracking for edit recovery.
  - `Remove as Spam`: Remove and mark as spam *(automatically downgraded to `Filter` on previously approved items so approved posts are never marked as spam)*.
- **Action Reason**: Shown in moderation logs, removal notes (`<= 99` characters), and ModNotes (defaults to `Domain policy violation`).
- **Auto-Escalate to Modmail**: Optional strike count within a rolling 7-day window. When a user reaches the threshold, DomainGuard sends an archivable alert to your subreddit's **Modmail Inbox**.
- **Reply to Content**: Optionally posts a reply comment before removing/filtering. Supported placeholders:
  - `{{author}}` — Author username
  - `{{kind}}` — `post` or `comment`
  - `{{rule}}` — Rule name
  - `{{domain}}` — Matched domain (or `missing-required-link`)
  - `{{requiredDomains}}` — Preview of required domains (up to 4 listed)
- **Send Modmail Notice**: Optionally sends a subreddit Modmail conversation to the author. Automatically skipped for deleted, removed, or unavailable accounts.

### Viewable Queue Attribution & Safe Comment Links

- **Labeled Subreddit Removal Reasons**: On removals, DomainGuard lazily creates and caches concise subreddit Removal Reasons (`DomainGuard: Missing Link`, `DomainGuard: Restricted Link`, `DomainGuard: Link Policy`, `DomainGuard: Spam Link`, `DomainGuard: Needs Review`, `DomainGuard: Mod Removal`) so Reddit desktop and mobile show a clear label instead of a bare "Add removal reason" button, alongside a plain-English `DomainGuard:` mod note and a post-linked user ModNote.
- **Clean Action History on Grace-Period Expiry**: When a `Silent Temp Remove` post is already removed and its grace period expires without edits, DomainGuard skips issuing a second removal while updating the visible removal note to `Grace period expired` (preserving the specific Removal Reason category) and recording an expiry ModNote before untracking.
- **Automatic Domain-Ending Filter in Bot Comments & Author Modmail**: Every rendered reply comment and author Modmail notice automatically strips trailing TLD endings (such as `.com`, `.app`, `.link`, `.co.uk`, `.com.au`) from external domains and URLs so Reddit's site-wide URL filter does not auto-remove DomainGuard's own notices (while keeping `reddit.com` links intact and recording full hostnames in moderator-only logs and queues).

### Step 5: Review & Safety
- **Dry Run Mode**: Test an individual rule in log-only mode even while the rest of the app is in **Live Mode**.
- **Moderators Exempt** *(default: On)*: Skips enforcement on content submitted by subreddit moderators.

---

## Global Settings Reference

Open **DomainGuard Dashboard > Settings** to configure subreddit-wide behavior:

| Setting | Default | Range / Options | Description |
|---|---|---|---|
| **Moderation Mode** | `Test Mode (Log Only)` | `Test Mode (Log Only)` / `Live Mode` | In Test Mode, matches are logged and up to 10 throttled Modmail Inbox previews per hour are sent without moderating user content. |
| **Delayed Post Check** | `0s` (Immediate) | `0–300` seconds (`Off`, `15s`, `30s`, `60s`, `120s`) | Waits before checking new submissions so AutoModerator and companion bots run first. Skips posts already removed, spammed, author-deleted, admin-removed, or approved during the delay. |
| **Automated Re-Check on Edit & Schedule** | `Enabled` | `Enabled` / `Disabled` | Tracks submissions held by `Filter` or `Silent Temp Remove` and rechecks them immediately on edit and on the recurring schedule. |
| **Time Between Checks** | `15 Minutes` | `5–55` minutes or `1–24` hours | Controls how often the scheduled background sweep re-evaluates tracked posts and expires overdue items. |
| **When Author Removes Restricted Link** | `Auto-Approve` | `Auto-Approve`, `Send to Review Queue`, `ModNote & Queue Only` | Action taken once a held post passes all rules after being edited. |
| **Review Queue Reason & ModNote Text** | `Restricted link removed - needs review` | Custom text | Used when the clean-recheck policy is `Send to Review Queue` or `ModNote & Queue Only`. |
| **Filter Grace Period** | `1 Day (24h)` | `1–48` hours (`2h`, `4h`, `6h`, `12h`, `1d`, `2d`) | How long authors have to edit a held post before it expires. |
| **Add ModNote on Initial Action** | `On` | `On` / `Off` | Adds a user ModNote documenting the restricted link or policy violation. |
| **Clean Up Bot Comment on Recheck** | `On` | `On` / `Off` | Deletes DomainGuard's notification comment once the post becomes clean or is approved. |
| **Unlock Post on Clean Recheck** | `On` | `On` / `Off` | Unlocks the post automatically if it was locked when cleaned or approved. |
| **Auto-Remove After Grace Period** | `On` | `On` / `Off` | Permanently removes unedited posts when the grace period expires; turn Off to untrack without removing. |
| **Always-Allowed Exempt Domains** | Reddit media & links | One domain per line | Domains skipped during evaluation (`reddit.com`, `redd.it`, `i.redd.it`, `v.redd.it`, `preview.redd.it`, `packaged-media.redd.it`). |
| **Export / Import Config** | — | JSON array of rules | Copy all rules as JSON to your clipboard or paste an exported JSON backup to restore or share rules. |

---

## How Domain Extraction Works

DomainGuard uses a two-stage extractor designed to catch both explicit links and bare domain mentions without creating false positives:

1. **Explicit URLs (`http://`, `https://`, `www.`)**: Parsed first with the standard URL parser so only the actual hostname (for example, `play.google.com` or `github.com`) is extracted. Parsed URLs are removed from the text before the second stage runs, so query parameters, URL paths, and fragments are never re-scanned as extra domains.
2. **Bare Web Domains**: Remaining plain text is checked for standalone web domains (such as `discord.com` or `play.google.com/store/apps/details?id=...`) with strict token boundary checks:
   - Bare URL tails (`/path?query#hash`) are consumed so query parameters like `?id=tv.example.app` are ignored.
   - Email addresses (`user@example.com`), file names (`image.png`, `config.json`, `archive.zip`), version numbers (`1.0.123`), IP-like numeric strings, and Android/Java reverse-DNS package IDs (`com.example.app`, `com.example_m.app`, `org.example.tools.pro`) are rejected in allowlist matching.
   - Real standalone `.app` or other web links (such as `https://example.app` or bare `example.app` in body text) continue to be detected accurately.

---

## Practical Examples

### Example 1: App Showcase Allowlist + Required Store Link
- **Rule Mode**: `Allowlist`
- **Scope / Source**: `Both` / `Anywhere`
- **Allowed Domains**: `play.google.com`, `github.com`, `f-droid.org`, `youtube.com`, `youtu.be`
- **Require at least one allowed link**: Enabled
- **Required Domains**: `play.google.com`, `github.com`, `f-droid.org`
- **Exempt Post Flairs**: `Discussion`, `Question`, `Meta`
- **Action**: `Silent Temp Remove` with a friendly comment telling the author to remove unapproved links or add a store/repo link within the grace period.
- **Result**:
  - A post linking `https://play.google.com/store/apps/details?id=tv.example.app` and a YouTube demo passes cleanly.
  - A screenshot post with only a YouTube link is temp-removed with the missing-required-link notice and auto-approved (or sent to **Needs Review**) as soon as the author edits in a Play Store or GitHub link.
  - A post with `Discussion` flair and no links passes cleanly, while a comment containing an unapproved domain is still caught.

### Example 2: Coordinating with AutoModerator
- Set **Delayed Post Check** to `30s` or `60s` in **Settings**.
- AutoModerator rules run immediately on new posts. If AutoModerator already removes or filters a post during the delay, DomainGuard skips it cleanly so authors do not receive duplicate removal comments.

---

## Moderator Approval Protection & Edit Delta Checks

- When a human moderator approves a post on Reddit (or via the dashboard **Needs Review** tab), DomainGuard removes it from tracking, deletes its warning comment, unlocks it if needed, and records a **30-day approved-domain baseline**.
- If the author later edits that approved post without adding any new unapproved domains, DomainGuard skips re-filtering it.
- If the author edits in a **new** unapproved domain (bait-and-switch edit), DomainGuard evaluates only the newly added domain and downgrades any `Remove as Spam` action to `Filter (Mod Queue)` so approved posts are never marked as spam.
- Posts protected by Reddit admin takedowns (`anti_evil_ops`, `community_ops`, `content_takedown`, `copyright_takedown`) are detected and skipped cleanly without commenting or modifying state.

---

## Troubleshooting

- **My test post as a moderator was not caught**: By default, rules have **Moderators Exempt** turned on. Either test using the **Test** tab (with **Regular User** selected) or temporarily turn off **Moderators Exempt** on a rule in **Test Mode (Log Only)**.
- **DomainGuard is logging matches but not removing posts**: Confirm the top header shows **Live Mode** (not **Test Mode**) and that the rule's own **Dry Run Mode** toggle in Step 5 is turned off.
- **A Play Store or GitHub link was flagged unexpectedly**: Paste the exact post text into the **Test** tab to see the exact **Extracted Hosts** list and verify whether the domain is listed in your allowlist or **Always-Allowed Exempt Domains**.
- **Posts are not rechecking automatically**: Open **Settings** and confirm **Automated Re-Check on Edit & Schedule** is enabled, check the **Last Scheduled Recheck** card on the **Status** tab, or click **Run Recheck Now** / **Recheck All Posts** to run an immediate sweep.
- **Need additional help**: Post in **[r/grantdb](https://www.reddit.com/r/grantdb)** with the app name (`domain-guard`), what you expected, what happened, and any error details or screenshots.

---

## Privacy & Data Retention

- All configuration and operational state is stored strictly in Reddit's subreddit-scoped Devvit Redis storage with zero external HTTP calls or third-party databases.
- Activity logs and tracked held posts are each capped at 500 entries; deleted posts are automatically untracked on `onPostDelete`.
- Approved-domain baselines and last-recheck summaries expire after 30 days; deduplication markers expire after 1 hour; risk-score caches expire after 15 minutes; moderator caches expire after 5 minutes; repeat-strike counters expire after 7 days.
