> **User Guide & Overview** | [View Deep Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/gate-defender)

# Gate Defender

> **Arcade survival shooter built for Reddit communities and Stargate SG-1 fans.**

Gate Defender is an interactive custom-post arcade survival shooter that runs directly inside Reddit. Step into the role of SGC outpost personnel, defend the active Stargate from escalating assault waves, protect Ancient outpost ruins, upgrade your turret through kill streaks, and compete for the top rank on the per-post SGC Operatives leaderboard.

---

## At a Glance

- **High-Velocity Railgun Combat**: Responsive aiming across mouse, keyboard, and mobile touch controls with kinetic splash damage, 500-round magazines, ammo supply drops, and Dual Cannon / 3x Railgun overcharge tiers.
- **Iris Barrier & Adaptive Ruins**: A multi-hit Iris energy dome and screen-adaptive Ancient outpost ruin rings (6 on mobile, 10 on desktop, 14 on fullscreen) shield the Stargate perimeter.
- **Live SGC Operatives Leaderboard**: Persistent top-10 leaderboard accessible from the Start Menu, in-game `TOP OPERATIVES` modal, and Game Over screen with server-side score plausibility verification.
- **One-Click Moderator Launch**: Moderators can create a new Gate Defender game post directly from the subreddit menu (`...`) with zero configuration required.

---

## How It Works

### 1. Create a Game Post — One-Click Moderator Launch
- A moderator opens the subreddit menu (`...`) and selects **Create Gate Defender Game**.
- The app submits an interactive custom post featuring the Gate Defender Feed Card and quick-play briefing.

### 2. Launch Into Full View — Dedicated Gameplay Canvas
- Players tap **LAUNCH GAME** on the Feed Card to open Full View with a dedicated game canvas and compact top HUD (`AMMO`, `IRIS`, `HULL`, `STREAK`, `DEFENDERS`).
- Players can return to the Reddit feed at any time using **EXIT** or **EXIT TO FEED**.

### 3. Defend the Stargate — Escalating Waves & Overcharge Tiers
- Aim and fire using mouse/touch drag, keyboard (`A`/`D` or Arrow keys + `Space`), or on-screen mobile touch controls.
- Shoot falling SGC supply crates for +100 ammo, chain unbroken kill streaks for Dual Cannon (400 pts) and 3x Railgun (1,000 pts) overcharge, and earn Iris barrier recharges every 10 kills.

### 4. Verify & Record High Scores — Server-Validated Leaderboard
- Each run starts a server-side session token (`/api/start-game`) used to verify score plausibility on completion (`/api/save-score`).
- Verified personal-best scores are saved atomically to the post's top-10 SGC Operatives leaderboard in Redis and synced across all leaderboard views.

---

## Quick Setup

1. Add **Gate Defender** to your subreddit from the Reddit App Directory.
2. Open your subreddit menu (`...`) and select **Create Gate Defender Game**.
3. Tap **LAUNCH GAME** on the new post to start defending the gate and climb the SGC Operatives leaderboard.

---

## Support

Need help, found a bug, or have a feature request? Post in **[r/grantdb](https://www.reddit.com/r/grantdb)** with the app name (`gate-defender`), what you expected, what happened, and any error details or screenshots.

---

## Documentation

- [Full User Guide](https://www.reddit.com/r/grantdb/wiki/gate-defender/)
- [Technical Reference & Settings Spec](https://www.reddit.com/r/grantdb/wiki/index/all-apps/gate-defender/)

---

## Legal

- [Terms of Service](https://github.com/grantdb/reddit-app-legal/blob/main/gate-defender/TERMS.md)
- [Privacy Policy](https://github.com/grantdb/reddit-app-legal/blob/main/gate-defender/PRIVACY.md)

*Built for fun on Reddit*
