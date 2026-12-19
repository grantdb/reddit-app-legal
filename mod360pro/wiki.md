> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/mod360pro/) | **Technical Reference & Settings Spec**

# Mod360 Pro

Category: Moderation  
Version: v0.0.82  
Visibility: Public  
Summary: Unified 360-degree moderation engine and waterfall pipeline consolidating 14+ moderation tools.

## Overview
Unified 360-degree moderation engine and waterfall pipeline consolidating 14+ moderation tools.

## Key Features
- Not documented yet.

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
- Add mod360pro to your subreddit from the Reddit App Directory.
- Open your subreddit menu (`...`) and select mod360pro: Control Center.
- Configure rules, run dry tests in Live Review > Activity & Testing, and verify behavior in Test Mode (Log Only)**.
- Flip the Live Mode switch in Overview > Status when you are ready for active enforcement.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.82 — 2026-12-19
- Migrate README.md to the 3-tier native Markdown readme-standard (clean ## How It Works numbered steps, zero post-tagline blockquotes, ## Support -> ## Documentation -> ## Legal).

0.0.81 — 2026-12-19
- Devvit SDK 0.15.8 upgrade + full standalone fleet parity (domain-guard, suspended-remove, sticky-pro, queue attribution, quiet Zero-PII logs) + comprehensive Control Center UI/UX overhaul: 6-tab layout with dedicated Live Review & lean Overview, C3 diagonal caution-stripe Live Mode switch, compact 2-row header with Panic Pause on Row 1 and locked 360 brand badge, flanked left/right nav scroll arrows with active-tab auto-scroll, inline header search + Full Guide modal with soft amber term highlighting & hidden keyword fallback, auto-saving dormant Add-Ons with Live Review guidance, contextual per-section Safety Packs, Manual Restore Points & backup timing visibility, YAML Analyzer placement, compact Modmail backup option, caution-amber flat ADV sub-tabs, and complete removal of Copy & Resubmit and Wiki Sync. Verified clean on r/mod360pro_dev playtest (0 log errors).

0.0.80 — 2026-12-14
- Fix dual vertical scrollbars in HelpView modal/drawer via canonical lockModalScroll() + html.app-expanded-mode.modal-open lock, wire fetchCachedJson() into ConflictChecklist/QueueHealthView/RulesAdvisorView/SubSetupView to eliminate redundant tab-switch API refetches, upgrade Advanced settings to full indigo/purple outline with header ADV badge, add larger click-to-exit bar on root Status Back navigation, and update ART-003 to plain-English Test Mode (Log Only) vs. Live Mode.

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/mod360pro/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/mod360pro/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/mod360pro)
- [Support](https://www.reddit.com/r/grantdb)