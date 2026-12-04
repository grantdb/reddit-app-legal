> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/playscraper-bot/) | **Technical Reference & Settings Spec**

# Playscraper Bot

Category: Metadata  
Version: v1.0.159  
Visibility: Unlisted  
Summary: AI-powered metadata extraction via Gemini 2.5. Eligibility-first processing with configurable delay. Security-hardened moderator gates.

## Overview
> **Distinguished sticky comment**
> - A formatted, stickied moderator comment summarizing the app is posted to the thread.

---

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)
- http: External HTTP Fetch access [Domains: generativelanguage.googleapis.com, play.google.com, f-droid.org, github.com, gitlab.com, codeberg.org]

## Triggers and Activation
### Menu Actions
- Playscraper Bot: Enter App Link: Manually enter an app or repository URL to scan for this post (Location: post)
- Playscraper Bot: Scan Post: Manually run the scraper bot on this post (Location: post)

### Custom Post Types and Entrypoints
- Features interactive custom post UI or Block views rendered natively on Reddit. (Entrypoint: src/main.ts)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> App Settings.

- legal_docs: Terms & Privacy (string, default: See help text for official documentation links.). https://github.com/grantdb/reddit-app-legal/tree/main/playscraper-bot
- gemini_api_key: Google Gemini API Key (string, default: -). Get a free API key from Google AI Studio (aistudio.google.com).
- automation_mode: Automation Mode (select, default: auto). Select whether the bot should automatically process new posts or only run when manually triggered.
- comment_detail_level: Comment Detail Level (select, default: general). Controls how much information the bot includes in its comment. "General" shows key stats; "Full" adds IAPs, updated date, and an AI-generated description.
- enabled_sources: App Sources to Detect (select, default: playstore,github,fdroid). Select which app stores and repositories the bot will detect and look up. Disabled sources are silently ignored.
- delayedProcessingEnabled: Enable Delayed Processing (boolean, default: true). When enabled, the bot waits before processing a new post. It checks if the post is still valid before calling external APIs.
- delayedProcessingSeconds: Processing Delay (seconds) (number, default: 20). How many seconds to wait before checking a new post (min: 5, max: 100). Default: 20.
- skipIfRemoved: Skip if Post is Removed (boolean, default: true). If the post is removed by the time the bot checks, skip processing entirely.
- skipIfFiltered: Skip if Post is Filtered (In Modqueue) (boolean, default: true). If the post is filtered (awaiting mod approval) when the bot checks, skip processing.
- skipIfSpam: Skip if Post is Marked as Spam (boolean, default: true). If the post is marked as spam when the bot checks, skip processing.
- processOnModApprove: Check Approved Posts for Missing Comment (boolean, default: true). When a moderator approves a post (including posts released from the Needs Review queue), verify whether the bot has commented and scan the post if not.

## Automation Capabilities
- Submits Automated Comments: Yes — Posts automated comments on target submissions.
- Attaches Removal Notes: No — Does not attach removal notes.
- Approves Content: No — Does not approve content.
- Removes or Filters Content: Yes — Removes or filters non-compliant submissions.
- Dispatches Modmail Alerts: No — Does not send modmail notifications.
- Updates User or Post Flair: No — Does not update flair.

## Data Storage
This app utilizes Reddit Redis storage for state management, caching, and rate limiting.

- Key-Value Strings (deduplication & cooldown markers)
- Key patterns: playscraper:gemini_cooldown_until, playscraper:gemini_cooldown_streak, og:title

## Setup and Usage
- Install: Add Playscraper Bot via the Reddit App Directory.
- Configure API Key: Obtain a Google Gemini API Key from Google AI Studio and add it in Mod Tools > App Settings > Playscraper Bot.
- Customize: Choose enabled sources, delay settings, and your preferred Comment Detail Level.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
1.0.159 — 2026-12-04
- Fix ModAction post approval trigger (match approvelink), verify live bot comment existence on approved Needs Review posts, clear stale processed markers, add 30s dedup lock and processOnModApprove setting
- Fix `ModAction` trigger to match Reddit's `approvelink` post approval action (instead of `'approve'`), verify whether a live non-removed bot comment exists on approved posts (including posts released from the Needs Review queue), clear stale `processed:` markers when missing, add a 30s dedup lock, respect `automation_mode`, and expose the `processOnModApprove` setting toggle

1.0.158 — 2026-11-30
- Fix Gemini HTTP 429 rate-limit bursts by skipping Gemini when HTML/JSON-LD already extracted core fields, gating Google Search grounding to empty-HTML fallback only, trimming HTML context to 12k chars, and escalating 429 cooldown (60s -> 5m -> 15m)

1.0.157 — 2026-11-24
- Fail fast on Gemini HTTP 429 with immediate Redis cooldown to prevent Devvit job timeouts, fix Play Store downloads HTML regex, and merge HTML-extracted IAP status

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/playscraper-bot/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/playscraper-bot/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/playscraper-bot)
- [Support](https://www.reddit.com/r/grantdb)