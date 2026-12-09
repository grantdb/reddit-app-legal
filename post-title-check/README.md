> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/post-title-check)

# Post Title Check

> **Enforce editorial standards, require title tags, and guide authors automatically.**

Post Title Check ensures your subreddit feed stays readable, informative, and clean. Validating submission titles against word counts, bracket tags, banned phrases, and character sets, it delivers instant, friendly removal feedback so authors can fix their titles and resubmit.

---

## At a Glance

- **Enforce title requirements**: Mandate required category brackets (e.g. `[News]`, `[OC]`, `[Guide]`).
- **Set minimum word counts**: Prevent lazy, vague titles like "Help" or "Look at this".
- **Block clickbait phrases**: Automatically filter clickbait terms, spoilers, or prohibited phrases.
- **Optional simple body check**: Validate minimum body character count, minimum body word count, and banned phrases on text posts (or all posts).
- **Flexible exceptions**: Exempt moderators, approved users, specific user flair template IDs, or specific post flair template IDs.
- **Optional locking & configurable Copy & Resubmit**: Optionally lock removed posts and/or lock the app's distinguished sticky removal comment, and configure Copy & Resubmit delivery (`Public comment + PM`, `Author PM only`, `Public comment only`, or `Off`), including options to include/exclude original body and link URL or hide original text on Banned Phrase removals.

---

## How It Works: The 4-Step Operational Pipeline

### 01 · Submit
> **New post detection**
> - A user submits a new post to the subreddit.

---

### 02 · Evaluate
> **Exceptions, title, and optional body validation**
> - Post Title Check first checks exemptions (moderators, approved users, user flair template IDs, and post flair template IDs), then evaluates the title and optional body rules (length, word count, bracket tags, English/ASCII, and banned phrases).

---

### 03 · Action
> **Automated removal, sticky notice, and optional locking**
> - If a violation is detected, the post is removed with a queue removal note, a distinguished sticky comment is published, and the post and/or removal comment can optionally be locked.

---

### 04 · Guide
> **Copy & Resubmit author PM**
> - The author receives a private message with their original text and instructions to correct and resubmit.

---

## Quick Setup

1. **Install**: Add **Post Title Check** to your subreddit through the Reddit App Directory.
2. **Configure Rules**: Open **Mod Tools > Installed Apps > Post Title Check** to configure title rules, optional body checks, exemptions, and locking options.
3. **Add Banned Words**: Enter prohibited clickbait phrases separated by commas.
4. **Save**: Automated title validation begins immediately on all incoming community submissions.

---

## Support

> **Need Help?** Post in [https://www.reddit.com/r/grantdb](https://www.reddit.com/r/grantdb) with the app name, what you expected, what happened, and any error text or screenshots.
>
> - **User Guide**: [https://www.reddit.com/r/grantdb/wiki/post-title-check/](https://www.reddit.com/r/grantdb/wiki/post-title-check/)
> - **Technical Reference**: [https://www.reddit.com/r/grantdb/wiki/index/all-apps/post-title-check/](https://www.reddit.com/r/grantdb/wiki/index/all-apps/post-title-check/)

---

## Legal

This application is subject to the following legal agreements:
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/post-title-check/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/post-title-check/PRIVACY.md)

---
*Built for Reddit's moderator community.*
