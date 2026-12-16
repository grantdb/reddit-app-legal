> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/reference-reply-bot)

# Reference Reply Bot

> Automated support intake, tailored troubleshooting replies, and `fixed` resolution tracking for `r/grantdb`.

Reference Reply Bot watches new support posts, identifies which app a post is asking about, replies with practical troubleshooting steps and documentation links, and updates the post flair to `Fixed` when the author or a moderator replies `fixed`.

---

## At a Glance

- **Automatic Support Intake**: Monitors new posts matching your configured support flairs (default: `Support`, `Bug`, `Bug Report`, `Help`, `Question`) or detected support intent, with per-post deduplication and a configurable per-user cooldown (default 15 minutes; moderators bypass cooldown).
- **App Matching & Completeness Checks**: Matches app names and aliases from the seeded knowledge base, checks whether key details are included, and adds a gentle reminder when important troubleshooting info is missing.
- **Automated `fixed` Resolution**: Listens for `fixed` replies (also accepts `!fixed` or `/fixed`) from the post author or a moderator, applies the configured `Fixed` post flair template, and posts a follow-up asking what solved the issue.
- **Moderator Menu Controls**: Includes **GrantDB Support: Moderator Hub** on the subreddit menu (seed/sync knowledge base, clear your testing cooldown, or clear cache) and **GrantDB Support: Analyze & Reply to Post** on any post menu for on-demand replies.

---

## How It Works

### 1. Monitor New Support Posts
- Checks each new post against your enabled toggle, monitored support flairs, and detected support intent.
- Prevents duplicate replies with a one-time reply record per post, a short concurrency lock, and your configured per-user cooldown window.

### 2. Match the App & Check Intake Details
- Scans the post title and body against the seeded knowledge base (sourced from `wiki/bot_knowledge`) to identify the app.
- Scores how complete the report is against your completeness threshold to decide whether to append a missing-details reminder.

### 3. Post Troubleshooting Guidance
- Replies with your custom intro template, tailored troubleshooting tips, and up to your configured link cap (default 2).
- Appends an optional resolution footer inviting the author to reply `fixed` once the problem is solved.

### 4. Track `fixed` Confirmations
- When the post author or a subreddit moderator replies `fixed`, applies your configured `Fixed` post flair template.
- Posts a follow-up asking the user to briefly share what fixed the issue so future readers benefit.

---

## Quick Setup

1. Add **Reference Reply Bot** to your subreddit and make sure a `Fixed` post flair template exists.
2. Open **Mod Tools > Installed Apps > Reference Reply Bot** to review your monitored support flairs, cooldown window, link cap, and custom reply templates.
3. Open the subreddit menu (`...`) and select **GrantDB Support: Moderator Hub** to seed or sync the knowledge base (it also auto-seeds on the first support post if empty).

---

## Support

Need help, found a bug, or have a feature request? Post in [r/grantdb](https://www.reddit.com/r/grantdb) with the app name (`reference-reply-bot`), what you expected, what happened, and any error details or screenshots.

---

## Documentation

- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/reference-reply-bot/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/reference-reply-bot/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/reference-reply-bot/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/reference-reply-bot/PRIVACY.md)

*Built for Reddit's moderator community.*
