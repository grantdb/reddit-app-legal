# Privacy Policy for mod360pro

Last updated: December 14, 2026

This Privacy Policy describes how mod360pro handles information.

## Information Collection
mod360pro operates entirely within Reddit's Devvit platform ecosystem and only inspects public submissions, comments, and public metadata within subreddits where it is installed. The application does not collect, sell, or persist Personally Identifiable Information (PII).

## Data Usage & Storage
1. **Moderator Status & Karma Caching**: Temporarily cached in isolated Reddit Redis storage to prevent redundant API lookups.
2. **Frequency Data**: Rate-limiting timestamps and duplicate content hashes are stored in volatile Redis sets with automated time-to-live (TTL) expiration.
3. **Audit Records**: Zero-PII action logs are maintained in Reddit Redis solely for subreddit moderator inspection.

## Third-Party Services & Optional Image Metadata Fetch
mod360pro does not sell or transmit user personal data to third-party services or external AI APIs. When moderators explicitly enable optional Local AI Image Forensics, mod360pro performs read-only HTTPS fetches (capped at 4 MB) of submitted image bytes exclusively from `i.redd.it`, `preview.redd.it`, `external-preview.redd.it`, and `i.imgur.com` to inspect embedded C2PA, IPTC, XMP, PNG, and EXIF metadata locally within Reddit's Devvit infrastructure. No user personal information is transmitted in these requests.

## Data Deletion
When a Reddit post is deleted by its author, mod360pro scrubs associated operational metadata (such as held-post titles and tracking entries) from subreddit Redis storage.

## Contact
For support or questions regarding mod360pro, contact u/grantdb or visit r/grantdb.
