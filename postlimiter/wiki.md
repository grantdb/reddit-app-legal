> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/postlimiter/) | **Technical Reference & Settings Spec**

# PostLimiter

Category: Moderation  
Version: v0.0.11  
Visibility: Public  
Summary: Configurable independent per-user, per-subject rolling post quota engine for Reddit moderators.

## Overview
Technical specification for PostLimiter covering declared permissions (reddit, redis), 8 event trigger(s), 2 menu action(s), 75 scheduler task(s), configuration surface, data storage, and release history. See the Full User Guide linked in the header and Links section for setup walkthroughs, examples, and troubleshooting.

## Key Features
- See the Full User Guide (linked in the header and Links section) for a full overview of features and workflows.

## Permissions Used
- reddit: Reddit API access (declared in devvit.json; source uses Reddit read and moderation/write methods; see Automation Capabilities)
- redis: Reddit Redis storage (declared in devvit.json and verified in source; see Data Storage for categories and retention)

## Triggers and Activation
### Event Triggers
- PostSubmit: Declared in devvit.json blocks.triggers with a matching Devvit.addTrigger handler in source.
- PostCreate: Declared in devvit.json blocks.triggers with a matching Devvit.addTrigger handler in source.
- PostDelete: Declared in devvit.json blocks.triggers with a matching Devvit.addTrigger handler in source.
- PostUpdate: Declared in devvit.json blocks.triggers with a matching Devvit.addTrigger handler in source.
- PostFlairUpdate: Declared in devvit.json blocks.triggers with a matching Devvit.addTrigger handler in source.
- ModAction: Declared in devvit.json blocks.triggers with a matching Devvit.addTrigger handler in source.
- AppInstall: Subscribed in source via Devvit.addTrigger({ event: 'AppInstall' }).
- AppUpgrade: Subscribed in source via Devvit.addTrigger({ event: 'AppUpgrade' }).

### Menu Actions
- PostLimiter: Test Rule Match: Preview which subject and quota rule would apply for a sample title and flair. (Location: subreddit)
- Check PostLimiter Quotas: Inspect quotas, exclude/restore posts, reset limits, manage exemptions, and view logs. (Location: subreddit)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> Installed Apps.

