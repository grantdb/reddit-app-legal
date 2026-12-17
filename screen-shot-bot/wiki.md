> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/screen-shot-bot/) | **Technical Reference & Settings Spec**

# Screen-Shot Bot

Category: Rendering  
Version: v1.0.87  
Visibility: Public  
Summary: Automated screen-capture and visual logging utility.

## Overview
Automated screen-capture and visual logging utility.

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)
- redis: Redis key-value storage (state tracking, caching, strike memory)
- http: External HTTP Fetch access [Domains: generativelanguage.googleapis.com, i.redd.it, preview.redd.it, imgur.com]

## Triggers and Activation
### Menu Actions
- Screenshot Bot: Extract Text: Uses Gemini Vision to extract text from screenshots or terminal photos (Location: post)

### Custom Post Types and Entrypoints
- Features interactive custom post UI or Block views rendered natively on Reddit. (Entrypoint: src/main.ts)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> App Settings.

- legal_docs: Terms & Privacy (string, default: See help text for official documentation links.). LEGAL_DOCS_URL
- geminiApiKey: Gemini API Key (string, default: -). Gemini API Key
- characterLimit: Comment Character Limit (number, default: 1500). Maximum characters in a comment before truncating.
- max_comments_per_hour: Hourly Comment Rate Limit (number, default: 30). Maximum bot comments allowed per hour across the subreddit for automated runs. Hard-capped at 60.
- comment_format: Comment Format Style (select, default: spoiler). Select how the stickied comment should be rendered to save vertical space.
- detection_target: Extraction Target (select, default: all). Select what types of terminal screenshots the bot should look for.
- automation_mode: Automation Mode (select, default: auto). Select whether the bot should automatically process new posts or only run when manually triggered.

## Automation Capabilities
- Submits Automated Comments: Yes — Posts automated comments on target submissions.
- Attaches Removal Notes: No — Does not attach removal notes.
- Approves Content: No — Does not approve content.
- Removes or Filters Content: No — Does not remove or filter content.
- Dispatches Modmail Alerts: No — Does not send modmail notifications.
- Updates User or Post Flair: No — Does not update flair.

## Data Storage
This app utilizes Reddit Redis storage for state management, caching, and rate limiting.

- Key-Value Strings (deduplication & cooldown markers)

## Setup and Usage
- Add Screen Shot Bot to your subreddit from the Reddit App Directory.
- Open Mod Tools > Installed Apps > Screen Shot Bot and enter your Gemini API Key.
- Optionally adjust Extraction Target, Comment Format Style, Comment Character Limit, Hourly Comment Rate Limit, and Automation Mode (Automatic or Manual Only).
- Submit a test terminal screenshot or select Screenshot Bot: Extract Text from any image post's moderator menu.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
1.0.87 — 2026-12-17
- Devvit SDK baseline upgrade to v0.15.8 + code-driven compact README.

1.0.86 — 2026-11-18
- Migrate Gemini Vision candidate models to gemini-3.5-flash-lite / gemini-3.6-flash and avoid 429 bursting

1.0.85 — 2026-11-11
- Devvit SDK v0.15.2 baseline and minor/patch dependency maintenance update.

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/screen-shot-bot/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/screen-shot-bot/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/screen-shot-bot)
- [Support](https://www.reddit.com/r/grantdb)