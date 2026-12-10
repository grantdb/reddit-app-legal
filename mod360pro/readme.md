> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/mod360pro)

# mod360pro

> **The all-in-one Reddit moderation control center. Sub-10ms spam gates, deep multi-rule content evaluation, timed quarantine, and two-way wiki sync in a single unified engine.**

mod360pro replaces fragmented moderation bots and competing sticky comments with one coherent, high-speed moderation pipeline. Manage keyword filters, domain policies, sliding-window rate limits, user verification tiers, reputation scoring, and disaster backups from a single native dashboard.

---

## At a Glance

- **Subreddit Setup & Readiness Audit**: Automated 8-section inspection of community settings, rules, AutoMod baseline, flairs, mod team redundancy, and wiki permissions with 0–100 foundation scoring, persistent Redis checklists, and direct 1-click Mod Tool launchers.
- **Intelligent Standalone Deconfliction**: Automatically isolates and displays only active bot conflicts (from 20+ recognized standalone fleet apps) and duplicate AutoMod rules with 1-click safe deconfliction to shadow mode.
- **Contextual In-App Help & Deep Linking**: Contextual help buttons on every setting and tab deep-linking directly into relevant articles with a dedicated back button returning moderators to their exact setting and scroll position.
- **AutoMod Backup Vault & Automations Migration**: Converts legacy AutoModerator rules into modern Reddit Mod Tools Automations recipes (with 1-click token copy) or high-speed mod360pro native rules, demoting AutoMod into a passive 30-snapshot backup vault.
- **Sub-10ms Pre-AutoMod Gate**: Intercepts rapid-fire submission floods and duplicate content hashes on `onPostSubmit` via atomic Redis before content enters the community.
- **Deep Multi-Rule Content Engine**: Evaluates author status (suspended/shadowbanned accounts), domain policies, keyword regexes, title format rules, and topic guides on `onPostCreate`.
- **Held Posts & Timed Holds**: Holds borderline posts in a temporary review queue (15m–48h) with automated expiration timers and 1-click mod release.
- **Single Consolidated Sticky Notice**: Groups all rule violations into exactly one clean markdown notice. Zero bot comment clutter.
- **0–100 User Trust Score**: Instant trust score computed from account age, karma ratio, verified email, and domain history.
- **In-Feed Mod Quick Actions**: Instant context menu tools (`Check Reputation` and `Post Sticky Template`) on posts and comments without cluttering native moderator menus.
- **Spam Rescue**: Dedicated review list in the dashboard for instant 1-click restoration of Reddit spam-filter false positives.
- **Two-Way Wiki Sync**: Bi-directional rule synchronization with `r/subreddit/wiki/mod360_rules` for effortless team collaboration.
- **Backups & Modmail Export**: 1-click snapshot exporting the entire active configuration directly to mod team Modmail or JSON with 1-click version rollback.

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

### 03 · Quarantine or Verdict

> **Atomic enforcement with timed holding**
> - Clear violations trigger immediate removal with concurrency locks (`SET NX`).
> - Borderline posts enter the timed quarantine state machine awaiting manual review or auto-expiry.

---

### 04 · Single-Notice Dispatch

> **Zero bot comment clutter**
> - Violations are assembled into a single formatted sticky comment detailing exact community guidelines violated and appeal steps.

---

### 05 · Rescue Hub Logging

> **Instant false-positive reversal**
> - Removed items are archived into the in-dashboard Rescue Hub, allowing any moderator to reverse false positives with one click.

---

## Execution Pipeline & Action Matrix

| Pipeline Stage | Event Trigger | Evaluation Scope | Standard Latency | Default Action |
| :--- | :--- | :--- | :--- | :--- |
| **Stage 1: Pre-Filter** | `onPostSubmit` | Duplicate content hashes, sliding-window frequency & burst limits | `< 8ms` (Redis-only) | Immediate Reject & Filter |
| **Stage 2: Deep Evaluation** | `onPostCreate` | Suspended / shadowbanned users, domain policies, regex keywords, title format | `< 35ms` | Atomic Removal & Lock |
| **Stage 3: Timed Quarantine** | Post Evaluation | Marginal domains, new user threshold edge-cases, flagged link shorteners | Instant State Transition | Hold with Countdown Timer |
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

