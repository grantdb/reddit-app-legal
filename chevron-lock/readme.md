> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/chevron-lock)

# Chevron Lock

> **Operate an unstable SGC dialing console and lock destination chevrons before gate collapse.**

**Chevron Lock** is an interactive Stargate dialing puzzle game built for Reddit custom posts. Players identify, repair, and reorder gate address sequences across 7 escalating rounds under time pressure and compete on subreddit all-time and daily seed leaderboards with server-authoritative scoring.

---

## At a Glance

- **7-Round Escalating Difficulty**: Onboarding starts at 3 chevrons and ramps smoothly to a full 7-chevron Master Gate Lock.
- **3 Dynamic Puzzle Modes**: Test memory and reflexes across Recall, Repair (corrupted DHD slots), and Reorder (scrambled glyph sequences).
- **Subreddit Leaderboards**: Server-authoritative scoring with zero client trust, monotonic personal best tracking, and deterministic daily seeds.
- **Responsive Tactical Console**: Native Feed Card launch preview and full Expanded View console with native Reddit Exit support.

---

## How It Works: The 4-Step Operational Pipeline

### 01 · Launch Console

> **Feed Card Entry**
> - Moderators create a Chevron Lock custom post from the subreddit menu (**Create Chevron Lock Post**).
> - Players select **Start Random Run**, **Start Daily Dial**, or **Subreddit Leaderboard** directly from the Feed Card.

---

### 02 · Calibrate & Analyze

> **Round Briefing**
> - The server generates a seeded 7-round sequence (procedural or shared UTC daily seed) and delivers sanitized round parameters.
> - Players memorize sequences in Recall rounds, locate corrupted slots in Repair rounds, or inspect scrambled glyphs in Reorder rounds.

---

### 03 · Encode & Lock Chevrons

> **Server-Authoritative Validation**
> - Operators select glyphs from the DHD pool, use optional hints (-15 pts), and submit via **Lock Chevrons**.
> - Every submission, timer check, stability penalty, and hint is validated on the Devvit server.

---

### 04 · Debrief & Rank

> **Leaderboard Recording**
> - Upon clearing all 7 rounds or suffering a stability collapse, the server computes the final score breakdown.
> - Authenticated players' personal bests and daily challenge scores are recorded in subreddit-scoped Redis sorted sets.

---

## Quick Setup

1. **Install**: Add **Chevron Lock** to your subreddit via the Reddit App Directory.
2. **Create Post**: Open the subreddit Moderator Menu (`...`) and select **Create Chevron Lock Post**.
3. **Play & Compete**: Community members launch the dialing console directly from the post Feed Card.

---

## Support

> **Official Support Community**
> - Post questions, bug reports, or feature requests in [https://www.reddit.com/r/grantdb](https://www.reddit.com/r/grantdb).
> - Include the app name, what you expected, what happened, and any error text or screenshots.
> - [Full User Guide](https://www.reddit.com/r/grantdb/wiki/chevron-lock/)
> - [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/chevron-lock/)

---

## Legal

This application is subject to the following legal agreements:
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/chevron-lock/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/chevron-lock/PRIVACY.md)

---
*Built for fun on Reddit*
