> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/logscan)

# Logscan

> Structured, redacted operational log buffering and scheduled telemetry reporting to a central Logscan collector.

Logscan buffers redacted operational errors, scheduler lifecycle events, and warnings inside each subreddit installation and flushes them in batches to a central Logscan collector so recurring failures across installations can be grouped and diagnosed quickly — without ever transmitting Reddit user content or personal information.

---

## At a Glance

- **Client-Side Redaction & Local Buffering**: Filters context fields through a strict allowlist, strips tokens/keys/PII, caps stack traces at 20 lines, and buffers events in priority-aware installation storage so critical errors are preserved first.
- **Scheduled Batch Delivery**: Runs 3 recurring background jobs — a 1-minute queue flush (up to 50 events per batch), a 15-minute rollup, and a daily 03:00 UTC cleanup — with a single bounded HTTPS fallback if local storage fails.
- **Hidden Developer Credentials & Mod Controls**: Keeps the collector endpoint URL and secret API key in developer-managed App settings (invisible to subreddit moderators), while giving moderators simple installation toggles for enabling reporting, minimum log level, and sample rates.
- **Diagnostic Menu Action**: Includes a moderator menu item (**Logscan: Run Diagnostic Sample Events**) to test end-to-end event delivery on demand.

---

## How It Works

### 1. Redact & Buffer Locally
- Application handlers log structured operational events with a correlation ID, allowlisted technical context, redacted strings, and capped stack traces.
- Events are queued locally in priority order so lower-severity entries are evicted first if the buffer fills up.

### 2. Flush Batches on Schedule
- Every minute, the background flush job drains up to 50 buffered events and sends them over HTTPS to the configured Logscan collector.
- If delivery fails, events stay queued for the next tick without recursive error loops.

### 3. Group Incidents Across Subreddits
- The central collector deduplicates batches and groups matching app error signatures across installations into actionable incident reports.

---

## Quick Setup

1. Add **Logscan** to your subreddit from the Reddit App Directory.
2. Open **Mod Tools > Installed Apps > Logscan** to adjust **Enable Logscan Structured Reporting**, **Logscan Minimum Log Level**, or sample rates (developer-managed collector credentials are configured separately via the Devvit CLI).
3. Open your subreddit menu (`...`) and select **Logscan: Run Diagnostic Sample Events** to verify end-to-end delivery.

---

## Fetch Domains

- `zboivpuygpsapoejfbpf.supabase.co` — Dedicated Supabase project hosting the central Logscan ingest endpoint (`POST /functions/v1/logscan-ingest/v1/events/batch`).
  - **Why external storage is required**: Per-installation Devvit storage is isolated per subreddit and cannot correlate recurring app failures across multiple communities.
  - **Data sent**: Strictly allowlist-filtered, redacted operational telemetry only (app name, version, subreddit name, severity level, error code, component, and stack traces capped at 20 lines). No Reddit user posts, comments, private messages, PII, or credentials are transmitted.
  - **Security**: Outbound requests use HTTPS only and authenticate with a developer-managed, App-scoped secret API key.

---

## Support

Need help, found a bug, or have a feature request? Post in [r/grantdb](https://www.reddit.com/r/grantdb) with the app name (`logscan`), what you expected, what happened, and any error details or screenshots.

---

## Documentation

- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/logscan/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/logscan/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/logscan/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/logscan/PRIVACY.md)

*Built for Reddit's moderator community.*
