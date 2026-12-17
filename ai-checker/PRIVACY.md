# Privacy Policy - AI Checker

Last Updated: December 17, 2026

## 1. Information Collected
AI Checker processes public subreddit posts only when manually scanned by an authorized moderator or when a subreddit enables optional automated post scanning:
- Post text (title and body) and attached image URLs (up to 3 images per post, capped at 4 MB each).
- Post IDs, subreddit IDs/names, and moderator list membership (used to skip moderator posts during auto-scans and enforce rate limits).
- Moderator-configured installation settings and optional third-party API keys.

AI Checker does not collect, store, or sell private messages, email addresses, browsing history, or persistent user profiles.

## 2. External Requests (HTTP Fetch)
Depending on your subreddit's active detection mode and configured API keys, AI Checker makes outbound HTTPS requests only to the following allowlisted domains:
- **`i.redd.it`**, **`preview.redd.it`**, **`external-preview.redd.it`**, and **`i.imgur.com`**: Read-only GET requests to fetch submitted post images for local C2PA/EXIF metadata forensics and vision analysis.
- **`generativelanguage.googleapis.com`** (Google Gemini): Optional text/image AI detection when a Gemini API key is configured (sent via the `x-goog-api-key` header).
- **`api.gptzero.me`** (GPTZero): Optional text AI detection when a GPTZero API key is configured.
- **`api.sightengine.com`** (Sightengine): Optional image AI detection when Sightengine credentials are configured.
- **`api.thehive.ai`** (Hive Moderation): Optional text/image AI detection when a Hive API key is configured.

In **Local Forensics Only** mode (or when local forensics yields a deterministic hit in **Smart Hybrid** mode), zero content is transmitted to external AI providers.

## 3. Storage & Security
AI Checker does not store scanned post text, images, or user profiles in any database. Content is processed transiently in memory during each scan. Only minimal operational locks are stored in Reddit-provided Redis storage:
- Per-subreddit hourly auto-scan rate-limit counter (expires at end of the hour plus 10 minutes).
- Processed post deduplication lock (expires after 7 days).

API keys are stored exclusively in Reddit's installation settings for your subreddit.

## 4. Data Retention & Deletion
All Redis operational keys expire automatically (within 1 hour to 7 days). Moderators can disable auto-scanning, clear API keys, or uninstall the app at any time.

## 5. Updates to Policy
This policy may be updated periodically to reflect application enhancements.

## 6. Contact
For privacy questions or support, post in r/grantdb.
