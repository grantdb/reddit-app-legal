> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/automod-easy)

# AutoMod Easy

> **Write, test, and safely deploy AutoModerator rules in a visual sandbox inside Reddit.**

AutoMod Easy turns error-prone YAML editing into a guided rule studio right inside your subreddit. Audit your live `config/automoderator` rules for syntax and regex risks, simulate draft rules against sample posts and comments without touching live traffic, browse starter templates and Rules Hub migration blueprints, and deploy updates with automatic rollback snapshots.

---

## At a Glance

- **Visual Sandbox Simulator**: Test multi-document AutoModerator YAML against sample titles, bodies, domains, and account details with word-boundary matching before publishing.
- **Rule Health & Regex Linter**: Inspects your live `config/automoderator` wiki page for syntax errors, unescaped regex patterns, risky wildcards, and schema issues.
- **Starter Templates & Rules Hub Advisor**: Customize ready-made templates for profanity, spam links, title tags, and account age gates, or view Rules Hub / Automations migration blueprints.
- **Safe Wiki Saves & Rollback**: Deploys directly to `config/automoderator` (for moderators with `all` or `wiki` permissions) and automatically saves up to 20 unique pre-change snapshots for 1-click diff and restore.

---

## How It Works

### 1. Launch & Audit Live Rules

- Open your subreddit menu (`...`) and select **AutoMod Easy** to load your current `config/automoderator` page and inspect syntax, regex safety, and Rules Hub compatibility.

### 2. Draft or Customize Rules

- Start from built-in templates or edit YAML directly, and use the **Migration** tab to map common legacy AutoModerator rules to Rules Hub / Automations patterns.

### 3. Simulate in the Sandbox

- Run your draft rules against sample posts and comments to see exactly which rules trigger and why — with zero effect on live subreddit content.

### 4. Deploy With Rollback Protection

- Before every save, append, or restore, AutoMod Easy records a timestamped snapshot so you can compare diffs and roll back to any of the last 20 revisions.

---

## Quick Setup

1. Add **AutoMod Easy** to your subreddit from the Reddit App Directory.
2. Open your subreddit menu (`...`) and select **AutoMod Easy**.
3. Review your rule health audit, test edits in the **Sandbox**, and deploy changes safely with automatic snapshot backups.

---

## Support

Need help, found a bug, or have a feature request? Post in [r/grantdb](https://www.reddit.com/r/grantdb) with the app name (`automod-easy`), what you expected, what happened, and any error details or screenshots.

---

## Documentation

- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/automod-easy/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/automod-easy/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/automod-easy/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/automod-easy/PRIVACY.md)

*Built for Reddit's moderator community.*
