> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/sub-signals)

# Sub Signals

> **A strictly read-only moderator analytics dashboard for tracking live moderation activity, queue health, content trends, and contributor signals inside Reddit.**

Sub Signals gives subreddit moderation teams a fast, responsive analytics workspace directly inside a custom post. Built on Devvit Web with a Hono backend and React webview, it combines live moderation logs with automated hourly UTC snapshots stored in Redis so moderators can inspect 24-hour, 7-day, and 30-day trends without ever altering posts, comments, or user states.

---

## At a Glance

- **Strictly Read-Only Monitoring**: Sub Signals never removes, approves, locks, bans, or modifies any post, comment, or user. Every `/api/*` endpoint verifies subreddit moderator permissions server-side and returns HTTP 403 for non-moderators.
- **24h / 7d / 30d Overview, Community Pulse & Queue/Modmail Health**: Track Mod actions, Removals, Approvals, Bans, Reports handled (approximation), Active mods vs. total team size, Human vs. AutoMod/Bot split, daily Removals vs. Approvals trends, Subscribers & net growth, Online Now & peak online users, Banned/Muted counts, full 4-queue health (Needs Review, Reported, Unmoderated, Spam), Queue SLA age buckets (`<1h`, `1-6h`, `6-24h`, `>24h`), and read-only Modmail inbox counts.
- **Automated Snapshots & Manual Sync**: Hourly UTC collectors (`hourly-mod-snapshot`, `hourly-content-snapshot`), daily rollup/cleanup jobs (`daily-rollup`, `daily-cleanup`), passive comment counters, and a 5-minute cooldown **Sync Now** control keep Redis aggregates fresh without external databases or HTTP calls.
- **Full Content & Contributor Insights**: Explore post type breakdowns, engagement by post type and flair (avg score & comments), post removal rate, day-of-week posting volume (Mon–Sun), Mod Coverage vs. Posting Hours (24h UTC), top linked domains, top removal reasons, daily post volume sparklines, Top Posts (by score and comments), Top Posters, Top Commenters, Most Moderated Users, and the Moderator Leaderboard — with a **Hide Bots** toggle and **Light/Dark** theme switcher.

---

## How It Works: The 4-Step Operational Pipeline

### 01 · Open the Dashboard
> **Subreddit Menu Launch**
> - Moderators open the subreddit overflow menu and select **Open Sub Signals**.
> - The server checks Redis for an existing active dashboard post or creates a new custom post using the `dashboard` entrypoint.

---

### 02 · Collect Signals
> **Scheduled UTC Snapshots & Passive Comment Counting**
> - Hourly scheduled tasks ingest up to 1,000 recent moderation log entries (`hourly-mod-snapshot`), queue backlog counts, and recent posts (`hourly-content-snapshot`) into subreddit-scoped Redis hashes with atomic deduplication.
> - Deduplicated `onCommentSubmit` and `onCommentCreate` triggers passively increment daily comment and top-commenter counters.
> - Daily UTC jobs (`daily-rollup` and `daily-cleanup`) build compact 90-day rollups and prune raw daily hashes after 45 days.

---

### 03 · Verify Access
> **Fail-Closed Moderator Guard**
> - Every `/api/*` endpoint verifies moderator status via Devvit server context before reading or returning any analytics data.
> - Non-moderators receive HTTP 403 (`moderator_required`) and never see moderator-only metrics in the initial HTML payload.

---

### 04 · Explore Trends
> **Zero-Scroll Feed Card & Full View Workspace**
> - View a compact, zero-overflow KPI summary on the inline Feed Card (Mod actions, Needs Review backlog, Subscribers/Online, Active mods, Human vs. Bot split, and quick-jump buttons) with zero clipped content.
> - Tap **Open Full Dashboard** (or a quick-jump tab) to enter Full View and explore **Overview**, searchable/paginated **Mod Actions**, **Content** insights, and **Users** leaderboards on desktop or mobile.

---

## Quick Setup

1. **Install**: Add **Sub Signals** to your subreddit from the Reddit Developer Portal.
2. **Open Dashboard**: Select **Open Sub Signals** from the subreddit moderator menu to create or open the dashboard post.
3. **Capture Initial Snapshot**: Open **Status** and click **Sync Now** to populate your initial metrics immediately, then let the hourly UTC collectors build 7-day and 30-day history automatically.

---

## Support

> **Need Help?** Post in [https://www.reddit.com/r/grantdb](https://www.reddit.com/r/grantdb) with the app name, what you expected, what happened, and any error text or screenshots.
>
> - **User Guide**: [https://www.reddit.com/r/grantdb/wiki/sub-signals/](https://www.reddit.com/r/grantdb/wiki/sub-signals/)
> - **Technical Reference**: [https://www.reddit.com/r/grantdb/wiki/index/all-apps/sub-signals/](https://www.reddit.com/r/grantdb/wiki/index/all-apps/sub-signals/)

---

## Legal

This application is subject to the following legal agreements:
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/sub-signals/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/sub-signals/PRIVACY.md)

---
*Built for Reddit's moderator community.*
