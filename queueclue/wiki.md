> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/queueclue/) | **Technical Reference & Settings Spec**

# QueueClue

Category: Utility  
Version: v0.0.30  
Visibility: Public  
Summary: Find the available source and reason behind a queue item.

## Overview
Moderators often open Needs Review, Removed, or Spam and see an item with no obvious explanation. QueueClue gathers all available evidence on demand into a structured Review Summary answering four core questions:

1. What happened to this post or comment?
2. Who or what performed the action (AutoModerator, a community moderator, a verified Devvit app, Reddit Trust & Safety, or the author)?
3. Why was the action taken (rule reason, attached removal reason, moderation log details, removal comment, or deletion classification)?
4. What evidence supports that explanation — and what information is conflicting or unavailable from Reddit?

QueueClue is strictly read-only: it never approves, removes, filters, locks, comments on content, or writes moderation notes.

## Key Features
- Strictly Read-Only Inspection: Opens a native read-only modal from any post or comment moderator menu and returns you to the exact same queue position when closed.
- Evidence-Classified Review Summary: Separates Summary, Confirmed Evidence, Moderation Timeline, Conflicting Evidence, Possible Explanations, Reports & Signals, Author Context, and Unavailable / Check Details.
- Moderation Log & Removal Reason Correlation: Matches the exact post (`t3_`) or comment (`t1_`), prioritizes removal and `addremovalreason` entries over unrelated edits, resolves removal reason IDs when available, and deduplicates stored trigger events against live moderation logs.
- Devvit App & Actor Identification: Recognizes verified Devvit app accounts (both first-party and third-party) using Reddit's `AccountTypeV2` metadata on `ModAction` events, identifies Reddit administrators and AutoModerator, and never guesses bot status from usernames.
- Deletion Event Classification: Captures `onPostDelete` and `onCommentDelete` non-content source and reason categories (author deletion, admin removal, spam, legal, explicit content) to fill visibility gaps — especially on comments where Reddit omits `removedByCategory`.
- Crowd Control vs. Removal Separation: Clearly distinguishes Crowd Control comment collapses from actual removals.
- On-Demand Author Context & Community History: Displays account status (active, deleted, suspended, or unavailable), age at posting, global and subreddit karma, verified email, approved/banned flags, up to 5 recent user mod notes, and optional recent subreddit posts and comments.

## Permissions Used
- reddit: Reddit API access declared in devvit.json (see Triggers, Menu Actions, and Automation Capabilities for verified usage)
- redis: Reddit Redis storage declared in devvit.json (see Data Storage for detected operations)

## Triggers and Activation
### Event Triggers
- AutomoderatorFilterPost: Declared in devvit.json blocks.triggers for AutomoderatorFilterPost events.
- AutomoderatorFilterComment: Declared in devvit.json blocks.triggers for AutomoderatorFilterComment events.
- ModAction: Declared in devvit.json blocks.triggers for ModAction events.
- PostDelete: Declared in devvit.json blocks.triggers for PostDelete events.
- CommentDelete: Declared in devvit.json blocks.triggers for CommentDelete events.

### Menu Actions
- QueueClue: Why filtered? — Find the available source and reason behind a queue item (Location: post)
- QueueClue: Why filtered? — Find the available source and reason behind a queue item (Location: comment)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> Installed Apps.

- Enable for posts (`enablePosts`, boolean, default: true). Allow moderators to open QueueClue on posts.
- Enable for comments (`enableComments`, boolean, default: true). Allow moderators to open QueueClue on comments.
- Show author signals and recent mod notes (`showAuthorContext`, boolean, default: true). Display author account age, karma, and recent user mod notes during inspection.
- Show author's previous posts & comments in this community (`showAuthorHistory`, boolean, default: true). On-demand lookup of the author’s recent posts and comments in this subreddit (never stored in Redis).
- Moderation Log Scan Depth (`modLogScanLimit`, select, default: 50). How many recent moderation log entries to scan on-demand (higher depth helps busier communities).
- Community Time Zone (`timezone`, select, default: UTC). Select your community’s primary time zone to display local dates and times alongside UTC.
- Custom IANA Time Zone Identifier (`customTimezone`, string, default: (blank)). Only used if Community Time Zone is set to "Custom". Enter any valid IANA identifier (e.g. America/Sao_Paulo).

## Automation Capabilities
- Submits Automated Comments: No — Does not submit automated comments.
- Attaches Removal Notes: No — Does not attach removal notes.
- Approves Content: No — Does not approve content.
- Removes or Filters Content: No — Does not remove or filter content.
- Dispatches Modmail Alerts: No — Does not send modmail notifications.
- Updates User or Post Flair: No — Does not update flair.

## Data Storage
This app declares Reddit Redis storage.

- Key-Value Strings (get/set operations)
- Key patterns: qc:ev:

## Setup and Usage
- Open the Reddit App Directory and add QueueClue to your subreddit (requires a moderator account with app installation permissions).
- QueueClue works immediately after installation with defaults enabled for both posts and comments.
- Open your subreddit's Needs Review queue, open the moderator menu (`...`) on any post or comment, and select QueueClue: Why filtered?.
- Optional: Open Mod Tools > Installed Apps > QueueClue to adjust toggles, scan depth (`50` or `100`), or your Community Time Zone.

## Troubleshooting
- Moderation log shows no matching action: In active subreddits, older actions may fall beyond the `50`-entry default scan depth. Switch Moderation Log Scan Depth to `100` in Mod Tools > Installed Apps > QueueClue. Note that Reddit Trust & Safety (`anti_evil_ops`), Legal removals, and some Reddit automated removals are never written to the subreddit moderation log.
- Moderation log lookup failed: QueueClue explicitly reports when a moderation log lookup fails rather than saying no action was found. Retry after a moment and verify QueueClue remains installed with moderator permissions.
- AutoModerator filtered an item, but no rule reason appears: Either the AutoModerator rule does not define an `action_reason`, the item was filtered before QueueClue was installed, the 30-day cache expired, or the author deleted the item (which purges the cached reason). Enable Show author signals and recent mod notes to inspect account age and karma signals alongside the item.
- QueueClue says it is disabled for posts or comments: Open Mod Tools > Installed Apps > QueueClue and verify Enable for posts and Enable for comments are turned on.
- Authorization denied message: Confirm you are signed in to a moderator account with `all` or `posts` permissions on the subreddit where the post or comment lives.
- Need additional help: Post in [r/grantdb](https://www.reddit.com/r/grantdb) with the app name (`queueclue`), what you expected, what happened, and any error details.

## Version History
0.0.30 — 2026-12-22
- Improve removal source accuracy, addremovalreason & mod-log correlation, Devvit app/actor identification, onPostDelete/onCommentDelete classification with author-delete cache purge, privacy fix removing author from AutoMod storage, structured evidence-classified Review Summary, and docs v2 validation. [Follow-up noted: port QueueClue detection/privacy improvements to mod360pro later.]

0.0.29 — 2026-12-21
- Parallelize post/comment menu lookup waves to cut tablet/mobile menu-to-modal latency and bound moderation log scans.

0.0.28 — 2026-12-17
- Devvit SDK baseline upgrade to v0.15.8 + documentation updates.

## Links
- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/queueclue/)
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/queueclue/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/queueclue/PRIVACY.md)
- [Support](https://www.reddit.com/r/grantdb)