- Enable PostLimiter (`enabled`, boolean, default: true). Master toggle for quota checks on new posts.
- Quota Mode (`quotaMode`, select, default: auto_topic). Auto-Detect Topic works for any topic automatically (same topic = limited, different topic = allowed). Per-Flair gives each post flair its own limit automatically. Custom Subject Rules uses the advanced rules below.
- Who Does the Topic Limit Apply To? (Auto-Detect Mode) (`topicScope`, select, default: same_user). Same User Only tracks each user independently. All Users limits the same topic across the entire subreddit.
- Max Posts Per Topic / Subject (`defaultMaxPosts`, number, default: 1). Maximum posts allowed about the same topic within the rolling window (e.g. 1).
- Rolling Time Window (`defaultWindowValue`, number, default: 24). Rolling cooldown duration (e.g. 24 hours or 7 days).
- Time Unit (`defaultTimeUnit`, select, default: hours). Time Unit
- Action When Limit Exceeded (`defaultAction`, select, default: filter_comment). Action When Limit Exceeded
- Topic Matching Sensitivity (Auto-Detect Mode) (`topicSensitivity`, select, default: balanced). Balanced (default) catches same-topic reposts while allowing different topics (e.g. fishing boat vs sports car).
- Max Overall Posts Per User (0 = Unlimited) (`overallMaxPosts`, number, default: 0). Hard cap on total posts per user across ALL topics/subjects within the overall window (e.g. 3 posts per 24 hours). Set to 0 to disable.
- Overall Limit Rolling Window (`overallWindowValue`, number, default: 24). Rolling window for Max Overall Posts Per User (e.g. 24 hours or 7 days).
- Overall Limit Time Unit (`overallTimeUnit`, select, default: hours). Overall Limit Time Unit
- Action When Overall Limit Exceeded (`overallAction`, select, default: filter_comment). Action When Overall Limit Exceeded
- Too Many Overall Posts - Removal / Report Reason (`overallLimitReason`, string, default: DEFAULT_REMOVAL_MESSAGES.overallLimitReason). Placeholders: {maxPosts}, {window}, {remainingTime}, {author}, {subreddit}.
- Too Many Overall Posts - User Message (`overallLimitMessage`, paragraph, default: DEFAULT_REMOVAL_MESSAGES.overallLimitMessage). Shown when a user hits Max Overall Posts Per User across any topics.
- Duplicate / Similar Title - Removal / Report Reason (`duplicateTitleReason`, string, default: DEFAULT_REMOVAL_MESSAGES.duplicateTitleReason). Placeholders: {matchedTitle}, {maxPosts}, {window}, {remainingTime}, {author}, {subreddit}.
- Duplicate / Similar Title - User Message (`duplicateTitleMessage`, paragraph, default: DEFAULT_REMOVAL_MESSAGES.duplicateTitleMessage). Shown when a post is removed for having an identical or very similar title.
- Same Topic / Same Link - Removal / Report Reason (`sameTopicReason`, string, default: DEFAULT_REMOVAL_MESSAGES.sameTopicReason). Placeholders: {matchedTitle}, {maxPosts}, {window}, {remainingTime}, {author}, {subreddit}.
- Same Topic / Same Link - User Message (`sameTopicMessage`, paragraph, default: DEFAULT_REMOVAL_MESSAGES.sameTopicMessage). Shown when a post matches an active topic by shared keywords or same external link URL.
- Subject / Flair Quota - Removal / Report Reason (`defaultRemovalReason`, string, default: DEFAULT_REMOVAL_REASON). Used in Per-Flair and Custom Subject modes. Placeholders: {subject}, {maxPosts}, {window}, {remainingTime}, {author}, {subreddit}, {rulesUrl}.
- Subject / Flair Quota - User Message (`defaultUserMessage`, paragraph, default: DEFAULT_USER_MESSAGE). Used in Per-Flair and Custom Subject modes. Supports {subject}, {maxPosts}, {window}, {remainingTime}, {author}, {subreddit}, {rulesUrl}.
- Subreddit Rules / Wiki Link (Optional) (`subredditRulesUrl`, string, default: (blank)). Optional URL automatically linked in user-facing quota messages.
- Distinguished Mod Comment Behavior (`commentBehavior`, select, default: always). Controls when PostLimiter posts a distinguished moderator comment.
- Exempt Subreddit Moderators (`exemptModerators`, boolean, default: true). Exempt Subreddit Moderators
- Exempt AutoModerator (`exemptAutoModerator`, boolean, default: true). Exempt AutoModerator
- Exempt Usernames (`exemptUsers`, paragraph, default: (blank)). Comma- or newline-separated usernames (with or without u/ prefix).
- Exempt User Flairs (`exemptUserFlairs`, string, default: (blank)). Comma-separated user flair texts exempt from quotas (case-insensitive).
- Exempt Post Flairs (`exemptPostFlairs`, string, default: (blank)). Comma-separated post flair texts exempt from quotas (case-insensitive).
- Count Posts Removed by PostLimiter (`defaultCountRemovedPosts`, boolean, default: false). Recommended OFF: posts removed by PostLimiter do not extend wait time.
- Keep PostLimiter-Removed Posts Counted (`countRemovedByPostLimiter`, boolean, default: false). Default OFF.
- Count Posts Removed by Moderators (`countRemovedByModerator`, boolean, default: false). Default OFF: enable if moderator-removed posts should keep counting.
- Count Posts Removed by AutoModerator (`countRemovedByAutoModerator`, boolean, default: false). Default OFF.
- Count Posts Deleted by Author (`countDeletedByAuthor`, boolean, default: false). Default OFF: deleting a post frees the user quota slot. Turn ON to block delete-and-repost bypasses (deleted post text is still scrubbed for privacy compliance).
- Count Posts Marked as Spam (`countMarkedAsSpam`, boolean, default: false). Default OFF.
- Restore Counted Status When Approved by Moderator (`recountOnModApproval`, boolean, default: true). Restore Counted Status When Approved by Moderator
- Re-Attribute Subject on Post Flair Change (`reevaluateOnFlairChange`, boolean, default: true). Re-Attribute Subject on Post Flair Change
- Primary Subject Name (Optional) (`primarySubjectName`, string, default: (blank)). Optional named subject (e.g. "Game A"). Leave blank for Auto-Detect Topic mode.
- Primary Subject Slug (`primarySubjectSlug`, string, default: (blank)). Primary Subject Slug
- Matching Post Flair Text(s) (`primarySubjectFlairTexts`, string, default: (blank)). Matching Post Flair Text(s)
- Matching Post Flair CSS Class(es) (`primarySubjectFlairCss`, string, default: (blank)). Matching Post Flair CSS Class(es)
- Matching Title Prefix(es) (`primarySubjectTitlePrefixes`, string, default: (blank)). Matching Title Prefix(es)
- Matching Title Tag(s) Anywhere in Title (`primarySubjectTitleTags`, string, default: (blank)). Matching Title Tag(s) Anywhere in Title
- Primary Subject Max Posts (`primarySubjectMaxPosts`, number, default: 1). Primary Subject Max Posts
- Primary Subject Rolling Window (`primarySubjectWindowValue`, number, default: 24). Primary Subject Rolling Window
- Primary Subject Time Unit (`primarySubjectTimeUnit`, select, default: hours). Primary Subject Time Unit
- Primary Subject Action (`primarySubjectAction`, select, default: filter_comment). Primary Subject Action
- Primary Subject Custom Removal Reason (`primarySubjectRemovalReason`, string, default: (blank)). Primary Subject Custom Removal Reason
- Primary Subject Custom Message (`primarySubjectMessage`, paragraph, default: (blank)). Primary Subject Custom Message
- Count Removed Posts for Primary Subject (`primarySubjectCountRemoved`, boolean, default: false). Count Removed Posts for Primary Subject
- Additional Subject Rules JSON Array (`additionalSubjectsJson`, paragraph, default: []). Optional compact JSON array (max MAX_SUBJECT_RULES rules, max MAX_SUBJECTS_JSON_BYTES bytes).
- Multi-Subject Conflict Resolution (`conflictResolution`, select, default: strictest). Multi-Subject Conflict Resolution
- Designated Primary Subject Slug (`primaryConflictSubjectSlug`, string, default: (blank)). Designated Primary Subject Slug
- Enable Optional Regex Title Matching (Off by Default) (`enableRegexMatching`, boolean, default: false). Enable Optional Regex Title Matching (Off by Default)
- Unmatched Post Behavior (Custom Subject / Per-Flair Modes) (`fallbackBehavior`, select, default: allow). Unmatched Post Behavior (Custom Subject / Per-Flair Modes)
- Fallback Removal / Report Reason (`fallbackRemovalReason`, string, default: DEFAULT_FALLBACK_REMOVAL_REASON). Fallback Removal / Report Reason
- Fallback User Message (`fallbackMessage`, paragraph, default: DEFAULT_FALLBACK_MESSAGE). Fallback User Message
- Enable Duplicate-Title Enforcement (Custom Mode - Off by Default) (`duplicateTitleDetectionEnabled`, boolean, default: false). Only applies in Custom Subject / Per-Flair modes. Auto-Detect Topic mode handles same-topic detection automatically.
- Duplicate-Title Scope (`duplicateTitleScope`, select, default: same_user). Duplicate-Title Scope
- Title Similarity Threshold (0.50 to 1.00) (`duplicateTitleSimilarityThreshold`, number, default: 0.85). Title Similarity Threshold (0.50 to 1.00)
- Duplicate-Title Lookback Window (`duplicateTitleWindowValue`, number, default: 24). Duplicate-Title Lookback Window
- Duplicate-Title Time Unit (`duplicateTitleTimeUnit`, select, default: hours). Duplicate-Title Time Unit
- Duplicate-Title Action (`duplicateTitleAction`, select, default: allow). Duplicate-Title Action
- Logging Level (`logLevel`, select, default: info). Logging Level
- Terms & Privacy (`legal_docs`, string, default: See help text for official documentation links.). https://github.com/grantdb/reddit-app-legal/blob/main/postlimiter/TERMS.md

