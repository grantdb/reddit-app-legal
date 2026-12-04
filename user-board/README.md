> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/user-board)

# User Board

> **Gamify community engagement and showcase your top contributors in a live, quality-driven leaderboard with a Top-3 podium, search, and moderator tuning console.**

User Board recognizes and rewards your most valuable community members. Calculating participation scores based on community reception (post upvotes, comment upvotes, post discussions, and replies) rather than raw post volume, it renders an interactive Top-3 podium and contributor leaderboard directly inside your subreddit feed, with an Expanded Dashboard for full standings, live username search, and moderator controls.

---

## At a Glance

- **Top-3 Podium & Zero-Scroll Inline Board**: Showcases `#1 Gold`, `#2 Silver`, and `#3 Bronze` contributors above compact ranked rows with relative score bars, trend pills, and clean pagination.
- **Engagement-first scoring**: Rewards positive community reception (post upvotes, comment upvotes, discussion sparked, and replies received) while clamping downvoted posts to zero.
- **Expanded Dashboard & Live Search**: Anyone can open **Full Board** to browse 7D/30D/90D standings, filter by username, sort by Type, Level, or Trends, and inspect per-user metric drawers with direct profile links.
- **1-Click Scoring Presets & Custom Weights**: Moderators can choose *Balanced*, *Quality-First*, *Discussion-Focused*, or *Consistent Regulars* presets—or fine-tune all 7 weights independently.
- **Themes, Accent Colors & Exclusions**: Supports Dark and Light modes, 5 Accent Color presets (Blue, Emerald, Amber, Violet, Crimson), moderator exclusion, and a custom excluded users/bots list.
- **Scheduled Background Refresh**: Devvit Web scheduler (`recomputeLeaderboardJob`) automatically refreshes cached Redis snapshots on your configured interval (1h to 24h).

---

## How It Works: The 4-Step Operational Pipeline

### 01 · Deploy
> **Generate the community leaderboard post**
> - A moderator clicks **Create Subreddit User Board** from Subreddit Mod Tools to publish the interactive custom post (automatically respecting SFW and 18+/NSFW subreddit settings).

---

### 02 · Collect
> **Scan recent posts and comment threads**
> - On install, scheduled refresh, or manual recompute, the server scans recent submissions and top comment threads within the active timeframe window while filtering out removed, spam, moderator (optional), and excluded bot accounts.

---

### 03 · Score & Rank
> **Calculate weighted engagement standings**
> - Each contributor is scored across post upvotes, comment upvotes, post discussions, replies received, baseline volume, and active days, then assigned a contributor role (*Top Poster*, *Commenter*, *Engager*, *Consistent*, *Rising Star*) and level tier (*Bronze* to *Diamond*).

---

### 04 · Showcase & Tune
> **Interactive podium, full board, and moderator console**
> - Visitors browse the Top-3 podium and ranked list directly in the feed or open **Full Board** to search and inspect detailed stats. Moderators click **Settings** to tune weights, apply presets, pick an accent color, or trigger an immediate recount.

---

## Quick Setup

1. **Install**: Add **User Board** to your subreddit through the Reddit App Directory.
2. **Create Board**: Select **Create Subreddit User Board** from Subreddit Mod Tools.
3. **Customize (Optional)**: Click **Settings** in the board header to pick a scoring preset, accent color, timeframe, or excluded bots list.
4. **Pin**: Sticky the generated post to showcase your top community contributors.

---

## Support

> **Need Help?** Post in [https://www.reddit.com/r/grantdb](https://www.reddit.com/r/grantdb) with the app name, what you expected, what happened, and any error text or screenshots.
>
> - **User Guide**: [https://www.reddit.com/r/grantdb/wiki/user-board/](https://www.reddit.com/r/grantdb/wiki/user-board/)
> - **Technical Reference**: [https://www.reddit.com/r/grantdb/wiki/index/all-apps/user-board/](https://www.reddit.com/r/grantdb/wiki/index/all-apps/user-board/)

---

## Legal

This application is subject to the following legal agreements:
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/user-board/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/user-board/PRIVACY.md)

---
*Built for Reddit's moderator community.*