### Timed Quarantine State Machine

- **Configurable Countdown Windows**: Hold flagged items for 15m, 30m, 1h, 2h, 4h, 8h, 24h, or 48h.
- **Auto-Expiration Handling**: Unreviewed items in quarantine automatically expire to permanent removal once the timer concludes.
- **1-Click Mod Release**: Release and approve quarantined items directly from the mod dashboard or feed action menu.

### In-Feed Moderator Tools & Reputation Score

- **0–100 Community Safety Score**: Calculated from author age, karma ratios, email verification, and community post history.
- **Native Post & Comment Menu Actions**:
  - `Check Reputation`: Displays comprehensive trust breakdown and violation count on posts and comments.
  - `Post Sticky Template`: Posts and pins a pre-configured sticky notice on a submission.

### Wiki Sync & Disaster Recovery

- **Two-Way Wiki Synchronization**: Edit your rules in `r/subreddit/wiki/mod360_rules` or in the visual dashboard; changes sync bi-directionally.
- **Encrypted Modmail Snapshots**: Export complete configuration snapshots directly to Subreddit Modmail for permanent, tamper-proof archival.
- **Zero-Risk Shadow Mode**: Run new rules in passive shadow mode with audit logging before switching them to active live enforcement.

---

## Quick Setup (60 Seconds)

1. **Install**: Add **mod360pro** to your subreddit from the Reddit App Directory.
2. **Open Control Center**: Navigate to **Mod Tools > mod360pro: Control Center**.
3. **Verify Settings in Shadow Mode**: Test rules and run simulations using the in-dashboard test benches.
4. **Switch to Live Enforcement**: Toggle operational status to **Live** in the Overview tab.

---

## Dashboard Specifications

| Control Domain | Core Functions | Direct Moderator Action |
| :--- | :--- | :--- |
| **Overview & Triage** | Community health audit score, 8-section Sub Setup foundation auditor, quarantine queue, activity pulse | Run setup audit, toggle mode, test pipeline, release posts |
| **Content Policies** | Keywords & regex engine, domain & link shortener blockers, title & format syntax | Add, test, and tune content rules |
| **Users & Rate Limits** | Karma minimums, account age milestones, verification tiers, sliding burst rate limiters | Adjust contributor trust tiers and post quotas |
| **Enforcement & Actions** | Timed quarantine state machine, duplicate hashing, sticky templates | Review quarantine, inspect reports, release posts |
| **Storage & Backups** | Two-way wiki policy sync, manual Redis backups, and modmail disaster recovery | Export or import configs, sync with subreddit wiki |
| **Migrate & Integrations** | AutoMod to Automations migration, AutoMod backup vault (30 snapshots), intelligent conflict-only scanner | Convert AutoMod rules, restore vault snapshots, safe deconfliction |
| **Help & Manual** | 32-article operational manual with in-app deep linking, interactive search, and return navigation | Browse articles, search topics, context-link from settings |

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

> **Official Support Community**: [https://www.reddit.com/r/grantdb](https://www.reddit.com/r/grantdb)
>
> - User Guide: [https://www.reddit.com/r/grantdb/wiki/mod360pro/](https://www.reddit.com/r/grantdb/wiki/mod360pro/)
> - Technical Reference: [https://www.reddit.com/r/grantdb/wiki/index/all-apps/mod360pro/](https://www.reddit.com/r/grantdb/wiki/index/all-apps/mod360pro/)

For help, bug reports, or feature requests, post in r/grantdb with the app name (`mod360pro`), expected vs. actual behavior, and any relevant details.

---

## Legal

This application is subject to the following legal agreements:

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/mod360pro/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/mod360pro/PRIVACY.md)

---
*Made for Mods to mod*
