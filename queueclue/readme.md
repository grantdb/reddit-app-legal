> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/queueclue)

# QueueClue — Full User Guide

QueueClue is a strictly read-only moderation assistant for Reddit communities. It inspects available Reddit metadata, subreddit moderation logs, and captured filter/action events to explain why a post or comment was filtered, removed, reported, or collapsed — without altering any moderation state.

---

## Overview

Moderators often open **Needs Review**, **Removed**, or **Spam** and see an item with no obvious explanation. QueueClue gathers all available evidence on demand into a structured **Review Summary** answering four core questions:

1. **What happened** to this post or comment?
2. **Who or what performed the action** (AutoModerator, a community moderator, a verified Devvit app, Reddit Trust & Safety, or the author)?
3. **Why** was the action taken (rule reason, attached removal reason, moderation log details, removal comment, or deletion classification)?
4. **What evidence supports that explanation** — and what information is conflicting or unavailable from Reddit?

QueueClue is strictly read-only: it never approves, removes, filters, locks, comments on content, or writes moderation notes.

---

## Key Features

- **Strictly Read-Only Inspection**: Opens a native read-only modal from any post or comment moderator menu and returns you to the exact same queue position when closed.
- **Evidence-Classified Review Summary**: Separates **Summary**, **Confirmed Evidence**, **Moderation Timeline**, **Conflicting Evidence**, **Possible Explanations**, **Reports & Signals**, **Author Context**, and **Unavailable / Check Details**.
- **Moderation Log & Removal Reason Correlation**: Matches the exact post (`t3_`) or comment (`t1_`), prioritizes removal and `addremovalreason` entries over unrelated edits, resolves removal reason IDs when available, and deduplicates stored trigger events against live moderation logs.
- **Devvit App & Actor Identification**: Recognizes verified Devvit app accounts (both first-party and third-party) using Reddit's `AccountTypeV2` metadata on `ModAction` events, identifies Reddit administrators and AutoModerator, and never guesses bot status from usernames.
- **Deletion Event Classification**: Captures `onPostDelete` and `onCommentDelete` non-content source and reason categories (author deletion, admin removal, spam, legal, explicit content) to fill visibility gaps — especially on comments where Reddit omits `removedByCategory`.
- **Crowd Control vs. Removal Separation**: Clearly distinguishes Crowd Control comment collapses from actual removals.
- **On-Demand Author Context & Community History**: Displays account status (active, deleted, suspended, or unavailable), age at posting, global and subreddit karma, verified email, approved/banned flags, up to 5 recent user mod notes, and optional recent subreddit posts and comments.

---

## Quick Setup

1. Open the Reddit App Directory and add **QueueClue** to your subreddit (requires a moderator account with app installation permissions).
2. QueueClue works immediately after installation with defaults enabled for both posts and comments.
3. Open your subreddit's **Needs Review** queue, open the moderator menu (`...`) on any post or comment, and select **QueueClue: Why filtered?**.
4. Optional: Open **Mod Tools > Installed Apps > QueueClue** to adjust toggles, scan depth (`50` or `100`), or your **Community Time Zone**.

---

## Configuration and Settings

Open **Mod Tools > Installed Apps > QueueClue** to adjust any installation setting:

| Setting | Default | Description |
|---|---|---|
| **Enable for posts** | `true` | Allows moderators to run QueueClue on posts and enables post trigger capture. |
| **Enable for comments** | `true` | Allows moderators to run QueueClue on comments and enables comment trigger capture. |
| **Show author signals and recent mod notes** | `true` | Displays on-demand account status, account age at posting, karma, subreddit karma, verified email, approved/banned status, and up to 5 recent user mod notes. |
| **Show author's previous posts & comments in this community** | `true` | Performs an on-demand lookup of the author's recent posts and comments in your subreddit (live vs. removed status; never stored in Redis). |
| **Moderation Log Scan Depth** | `50` | Choose `50` recent entries (faster default) or `100` recent entries (deeper scan for busier communities). |
| **Community Time Zone** | `UTC` | Displays timestamps in your community's local time alongside UTC and relative elapsed time. |
| **Custom IANA Time Zone Identifier** | *(blank)* | Used only when **Community Time Zone** is set to `Custom` (for example, `America/Sao_Paulo`). |

### Moderator Permissions Required

Only moderators of the current subreddit with **`all`** or **`posts`** permissions can open QueueClue. QueueClue verifies your moderator permissions and confirms the target post or comment belongs to your current subreddit before reading any records.

---

## Using QueueClue on Posts and Comments

1. Navigate to **Mod Tools > Queue** (**Needs Review**, **Reported**, **Removed**, **Spam**, or **Unmoderated**), or open any post or comment directly in your subreddit.
2. Open the moderator action menu (`...`) on the post or comment.
3. Select **QueueClue: Why filtered?**.
4. Review the read-only **Review Summary** modal and select **Close** to return to your queue.

