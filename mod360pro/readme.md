> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/mod360pro)

# mod360pro

> **The all-in-one Reddit moderation control center. Sub-10ms spam gates, deep multi-rule content evaluation, timed held posts, and off-site Modmail/JSON backups in a single unified engine.**

mod360pro replaces fragmented moderation bots and competing sticky comments with one coherent, high-speed moderation pipeline. Manage keyword filters, domain policies, sliding-window rate limits, user verification tiers, reputation scoring, and disaster backups from a single native dashboard.


---

## At a Glance

- **Subreddit Setup & Readiness Audit**: Automated 8-section inspection of community settings, rules, AutoMod baseline, flairs, mod team redundancy, and wiki permissions with 0–100 foundation scoring, persistent Redis checklists, and direct 1-click Mod Tool launchers.
- **Intelligent Standalone Deconfliction**: Automatically isolates and displays only active bot conflicts (from 20+ recognized GrantDB Apps) and duplicate AutoMod rules with 1-click safe deconfliction to Test Mode (Log Only).
- **Contextual In-App Help & Deep Linking**: Contextual help buttons on every setting and tab deep-linking directly into relevant articles with a dedicated back button returning moderators to their exact setting and scroll position.
- **AutoMod Migration Advisor & Read-Only Backup Vault**: Analyzes AutoModerator YAML rules for Reddit Mod Tools Automations recipes (with 1-click token copy) or high-speed mod360pro native rules, alongside a read-only AutoMod snapshot archive.
- **Sub-10ms Pre-AutoMod Gate**: Intercepts rapid-fire submission floods and duplicate content hashes on `onPostSubmit` via atomic Redis before content enters the community.
- **Deep Multi-Rule Content Engine**: Evaluates author status (suspended/shadowbanned accounts), domain policies, keyword regexes, title format rules, local AI image/text forensics, and topic guides across `onPostCreate`, `onPostUpdate`, `onCommentSubmit`, and `onCommentCreate`.
- **Held Posts & Timed Holds**: Holds borderline posts in a temporary review queue (15m–48h) with automated expiration timers and 1-click mod release.
- **Single Consolidated Sticky Notice**: Groups all rule violations into exactly one clean markdown notice. Zero bot comment clutter.
- **0–100 User Trust Score**: Instant trust score computed from account age, karma ratio, verified email, and domain history.
- **In-Feed Mod Quick Actions**: Instant context menu tools (`mod360pro: Check Reputation` and `mod360pro: Sticky Notice`) on posts and comments without cluttering native moderator menus.
- **Queue & Tools Add-Ons**: Opt-in Needs Review Inspector, Team Dispatch atomic claim locks, batch Modmail Inbox Cleanup, Queue Health SLA alerts, and Spam Rescue for 1-click restoration of Reddit spam-filter false positives.
- **Backups, Export/Import & Version History**: 1-click archivable Modmail Inbox snapshots, downloadable JSON backups, sanitized shareable templates, and 1-click rollback across your last 10 saves.

## How It Works: The 5-Step Operational Pipeline

### 01 · Fast-Gate Interception (`onPostSubmit`)

> **Sub-10ms atomic Redis gate**
> - Incoming submissions pass through an atomic Redis gate in single-digit milliseconds.
> - Blocks duplicate cross-posts and rapid-fire flood bursts without external API round-trips.

---

### 02 · Deep Content Inspection (`onPostCreate`)

> **Unified multi-rule evaluation**
> - Surviving posts undergo modular inspection across author status (suspended / shadowbanned accounts), keyword regex lists, domain rules, title compliance, and verification tiers.

---

### 03 · Held Posts or Verdict

> **Atomic enforcement with timed holding**
> - Clear violations trigger immediate removal with concurrency locks (`SET NX`) and plain-English `Mod360 Pro:` removal notes.
> - Borderline posts enter the timed Held Posts queue awaiting manual review or auto-expiry.

---

### 04 · Single-Notice Dispatch

> **Zero bot comment clutter**
> - Violations are assembled into a single formatted sticky comment detailing exact community guidelines violated and appeal steps.

---

### 05 · Spam Rescue & Lifecycle Sync

> **False-positive recovery & quota accuracy**
> - Clean posts caught by Reddit's own spam filter are surfaced in Spam Rescue for 1-click restoration, while `onModAction`, `onPostUpdate`, and `onPostDelete` keep quotas and held items synchronized.

---

## Execution Pipeline & Action Matrix

| Pipeline Stage | Event Trigger | Evaluation Scope | Standard Latency | Default Action |
| :--- | :--- | :--- | :--- | :--- |
| **Stage 1: Pre-Filter** | `onPostSubmit` | Duplicate content hashes, sliding-window frequency & burst limits | `< 8ms` (Redis-only) | Immediate Reject & Filter |
| **Stage 2: Deep Evaluation** | `onPostCreate` | Suspended / shadowbanned users, domain policies, regex keywords, title format | `< 35ms` | Atomic Removal & Lock |
| **Stage 3: Held Posts** | Post Evaluation | Marginal domains, new user threshold edge-cases, flagged link shorteners | Instant State Transition | Hold with Countdown Timer |
| **Stage 4: Topic Guide Match** | Clean Submissions | Community FAQ keywords, guide tags, resource suggestions | Non-blocking | Suggest Resource Wiki |
| **Stage 5: Notice & Audit** | Violations Detected | Markdown notification consolidation, rescue log capture, atomic lock | Synchronous | Single Sticky Notice |

---

## Core Features

### High-Speed Spam & Flood Protection

- **Sliding-Window Frequency Limiter**: Configurable post-per-minute counters that clamp burst submissions and coordinated spam floods.
- **Duplicate Content Fingerprinting**: Per-subreddit hash caching that catches identical link and text spam across multiple accounts.
- **Suspended & Shadowban Filter**: Real-time user API check identifying deleted or suspended accounts before they clutter the moderation queue.

