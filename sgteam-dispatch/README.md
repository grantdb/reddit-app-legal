> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/sgteam-dispatch)

# SG Team Dispatch

> **Lead elite SG-1 tactical squads through offworld Stargate operations directly inside Reddit.**

**SG Team Dispatch** is a 5-phase branching tactical mission game built for Reddit custom posts. Commanders assemble 4-member specialist squads from 8 distinct SGC roles, balance vital squad resources across offworld encounters, and compete on subreddit all-time and daily seed leaderboards with server-authoritative scoring.

---

## At a Glance

- **8 Specialist Roles**: Assemble 4-member rosters across Team Leader, Scientist, Linguist, Medic, Heavy, Scout, Engineer, and Jaffa Ally roles with unique stat bonuses and situational perks.
- **5-Phase Branching Missions**: Navigate multi-tier offworld encounters while balancing Health, Time, Intel, Morale, and Goa'uld Alert meters.
- **Subreddit Leaderboards**: Server-authoritative state validation, terminal-state scoring enforcement, monotonic personal best tracking, and deterministic daily seeds.
- **Responsive Tactical Console**: Native Feed Card briefing and full Expanded View mission console with native Reddit Exit support.

---

## How It Works: The 4-Step Operational Pipeline

### 01 · Mission Briefing

> **Feed Card Entry**
> - Moderators create an SG Team Dispatch custom post from the subreddit menu (**Create SG Team Dispatch Post**).
> - Commanders choose **Launch Random Mission**, **Daily Subreddit Challenge**, or **Subreddit Leaderboard** directly from the Feed Card.

---

### 02 · Squad Loadout

> **4-Specialist Roster Selection**
> - Select 4 unique specialists from the 8 available SGC roles to unlock tailored tactical options during encounters.
> - The server validates squad selection and initializes a seeded 5-encounter mission in Redis.

---

### 03 · Offworld Encounters

> **Server-Validated Branching Decisions**
> - Progress through 5 encounter phases across Ancient Ruins, Goa'uld Stronghold, and Alien Outpost biomes.
> - Each tactical decision is resolved server-side, updating Health, Time, Intel, Morale, and Alert.

---

### 04 · Extract & Rank

> **Debrief & Leaderboard Recording**
> - Once all 5 encounters conclude (or squad Health reaches 0), the server computes the ending tier and canonical score breakdown.
> - Authenticated commanders' personal bests and daily challenge scores are recorded in subreddit-scoped Redis sorted sets.

---

## Quick Setup

1. **Install**: Add **SG Team Dispatch** to your subreddit via the Reddit App Directory.
2. **Create Post**: Open the subreddit Moderator Menu (`...`) and select **Create SG Team Dispatch Post**.
3. **Deploy & Compete**: Community members assemble squads and launch missions directly from the post Feed Card.

---

## Support

> **Official Support Community**
> - Post questions, bug reports, or feature requests in [https://www.reddit.com/r/grantdb](https://www.reddit.com/r/grantdb).
> - Include the app name, what you expected, what happened, and any error text or screenshots.
> - [Full User Guide](https://www.reddit.com/r/grantdb/wiki/sgteam-dispatch/)
> - [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/sgteam-dispatch/)

---

## Legal

This application is subject to the following legal agreements:
- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/sgteam-dispatch/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/sgteam-dispatch/PRIVACY.md)

---
*Built for fun on Reddit*
