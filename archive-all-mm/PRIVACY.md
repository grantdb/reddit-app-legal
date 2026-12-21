# Privacy Policy - Archive All Modmail

Last Updated: December 20, 2026

## 1. Information Processed
When initiated manually by an authorized subreddit moderator, Archive All Modmail reads Modmail conversation identifiers and folder status metadata solely to issue archive requests across the moderator's selected queues.

## 2. Storage & Security
Archive All Modmail stores only minimal operational job state inside Reddit-managed Redis storage scoped strictly to the subreddit installation:
- **Session lock**: Prevents overlapping archive runs on the same subreddit.
- **Progress and summary counters**: Running and final archived/skipped conversation counts, automatically expiring after **7 days**.

Archive All Modmail **never** stores Modmail message text, conversation subjects, participant usernames, or personal data in Redis.

## 3. Third-Party Sharing & External Requests
Archive All Modmail runs entirely on Reddit's Devvit infrastructure. It makes **zero external HTTP requests** and never transmits, exports, or sells any data to third parties.

## 4. Data Retention & Deletion
All operational progress counters expire automatically after 7 days. Uninstalling the Application from a subreddit removes its Redis installation state.

## 5. Contact
For privacy questions or support, post in [r/grantdb](https://www.reddit.com/r/grantdb).
