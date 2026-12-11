> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/mod360pro/) | **Technical Reference & Settings Spec**

# Mod360 Pro

Category: Moderation  
Version: v0.0.76  
Visibility: Public  
Summary: Unified 360-degree moderation engine and waterfall pipeline consolidating 14+ moderation tools.

## Overview
Unified 360-degree moderation engine and waterfall pipeline consolidating 14+ moderation tools.

## Key Features
- Sliding-Window Frequency Limiter: Configurable post-per-minute counters that clamp burst submissions and coordinated spam floods.
- Duplicate Content Fingerprinting: Per-subreddit hash caching that catches identical link and text spam across multiple accounts.
- Suspended & Shadowban Filter: Real-time user API check identifying deleted or suspended accounts before they clutter the moderation queue.
- Domain & URL Shortener Engine: Native detection for link shorteners, tracking parameters, chat links, and blacklisted domains.
- Multi-Group Keyword & Regex Engine: Case-insensitive matching, word boundaries, and customizable match thresholds with built-in test simulators.
- Author Verification Tiers: Restrict posting privileges based on verified email requirements, subreddit flair templates, or minimum karma milestones.
- Configurable Countdown Windows: Hold flagged items for 15m, 30m, 1h, 2h, 4h, 8h, 24h, or 48h.
- Auto-Expiration Handling: Unreviewed items in quarantine automatically expire to permanent removal once the timer concludes.
- Click Mod Release: Release and approve quarantined items directly from the mod dashboard or feed action menu.
- –100 Community Safety Score: Calculated from author age, karma ratios, email verification, and community post history.
- Native Post & Comment Menu Actions:
- `Check Reputation`: Displays comprehensive trust breakdown and violation count on posts and comments.
- `Post Sticky Template`: Posts and pins a pre-configured sticky notice on a submission.
- Two-Way Wiki Synchronization: Edit your rules in `r/subreddit/wiki/mod360_rules` or in the visual dashboard; changes sync bi-directionally.
- Encrypted Modmail Snapshots: Export complete configuration snapshots directly to Subreddit Modmail for permanent, tamper-proof archival.
- Zero-Risk Shadow Mode: Run new rules in passive shadow mode with audit logging before switching them to active live enforcement.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)
- http: External HTTP Fetch access [Domains: i.redd.it, preview.redd.it, external-preview.redd.it, i.imgur.com]

## Triggers and Activation
### Menu Actions
- PostSubmit: Delivered by Reddit event router to endpoint /internal/trigger/post-submit.
- PostCreate: Delivered by Reddit event router to endpoint /internal/trigger/post-create.
- PostUpdate: Delivered by Reddit event router to endpoint /internal/trigger/post-update.
- PostDelete: Delivered by Reddit event router to endpoint /internal/trigger/post-delete.
- CommentSubmit: Delivered by Reddit event router to endpoint /internal/trigger/comment-submit.
- CommentCreate: Delivered by Reddit event router to endpoint /internal/trigger/comment-create.
- ModAction: Delivered by Reddit event router to endpoint /internal/trigger/modaction.
- AppInstall: Delivered by Reddit event router to endpoint /internal/on-app-install.
- AppUpgrade: Delivered by Reddit event router to endpoint /internal/on-app-install.

### Custom Post Types and Entrypoints
- Features interactive custom post UI or Block views rendered natively on Reddit. (Entrypoint: src/main.ts)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> App Settings.

- Basic Settings: Remove Active Sticky Comment (Unpin & Delete) (all, default: -). Remove Active Sticky Comment (Unpin & Delete)
- postStickyForm: Post ID (string, default: -). Post ID
- templateChoice: Choose Action or Template (select, default: [defaultChoice]). Choose Action or Template
- customText: Custom Markdown Message (Optional) (paragraph, default: -). Used if
- pinToTop: Pin Comment to Top (Distinguish & Sticky) (boolean, default: true). Pin Comment to Top (Distinguish & Sticky)
- lockComment: Lock Comment (Prevent Replies) (boolean, default: true). Lock Comment (Prevent Replies)
- duration: Auto-Unsticky Expiration Timer (select, default: -). Automatically unpins and removes this sticky comment when duration expires.
- mod360_unsticky_timer: Doxxing & PII Protection (all, default: -). Doxxing & PII Protection

## Automation Capabilities
- Submits Automated Comments: Yes — Posts automated comments on target submissions.
- Attaches Removal Notes: Yes — Attaches removal notes.
- Approves Content: Yes — Approves content.
- Removes or Filters Content: Yes — Removes or filters non-compliant submissions.
- Dispatches Modmail Alerts: Yes — Sends modmail notifications.
- Updates User or Post Flair: Yes — Updates post or user flair based on rules.

## Data Storage
This app utilizes Reddit Redis storage for state management, caching, and rate limiting.

- Key-Value Strings (deduplication & cooldown markers)
- Hashes (structured records & alias indices)
- Key patterns: mod360:dashboard_post_id, mod360:rules:config, node:http, mod360:dispatch:claim:, mod360:dispatch:note:, mod360:emoji_heal_v1_done

## Setup and Usage
- Install: Add mod360pro to your subreddit from the Reddit App Directory.
- Open Control Center: Navigate to Mod Tools > mod360pro: Control Center.
- Verify Settings in Shadow Mode: Test rules and run simulations using the in-dashboard test benches.
- Switch to Live Enforcement: Toggle operational status to Live in the Overview tab.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.76 — 2026-12-11
- Option A UI visual separation (deepened canvas, alternating section-card surface tints, recessed inset metric/sub-panel tiles, header dividers, 18px section gaps), Queue & Tools default sub-tab reordered to Held Posts (always ready) with Add-On badges on opt-in tabs, and Option A Single Persistent Sentinel browser-back coordinator (closes Search/Help to exact working section & scrollY without jumping to Status or exiting expanded mode)

0.0.75 — 2026-12-10
- Remove wildcard-origin window.parent.postMessage('*', ...) in exitExpandedModeDirect() and use official @devvit/client exitExpandedMode() to clear Devvit App Review Security warning

0.0.74 — 2026-12-10
- v0.0.74 4-track standalone parity (Suspended Accounts Option A + v1.0.107 recovery fix, PostLimiter onPostDelete + SHA-256 + deletedByAuthor, AI Detection PNG chunk-aware C2PA/IPTC/EXIF + UI + Modmail, QueueClue read-only Author Context) PLUS v0.0.75 Rules Hub / Automations / Safety Filters integration, multi-target AutoMod YAML Paste Advisor & 13-app 3rd-party Mod App Migration Advisor, renamed Import & Advisor tab, mobile-safe Global Header Search modal (Ctrl+K, settings + help), and 7 new Help articles (ART-044 to ART-050)

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/mod360pro/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/mod360pro/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/mod360pro)
- [Support](https://www.reddit.com/r/grantdb)