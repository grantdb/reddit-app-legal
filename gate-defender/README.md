> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/gate-defender)

# Gate Defender

> **Arcade survival shooter built for Reddit communities and Stargate SG-1 fans.**

Gate Defender is an interactive custom-post arcade survival shooter that runs directly inside Reddit. Step into the role of SGC outpost personnel, defend the active Stargate from escalating assault waves, protect Ancient outpost ruins, upgrade your turret through kill streaks, and compete for the top rank on the per-post SGC Operatives leaderboard.

## At a Glance

- **High-Velocity Railgun Combat**: Responsive aiming across mouse, keyboard, and mobile touch controls with kinetic splash damage, 500-round magazines, ammo supply drops, and Dual Cannon / 3x Railgun overcharge tiers.
- **Iris Barrier & Adaptive Ruins**: A multi-hit Iris energy dome and screen-adaptive Ancient outpost ruin rings (6 on mobile, 10 on desktop, 14 on fullscreen) shield the Stargate perimeter.
- **Live SGC Operatives Leaderboard**: Persistent top-10 leaderboard accessible from the Start Menu, in-game `TOP OPERATIVES` modal, and Game Over screen with server-side score plausibility verification.
- **One-Click Moderator Launch**: Moderators can create a new Gate Defender game post directly from the subreddit menu with zero configuration required.

## How It Works: The 4-Step Operational Pipeline

### 01 · Create a Game Post

> **One-click moderator launch from the subreddit menu**
> - A moderator selects **Create Gate Defender Game** from the subreddit menu.
> - The app submits an interactive custom post featuring the Gate Defender launch screen and quick-play briefing.

---

### 02 · Launch Into Full View

> **Dedicated expanded gameplay canvas on mobile and desktop**
> - Players tap **LAUNCH GAME** on the Feed Card to open Full View with a dedicated game canvas and compact top HUD (`AMMO`, `IRIS`, `HULL`, `STREAK`, `DEFENDERS`).
> - Players can exit back to the Reddit feed at any time using **EXIT** or **EXIT TO FEED**.

---

### 03 · Defend the Stargate

> **Escalating waves, kill-streak bonuses, and adaptive controls**
> - Aim and fire with mouse/touch drag, keyboard (`A`/`D` or Arrow keys + `Space`), or on-screen mobile touch controls.
> - Shoot falling SGC supply crates for +100 ammo, chain unbroken kill streaks for Dual Cannon (400 pts) and 3x Railgun (1,000 pts) overcharge, and earn Iris barrier recharges every 10 kills.

---

### 04 · Verify & Record High Scores

> **Server-side session validation and atomic Redis leaderboard updates**
> - Each run starts a server-side session token (`/api/start-game`) used to verify score plausibility on completion (`/api/save-score`).
> - Verified personal-best scores are saved atomically to the post's top-10 SGC Operatives leaderboard and synced across all leaderboard views.

## Quick Setup

1. **Install**: Add **Gate Defender** to your subreddit from the Reddit App Directory.
2. **Create a Game Post**: Open the subreddit menu and select **Create Gate Defender Game**.
3. **Play & Compete**: Tap **LAUNCH GAME** on the new post to start defending the gate and climb the SGC Operatives leaderboard.

---

## Support

> **Community Support & Feature Requests**
> For questions, troubleshooting, or bug reports, join the official community:
> **[https://www.reddit.com/r/grantdb](https://www.reddit.com/r/grantdb)**

- **User Guide**: [https://www.reddit.com/r/grantdb/wiki/gate-defender/](https://www.reddit.com/r/grantdb/wiki/gate-defender/)
- **Technical Reference**: [https://www.reddit.com/r/grantdb/wiki/index/all-apps/gate-defender/](https://www.reddit.com/r/grantdb/wiki/index/all-apps/gate-defender/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/gate-defender/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/gate-defender/PRIVACY.md)

---
*Built for fun on Reddit*
