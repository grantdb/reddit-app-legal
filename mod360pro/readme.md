> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/mod360pro)

# mod360pro

> **The all-in-one Reddit moderation control center. Fast pre-AutoMod spam gates, multi-rule content evaluation, timed held posts, and off-site Modmail/JSON backups in a single unified engine.**

mod360pro replaces fragmented moderation bots and competing sticky comments with one coherent, high-speed moderation pipeline. Manage keyword filters, domain policies, sliding-window rate limits, user verification tiers, reputation scoring, manual restore points, and off-site backups from a single native dashboard.

---

## At a Glance

- **Subreddit Setup & Readiness Audit**: Automated 8-section inspection of community settings, rules, AutoMod baseline, flairs, mod team redundancy, and wiki permissions with 0–100 foundation scoring, persistent Redis checklists, and non-closing Mod Tools URL helpers.
- **Intelligent Standalone Deconfliction**: Automatically isolates active bot conflicts (from 20+ recognized GrantDB Apps) and duplicate AutoMod rules with 1-click safe deconfliction to Test Mode (Log Only).
- **Inline Search & 59-Article Full Guide**: Header `Ctrl+K` search with instant highlighted matches and contextual `?` triggers on every section opening the Full Guide straight to the matching article.
- **AutoMod Migration Advisor & Read-Only Backup Vault**: Analyzes AutoModerator YAML rules for Reddit Mod Tools Automations recipes or native mod360pro rules, alongside a read-only AutoMod snapshot archive.
- **Fast Pre-AutoMod Gate (`onPostSubmit`)**: Intercepts rapid-fire submission floods and duplicate content hashes via atomic Redis before content enters the community.
- **Deep Multi-Rule Content Engine**: Evaluates author status (suspended and shadowbanned accounts), domain policies (including Delayed Post Check and Required Link allowlists), keyword regexes, title and post-type rules, local AI image/text forensics, and topic guides across `onPostCreate`, `onPostUpdate`, `onCommentSubmit`, and `onCommentCreate`.
- **Held Posts & Timed Holds**: Holds borderline posts in a temporary review queue (15m–48h) with automated expiration timers and 1-click moderator release.
- **Single Consolidated Sticky Notice**: Groups all rule violations into one clean markdown notice with plain-English `Mod360 Pro:` removal notes and zero bot comment clutter.
- **In-Feed Mod Quick Actions**: Context menu tools (`mod360pro: Check Reputation` on posts/comments and `mod360pro: Sticky Notice` on posts) without cluttering native moderator menus.
- **Live Review & Opt-In Add-Ons**: Dedicated **Live Review** tab for Held Posts, Reported Posts, Activity & Testing, Spam Rescue, and Test vs Live Log, plus dormant opt-in Add-Ons (Needs Review Inspector, Team Dispatch, Modmail Cleanup, and Queue Health SLA alerts) that activate with zero standby overhead.
- **Backups, Manual Restore Points & Rollback**: Portable JSON export/import, sanitized shareable templates, archivable Modmail Inbox snapshots, labeled Manual Restore Points, and automatic revision history (latest 10 snapshots) with 1-click rollback.

---

## How It Works

### 1. Fast-Gate Interception — Atomic Redis Pre-Check (`onPostSubmit`)
- Incoming submissions pass through an atomic Redis gate before entering the community feed.
- Catches duplicate cross-posts and rapid-fire flood bursts without unnecessary API round-trips.

### 2. Deep Content Inspection — Unified Multi-Rule Evaluation (`onPostCreate` & Comments)
- Surviving posts and comments are evaluated across author status (suspended and shadowbanned accounts), keyword/regex lists, domain and link-shortener policies, title/post-type rules, local AI forensics, and verification tiers.
- Optional Delayed Post Check lets AutoModerator and companion bots act first before evaluating links.

### 3. Held Posts or Atomic Verdict — Consistent Queue Attribution
- Clear violations trigger immediate action behind atomic `SET NX` locks and attach plain-English `Mod360 Pro:` removal notes.
- Borderline posts enter the timed Held Posts queue awaiting moderator release or automatic expiration.

