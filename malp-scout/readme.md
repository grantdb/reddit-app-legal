> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/malp-scout)

# MALP-Scout

> **Manual-only Stargate SG-1 content scouting and post drafting tool for Reddit moderators.**

**MALP-Scout** is an on-demand Stargate SG-1 content scout built for subreddit moderators. Using a local, hand-curated SG-1 knowledge base with strict zero-crossover filtering, it surfaces cast birthdays, episode spotlights, and show milestones for moderator preview, editing, and optional publishing — with zero external network calls, background schedulers, or automatic posting.

---

## At a Glance

- **100% Manual & Moderator Control**: Triggered strictly via **MALP: Launch Reconnaissance** in the Subreddit or Post Mod Menu. Zero auto-posting or background crons.
- **Local Curated SG-1 Knowledge Base**: Hand-reviewed dataset covering SG-1 main/recurring cast birthdays, notable episode air dates, and franchise milestones.
- **Strict Zero-Crossover Policy**: Enforces SG-1-only filtering, excluding Stargate Atlantis (SGA) and Stargate Universe (SGU) crossover content.
- **Configurable Quality Floor & Flair**: Moderators can configure the minimum quality tier (`Low`, `Medium`, `High`) and default post flair template ID in **Mod Tools > Installed Apps > MALP-Scout**.

---

## How It Works: The 4-Step Operational Pipeline

### 01 · Launch Reconnaissance

> **Moderator Menu Trigger**
> - Open the Subreddit Mod Menu (`...`) or any Post overflow menu and select **MALP: Launch Reconnaissance**.
> - Reads the subreddit's configured **Minimum Candidate Quality Tier** setting.

---

### 02 · Score & Filter Candidates

> **Deterministic Local Scouting**
> - Evaluates records in the bundled `sg1_curated_knowledge.json` dataset, prioritizes today's birthdays/anniversaries, enforces SG-1-only filtering, and generates up to 10 ranked candidates.
> - Returns fewer candidates if fewer items meet the configured quality floor — never pads with filler.

---

### 03 · Inspect & Edit

> **Pre-Publish Confirmation Form**
> - Choose a candidate from the picker to open the full title and Markdown editor.
> - Customize the title, body Markdown, spoiler flag, and optional default MALP post flair before publishing.

---

### 04 · Publish Post

> **Moderator-Approved Submission**
> - Click **Publish Post Now** to submit the text post to the subreddit via the App Account.
> - If a configured flair template ID is rejected by Reddit, the app automatically retries submission without flair so publishing still succeeds.

---

## Quick Setup

1. **Install**: Add **MALP-Scout** to your subreddit via the Reddit App Directory.
2. **Configure Settings (Optional)**: Open **Mod Tools > Installed Apps > MALP-Scout** to adjust **Minimum Candidate Quality Tier** (`Low` / `Medium` / `High`) or **Default Post Flair Template ID**.
3. **Run on Demand**: Select **MALP: Launch Reconnaissance** from the Subreddit or Post menu whenever you want to draft a spotlight post.

---

## Support

> **Official Support Community**
> - Post questions, bug reports, or feature requests in [https://www.reddit.com/r/grantdb](https://www.reddit.com/r/grantdb).
> - Include the app name, what you expected, what happened, and any error text or screenshots.
> - [Full User Guide](https://www.reddit.com/r/grantdb/wiki/malp-scout/)
> - [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/malp-scout/)

---

## Legal

This application is subject to the following legal agreements:
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/malp-scout/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/malp-scout/PRIVACY.md)

---
*Built for Reddit's moderator community.*
