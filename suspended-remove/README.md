> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/suspended-remove)

# Suspended Remove

> **Clean mod queue backlogs from suspended and shadowbanned accounts automatically.**

Suspended Remove safely clears content left behind by suspended, deleted, or shadowbanned accounts. Featuring a configurable multi-stage verification pipeline with customizable waiting actions (Filter & Hide, Filter & Keep Public, or Temp Remove) and auto-recovery, it keeps your mod queue clean while protecting false flags.

---

## At a Glance

- **Two-stage verification**: Hold suspected items during a configurable confirmation window (`confirmChecks >= 2`) before applying permanent removal.
- **Three waiting-stage modes**: Choose between Filter & Hide, Filter & Keep Public, or Temporary Remove.
- **Automated account recovery**: Automatically restore and approve content if an account becomes accessible again.
- **Historical Post Cleanup**: Optionally search the subreddit and go back in time to remove (and optionally lock) past posts from confirmed suspended users.
- **User Removal Reason & Post/Comment Locking**: Optionally post a moderator-distinguished (and stickied/locked) removal comment on final action with configurable scope and prior-removal guards, and independently toggle locking removed posts and removed comments.
- **Source-Aware Queue Removal Reasons & Mod Notes**: Automatically attaches a source-aware subreddit Removal Reason (replacing `Add removal reason` in the Removed Queue with labels like `Suspended Remove (Orig: Reddit Spam)`) plus detailed internal mod notes and user profile notes.
- **Background queue scanning**: Continuously scans posts and comments across modqueue and spam folders.
- **Opt-in live submit scanning**: Optionally enable immediate author verification on `PostSubmit` and/or `CommentSubmit` (both start OFF by default in settings).

---

## How It Works: The 4-Step Operational Pipeline

### 01 · Scan
> **Modqueue, spam, and optional live submit discovery**
> - Suspended Remove scans posts and comments across your subreddit's modqueue and spam queue, and (when toggled on in settings) checks newly submitted posts and comments immediately on submit.

---

### 02 · Verify
> **Author accessibility check**
> - The engine tests author profile accessibility against the Reddit User API.

---

### 03 · Hold
> **Configurable waiting-period action**
> - When `confirmChecks >= 2`, your chosen waiting-period action (*Filter & Hide*, *Filter & Keep Public*, or *Temp Remove*) is applied during the recheck window.

---

### 04 · Action, Purge or Recover
> **Final enforcement or automatic recovery**
> - If the account remains inaccessible after all scheduled checks, the configured final action executes (along with optional user-facing removal comment, post lock, and Historical Cleanup), including for items originally filtered or removed by Reddit, AutoModerator, or another moderator/app (preserving the original reason in the final mod note); if the account recovers, items held only by Suspended Remove are automatically approved (or marked ready for review) while prior-filtered items keep their original reason untouched. Reddit admin/legal takedowns are always left completely untouched.

---

## Built for Queue Hygiene & Safe Verification

- **Two-Stage Enforcement**: Protects innocent users with a configurable waiting period before executing permanent removals.
- **Customizable Waiting Actions**:
  - *Filter & Hide*: Pulls items from public view into Needs Review while checks run.
  - *Filter & Keep Public*: Keeps items visible on the subreddit while tracking them in Needs Review.
  - *Temporary Remove*: Moves items to the removed queue during multi-day checks.
- **Automatic Account Recovery**: If an account is unsuspended or verified accessible on a subsequent check, Suspended Remove can automatically approve the item.
- **Optional User Removal Reason Comment**: Optionally post a distinguished, stickied, and locked removal reason comment on final action (Posts only or Posts & comments) with customizable `{author}`, `{subreddit}`, and `{itemType}` placeholders and a prior-removal guard to prevent double-commenting.
- **Optional Post & Comment Locking**: Independently toggle locking removed posts on final action, locking removed comments on final action (after any removal reply is posted), and locking removed historical posts.
- **Source-Aware Queue Removal Reasons (Saved Responses in Mod Tools)**: Because Reddit's Removed Queue card pill can only display saved subreddit Removal Reason titles, Suspended Remove lazily creates concise source-aware Removal Reasons in **Mod Tools > Saved Responses > Removal Reasons** (such as `Suspended Remove: Suspended Account`, `Suspended Remove (Orig: Reddit Spam)`, `Suspended Remove (Orig: AutoMod)`, or `Suspended Remove [WAITING] (Orig: Spam)`) only for sources actually encountered in your subreddit. Expect roughly **4-6 `Suspended Remove` entries** to appear in your Mod Tools Saved Responses list (and in your moderators' manual "Add removal reason" dropdown) over time so the Removed Queue clearly shows both Suspended Remove and the original filter/removal source.
- **Optional Historical Content Cleanup**: When enabled in Mod Settings, the app searches subreddit archives to remove (and optionally lock) past posts submitted by confirmed suspended authors.
- **Granular Mod Notes**: Independently toggle and customize internal mod notes attached during the waiting stage and final removal.
- **Automated Retention Capping**: Items in the verification pipeline are automatically expired and pruned after 14 days.
- **Native Settings Control**: Configure confirmation check counts, waiting modes, removal actions, and historical cleanup directly in Subreddit Mod Tools.

---

## Quick Setup

1. **Install**: Add **Suspended Remove** to your subreddit through the Reddit App Directory.
2. **Configure Pipeline**: Open **Mod Tools > Installed Apps > Suspended Remove**.
3. **Choose Waiting Mode**: Select your preferred waiting-stage action (*Filter & Hide* recommended).
4. **Historical Cleanup (Optional)**: Enable "Remove historical posts from suspended accounts" if you wish to purge older submissions from suspended users.
5. **Save**: Background queue scanning activates immediately with zero manual maintenance.

*No more orphaned mod queue items. Clean, safe queue automation directly inside Reddit.*

---

## Advanced Capabilities

Suspended Remove is engineered for resilient API status resolution and stateful multi-day queue tracking.

- **Account Accessibility Verifier**: Distinguishes between deleted accounts, shadowbanned users, and network timeouts.
- **Historical Post Purge Engine**: Searches subreddit archives via author indexing to identify and safely remove older submissions from confirmed suspended accounts.
- **Stateful Redis Queue**: Tracks pending items across configurable multi-day recheck schedules with atomic updates.
- **Auto-Recovery Restorer**: Re-evaluates queued items on subsequent crons and executes automated approvals upon profile restoration.
- **Mod Note Synchronizer**: Directly appends internal Reddit Mod Notes with customizable format templates.

---

## Designed to Assist Moderators

Suspended Remove verifies account accessibility to assist in queue hygiene and orphaned content management. Multi-stage checks and mod notes ensure transparency—human moderators retain full authority to review, approve, or adjust account verification settings at any time.

---

## Support

For help, bug reports, or feature requests, post in r/grantdb.
Please include:
- The app name.
- What you expected to happen.
- What happened instead.
- Any error message.
- Screenshots or relevant details.

## Legal

This application is subject to the following legal agreements:
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/suspended-remove/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/suspended-remove/PRIVACY.md)

---
*Built for Reddit's moderator community.*
