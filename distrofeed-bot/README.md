> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/distrofeed-bot)

# DistroFeed Bot
> **Manual-only Linux release scouting and moderator pre-publish curation powered by Google Gemini.**

DistroFeed Bot is a manual-only candidate scouting and pre-editing tool for Linux and open-source subreddits. Moderators trigger scans on demand to gather recent Linux distribution and kernel updates via Google Gemini with search grounding, then inspect, edit, and publish approved posts with optional AI-disclosed TL;DR sticky comments.

---

## At a Glance
- **100% Manual Moderator Control**: Zero auto-posting or background crons. Everything runs on demand from the subreddit menu (`...`).
- **Gemini Search Grounding**: Uses Google Gemini (`gemini-3.5-flash-lite` with fallback to `gemini-2.5-flash-lite` / `gemini-2.5-flash`) with search grounding to scout recent Linux releases from DistroWatch, Phoronix, and 9to5Linux.
- **Interactive Pre-Publish Editor**: Review and edit the post title, target URL, TL;DR summary, post flair, and optional sticky comment before anything is posted.
- **Deduplication**: Tracks previously posted URLs and topic slugs so the same release is not surfaced twice.

---

## How It Works
### 1. Scout Updates
- Open your subreddit menu (`...`), select **DistroFeed Bot**, and choose **1. Scout Distro Updates** to start a background AI scan.

### 2. Review Candidates
- Open **DistroFeed Bot** and choose **2. Review Scouted Updates** to pick from deduplicated candidates (or check scan status if still running).

### 3. Edit & Publish
- Customize the title, link URL, TL;DR summary, post flair, and optional sticky comment, then click **Publish Post Now**.
- Optional sticky comments include a clear disclosure that the summary is AI-assisted via Gemini and reviewed by moderators.

---

## Quick Setup
1. Add **DistroFeed Bot** to your subreddit from the Reddit App Directory.
2. Open **Mod Tools > Installed Apps > DistroFeed Bot** and add your Google Gemini API key (from Google AI Studio).
3. Open your subreddit menu (`...`) and select **DistroFeed Bot** whenever you want to scout or review updates.

---

## Fetch Domains
DistroFeed Bot makes outbound HTTPS requests exclusively to the following allowlisted domain:
- `generativelanguage.googleapis.com` — Calls Google Gemini (using the moderator-configured API key) with Google Search grounding to retrieve recent Linux release announcements and draft TL;DR summaries.

---

## Support
Need help, found a bug, or have a feature request? Post in **[r/grantdb](https://www.reddit.com/r/grantdb)** with the app name (`distrofeed-bot`), what you expected, what happened, and any error details or screenshots.

---

## Documentation
- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/distrofeed-bot/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/distrofeed-bot/)

---

## Legal
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/distrofeed-bot/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/distrofeed-bot/PRIVACY.md)

*Built for Reddit's moderator community.*