### Deep Content Policies

- **Domain & URL Shortener Engine**: Native detection for link shorteners, tracking parameters, chat links, and blacklisted domains.
- **Multi-Group Keyword & Regex Engine**: Case-insensitive matching, word boundaries, and customizable match thresholds with built-in test simulators.
- **Author Verification Tiers**: Restrict posting privileges based on verified email requirements, subreddit flair templates, or minimum karma milestones.

### Timed Held Posts Queue

- **Configurable Countdown Windows**: Hold flagged items for 15m, 30m, 1h, 2h, 4h, 8h, 24h, or 48h.
- **Auto-Expiration Handling**: Unreviewed held items automatically expire to permanent removal once the timer concludes.
- **1-Click Mod Release**: Release and approve held items directly from the mod dashboard.

### In-Feed Moderator Tools & Reputation Score

- **0–100 Community Safety Score**: Calculated from author age, karma ratios, email verification, and community post history.
- **Native Post & Comment Menu Actions**:
  - `mod360pro: Check Reputation`: Displays comprehensive trust breakdown and account signals on posts and comments.
  - `mod360pro: Sticky Notice`: Posts and pins a pre-configured sticky notice (with optional expiry timer) or removes an active sticky on a submission.

### Backups, Templates & Disaster Recovery

- **Archivable Modmail Inbox Backups**: Export complete multi-part JSON configuration snapshots directly to your Subreddit Modmail Inbox for off-site recovery and permanent archival.
- **Portable JSON Export & Import**: Download or copy exact full backups for cloning across subreddits, or export sanitized shareable templates with Replace or Merge import preview.
- **Zero-Risk Test Mode (Log Only)**: Run new rules in passive Test Mode with activity logging before switching them to active Live Mode.

---

## Quick Setup (60 Seconds)

1. **Install**: Add **mod360pro** to your subreddit from the Reddit App Directory.
2. **Open Control Center**: Navigate to **Mod Tools > mod360pro: Control Center**.
3. **Verify Settings in Test Mode (Log Only)**: Test rules and run simulations using the in-dashboard safe rule testers.
4. **Switch to Live Mode**: Toggle operational status to **Live** in the Overview tab.

---

## Dashboard Specifications

| Control Domain | Core Functions | Direct Moderator Action |
| :--- | :--- | :--- |
| **Overview** | Live/Test Mode toggle, live KPI strip, conflict status bar, active module matrix, and combined **Rules & Safety** (Reddit Rules Hub, Automations, 5 Safety Filters, and Rule Scanner) | Toggle Test/Live Mode, check conflicts, scan sidebar rules, or jump to module settings |
| **Live Review** | Held Posts, Reported Posts, Activity & Testing (Safe Rule Tester & filterable logs), Spam Rescue, Test vs Live Log, plus activated Add-Ons (Needs Review Inspector, Team Dispatch, Modmail Cleanup, Queue Health) | Review held/reported items, dry-run rules, inspect logs, claim cases, archive modmail, restore false positives |
| **Posts & Words** | Keywords & regex engine, domain & link shortener blockers, Delayed Post Check & Required Link allowlist, title & post-type rules, and local AI image/text forensics | Add, test, and tune content rules |
| **Users & Limits** | Accounts & Suspended (age/karma minimums, verified email, two-stage suspended verification), sliding burst & per-flair post limits, delete-and-repost protection, and repeat offenders | Adjust contributor trust tiers and post quotas |
| **Flair & Sticky** | Auto-flair rules, auto-lock on removal, mod notes, sticky comment templates with `!sticky` shortcuts, and Topic Guides | Configure post flairing, locking, sticky templates, and FAQ replies |
| **Setup & Backups** | 8-section Subreddit Setup audit, Import & Advisor (AutoMod YAML & app conflicts), Add-Ons standby manager, Modmail Inbox/JSON backups, and 1-click version rollback history | Run setup audit, activate add-ons, check conflicts, export or import configs, and roll back revisions |
| **Header Search & Guide** | Inline header `Ctrl+K` settings & guide search plus 59-article Full Guide with contextual `?` triggers on every section | Search any setting or open the Full Guide straight to the matching article |

---

## Designed to Assist Moderators

mod360pro is built strictly on human-in-the-loop principles. All automated actions are transparent, auditable, and fully reversible:

- **No Black Box AI**: Clear rule matches and explicit logic paths.
- **Zero PII Storage**: Only standard Reddit IDs and metadata are processed; no personal identifiable data is ever collected or stored.
- **Moderator Authority**: Human moderators retain full authority to override, release, approve, or reconfigure any rule at any time.

---

## Fetch Domains

When optional local AI image forensics is enabled, `mod360pro` fetches image bytes (capped at 4 MB and an 8-second timeout) exclusively from the following hostnames to inspect embedded C2PA, IPTC, XMP, PNG metadata chunks, and camera EXIF headers without calling third-party AI APIs:

- `i.redd.it`
- `preview.redd.it`
- `external-preview.redd.it`
- `i.imgur.com`

---

## Support

> **Official Support Community**: [r/grantdb](https://www.reddit.com/r/grantdb)
>
> - User Guide: [Full User Guide](https://www.reddit.com/r/grantdb/wiki/mod360pro/)
> - Technical Reference: [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/mod360pro/)

For help, bug reports, or feature requests, post in r/grantdb with the app name (`mod360pro`), expected vs. actual behavior, and any relevant details.

---

## Legal

This application is subject to the following legal agreements:

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/mod360pro/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/mod360pro/PRIVACY.md)

*Made for Mods to mod*
