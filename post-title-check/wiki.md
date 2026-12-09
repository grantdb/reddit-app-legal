> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/post-title-check/) | **Technical Reference & Settings Spec**

# Post Title Check

Category: Validation  
Version: v0.0.95  
Visibility: Public  
Summary: Real-time title validation against community guidelines. Now with support for customizable removal reasons per rule.

## Overview
Real-time title validation against community guidelines. Now with support for customizable removal reasons per rule.

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)

## Triggers and Activation
### Menu Actions
- PostSubmit: Subscribed in main.ts via Devvit.addTrigger({ event: 'PostSubmit' }).
- PostCreate: Subscribed in main.ts via Devvit.addTrigger({ event: 'PostCreate' }).
- AppInstall: Subscribed in main.ts via Devvit.addTrigger({ event: 'AppInstall' }).
- AppUpgrade: Subscribed in main.ts via Devvit.addTrigger({ event: 'AppUpgrade' }).

### Custom Post Types and Entrypoints
- Features interactive custom post UI or Block views rendered natively on Reddit. (Entrypoint: src/main.ts)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> App Settings.

- legal_docs: Terms & Privacy (string, default: See help text for official documentation links.). LEGAL_DOCS_URL
- removalMessage: Global Preamble Message (string, default: Hi! Your post was automatically removed because its title does not meet the requirements for r/{subreddit}.). The preamble added to every removal comment. The specific rule violation will be appended automatically.
- removalCommentTemplate: Removal Comment Template (string, default: {preamble}

**Reason:** {reason}). Full template for the removal comment. Use {preamble} for the global preamble and {reason} for the specific rule reason. Markdown is supported.
- minWordCount: Minimum Word Count (number, default: 3). Posts whose titles have fewer words than this will be removed. Set to 0 to disable minimum word count checking.
- reasonMinWordCount: Custom Removal Reason (paragraph, default: Your title is too short (minimum {minWordCount} words required). Please use more words so the post is descriptive enough for other users.). The reason appended to the removal comment when this rule is violated. Use {minWordCount} for required word count.
- bannedPhrases: Banned Phrases (comma-separated) (string, default: ). A comma-separated list of phrases. Any post title containing one of these phrases will be removed. Case-insensitive. Single words are matched as whole words only (e.g. "SYN" will NOT match "SYNWAVE"). Multi-word phrases are matched anywhere in the title.
- reasonBannedPhrases: Custom Removal Reason (paragraph, default: Your title contains a banned phrase: "{phrase}". Please rewrite your title without this phrase.). The reason appended to the removal comment when this rule is violated. Use {phrase} to inject the matched phrase.
- requireBrackets: Require Brackets [...] (boolean, default: false). When enabled, post titles must contain at least one bracketed tag, e.g. [Game] or [Tool].
- reasonRequireBrackets: Custom Removal Reason (paragraph, default: Your title is missing a required [Tag] (e.g. `[Game]`, `[Tool]`). Please include a bracketed category tag.). The reason appended to the removal comment when this rule is violated.
- englishOnly: English / ASCII Only (boolean, default: false). When enabled, post titles must consist of printable ASCII / Latin characters or emojis only. Foreign non-Latin scripts will be removed.
- reasonEnglishOnly: Custom Removal Reason (paragraph, default: Your title contains characters outside of the supported (English) character set. Please rewrite your title using standard English characters.). The reason appended to the removal comment when this rule is violated.
- enableBodyCheck: Enable Post Body Check (boolean, default: false). Turn on to validate post body length, word count, and banned phrases.
- bodyCheckPostScope: Apply Body Check To (select, default: text_posts_only). Text posts only skips link, image, video, and gallery posts that naturally have an empty body.
- minBodyLength: Minimum Body Characters (number, default: 0). Posts with fewer characters in the body than this will be removed. Set to 0 to disable.
- minBodyWords: Minimum Body Words (number, default: 0). Posts with fewer words in the body than this will be removed. Set to 0 to disable.
- bodyBannedPhrases: Body Banned Phrases (comma-separated) (string, default: ). Comma-separated list of phrases prohibited in the post body. Single words match whole words; multi-word phrases match anywhere.
- reasonBodyCheck: Custom Body Check Removal Reason (paragraph, default: Your post body does not meet community requirements ({detail}). Please update your post body and resubmit.). Reason appended when a body rule is violated. Supported placeholders: {detail}, {minBodyLength}, {minBodyWords}, {phrase}.
- moderatorExempt: Exempt Moderators from Checks (boolean, default: false). When enabled, posts submitted by subreddit moderators will skip all title and body checks.
- approvedUserExempt: Exempt Approved Users from Checks (boolean, default: false). When enabled, posts submitted by approved subreddit users will skip all title and body checks.
- exemptUserFlairTemplateIds: Exempt User Flair Template IDs (comma-separated) (string, default: ). Comma-separated user flair template UUIDs. Authors with any matching user flair template ID skip all checks.
- exemptPostFlairTemplateIds: Exempt Post Flair Template IDs (comma-separated) (string, default: ). Comma-separated post flair template UUIDs. Posts with any matching post flair template ID skip all checks.
- lockRemovedPost: Lock removed post (boolean, default: false). When enabled, locks the removed post thread so no new comments can be added.
- lockRemovalComment: Lock app removal comment (boolean, default: false). When enabled, locks the distinguished removal comment posted by Post Title Check so users cannot reply to it.
- copyResubmitMode: Copy & Resubmit Delivery (select, default: both). Choose where to show the Copy & Resubmit block. Author PM only keeps removed-post sticky comments short and private.
- copyResubmitIncludeBody: Include original post body (boolean, default: true). When enabled, includes up to 1,500 characters of the original text post body in Copy & Resubmit.
- copyResubmitIncludeUrl: Include original link URL (boolean, default: true). When enabled, includes the submitted URL for link posts in Copy & Resubmit.
- copyResubmitSkipOnBannedPhrase: Hide original text on Banned Phrase removals (boolean, default: true). When enabled, omits the Copy & Resubmit block when a post is removed for a banned phrase so offensive terms, spam, or spoilers are not repeated.

