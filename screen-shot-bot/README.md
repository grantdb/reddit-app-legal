> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/screen-shot-bot)

# Screen Shot Bot

> **Transcribe terminal screenshots and crash logs into searchable, stickied Reddit comments using Google Gemini Vision.**

Screen Shot Bot extracts readable text from terminal screenshots, boot logs, system info outputs, and configuration photos posted in technical support communities. Instead of making helpers decipher blurry photos, it posts a clean, AI-assisted transcription comment automatically on new or moderator-approved image posts — or on demand from any post's moderator menu.

---

## At a Glance

- **AI-Assisted Terminal OCR**: Uses Google Gemini Vision (`gemini-3.5-flash-lite` with `gemini-3.6-flash` fallback) with your subreddit's Gemini API key to transcribe up to 3 images per post.
- **Configurable Extraction Targets**: Choose **All Terminal Outputs**, **Errors & Crash Logs Only**, **System Info Only (neofetch)**, or **Configuration Files**, skipping unrelated images automatically.
- **Flexible Comment Styles**: Render transcriptions as a **Spoiler** (default), **Standard** code block, or **Compact** superscript block with configurable character limits and automatic URL stripping.
- **Automatic & Manual Triggers**: Runs on new image posts and moderator-approved posts (with configurable hourly rate limits up to 60/hour), or manually via **Screenshot Bot: Extract Text** on any post menu.

---

## How It Works

### 1. Detect Image Posts

- Monitors new image posts and moderator-approved posts (when **Automation Mode** is set to Automatic) and schedules a short background check with duplicate-run locking.
- Supports single images, galleries, and inline body images hosted on Reddit or Imgur.

### 2. Extract Terminal Text With Gemini Vision

- Fetches up to 3 post images, checks them against your selected **Extraction Target**, and extracts horizontal lines of terminal text using Google Gemini Vision.
- Skips non-matching or very short (<25 character) results so unrelated photos receive no comment.

### 3. Post or Update a Stickied Comment

- Strips raw URLs from extracted text, applies your chosen **Comment Format Style** and **Comment Character Limit**, and posts (or updates) a distinguished, stickied comment with a visible AI-assisted transcription disclosure.
- Moderators can re-run extraction anytime from a post's overflow menu (`...`) via **Screenshot Bot: Extract Text**.

---

## Quick Setup

1. Add **Screen Shot Bot** to your subreddit from the Reddit App Directory.
2. Open **Mod Tools > Installed Apps > Screen Shot Bot** and enter your **Gemini API Key**.
3. Optionally adjust **Extraction Target**, **Comment Format Style**, **Comment Character Limit**, **Hourly Comment Rate Limit**, and **Automation Mode** (Automatic or Manual Only).
4. Submit a test terminal screenshot or select **Screenshot Bot: Extract Text** from any image post's moderator menu.

---

## Fetch Domains

- `generativelanguage.googleapis.com` — Sends fetched post image bytes and extraction instructions to Google Gemini Vision using the moderator-configured API key (sent via request header).
- `i.redd.it` — Fetches Reddit-hosted post images (downscaled to `width=1080`) for OCR processing.
- `preview.redd.it` — Fetches Reddit preview and inline post images for OCR processing.
- `imgur.com` — Fetches Imgur-linked post images for OCR processing.

---

## Support

Need help, found a bug, or have a feature request? Post in [r/grantdb](https://www.reddit.com/r/grantdb) with the app name (`screen-shot-bot`), what you expected, what happened, and any error details or screenshots.

---

## Documentation

- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/screen-shot-bot/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/screen-shot-bot/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/screen-shot-bot/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/screen-shot-bot/PRIVACY.md)

*Built for Reddit's moderator community.*
