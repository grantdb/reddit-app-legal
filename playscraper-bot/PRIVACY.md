# Privacy Policy for playscraper-bot

Last updated: December 15, 2026

## 1. Information Collection
The `playscraper-bot` Devvit application enhances subreddit posts by automatically fetching and summarizing public metadata for app store listings and open-source repositories linked in the community.

- **Data we access:** The bot reads public post and comment text solely to detect supported URLs from Google Play Store (`play.google.com`), F-Droid (`f-droid.org`), GitHub (`github.com`), GitLab (`gitlab.com`), and Codeberg (`codeberg.org`).
- **Data we collect:** The bot does NOT collect, store, or transmit any personally identifiable information (PII), Reddit usernames, account details, or browsing history of Reddit users.
- **External Services:** To extract structured app/repository details, the bot fetches the public listing page from the linked allowlisted domain (`play.google.com`, `f-droid.org`, `github.com`, `gitlab.com`, or `codeberg.org`), strips scripts/styles/SVGs, and sends the extracted app/repository ID along with the cleaned public listing HTML snippet to the **Google Gemini API** (`generativelanguage.googleapis.com`) using the subreddit moderator's configured API key. No Reddit user content or PII is sent to external services.

## 2. Storage and Security
Post content is processed ephemerally in memory during Devvit trigger execution. Short-TTL operational keys (processing locks, deduplication markers, and rate-limit cooldowns) are stored inside Reddit-managed Redis; no user PII is stored.

## 3. Third-Party Access
We do not share, sell, or distribute any Reddit user information to third parties. Outbound network requests are strictly limited to the allowlisted public listing domains and the Google Gemini API.

## 4. Consent
By installing and using `playscraper-bot` in your subreddit, you consent to the bot reading public post and comment content strictly for detecting and summarizing supported app store and repository links.

## 5. Contact
If you have any questions or concerns regarding this privacy policy, please post in [r/grantdb](https://www.reddit.com/r/grantdb).
