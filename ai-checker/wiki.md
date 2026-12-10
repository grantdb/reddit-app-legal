> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/ai-checker/) | **Technical Reference & Settings Spec**

# AI Checker

Category: Security  
Version: v0.0.93  
Visibility: Public  
Summary: Moderator-triggered AI detection engine. Upgraded to native Gemini 1.5 Flash for high-speed analysis.

## Overview
Moderator-triggered AI detection engine. Upgraded to native Gemini 1.5 Flash for high-speed analysis.

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)
- http: External HTTP Fetch access [Domains: generativelanguage.googleapis.com, api.gptzero.me, api.sightengine.com, api.thehive.ai, i.redd.it, preview.redd.it, external-preview.redd.it, i.imgur.com]

## Triggers and Activation
### Menu Actions
- AI Checker: Scan Post: Manually scan this post for AI-generated content (Location: post)

### Custom Post Types and Entrypoints
- Features interactive custom post UI or Block views rendered natively on Reddit. (Entrypoint: src/main.tsx)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> App Settings.

- detectionProvider: Detection Mode / Provider (select, default: DetectionProvider.Hybrid). Smart Hybrid runs free local metadata/EXIF & text forensics first and only calls external APIs when inconclusive, cutting API usage by 50-80%. Choose Local Forensics Only to run with zero API keys.
- resultCommentTemplate: Result Comment Template (paragraph, default: This post has been reviewed with the community AI detection tool.

**Verdict:** {verdict}
**Score:** {score}/10
**Confidence:** {confidence}
**Content Type:** {content_type}

*This is an automated indicator intended to assist moderator review, not a definitive action. Contact moderators via modmail with any questions.*). Result Comment Template
- includeProviderConfidence: Include Provider Confidence in Comment (boolean, default: true). Include Provider Confidence in Comment
- distinguishResultComment: Distinguish Result Comment as Moderator (boolean, default: true). Distinguish Result Comment as Moderator
- lockResultComment: Lock Result Comment (boolean, default: false). Lock Result Comment
- minScoreToComment: Minimum AI Score to Post Public Comment (1 - 10) (number, default: 6). Only post a public comment when the composite AI score is at least this value (e.g. 6 skips authentic human posts). Set to 1 to always comment.
- manualScanOutputMode: Manual Scan Output Mode (select, default: comment_if_threshold). Controls whether manual moderator scans post a public comment or report privately via toast and Modmail.
- sendModmailCopy: Send Modmail Copy to Moderators (boolean, default: false). Send Modmail Copy to Moderators
- autoScanPosts: Enable Auto-Scan on New Posts (boolean, default: false). Enable Auto-Scan on New Posts
- delayedProcessingSeconds: Processing Delay (seconds) (number, default: 20). Delay before scanning to verify post eligibility (min 5s, max 100s).
- minConfidenceThreshold: Minimum Confidence Threshold (0.0 - 1.0) (number, default: 0.5). Ignore detections below this confidence level.
- gemini_api_key: Gemini API Key (Text & Image) (string, default: -). Native multimodal engine. Get a free API key at aistudio.google.com. Combining this with Sightengine or Hive provides optimal accuracy.
- sightengine_api_user: Sightengine API User (Image) (string, default: -). Dedicated visual forensics engine for image and art detection. Recommended alongside Gemini.
- sightengine_api_secret: Sightengine API Secret (Image) (string, default: -). Secret key from sightengine.com dashboard.
- gptzero_api_key: GPTZero API Key (Text) (string, default: -). Dedicated text perplexity and burstiness detection engine for written submissions.
- hive_api_key: Hive Moderation API Key (Text & Image) (string, default: -). Enterprise AI generation detection engine from thehive.ai.
- hive_project_id: Hive Project ID (string, default: text_ai_generated). Hive Project ID

## Automation Capabilities
- Submits Automated Comments: Yes — Posts automated comments on target submissions.
- Attaches Removal Notes: No — Does not attach removal notes.
- Approves Content: No — Does not approve content.
- Removes or Filters Content: Yes — Removes or filters non-compliant submissions.
- Dispatches Modmail Alerts: Yes — Sends modmail notifications.
- Updates User or Post Flair: No — Does not update flair.

## Data Storage
This app utilizes Reddit Redis storage for state management, caching, and rate limiting.

- Key-Value Strings (deduplication & cooldown markers)

## Setup and Usage
- Install: Add AI Checker to your subreddit through the Reddit App Directory.
- Choose Mode: Open Mod Tools > Installed Apps > AI Checker and select Smart Hybrid (recommended) or Local Forensics Only (no API keys required).
- Configure Output: Set your Minimum AI Score to Post Public Comment (default `6/10`) and Manual Scan Output Mode.
- Optional API Keys: Add one or more provider API keys (Gemini, Sightengine, Hive, or GPTZero) for escalated consensus on inconclusive posts.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.93 — 2026-12-10
- Upgrade LocalForensicAdapter with PNG chunk-aware C2PA/XMP scanning (caBX/iTXt/tEXt/eXIf at any offset), IPTC compositeWithTrainedAlgorithmicMedia (edited with AI) + Google AI/OpenAI/Meta signatures, deterministic-hit toast fix, Reddit AI Info link in Modmail reports, and unit tests

0.0.92 — 2026-12-09
- Add zero-API LocalForensicAdapter (C2PA, Stable Diffusion/ComfyUI/Midjourney/Firefly metadata, authentic camera EXIF, native diffusion dims, invisible Unicode watermarks, LLM stylometry), Smart Hybrid mode (Local First -> API only when uncertain) + Local Only mode, minScoreToComment + manualScanOutputMode, 3-image gallery scanning, 8s timeout + 4MB guard & removal of URL-text hallucination fallback in gemini.ts, and quiet idle PostCreate logs

0.0.91 — 2026-11-11
- Devvit SDK v0.15.2 baseline and minor/patch dependency maintenance update.

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/ai-checker/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/ai-checker/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/ai-checker)
- [Support](https://www.reddit.com/r/grantdb)