---

## Interpreting Removal Sources

QueueClue classifies removal sources strictly according to verified Reddit metadata, moderation logs, and trigger events:

- **AutoModerator Filter (`automod_filtered` / AutoModerator trigger)**: Held in Needs Review by an AutoModerator rule using `action: filter`. When the rule supplies an `action_reason`, QueueClue displays it verbatim. When no reason is supplied, QueueClue shows author signals (account age, karma) as potential filter triggers.
- **Subreddit Moderator, Devvit App, or Bot (`removelink` / `removecomment` / `spamlink` / `spamcomment` / `moderator`)**:
  - **Confirmed Devvit App**: Displayed with `(Confirmed Devvit App)` — and app display name when available — only when confirmed by Reddit's `ACCOUNT_TYPE_APP` metadata on captured `ModAction` events. Works for both your own apps and third-party Devvit apps.
  - **Standard Account**: Displayed neutrally as `u/<username>` (or `(Standard account — human moderator or third-party bot)`). Reddit does not universally distinguish third-party OAuth/PRAW bots from human moderators, so QueueClue never labels an account as a bot based on its username.
  - **Unavailable / Masked Identity**: Reported explicitly as `Moderator (identity unavailable or masked)` if Reddit omits the actor name.
- **Reddit Trust & Safety (`anti_evil_ops`)**: Removed directly by Reddit Trust & Safety for a Content Policy violation. Not logged in the subreddit moderation log and cannot be overturned by community moderators.
- **Reddit Operations (`community_ops`, `legal_operations`)**: Actioned directly by Reddit Community or Legal Operations. Internal administrative reasons are not exposed to subreddit apps.
- **Content Policy Takedown (`content_takedown`) vs. Copyright / DMCA Takedown (`copyright_takedown`)**: Reported separately so moderators know whether a takedown reflects Content Policy enforcement or a copyright/DMCA notice.
- **Author Self-Deletion (`author` / `PostDelete` or `CommentDelete` with `USER`)**: The author deleted their own post or comment.
- **Deleted Content or Account (`deleted`)**: The item or author account was deleted.
- **Reddit Platform / Generic `"reddit"` Category or Spam Classification**: Reddit uses the generic `"reddit"` removal category for multiple non-moderator systems and does not expose which specific filter acted. Similarly, a `spam` metadata flag can reflect Reddit spam filtering or a moderator/app spam action. QueueClue reports what is confirmed and lists Reddit Safety Filters (Reputation Filter, Harassment Filter, Ban Evasion Filter, Mature Content Filter, Crowd Control filtering) strictly under **Possible Explanations**.
- **Crowd Control Collapse (Comments)**: When `collapsedBecauseCrowdControl` is true on a live comment, QueueClue explicitly reports that Crowd Control collapsed the comment for display and that collapse alone is not a removal.
- **Unrecognized Removal Category**: Any unknown category string returned by Reddit is shown verbatim without guessing.

---

## Understanding Evidence Classifications

Every Review Summary separates information by certainty level so assumptions are never mistaken for confirmed facts:

- **SUMMARY**: Concise answers to *What happened*, *Who / what acted*, *Why*, *When*, and *Current status*.
- **CONFIRMED EVIDENCE**: Verified facts tagged with their exact source (`[AutoModerator trigger]`, `[Moderation log]`, `[Removal reason log]`, `[ModAction trigger]`, `[PostDelete trigger]` / `[CommentDelete trigger]`, `[Item metadata]`, `[Removal comment]`, `[Item mod note]`).
- **MODERATION TIMELINE**: Shown whenever two or more chronological events exist, ordered oldest to newest and deduplicated across stored triggers and live moderation logs.
- **CONFLICTING EVIDENCE**: Shown only when verified signals disagree (for example, an administrative takedown alongside a community moderator approval, simultaneous `approved` and `removed` flags, an author deletion alongside a moderator removal, or mismatched remover identities).
- **POSSIBLE EXPLANATIONS (not confirmed by Reddit)**: Shown only when confirmed evidence is inconclusive (such as generic `"reddit"` removals, spam-only flags, or unlogged removals).
- **REPORTS & SIGNALS**: Strictly separates user reports, moderator reports, AutoModerator reports (which are reports only, not confirmed filter events), spam classification metadata, Crowd Control collapses, and submitted external domains from confirmed removals.
- **AUTHOR CONTEXT**: Optional on-demand account signals, prior mod notes, and recent subreddit history.
- **UNAVAILABLE / CHECK DETAILS**: Distinguishes a successful moderation log check that found no match (including whether the scan depth limit was reached) from a failed moderation log lookup, plus any temporary cache notice.

---