### 4. Single-Notice Dispatch — Zero Bot Comment Clutter
- Multiple matched rules are consolidated into a single formatted sticky comment explaining which community rules were triggered and how to appeal.

### 5. Spam Rescue & Lifecycle Sync — False-Positive Recovery
- Clean posts caught by Reddit's own spam filter are surfaced in **Live Review > Spam Rescue** for 1-click restoration.
- `onModAction`, `onPostUpdate`, and `onPostDelete` triggers keep rate quotas, held posts, and edit rechecks synchronized.

---

## Quick Setup

1. Add **mod360pro** to your subreddit from the Reddit App Directory.
2. Open your subreddit menu (`...`) and select **mod360pro: Control Center**.
3. Configure rules, run dry tests in **Live Review > Activity & Testing**, and verify behavior in **Test Mode (Log Only)**.
4. Flip the **Live Mode** switch in **Overview > Status** when you are ready for active enforcement.

---

## Dashboard Specifications

| Control Domain | Core Functions | Direct Moderator Action |
| :--- | :--- | :--- |
| **Overview** | Caution-framed Live/Test Mode switch, live KPI strip, conflict status bar, active module matrix, and combined **Rules & Safety** (Reddit Rules Hub, Automations, 5 Safety Filters, and Rule Scanner) | Toggle Test/Live Mode, check conflicts, scan sidebar rules, or jump to module settings |
| **Live Review** | Held Posts, Reported Posts, Activity & Testing (Safe Rule Tester & filterable logs), Spam Rescue, Test vs Live Log, plus activated Add-Ons (Needs Review Inspector, Team Dispatch, Modmail Cleanup, Queue Health) | Review held/reported items, dry-run rules, inspect logs, claim cases, archive modmail, restore false positives |
| **Posts & Words** | Keywords & regex engine, domain & link shortener blockers, Delayed Post Check & Required Link allowlist, title & post-type rules, and local AI image/text forensics | Add, test, and tune content rules |
| **Users & Limits** | Accounts & Suspended (age/karma minimums, verified email, two-stage suspended verification), sliding burst & per-flair post limits, delete-and-repost protection, and repeat offenders | Adjust contributor trust tiers and post quotas |
| **Flair & Sticky** | Auto-flair rules, auto-lock on removal, mod notes, sticky comment templates with `!sticky` shortcuts, and Topic Guides | Configure post flairing, locking, sticky templates, and FAQ replies |
| **Setup & Backups** | 8-section Subreddit Setup audit, Import & Advisor (AutoMod YAML & app conflicts), Add-Ons standby manager, JSON/Modmail backups, Manual Restore Points, and 1-click version rollback history | Run setup audit, activate add-ons, check conflicts, export or import configs, save checkpoints, and roll back revisions |
| **Header Search & Guide** | Inline header `Ctrl+K` settings & guide search with highlighted matches plus 59-article Full Guide with contextual `?` triggers on every section | Search any setting or open the Full Guide straight to the matching article |

---

## Fetch Domains

When optional local AI image forensics is enabled, `mod360pro` fetches image bytes (capped at 4 MB and an 8-second timeout) exclusively from the following hostnames to inspect embedded C2PA, IPTC, XMP, PNG metadata chunks, and camera EXIF headers without calling third-party AI APIs:

- `i.redd.it` — Reads Reddit-hosted post images for local metadata inspection.
- `preview.redd.it` — Reads Reddit preview images for local metadata inspection.
- `external-preview.redd.it` — Reads Reddit external preview thumbnails for local metadata inspection.
- `i.imgur.com` — Reads Imgur-hosted images for local metadata inspection.

---

## Support

Need help, found a bug, or have a feature request? Post in **[r/grantdb](https://www.reddit.com/r/grantdb)** with the app name (`mod360pro`), what you expected, what happened, and any error details or screenshots.

---

## Documentation

- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/mod360pro/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/mod360pro/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/mod360pro/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/mod360pro/PRIVACY.md)

*Made for Mods to mod*
