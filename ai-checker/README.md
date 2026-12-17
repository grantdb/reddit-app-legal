> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/ai-checker)

# AI Checker

> **Zero-API local forensics and smart hybrid AI content detection for Reddit moderators.**

AI Checker helps moderators evaluate whether posts contain AI-generated images or text. Out of the box, it runs built-in local forensics (C2PA Content Credentials, Stable Diffusion/ComfyUI/Midjourney/Firefly metadata, camera EXIF, invisible Unicode watermarks, and stylometry) with zero API keys — and optionally escalates inconclusive posts to Google Gemini, Sightengine, Hive, or GPTZero for multi-provider consensus.

---

## At a Glance

- **Zero-API Local Forensics**: Works immediately without external keys by checking C2PA / IPTC AI metadata, generator parameters, camera EXIF counter-signals, diffusion dimensions, invisible Unicode watermarks, and text patterns.
- **Smart Hybrid Escalation**: Runs free local forensics first and only calls your configured external APIs when results are inconclusive.
- **Multi-AI Consensus**: Supports Google Gemini, Sightengine, Hive, and GPTZero cross-validation with divergence notices when providers disagree.
- **Gallery, Auto-Scan & Threshold Controls**: Scans up to 3 images per post, supports optional delayed auto-scanning (capped at 30/hour, skipping moderator posts), and gates public comments by a configurable minimum score (default `6/10`) or private Modmail + toast mode.
- **Archivable Modmail Breakdown**: Keeps specific provider names out of public comments while delivering full per-provider scores and reasoning to your Modmail Inbox.

---

## How It Works

### 1. Trigger a Scan

- Select **AI Checker: Scan Post** from any post's moderator menu, or enable **Enable Auto-Scan on New Posts** for delayed automated checks on new submissions.

### 2. Run Local Forensics

- Inspects up to 3 post images (capped at 4 MB each) for C2PA Content Credentials, AI generator metadata, camera EXIF, and dimensions — or checks text posts for disclosures, Unicode watermarks, and phrasing patterns.

### 3. Escalate When Needed

- In **Smart Hybrid** mode, deterministic local hits finish immediately with zero external calls; inconclusive posts escalate to any external APIs you configured (Gemini, Sightengine, Hive, or GPTZero).

### 4. Report Results

- Posts a distinguished indicator comment only when the composite score meets your threshold (or stays private in **Modmail & toast only** mode), and optionally sends the detailed breakdown to your Modmail Inbox.

---

## Quick Setup

1. Add **AI Checker** to your subreddit from the Reddit App Directory.
2. Open **Mod Tools > Installed Apps > AI Checker** and select **Smart Hybrid** (recommended) or **Local Forensics Only** (no API keys needed).
3. Configure **Minimum AI Score to Post Public Comment** (default `6/10`), **Manual Scan Output Mode**, and optional **Enable Auto-Scan on New Posts**.
4. Optional: Add one or more API keys (Gemini, Sightengine, Hive, or GPTZero) for external consensus on inconclusive posts.

---

## Fetch Domains

- `i.redd.it`, `preview.redd.it`, `external-preview.redd.it`, `i.imgur.com` — Fetches submitted post image bytes (capped at 4 MB) for local C2PA/EXIF forensics and vision analysis.
- `generativelanguage.googleapis.com` — Optional Google Gemini detection when a Gemini API key is configured (sent via `x-goog-api-key` header).
- `api.gptzero.me` — Optional GPTZero text detection when a GPTZero API key is configured.
- `api.sightengine.com` — Optional Sightengine image detection when Sightengine credentials are configured.
- `api.thehive.ai` — Optional Hive Moderation detection when a Hive API key is configured.

---

## Support

Need help, found a bug, or have a feature request? Post in [r/grantdb](https://www.reddit.com/r/grantdb) with the app name (`ai-checker`), what you expected, what happened, and any error details or screenshots.

---

## Documentation

- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/ai-checker/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/ai-checker/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/ai-checker/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/ai-checker/PRIVACY.md)

*Built for Reddit's moderator community.*
