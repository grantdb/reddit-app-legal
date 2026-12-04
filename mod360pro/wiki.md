> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/mod360pro/) | **Technical Reference & Settings Spec**

# Mod360 Pro

Category: Moderation  
Version: v0.0.68  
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

## Triggers and Activation
### Menu Actions
- PostSubmit: Delivered by Reddit event router to endpoint /internal/trigger/post-submit.
- PostCreate: Delivered by Reddit event router to endpoint /internal/trigger/post-create.
- PostUpdate: Delivered by Reddit event router to endpoint /internal/trigger/post-update.
- CommentSubmit: Delivered by Reddit event router to endpoint /internal/trigger/comment-submit.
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
- mod360_unsticky_timer: All (${totalRules}) (devvit-internal, default: -). All (${totalRules})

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
0.0.68 — 2026-12-04
- Add top-level Queue & Tools domain with opt-in lazy-loaded utility add-ons (Needs Review/QueueClue, Team Dispatch/Mod Dispatch, Modmail Cleanup/Archive All MM, Queue Health SLA alerts via fleet-notices, Companion Apps), plus node22 build tuning and trigger fast-path optimization
- Add top-level Queue & Tools domain with 7 subtabs (`Needs Review`, `Team Dispatch`, `Held Posts`, `Reported Posts`, `Modmail Cleanup`, `Queue Health`, and `Spam Rescue`) and opt-in `addons` config (`queueClue`, `modDispatch`, `modmailCleanup`, `queueAlerts`, all disabled by default for zero overhead)
- Add lazy-loaded utility subtabs: Needs Review Inspector (`QueueClue`), atomic Redis `SET NX` Team Dispatch claims with `onModAction` auto-release (`Mod Dispatch`), batched Modmail Inbox cleanup (`Archive All MM`), and Queue Health & 24h-deduped archivable SLA alerts (`fleet-notices`)
- Add Queue Alerts & Active Addons live summary card and unified clickable System Health + recommendations grid on the `Status & Health` page
- Optimize server build (`node22` target + tree-shaking) and hot comment trigger (`panicDisabled` fast-path, parallel subreddit/config load, and zero-PII log hygiene)

0.0.67 — 2026-12-04
- Parity with postlimiter: preserve lightweight rate/flair/auto-topic key metadata on removelink/spamlink so approvelink restores refunded quota slots, skip [Removed by Reddit]/[deleted by user] placeholder titles in RateRuleEvaluator, and redact raw moderator usernames from routine ModAction logs
- Parity with postlimiter: preserve lightweight rate/flair/auto-topic key metadata on `removelink`/`spamlink` so `approvelink` restores refunded quota slots (`SlidingWindowRateLimiter.restoreSubmission`), skip `[Removed by Reddit]` / `[deleted by user]` placeholder titles in `RateRuleEvaluator`, and redact raw moderator usernames from routine `ModAction` logs

0.0.66 — 2026-12-03
- Parity with suspended-remove: distinguish Needs Review automated filters (Reddit/AutoModerator) from human-mod/admin/spam-queue removals, preserve original reason during waiting/recovery, apply configured finalAction settings with [Orig: ...] modNote prefix once confirmed suspended, and gate user mod notes & historical cleanup on untouched items

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/mod360pro/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/mod360pro/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/mod360pro)
- [Support](https://www.reddit.com/r/grantdb)