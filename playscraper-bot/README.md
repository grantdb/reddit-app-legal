> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/playscraper-bot)

# Playscraper Bot
> **Automatically extracts and summarizes app store and open-source repository links in stickied moderator comments.**

Playscraper Bot helps moderators and community members verify shared apps at a glance. When someone shares a supported app store or repository link, the bot checks that the post is still live, retrieves public listing metadata, uses Google Gemini to extract standardized details, and posts a stickied summary comment with clear AI-assisted disclosure.

## At a Glance
- **Multi-Source Detection**: Supports links from Google Play Store, F-Droid, GitHub, GitLab, and Codeberg (configurable per subreddit).
- **Cost & Pricing Transparency**: Shows app pricing (Free or Paid) and in-app purchase info directly in the summary comment.
- **AI-Assisted Metadata Summaries**: Uses Google Gemini (with your subreddit's configured API key) to extract developer/owner, downloads or stars, category/language, ratings, content rating/license, and an optional short description.
- **Eligibility-First Delay**: Waits a configurable delay (5–100 seconds, default 20s) to confirm a new post is still live before calling external APIs, or processes immediately when a moderator approves a queued post.
- **Manual Moderator Controls**: Run **Playscraper Bot: Scan Post** or **Playscraper Bot: Enter App Link** on demand from any post's moderator menu (`...`).
- **Configurable Detail Levels**: Choose between **Confirmed Only**, **General Details**, or **Full Details** in app settings.

## How It Works
### 1. Detect Submission
- Detects supported app store or repository links in new posts, OP comments, moderator-approved posts, or manual post-menu scans.

### 2. Check Eligibility
- Waits the configured delay (bypassed on moderator approval) and confirms the post has not been removed or marked as spam.

### 3. Fetch Public Listing & Extract Metadata
- Fetches the public store or repository page with a bounded timeout, strips scripts/styles, and sends the cleaned public listing snippet to Google Gemini to extract structured metadata.

### 4. Post Stickied Summary
- Posts and locks a distinguished sticky comment with the extracted details, a direct link to the listing, and a clear AI-assisted summary disclosure in the footer.

## Quick Setup
1. Add **Playscraper Bot** to your subreddit from the Reddit App Directory.
2. Open **Mod Tools > Installed Apps > Playscraper Bot** and add your Google Gemini API key (from Google AI Studio).
3. Choose your enabled sources, automation mode (Auto or Manual Only), check delay, and Comment Detail Level.

## Fetch Domains
Playscraper Bot makes outbound HTTPS requests exclusively to the following allowlisted domains:
- `generativelanguage.googleapis.com` — Calls Google Gemini (using the moderator-configured API key) to extract structured app/repository metadata from cleaned public listing HTML.
- `play.google.com` — Fetches public Google Play Store app listing pages.
- `f-droid.org` — Fetches public F-Droid app listing pages.
- `github.com` — Fetches public GitHub repository pages.
- `gitlab.com` — Fetches public GitLab repository pages.
- `codeberg.org` — Fetches public Codeberg repository pages.

## Support
Need help, found a bug, or have a feature request? Post in **[r/grantdb](https://www.reddit.com/r/grantdb)** with the app name (`playscraper-bot`), what you expected, what happened, and any error details or screenshots.

## Documentation
- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/playscraper-bot/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/playscraper-bot/)

## Legal
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/playscraper-bot/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/playscraper-bot/PRIVACY.md)

*Built for Reddit's moderator community.*
