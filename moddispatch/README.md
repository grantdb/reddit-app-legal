> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/moddispatch)

# Mod Dispatch

> Mod Dispatch adds shared ownership, live coordination, suggestions, and handoffs to the Reddit mod queue.

Mod Dispatch helps moderator teams coordinate who is handling each reported post or comment so teammates never duplicate work or step on each other's actions. Everything works through native Reddit post/comment menus and a moderator-only coordination dashboard.

---

## At a Glance

- **Interactive Coordination Post**: Displays a compact Feed Card with live queue counts and active team coverage, expanding into a Full View dashboard with Queue Overview, My Work, Batch Operations, Team Workload, Activity Stream, and Settings tabs.
- **Native Post & Comment Menu**: Select **Mod Dispatch** from any post or comment menu (`...`) to claim an item, release a claim, add a shared moderator note, suggest a case to a teammate, hand off ownership, escalate to senior mods, mark resolved, or check case status.
- **Automatic Native Action Sync**: Listens to subreddit moderator actions (`onModAction`) and automatically releases claims and reconciles cases when a moderator approves, removes, spams, or bans natively on Reddit.
- **Automated Background Maintenance**: Runs scheduled sweeps for stale claims (every 5 minutes), stale case reminders (every 15 minutes), escalation follow-ups (every 30 minutes), presence cleanup (every 5 minutes), and case data retention cleanup (daily at 03:00 UTC).
- **Dashboard Settings**: Configure claim inactivity timeouts (`10`, `15`, `30`, or `60` minutes), terminal actions, case grouping, senior moderator overrides, retention periods (`14`–`90` days), and optional Discord/Slack alerts inside the **Settings** tab.

---

## How It Works

### 1. Open the Coordination Dashboard
- Open your subreddit menu (`...`) and select **Mod Dispatch: Dashboard** to create or open your subreddit's pinned coordination post.
- Review live unclaimed, active, suggested, escalated, and resolved counts on the Feed Card, or click **Full Dashboard** for the expanded view.

### 2. Claim & Coordinate Items Natively
- On any post or comment, open the overflow menu (`...`) and select **Mod Dispatch**.
- Claim the item so teammates see you are reviewing it, attach moderator-only notes, suggest it to another moderator, hand off ownership at shift change, or escalate it to senior moderators.

### 3. Batch Actions & Shift Handoffs
- Use **Batch Operations** in the expanded dashboard to claim, release, suggest, hand off, note, escalate, or resolve up to 50 items at once with automatic conflict checks.
- Use **Start Shift Handoff** under **Team Workload** to transfer your active claims to an incoming moderator without losing history.

### 4. Stay Synced Automatically
- When a moderator takes a terminal action natively on Reddit, Mod Dispatch reconciles the case and releases the claim automatically (uncertain matches are flagged under **Needs Review**).
- Expired claims return to the queue automatically so nothing sits locked indefinitely.

---

## Quick Setup

1. Add **Mod Dispatch** to your subreddit from the Reddit App Directory.
2. Open your subreddit menu (`...`) and select **Mod Dispatch: Dashboard**.
3. Open the dashboard **Settings** tab to configure your claim timeout, senior moderators, retention period, and optional webhook alerts.
4. Open any post or comment menu (`...`) and select **Mod Dispatch** to start coordinating cases.

---

## Fetch Domains

- `discord.com` — Optional senior-mod-configured Discord webhook for structured operational alerts (no private moderator notes or Reddit user content are sent externally).
- `hooks.slack.com` — Optional senior-mod-configured Slack webhook for structured operational alerts (no private moderator notes or Reddit user content are sent externally).

---

## Support

Need help, found a bug, or have a feature request? Post in [r/grantdb](https://www.reddit.com/r/grantdb) with the app name (`moddispatch`), what you expected, what happened, and any error details or screenshots.

---

## Documentation

- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/moddispatch/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/moddispatch/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/moddispatch/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/moddispatch/PRIVACY.md)

*Built for Reddit's moderator community.*