## Moderation Timelines and Subsequent Actions

When an item experiences multiple moderation actions, QueueClue correlates and deduplicates stored trigger events and live moderation log entries into one chronological timeline (oldest to newest):

- **Original action**: Marked `[Original action]` on the first recorded filter or removal event.
- **Removal reason attachment**: Correlated `addremovalreason` entries appear in sequence alongside the removal they explain.
- **Subsequent approvals and reversals**: Only marked `[Subsequent approval]` (and summarized as a later approval) when verified timestamps confirm the approval occurred after the removal or filter. If timestamps are unavailable, QueueClue reports neutrally that an approval is recorded without claiming its order.
- **Re-removals**: If an item was filtered or removed, approved, and later removed again, both the approval and subsequent removal are preserved in the timeline and reflected in **Current status**.

---

## Practical Examples

### Example 1: AutoModerator Filter Followed by Approval
- **Summary**: Shows AutoModerator filtered the item earlier, quotes the exact `action_reason`, shows the timestamp in your community time zone, and notes `Current status: A later approval was recorded by u/mod_name.`
- **Moderation Timeline**: Lists `[1] [Original action] AutoModerator filtered (...)` followed by `[2] [Subsequent approval] Post approval by u/mod_name`.

### Example 2: Third-Party Devvit App Removal with Removal Comment and Reason
- **Summary**: Identifies the acting account as `App Name (u/app-slug — Confirmed Devvit App)` and displays the correlated `addremovalreason` or removal log detail under **Why**.
- **Confirmed Evidence**: Merges the deduplicated `[ModAction trigger + Moderation log]` removal entry, the `[Removal reason log]`, the correlated `[Removal comment]`, and any `[Item mod note]`.

### Example 3: Generic `"reddit"` Removal on a Post
- **Summary**: States `Removed or filtered by Reddit platform systems (category: "reddit")` and `Why: Specific filter or trigger reason is not exposed by Reddit.`
- **Possible Explanations**: Notes that Reddit spam filtering, sitewide link/domain filtering, or an enabled Safety Filter (Reputation, Harassment, Ban Evasion, Mature Content, or Crowd Control) may have acted, while confirming Reddit does not expose the specific filter name.

### Example 4: Comment Collapsed by Crowd Control
- **Summary**: States `Comment collapsed by Crowd Control (not removed)` and `Current status: Collapsed by Crowd Control (still live; not removed).`

---

## Known Limitations

- **Reddit Safety Filter Granularity**: Devvit APIs do not expose whether Reputation Filter, Harassment Filter, Ban Evasion Filter, Mature Content Filter, or Reddit's spam filter triggered a specific removal.
- **Comments Lack `removedByCategory`**: Reddit's Devvit `Comment` API does not provide `removedByCategory` or `removedBy`. Capture of `onCommentDelete` helps classify admin, legal, spam, explicit content, and author deletions occurring after installation.
- **Third-Party OAuth Bots**: Non-Devvit bots run on standard Reddit user accounts and cannot be reliably distinguished from human moderators via Reddit's API.
- **Moderation Log Window**: Live log scans are bounded to `50` or `100` recent entries to keep desktop, tablet, and mobile response times fast. Very old actions outside that window will not appear in live log scans.
- **Pre-Installation Events**: Trigger-based evidence (AutoModerator filter reasons, `ModAction` account types, and `PostDelete`/`CommentDelete` classifications) is only captured after QueueClue is installed.

---

## Troubleshooting

- **Moderation log shows no matching action**: In active subreddits, older actions may fall beyond the `50`-entry default scan depth. Switch **Moderation Log Scan Depth** to `100` in **Mod Tools > Installed Apps > QueueClue**. Note that Reddit Trust & Safety (`anti_evil_ops`), Legal removals, and some Reddit automated removals are never written to the subreddit moderation log.
- **Moderation log lookup failed**: QueueClue explicitly reports when a moderation log lookup fails rather than saying no action was found. Retry after a moment and verify QueueClue remains installed with moderator permissions.
- **AutoModerator filtered an item, but no rule reason appears**: Either the AutoModerator rule does not define an `action_reason`, the item was filtered before QueueClue was installed, the 30-day cache expired, or the author deleted the item (which purges the cached reason). Enable **Show author signals and recent mod notes** to inspect account age and karma signals alongside the item.
- **QueueClue says it is disabled for posts or comments**: Open **Mod Tools > Installed Apps > QueueClue** and verify **Enable for posts** and **Enable for comments** are turned on.
- **Authorization denied message**: Confirm you are signed in to a moderator account with `all` or `posts` permissions on the subreddit where the post or comment lives.
- **Need additional help**: Post in [r/grantdb](https://www.reddit.com/r/grantdb) with the app name (`queueclue`), what you expected, what happened, and any error details.