## Automation Capabilities
- Submits Automated Comments: Yes — Posts automated comments on target submissions.
- Attaches Removal Notes: Yes — Attaches removal notes.
- Approves Content: No — Does not approve content.
- Removes or Filters Content: Yes — Removes or filters non-compliant submissions.
- Dispatches Modmail Alerts: Yes — Sends modmail notifications.
- Updates User or Post Flair: No — Does not update flair.

## Data Storage
This app declares Reddit Redis storage.

- Storage category: Subreddit-scoped key-value records (get/set operations)
- Storage category: Time- or score-indexed sorted sets (zAdd/zRange operations)
- Retention: Automatic Redis key expiration verified in source (30 day(s) TTL detected; see Privacy Policy for per-category retention).
- Deletion behavior: Verified Redis cleanup operations (del/hDel/zRem) alongside PostDelete/CommentDelete lifecycle triggers.

## Setup and Usage
- See the Full User Guide (linked in the header and Links section) for complete setup, configuration, and usage instructions.

## Troubleshooting
- Full Guide: See the Full User Guide (linked in the header and Links section) for troubleshooting and practical examples.

## Version History
0.0.11 — 2026-12-29
- Improved viewable queue notes: removed the duplicate PostLimiter prefix from Needs Review filter banners, added matched-title context to Auto-Topic and duplicate-title reasons, attached labeled subreddit Removal Reasons in the Removed Queue, and ensured all report reasons carry clear PostLimiter attribution.; Made default user comments match the configured action (for example, explaining that a post is held for moderator review in Filter + Comment mode instead of saying it was removed) while keeping custom messages unchanged.; Extended Check PostLimiter Quotas, Test Rule Match, and moderator approval handling to support Auto-Detect Topic, Per-Flair, and Overall Posting Limit modes, and fixed Per-Flair flair-change reassignment and comment-free fallback removals.; Batched Redis quota lookups for faster evaluation on busy subreddits and updated documentation.

0.0.10 — 2026-12-17
- Devvit SDK baseline upgrade to v0.15.8 + documentation updates.

0.0.9 — 2026-12-13
- Fix PostFlairUpdate orphaning __auto_topic__ posts in Auto-Detect Topic mode, add actorType and keptCounted fields to lifecycle_mod_action logs, and promote to public release.

## Links
- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/postlimiter/)
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/postlimiter/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/postlimiter/PRIVACY.md)
- [Support](https://www.reddit.com/r/grantdb)