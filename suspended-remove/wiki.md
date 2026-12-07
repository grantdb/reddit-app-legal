> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/suspended-remove/) | **Technical Reference & Settings Spec**

# Suspended Remove

Category: Security  
Version: v1.0.105  
Visibility: Public  
Summary: High-precision account purification engine. Fleet-wide security infrastructure.

## Overview
High-precision account purification engine. Fleet-wide security infrastructure.

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)

## Triggers and Activation
### Menu Actions
- Suspended Remove: Waiting Queue & Scan: View items waiting for recheck and optionally run an immediate modqueue scan (Location: subreddit)

### Custom Post Types and Entrypoints
- Features interactive custom post UI or Block views rendered natively on Reddit. (Entrypoint: src/main.ts)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> App Settings.

- enabled: Enable automated enforcement (boolean, default: true). Turn this off to pause all scan actions without uninstalling the app.
- scanOnPostSubmit: Scan new posts on submit (boolean, default: false). When enabled, checks the post author immediately on PostSubmit. Active users are cached for 1 hour so repeat posts incur zero extra lookups. Inaccessible accounts enter the configured waiting hold right away.
- scanOnCommentSubmit: Scan new comments on submit (boolean, default: false). When enabled, checks the comment author immediately on CommentSubmit. Active users are cached for 1 hour so repeat comments incur zero extra lookups. Inaccessible accounts enter the configured waiting hold right away.
- recheckInterval: Time between rechecks (select, default: legacy). Preferred setting for how long to wait between rechecks before final action (1h, 4h, 12h, or 1-4 days). Leave on "Use legacy" to preserve existing "Days between rechecks" installs.
- recheckDays: [Legacy] Days between rechecks (number, default: 0). Used only when "Time between rechecks" above is set to "Use legacy". Default: 0 (back-to-back checks). Use "Time between rechecks" above for hourly (1h, 4h, 12h) or daily intervals.
- confirmChecks: Required verification checks (number, default: 1). Default: 1 for legacy behavior and lowest rollout friction. Increase this if you want the app to confirm the account is still inaccessible more than once before final action.
- duringWaitAction: What to do during the waiting window (select, default: filter_hide_waiting). Filter & Hide removes the item from public view and places it into the Needs Review / ModQueue queue during checks. Filter & Keep Public keeps the item visible to the public on the subreddit while keeping it in the Needs Review queue. Temporary Remove moves the item out of the review queue and into the removed queue while checks continue. Important: if the app approves a filtered or temporarily removed item later, Reddit may not run AutoModerator and other moderation checks on it again like a brand-new post or comment.
- addDuringWaitNote: Add mod note to item during waiting window (boolean, default: true). Adds the waiting-period note to the item when the waiting action is applied. Turn this off if you do not want a note on the item during the checking period.
- duringWaitReason: Waiting-period mod note text (string, default: [WAITING] Suspended account recheck pending.). This note is added to the item when the waiting-period action is applied. The default starts with [WAITING] so moderators can quickly see that this item is already being tracked and does not need manual action yet.
- approveRecoveredTempRemovals: Auto-approve if account recovers (hidden/temp-removed items) (boolean, default: true). If a later check shows the account is accessible again, the app will automatically approve items that ONLY this app hid via "Filter & Hide" or removed via "Temp Remove". Items already filtered into Needs Review or Spam by Reddit, AutoModerator, or another app/moderator follow your configured Waiting and Final Action settings while preserving the original reason ([Orig: ...]), and are NEVER auto-approved on recovery. Reddit admin/legal takedowns are always left untouched. When turned off (or in "Filter & Keep Public" mode), items held by Suspended Remove receive a [CHECK COMPLETE] Ready for Review label. Note: approving an item may not re-run AutoModerator or other moderation checks the same way a brand-new submission would.
- returnRecoveredToNeedsReview: Return recovered items to Needs Review (when Auto-approve is off) (boolean, default: false). Used when "Auto-approve if account recovers" above is turned OFF. If a later check shows the account is accessible again, moves temp-removed or hidden items into Needs Review (via filter) with a [CHECK COMPLETE] Ready for Review mod note so a moderator can review and approve them manually.
- finalAction: Final action after threshold (select, default: remove). This is the preferred setting. Remove is recommended for most subreddits because it does not add spam signals to accounts that may be temporarily suspended by mistake. If both this and the deprecated setting below are configured, this setting is used first.
- markAsSpam: [Deprecated] Mark final removal as spam (boolean, default: false). This older setting is still shown for compatibility with existing installs. Use "Final action after threshold" above for new setup. If both are set, the new setting is used first.
- addFinalNote: Add mod note to item on final action (boolean, default: true). Adds the final-action note to the item when it is removed. Turn this off if you do not want a note on the item at removal time.
- finalReason: Final-action mod note text (string, default: Suspended account content removed — account inaccessible at time of removal.). This note is added to the item when the final action is applied.
- lockRemovedPosts: Lock removed posts on final action (boolean, default: false). When enabled, locks posts when the final removal action is applied so no new comments can be added. Does not lock comments.
- postRemovalComment: Post a removal reason comment on final action (boolean, default: false). When enabled, posts a removal reason comment on the removed item when final removal fires.
- removalCommentScope: Apply removal comment to (select, default: posts_only). Choose whether to post the removal reason comment on removed posts only, or on both removed posts and removed comments.
- removalCommentPriorGuard: When item was already filtered or removed by another system (select, default: skip_other_mod_or_app). Controls whether to post a removal comment when the item was already filtered or removed before Suspended Remove acted. Skipping other mod/app removals prevents double-commenting.
- stickyRemovalComment: Distinguish and sticky removal comment (posts) (boolean, default: true). Distinguishes the removal comment as a moderator reply and pins it to the top of removed posts. Replies on removed comments are distinguished as moderator replies.
- lockRemovalComment: Lock the removal comment (boolean, default: true). Locks the removal reason comment so users cannot reply to it.
- removalCommentText: Removal reason message (paragraph, default: Your {itemType} in r/{subreddit} was automatically removed by Suspended Remove because the account u/{author} appears to be suspended or shadowbanned.

If you believe this was a mistake, please check your account status at https://www.reddit.com/appeal and contact the moderators once your account is accessible again.). Message posted on final removal. Supported placeholders: {author}, {subreddit}, {itemType}.
- addUserNote: Add mod note to user on final action (boolean, default: true). Adds a note to the user's mod history when the final action fires. Only runs once, at final action time. Does not run during the waiting period.
- userNoteLabel: User note label (select, default: AUTO). Badge shown on the mod note in the user's profile. Match final action omits spam labels on normal removals and applies Spam Warning only when final action is Remove as spam.
- userNoteText: User note text (string, default: Account is suspended or shadowbanned. Item automatically removed.). User note text
- removeHistoricalPosts: Remove historical posts from suspended accounts (boolean, default: false). When enabled, when an account reaches final action and is confirmed suspended, the app searches the subreddit to go back in time and remove previous posts submitted by that user. Default: Disabled.
- historicalPostLimit: Maximum historical posts to remove per user (number, default: 10). Maximum number of past posts by this suspended author to search and remove in one pass (1–25). Default: 10.
- lockHistoricalPosts: Lock removed historical posts (boolean, default: false). When enabled alongside historical post cleanup, also locks past posts removed from confirmed suspended accounts. Default: Disabled.
- legalDocs: Terms & Privacy (string, default: See help text for official documentation links.). legal.legal_docs_url

## Automation Capabilities
- Submits Automated Comments: Yes — Posts automated comments on target submissions.
- Attaches Removal Notes: Yes — Attaches removal notes.
- Approves Content: Yes — Approves content.
- Removes or Filters Content: Yes — Removes or filters non-compliant submissions.
- Dispatches Modmail Alerts: No — Does not send modmail notifications.
- Updates User or Post Flair: No — Does not update flair.

## Data Storage
This app utilizes Reddit Redis storage for state management, caching, and rate limiting.

- Key-Value Strings (deduplication & cooldown markers)
- Hashes (structured records & alias indices)

## Setup and Usage
- Install: Add Suspended Remove to your subreddit through the Reddit App Directory.
- Configure Pipeline: Open Mod Tools > Installed Apps > Suspended Remove.
- Choose Waiting Mode: Select your preferred waiting-stage action (*Filter & Hide* recommended).
- Historical Cleanup (Optional)**: Enable "Remove historical posts from suspended accounts" if you wish to purge older submissions from suspended users.
- Save: Background queue scanning activates immediately with zero manual maintenance.
- No more orphaned mod queue items. Clean, safe queue automation directly inside Reddit.*

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
1.0.105 — 2026-12-07
- Add optional user-facing removal reason comment (distinguished/stickied/locked, scope & prior-removal guard, customizable template), optional post locking on final action and historical cleanup, fix GuardHub menu label, attributed historical/check-complete notes, atomic submit dedup, and README pipeline accuracy

1.0.104 — 2026-12-06
- Act on all suspended/inaccessible accounts in Needs Review (modqueue) and Spam queues regardless of prior filter status: follow waiting and final action settings, attach app-prefixed removal/temp-remove notes preserving [Orig: ...], and never auto-approve prior-filtered or spam items on recovery

1.0.103 — 2026-12-03
- Analyze Needs Review (modqueue) items filtered by Reddit/AutoModerator: preserve original reason during waiting/recovery, apply configured finalAction settings with [Orig: ...] modNote prefix once confirmed suspended, keep human-mod/admin/spam-queue items untouched (including gating userNote/historicalCleanup), and fast-path cached suspended users in scanModqueueJob
- Distinguish Needs Review (`modqueue`) automated filters (Reddit/AutoModerator) from human-mod/admin removals and spam-queue-only items via `priorRemovalKind`, `sourceQueue`, and `originalReason`
- Preserve original filter reason during waiting and recovery stages for Needs Review items, and execute configured Final Action settings (`finalAction`, `addFinalNote` with `[Orig: ...]` prefix, `addUserNote`, `removeHistoricalPosts`) once the author is confirmed suspended
- Gate `addUserNote` and `removeHistoricalPosts` so skipped human-mod/admin/spam-queue items remain completely untouched
- Fast-path cached suspended users in `scanModqueueJob` instead of skipping repeat items for 24h, clean up contradictory waiting-stage logs, and remove dead `shouldReturnPriorRemovedToQueue` variable

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/suspended-remove/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/suspended-remove/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/suspended-remove)
- [Support](https://www.reddit.com/r/grantdb)