## Automation Capabilities
- Submits Automated Comments: Yes — Posts automated comments on target submissions.
- Attaches Removal Notes: Yes — Attaches removal notes.
- Approves Content: No — Does not approve content.
- Removes or Filters Content: Yes — Removes or filters non-compliant submissions.
- Dispatches Modmail Alerts: No — Does not send modmail notifications.
- Updates User or Post Flair: No — Does not update flair.

## Data Storage
This app utilizes Reddit Redis storage for state management, caching, and rate limiting.

- Key-Value Strings (deduplication & cooldown markers)

## Setup and Usage
- Install: Add Post Title Check to your subreddit through the Reddit App Directory.
- Configure Rules: Open Mod Tools > Installed Apps > Post Title Check to configure title rules, optional body checks, exemptions, and locking options.
- Add Banned Words: Enter prohibited clickbait phrases separated by commas.
- Save: Automated title validation begins immediately on all incoming community submissions.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.95 — 2026-12-09
- Add Copy & Resubmit Options settings group (delivery mode: both/pm_only/comment_only/off, include body/URL, hide on banned phrase removals), direct resubmit link, safe Markdown/mention defanging, unbalanced fence & truncation handling, accurate self-post/body fallback, and 9800-char clamp

0.0.94 — 2026-12-07
- Add simple Body Check rule (text-posts-only/all-posts scope, min chars, min words, banned phrases, body in Copy & Resubmit), Exceptions (approved users, user flair template IDs, post flair template IDs), Locking Options (lock removed post + lock app removal comment), placeholder-title guard, zero-PII routine logs, and README updates

0.0.93 — 2026-12-05
- Queue Attribution Standard: attach visible Post Title Check removal note (addRemovalNote) immediately after post removal

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/post-title-check/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/post-title-check/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/post-title-check)
- [Support](https://www.reddit.com/r/grantdb)