> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/testrank)

# TestRank

> **Reward quality beta-testing feedback, track community tester XP, sync prestige user flairs, and maintain live subreddit leaderboards.**

TestRank is a tester recognition and leaderboard app built for beta-testing communities. App creators (OPs) award points directly from Reddit comment menus when testers join tests, share helpful feedback, report bugs, or verify fixes. TestRank updates weekly and monthly leaderboards, upgrades Reddit user flairs along a 6-tier prestige ladder, and gives moderators full audit and override tools.

---

## At a Glance

- **One-Click Comment Awards**: App creators award points directly from comment menus (`...`) for Registered Tester (`+5`), Helpful Feedback (`+10`), Bug Found (`+25`), and Fix Verified (`+30`).
- **6-Tier Prestige Flair Sync**: Automatically promotes testers from `App Explorer` (`0 pts`) through `Helpful Tester` (`50`), `Bug Hunter` (`150`), `Elite Tester` (`350`), `Master Tester` (`750`), to `Grandmaster Tester` (`1,500+`).
- **Live Community Leaderboards**: Interactive custom-post leaderboards (Feed Card + Full View) backed by real-time rankings.
- **Anti-Abuse Protection**: Server-side deduplication prevents duplicate awards on the same comment and blocks self-crediting.
- **Moderator Audit & Override**: Open **Open TestRank Mod Dashboard** from the subreddit menu (`...`) to inspect audit logs, manage eligibility, or adjust scores with mandatory reason logging.

---

## How It Works

### 1. Post Onboarding
- When a developer submits an eligible testing post (optionally requiring post flair), TestRank delivers onboarding instructions via sticky comment or direct message based on your subreddit settings.

### 2. Developer Awards from Comment Menus
- When testers reply with feedback, bug reports, or fix verifications, the OP selects **Mark Registered Tester**, **Mark Helpful Feedback**, **Mark Bug Found**, or **Mark Fix Verified** from the comment menu (`...`).

### 3. Live Leaderboards & Flair Progression
- Points update the subreddit leaderboard immediately and promote the tester's Reddit user flair as they reach new prestige tiers.

### 4. Moderator Oversight
- Moderators can review award history, adjust scores with reason logs, and manage pinned leaderboard posts from the subreddit menu (`...`).

---

## Quick Setup

1. Add **TestRank** to your subreddit from the Reddit App Directory.
2. Open your subreddit menu (`...`) and select **Create TestRank Leaderboard Post** to create the pinned community leaderboard.
3. Configure onboarding delivery and flair rules in **Mod Tools > Installed Apps > TestRank**.

---

## Support

Need help, found a bug, or have a feature request? Post in **[r/grantdb](https://www.reddit.com/r/grantdb)** with the app name (`testrank`), what you expected, what happened, and any error details or screenshots.

---

## Documentation

- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/testrank/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/testrank/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/testrank/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/testrank/PRIVACY.md)

*Built for Reddit's moderator community.*
