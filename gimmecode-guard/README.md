> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/gimmecode-guard)

# GimmeCode Guard
> **Weighted comment scoring to detect and handle low-effort "give me code" and link requests automatically.**

GimmeCode Guard evaluates new comments on your subreddit using a weighted scoring engine to catch low-effort code or link requests while sparing helpful comments, code snippets, and appreciative replies. Moderators configure thresholds, phrase lists, and warning templates inside the **GimmeCode Guard Dashboard** custom post.

---

## At a Glance
- **Weighted Scoring Engine**: Scores incoming comments based on matched request phrases (built-in default phrases plus custom phrases), word count, code blocks, and appreciation signals so legitimate discussion is not penalized.
- **Graduated Enforcement Thresholds**: Tracks cumulative user scores across comments and escalates cleanly through configurable **Warn** (default 3), **Report** (default 9), and **Remove** (default 15) thresholds.
- **Smart Exemptions**: Automatically exempts subreddit moderators, approved users, and post authors (configurable in the dashboard).
- **Dashboard, Simulator & Logs**: Open **GimmeCode Guard Dashboard** from the subreddit menu (`...`) to inspect stats, review flagged comments, edit phrases and warning templates, and test sample comments in the built-in Simulator.
- **Delete Cleanup**: Cleans up comment tracking automatically when comments are deleted.

---

## How It Works
### 1. Open Dashboard & Configure
- Open your subreddit menu (`...`) and select **GimmeCode Guard Dashboard** to create or view the control center custom post.
- Adjust Warn, Report, and Remove score thresholds, enable or customize phrases, set exemptions, and customize the warning reply template.

### 2. Score Incoming Comments
- When a new comment is submitted, GimmeCode Guard evaluates it against your phrase list and scoring signals, updating the author's cumulative score.

### 3. Warn, Report, or Remove
- Depending on the score tier reached, GimmeCode Guard posts your configured warning reply, reports the comment to the mod queue, or removes it and logs the action in the dashboard.

---

## Quick Setup
1. Add **GimmeCode Guard** to your subreddit from the Reddit App Directory.
2. Open your subreddit menu (`...`) and select **GimmeCode Guard Dashboard**.
3. Review your thresholds, phrases, and exemptions in the dashboard, and test sample comments in the built-in Simulator.

---

## Support
Need help, found a bug, or have a feature request? Post in **[r/grantdb](https://www.reddit.com/r/grantdb)** with the app name (`gimmecode-guard`), what you expected, what happened, and any error details or screenshots.

---

## Documentation
- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/gimmecode-guard/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/gimmecode-guard/)

---

## Legal
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/gimmecode-guard/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/gimmecode-guard/PRIVACY.md)

*Built for Reddit's moderator community.*
