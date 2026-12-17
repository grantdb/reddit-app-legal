# Privacy Policy - Screen Shot Bot

Last Updated: December 17, 2026

## 1. Information Collected
Screen Shot Bot processes public subreddit image submissions only to transcribe terminal screenshots and technical logs into comments:
- Image URLs and image data attached to posts (single images, galleries, and inline body images).
- Post IDs and subreddit names (used for rate limiting and deduplication).
- Moderator-configured installation settings, including the subreddit's Google Gemini API key.

Screen Shot Bot does not collect, store, or transmit private messages, user profiles, email addresses, or browsing history.

## 2. External Requests (HTTP Fetch)
Screen Shot Bot makes outbound HTTPS requests only to the following allowlisted domains:
- **`i.redd.it`**, **`preview.redd.it`**, and **`imgur.com`**: Read-only GET requests to fetch images attached to subreddit posts for OCR processing.
- **`generativelanguage.googleapis.com`**: Sends fetched image bytes (base64-encoded) along with OCR extraction instructions to the Google Gemini Vision API using the moderator-configured API key in the `x-goog-api-key` header.

No data is sent to any pastebin service or other third party.

## 3. Storage & Security
Screen Shot Bot does not store images, extracted text, or usernames in any database. Images are processed transiently in memory and discarded immediately after transcription. Only minimal operational locks are stored in Reddit-provided Redis storage:
- Post scheduling deduplication lock (expires after 1 hour).
- Per-subreddit hourly comment rate-limit counter (expires after 2 hours).
- Processed post deduplication lock (expires after 7 days).

## 4. Data Retention & Deletion
All Redis operational keys expire automatically (1 hour to 7 days). Uninstalling the app stops all processing immediately.

## 5. Updates to Policy
This policy may be updated periodically to reflect application enhancements.

## 6. Contact
For privacy questions or support, post in r/grantdb.
