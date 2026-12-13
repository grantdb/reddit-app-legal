> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/automod-easy)

# AutoMod Easy

> **Write, test, and optimize AutoModerator rules in a visual, safe sandbox.**

AutoMod Easy replaces error-prone YAML editing with an interactive rule builder and testing studio inside Reddit. Audit existing `config/automoderator` rules for safety risks, test configurations against sample posts in a secure sandbox, customize starter templates, check Rules Hub / Automations compatibility, and deploy changes to your subreddit wiki with automated pre-mutation rollback snapshots.

## At a Glance

- **Visual Sandbox Simulator**: Test multi-document AutoMod YAML against sample posts and comments with accurate word-boundary matching without touching live submissions.
- **Rule Health & Regex Linter**: Inspect your active `config/automoderator` page for syntax errors, unescaped regexes, risky wildcards, and schema issues.
- **Rules Hub & Automations Advisor**: Automatically detects legacy AutoMod vs. Rules Hub communities and provides copyable migration blueprints for common filter patterns.
- **Safe Wiki Deployment & Rollback**: Deploy verified rules directly to `config/automoderator` (requires `all` or `wiki` mod permissions) with automatic deduplicated rollback snapshots (up to 20 revisions).

## How It Works: The 4-Step Operational Pipeline

### 01 · Launch & Audit Existing Rules

> **Instant health scorecard and Rules Hub compatibility check**
> - Open **AutoMod Easy** from your subreddit menu to load your current `config/automoderator` wiki page.
> - The app inspects syntax, regex safety, and Rules Hub / Automations compatibility automatically.

---

### 02 · Draft or Customize Rules

> **Curated starter templates and visual YAML authoring**
> - Customize starter templates for profanity, spam links, title tags, and account age gates, or edit rules directly in the editor.
> - On Rules Hub communities, use the **Migration** tab to translate legacy enforcement patterns into natural-language Rules Hub / Automations policies.

---

### 03 · Simulate in the Sandbox

> **Zero-risk testing against sample posts and comments**
> - Run your draft YAML against sample titles, bodies, domains, and account metadata to verify which rules trigger and why.
> - Catch syntax mistakes, missing quotes, or overly broad wildcards before publishing to live traffic.

---

### 04 · Deploy With Automatic Snapshots

> **Permission-gated wiki saves and 1-click diff rollback**
> - Before any save, append, or restore writes to `config/automoderator`, AutoMod Easy captures a timestamped pre-mutation snapshot in Redis.
> - Compare side-by-side diffs and restore any of the last 20 unique revisions at any time.

## Quick Setup

1. **Install**: Add **AutoMod Easy** to your subreddit from the Reddit App Directory.
2. **Open Studio**: Launch **AutoMod Easy** from your subreddit moderation menu.
3. **Audit & Test**: Review your health scorecard, test new rules in the **Sandbox**, and deploy safely with automatic snapshot backups.

---

## Support

> **Community Support & Feature Requests**
> For questions, troubleshooting, or bug reports, join the official community:
> **[https://www.reddit.com/r/grantdb](https://www.reddit.com/r/grantdb)**

- **User Guide**: [https://www.reddit.com/r/grantdb/wiki/automod-easy/](https://www.reddit.com/r/grantdb/wiki/automod-easy/)
- **Technical Reference**: [https://www.reddit.com/r/grantdb/wiki/index/all-apps/automod-easy/](https://www.reddit.com/r/grantdb/wiki/index/all-apps/automod-easy/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/automod-easy/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/automod-easy/PRIVACY.md)

---
*Built for Reddit's moderator community.*
