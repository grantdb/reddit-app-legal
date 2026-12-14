> [Full User Guide](https://www.reddit.com/r/grantdb/wiki/malp-scout/) | **Technical Reference & Settings Spec**

# MALP-Scout

Category: Moderation  
Version: v0.0.24  
Visibility: Unlisted  
Summary: Manual-only Stargate SG-1 content scout for subreddit moderators.

## Overview
Manual-only Stargate SG-1 content scout for subreddit moderators.

## Key Features
- Not documented yet.

## Permissions Used
- reddit: Reddit API access (moderation actions, post/comment fetching, modmail)

## Triggers and Activation
### Menu Actions
- MALP: Launch Reconnaissance: Moderator menu action (Location: subreddit)
- MALP: Launch Reconnaissance: Moderator menu action (Location: post)

### Custom Post Types and Entrypoints
- Features interactive custom post UI or Block views rendered natively on Reddit. (Entrypoint: src/main.ts)

## Settings Reference
Subreddit moderators configure the app in Mod Tools -> App Settings.

- importance_floor: Minimum Candidate Quality Tier (select, default: Low). Minimum importance tier required for scouted SG-1 candidates.
- default_flair_id: Default Post Flair Template ID (string, default: MALP_FLAIR_ID). Optional Reddit flair template UUID to apply when "Apply default MALP post flair" is checked. Leave blank to post without flair.

## Automation Capabilities
- Submits Automated Comments: No — Does not submit automated comments.
- Attaches Removal Notes: No — Does not attach removal notes.
- Approves Content: No — Does not approve content.
- Removes or Filters Content: Yes — Removes or filters non-compliant submissions.
- Dispatches Modmail Alerts: No — Does not send modmail notifications.
- Updates User or Post Flair: No — Does not update flair.

## Data Storage
This app does not store persistent state in Redis.

## Setup and Usage
- Install: Add MALP-Scout to your subreddit via the Reddit App Directory.
- Configure Settings (Optional)**: Open Mod Tools > Installed Apps > MALP-Scout to adjust Minimum Candidate Quality Tier (`Low` / `Medium` / `High`) or Default Post Flair Template ID.
- Run on Demand: Select MALP: Launch Reconnaissance from the Subreddit or Post menu whenever you want to draft a spotlight post.

## Troubleshooting
- Check app console logs via devvit logs <subreddit> for real-time diagnostic output.
- Ensure all required app settings and API keys are properly configured in Mod Tools.

## Version History
0.0.24 — 2026-12-14
- Audit fixes: add importance_floor and default_flair_id app settings, add automatic no-flair retry fallback on submitPost, and upgrade README to 3-Tier standard (remove shields badges and legacy flowchart image).

0.0.23 — 2026-11-09
- Devvit SDK v0.15.2 baseline and minor/patch dependency maintenance update.

0.0.22 — 2026-11-03
- Standard fleet synchronization and maintenance.

## Links
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/malp-scout/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/malp-scout/PRIVACY.md)
- [GitHub Repository](https://github.com/grantdb/malp-scout)
- [Support](https://www.reddit.com/r/grantdb)