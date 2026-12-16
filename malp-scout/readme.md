> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/malp-scout)

# MALP-Scout

> Manual-only Stargate SG-1 content scout and post drafting tool for subreddit moderators.

MALP-Scout is an on-demand Stargate SG-1 content scout built for subreddit moderators. Using a bundled, hand-curated SG-1 knowledge base with strict zero-crossover filtering, it surfaces cast birthdays, episode spotlights, and show anniversaries for moderator review, editing, and optional publishing — with zero external network calls, background schedulers, or automatic posting.

---

## At a Glance

- **100% Manual Moderator Control**: Runs only when a moderator selects **MALP: Launch Reconnaissance** from the subreddit or post menu (`...`). Never auto-posts or runs background schedules.
- **Bundled Curated SG-1 Knowledge Base**: Hand-reviewed local dataset covering SG-1 cast birthdays, notable episode spotlights, and franchise anniversaries — zero external API calls and zero Redis storage.
- **Strict SG-1-Only Filtering**: Enforces zero-crossover filtering so Stargate Atlantis (SGA) and Stargate Universe (SGU) crossover items are excluded.
- **Configurable Quality Floor & Default Flair**: Set your **Minimum Candidate Quality Tier** (`Low`, `Medium`, or `High`) and **Default Post Flair Template ID** in **Mod Tools > Installed Apps > MALP-Scout**.

---

## How It Works

### 1. Launch Reconnaissance
- Open the subreddit menu (`...`) or any post menu and select **MALP: Launch Reconnaissance**.
- Reads your configured **Minimum Candidate Quality Tier** setting.

### 2. Score & Filter Candidates
- Evaluates the bundled Stargate SG-1 knowledge base, prioritizes today's birthdays and anniversaries, enforces SG-1-only filtering, and generates up to 10 ranked candidates.
- Returns only candidates that meet your quality floor — never pads the list with filler.

### 3. Review & Edit the Draft
- Pick a candidate in **MALP-Scout: Select Candidate** to open **MALP-Scout: Review & Edit Post**.
- Edit the post title and Markdown body, toggle the spoiler flag, and choose whether to apply your default MALP post flair.

### 4. Publish on Approval
- Click **Publish Post Now** to submit the text post to your subreddit.
- If a configured flair template ID is rejected by Reddit, MALP-Scout automatically retries publishing without flair so your post still goes through.

---

## Quick Setup

1. Add **MALP-Scout** to your subreddit from the Reddit App Directory.
2. Open **Mod Tools > Installed Apps > MALP-Scout** to set your **Minimum Candidate Quality Tier** (`Low`, `Medium`, or `High`) and optional **Default Post Flair Template ID**.
3. Select **MALP: Launch Reconnaissance** from the subreddit or post menu (`...`) whenever you want to draft a spotlight post.

---

## Support

Need help, found a bug, or have a feature request? Post in [r/grantdb](https://www.reddit.com/r/grantdb) with the app name (`malp-scout`), what you expected, what happened, and any error details or screenshots.

---

## Documentation

- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/malp-scout/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/malp-scout/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/malp-scout/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/malp-scout/PRIVACY.md)

*Built for Reddit's moderator community.*
