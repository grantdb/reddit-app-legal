> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/sub-signals)

# Sub Signals

> A strictly read-only moderator analytics dashboard for tracking moderation activity, queue health, content trends, and contributor insights inside Reddit.

Sub Signals gives subreddit moderation teams a fast analytics workspace inside a custom post. It combines live moderation logs with automated hourly snapshots so moderators can review 24-hour, 7-day, and 30-day trends without ever modifying posts, comments, or user states.

---

## At a Glance

- **Strictly Read-Only & Moderator-Gated**: Never removes, approves, locks, bans, or changes any post, comment, or user. All dashboard data is restricted to subreddit moderators — non-moderators cannot access metrics.
- **24h / 7d / 30d Overview & Queue Health**: Track mod actions, removals, approvals, bans, active moderators vs. team size, human vs. AutoMod/bot split, subscriber and online trends, 4-queue backlog counts (Needs Review, Reported, Unmoderated, Spam), queue wait-time age buckets, and read-only Modmail counts.
- **Automated Hourly Snapshots & Manual Sync**: Hourly collectors, daily rollups, passive comment counters, and a **Sync Now** button (5-minute cooldown) keep metrics fresh inside Reddit with zero external API calls.
- **Content & Contributor Insights**: View post type and flair engagement, removal rates, posting volume by day of week and hour, top linked domains, top removal reasons, Top Posts, Top Posters, Top Commenters, Most Moderated Users, and the Moderator Leaderboard — plus a **Hide Bots** toggle and Light/Dark theme switcher.

---

## How It Works

### 1. Open the Dashboard Post
- Open your subreddit menu (`...`) and select **Open Sub Signals**.
- Reopens your subreddit's existing dashboard post or creates a new custom post if one does not exist yet.

### 2. Collect Signals Automatically
- Hourly background snapshots gather recent moderation log activity, queue backlog counts, recent posts, and community stats, while passive triggers track daily comment counts and scrub deleted posts from cached top-post lists.
- Daily maintenance builds compact 90-day rollups and prunes older raw daily snapshots automatically.

### 3. Protect Moderator Data
- Every dashboard data request verifies moderator permissions on Reddit's servers before returning any metrics.

### 4. Review Trends in Feed Card or Full View
- Check key numbers at a glance on the compact Feed Card (mod actions, Needs Review backlog, subscribers/online, active moderators, and human vs. bot split).
- Click **Open Full Dashboard** (or any quick-jump tab) to explore **Overview**, searchable **Mod Actions**, **Content**, and **Users** views on desktop or mobile.

---

## Quick Setup

1. Add **Sub Signals** to your subreddit from the Reddit App Directory.
2. Open your subreddit menu (`...`) and select **Open Sub Signals** to create or open your dashboard post.
3. Click **Sync Now** inside the dashboard to load your first snapshot immediately, then let the hourly collectors build 7-day and 30-day history automatically.

---

## Support

Need help, found a bug, or have a feature request? Post in [r/grantdb](https://www.reddit.com/r/grantdb) with the app name (`sub-signals`), what you expected, what happened, and any error details or screenshots.

---

## Documentation

- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/sub-signals/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/sub-signals/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/sub-signals/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/sub-signals/PRIVACY.md)

*Built for Reddit's moderator community.*
