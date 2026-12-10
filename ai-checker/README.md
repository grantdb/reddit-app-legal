> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/ai-checker)

# AI Checker

> **Zero-API local forensics and smart hybrid AI content detection for Reddit moderators.**

AI Checker helps subreddit moderators identify AI-generated images and text using built-in zero-API local forensics (C2PA Content Credentials, Stable Diffusion/ComfyUI/Midjourney/Firefly metadata, camera EXIF, invisible Unicode watermarks, and LLM stylometry) with optional Smart Hybrid or Multi-AI Consensus escalation to external detection providers.

---

## At a Glance

- **Zero-API Local Forensics**: Works out of the box with no API keys by inspecting C2PA / IPTC *"created or edited with AI"* metadata (including PNG `caBX`/`iTXt` chunks at any offset), generator parameters, camera EXIF counter-signals, native diffusion dimensions, invisible Unicode watermarks, and LLM stylometry.
- **Smart Hybrid Escalation**: Runs free local forensics first and only calls configured external APIs when inconclusive, cutting API usage by 50-80%.
- **Multi-AI Consensus**: Supports Gemini, Sightengine, Hive, and GPTZero cross-validation with divergence alerts.
- **Gallery & Threshold Controls**: Scans up to 3 images per gallery post, respects a configurable minimum AI score to comment publicly, and supports private Modmail + toast manual scans.
- **Privacy & Anonymity**: Never reveals specific AI provider names in public comments and delivers full breakdowns to archivable Modmail Inbox.

---

## How It Works: The 4-Step Operational Pipeline

### 01 · Detect
> **Manual moderator scan or delayed auto-scan**
> - A moderator triggers **AI Checker: Scan Post** from the post menu, or an optional delayed auto-scan evaluates eligible new submissions.

---

### 02 · Local Forensics
> **Zero-API metadata, EXIF, and text inspection**
> - Inspects up to 3 image URLs (capped at 4 MB) for C2PA/Content Credentials, AI generator headers, camera EXIF, and diffusion dimensions, or scans text for AI disclosures, Unicode watermarks, and LLM phrasing clusters.

---

### 03 · Smart Escalation
> **Optional external API verification**
> - In Smart Hybrid mode, deterministic local hits finish immediately with zero API calls; inconclusive items escalate to your configured external providers (Gemini, Sightengine, Hive, or GPTZero).

---

### 04 · Report
> **Threshold-gated comment and archivable Modmail**
> - Posts a distinguished result comment only when the composite score meets your configured threshold (or stays private in Modmail & toast mode), with full provider reasoning sent to Modmail Inbox.

---

## Quick Setup

1. **Install**: Add **AI Checker** to your subreddit through the Reddit App Directory.
2. **Choose Mode**: Open **Mod Tools > Installed Apps > AI Checker** and select **Smart Hybrid** (recommended) or **Local Forensics Only** (no API keys required).
3. **Configure Output**: Set your **Minimum AI Score to Post Public Comment** (default `6/10`) and **Manual Scan Output Mode**.
4. **Optional API Keys**: Add one or more provider API keys (Gemini, Sightengine, Hive, or GPTZero) for escalated consensus on inconclusive posts.

---

## Fetch Domains

AI Checker requests HTTP fetch access strictly for media inspection and optional user-configured AI detection providers:

- `i.redd.it`, `preview.redd.it`, `external-preview.redd.it`, `i.imgur.com` — Fetches submitted post image bytes for local C2PA/EXIF metadata forensics and vision analysis.
- `generativelanguage.googleapis.com` — Optional Google Gemini API detection (only when a Gemini API key is configured).
- `api.gptzero.me` — Optional GPTZero text detection (only when a GPTZero API key is configured).
- `api.sightengine.com` — Optional Sightengine image detection (only when Sightengine credentials are configured).
- `api.thehive.ai` — Optional Hive Moderation detection (only when a Hive API key is configured).

---

## Support

> **Need Help?** Post in [https://www.reddit.com/r/grantdb](https://www.reddit.com/r/grantdb) with the app name, what you expected, what happened, and any error text or screenshots.
>
> - **User Guide**: [https://www.reddit.com/r/grantdb/wiki/ai-checker/](https://www.reddit.com/r/grantdb/wiki/ai-checker/)
> - **Technical Reference**: [https://www.reddit.com/r/grantdb/wiki/index/all-apps/ai-checker/](https://www.reddit.com/r/grantdb/wiki/index/all-apps/ai-checker/)

---

## Legal

This application is subject to the following legal agreements:
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/ai-checker/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/ai-checker/PRIVACY.md)

---
*Built for Reddit's moderator community.*
