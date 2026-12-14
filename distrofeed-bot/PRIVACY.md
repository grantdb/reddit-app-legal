# Privacy Policy for DistroFeed Bot

Effective Date: December 13, 2026

## 1. Information Collection
`DistroFeed-bot` is a manual, moderator-controlled Devvit application that helps moderators discover and publish Linux distribution release announcements.

- **Data we access:** When a moderator manually triggers a scan, the app sends fixed Linux news search prompts to Google's Gemini API (`generativelanguage.googleapis.com`) using the moderator's configured secret API key.
- **Data we collect:** The app does NOT collect, store, or transmit personally identifiable information (PII), user account details, browsing history, or Reddit user posts/comments to any third party.
- **Data Storage:** The app uses Reddit's built-in Devvit Redis storage (siloed per subreddit) strictly for operational state: short-TTL (2-hour) scouted release candidates and scan status keyed by moderator ID, a capped list of previously published release URLs (last 500), and 5-day topic-slug deduplication markers.

## 2. Storage and Security
The app does not maintain an external database. All data processing runs inside Reddit's Devvit sandbox, and the Google Gemini API key is stored using Devvit's encrypted secret app settings (`isSecret: true`).

## 3. Third-Party Services
Outbound network requests are strictly limited to `generativelanguage.googleapis.com` for on-demand Linux release scouting. No Reddit user data or subreddit member information is included in these requests.

## 4. Consent
By installing and using `DistroFeed-bot` in your subreddit, you consent to the app performing on-demand Gemini API requests and storing ephemeral deduplication/candidate state in Devvit Redis as described above.

## 5. Contact
If you have questions or concerns regarding this Privacy Policy, please post in [r/grantdb](https://www.reddit.com/r/grantdb).
