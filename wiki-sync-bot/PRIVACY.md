# Privacy Policy for WikiSync Bot

Last Updated: December 15, 2026

WikiSync Bot is built with privacy-first data handling principles.

1. **Information Processed**: WikiSync Bot synchronizes public app documentation snapshots, the subreddit `bot_knowledge` schema, and public app release announcements for authorized subreddits.
2. **External Read-Only Fetches**: WikiSync Bot makes read-only HTTPS GET requests to `raw.githubusercontent.com` to fetch documentation manifests (`wiki-manifest.json`), wiki page snapshots, `fleet-knowledge.bot.json`, and public release manifests (`releases/manifest.json`). No Reddit user data, credentials, or subreddit private data are sent to GitHub or any other external service.
3. **Zero Personal Data Collection**: WikiSync Bot does not collect, track, or profile personal user information, telemetry, or user browsing activity.
4. **Storage & Isolation**: Sync hashes, deduplication markers, and app settings are stored solely within Reddit's platform-managed Redis and Devvit settings storage.
5. **Third-Party Sharing**: WikiSync Bot does not sell or transmit any subreddit or user data to third parties.
