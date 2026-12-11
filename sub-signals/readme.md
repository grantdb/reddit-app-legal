> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/sub-signals)

# Sub Signals

> **A strictly read-only moderator analytics dashboard for tracking live moderation activity, queue health, content trends, and contributor signals inside Reddit.**

Sub Signals gives subreddit moderation teams a fast, responsive analytics workspace directly inside a custom post. Built on Devvit Web with a Hono backend and React webview, it combines live moderation logs with automated hourly UTC snapshots stored in Redis so moderators can inspect 24-hour, 7-day, and 30-day trends without ever altering posts, comments, or user states.

## At a Glance

- **Strictly Read-Only Monitoring**: Sub Signals never removes, approves, locks, bans, or modifies any post, comment, or user. Every `/api/*` endpoint verifies subreddit moderator permissions server-side and returns HTTP 403 for non-moderators.
- **24h / 7d / 30d Overview & Live Queue Health**: Track Mod actions, Removals, Approvals, Bans, Reports handled (approximation), Active mods, period-over-period deltas, top action types, recent moderator activity, and live Queue Health (Needs Review, Unmoderated, Reported, Spam, and oldest queued item age).
- **Automated Snapshots & Manual Sync**: Hourly UTC collectors (`hourly-mod-snapshot`, `hourly-content-snapshot`), daily rollup/cleanup jobs (`daily-rollup`, `daily-cleanup`), passive comment counters, and a 5-minute cooldown **Sync Now** control keep Redis aggregates fresh without external databases or HTTP calls.
- **Full Content & Contributor Insights**: Explore post type breakdowns, top flairs, top linked domains, top removal reasons, peak posting hours (UTC), daily post volume sparklines, Top Posts (by score and comments), Top Posters, Top Commenters, Most Moderated Users, and the Moderator Leaderboard — with a **Hide Bots** toggle and **Light/Dark** theme switcher.

## How It Works: The 4-Step Operational Pipeline

### 01 · Open the Moderator Dashboard Post

> **Subreddit Menu Launch**
> - Moderators open the subreddit overflow menu and select **Open Sub Signals**.
> - The server checks Redis for an existing active dashboard post or creates a new custom post using the `dashboard` entrypoint.

---

### 02 · Collect Hourly & Passive Read-Only Signals

> **Scheduled UTC Snapshots & Comment Counting**
> - Hourly scheduled tasks ingest up to 1,000 recent moderation log entries (`hourly-mod-snapshot`), queue backlog counts, and recent posts (`hourly-content-snapshot`) into subreddit-scoped Redis hashes with atomic deduplication.
> - Deduplicated `onCommentSubmit` and `onCommentCreate` triggers passively increment daily comment and top-commenter counters.
> - Daily UTC jobs (`daily-rollup` and `daily-cleanup`) build compact 90-day rollups and prune raw daily hashes after 45 days.

---

### 03 · Enforce Moderator-Only Access on Every Request

> **Fail-Closed Server Guard**
> - Every `/api/*` endpoint verifies moderator status via Devvit server context before reading or returning any analytics data.
> - Non-moderators receive HTTP 403 (`moderator_required`) and never see moderator-only metrics in the initial HTML payload.

---

### 04 · Explore Trends Across Four Tabs

> **Responsive Feed Card & Full View**
> - Switch between `24h`, `7d`, and `30d` windows, toggle **Hide Bots**, switch Light/Dark themes, or trigger a manual **Sync Now** from the compact top bar.
> - Inspect **Overview**, searchable/paginated **Mod Actions**, **Content** insights, and **Users** leaderboards on desktop or mobile.

## Quick Setup

1. Install **Sub Signals** on your subreddit from the Reddit Developer Portal.
2. Open your subreddit moderator menu and click **Open Sub Signals** to create or open the dashboard post.
3. Click **Sync Now** in the Status drawer to capture your initial snapshot immediately, then let the hourly UTC collectors build 7-day and 30-day history automatically.

## Support

> **Community Support**: Visit [https://www.reddit.com/r/grantdb](https://www.reddit.com/r/grantdb) for support, feedback, and release updates.

- User Guide: [https://www.reddit.com/r/grantdb/wiki/sub-signals/](https://www.reddit.com/r/grantdb/wiki/sub-signals/)
- Technical Reference: [https://www.reddit.com/r/grantdb/wiki/index/all-apps/sub-signals/](https://www.reddit.com/r/grantdb/wiki/index/all-apps/sub-signals/)

## Legal

Sub Signals is licensed under the BSD-3-Clause license and operates strictly within Reddit's Devvit runtime using subreddit-scoped Redis storage. See [Terms of Service](TERMS.md) and [Privacy Policy](PRIVACY.md) for full details.

---

**GrantDB Apps · Moderation**

---
*Built for Reddit's moderator community.*
