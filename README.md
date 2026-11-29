## Hi, I'm CatzPop 👋

Developer and owner of [**Far Beyond LLC**](https://farbeyond.dev), an independent game studio in the US. On my own projects I build Roblox games, Valorant and esports tooling, and streaming tools.

I care about performance first, testing everything, and actually finishing things.

**Languages:** Rust · Python · Luau · JavaScript/Node · HTML/CSS · C++ (Unreal Engine)

---

### 🎮 Far Beyond LLC

I own the studio, and the team builds these projects together. I helped start Stars Beyond and Horizon, and two other devs handle the day-to-day work.

- **[Stars Beyond](https://stars-beyond.com)** *(in development)*: a multiplayer space game in Unreal Engine 5. Every ship is built from up to hundreds of thousands of parts that crews build, repair and lose in battle, live, while the ship flies.
- **Horizon** *(open source, Apache 2.0)*: a high-performance game server in Rust. Game logic runs in plugins that hot-reload without a restart, and GORC replicates by distance and relevance.
- **Atlas**: the routing layer in front of Horizon. It handles encrypted connections and moves players between regions.
- **TerraForge**: procedural voxel terrain for Unreal Engine, in C++.

---

### 🛠️ Projects

#### [Voddy](https://voddy.app): multi-POV VOD review for esports coaches *(private alpha)*
A Windows app that plays every player's POV of a match side by side, synced by the game's own audio. It handles offsets and clock drift, so five recordings line up in about 2 seconds.
- GPU video playback, notes and drawings on the timeline, clip export that combines POVs into one WebM/MP4, HLS stream links, and teams with shared games, reviews and invites
- Python + PySide6 (Qt) on top of a Rust engine (PyO3) for decoding, audio, sync maths and encoding. The server is a Cloudflare Worker with D1 and Durable Objects
- Installer, GitHub Actions releases, and a CI check that keeps the bundle LGPL-clean
- Media handling is moving from PyAV to Rust, with each port tested against the old code sample for sample and packet for packet

#### Recorder: a Valorant screen recorder in pure Rust *(private)*
- 1080p60 with separate audio tracks (game, mic, Discord, desktop). No ffmpeg and no C/C++ libraries
- NVENC, AMF and QuickSync through hand-written Rust bindings. Pixels never leave the GPU, and it uses about 4% of one CPU core with no measurable effect on game performance
- Crash-safe: it writes MKV as it records (at most 1 s lost) and makes an MP4 copy at the end
- It never touches the game process, so it's safe with Vanguard anti-cheat

#### Feed the Black Hole: a Roblox idle game *(private for now)*
Pick up shapes with a magnet, throw them into a hole (aiming is a skill), and grow a real 3D black hole with the mass you feed it.
- 7 upgrade trees, drones, rebirth and a Rebirth Shop, Shiny / Rainbow / Cosmic variants, pets, a claw machine, and room themes you can try before you buy
- Global leaderboards, live friend masses and a weekly community black hole
- Server-authoritative Luau, with Python balance simulators re-run before any price change
- Showpiece: a ray-traced accretion disk with gravitational lensing

#### Pop Town: a cozy social game on Roblox
Plots and houses, furniture, fishing, cooking, cars, jobs and events. I write all the code; my co-developer **beebaloopy** does the world, UI visuals and sound.

#### CatzBot 2.0: a multi-server Discord bot *(private)*
- Server logging, Twitch live alerts, Valorant patch notes, and a scrim scheduler with RSVPs and Google Calendar sync
- Per-server settings, optional premium and a web dashboard
- Node 22, discord.js, Express and SQLite, with tests and CI

#### [Hue Lights](https://github.com/CatzPop/Hue-Lights): Philips Hue alerts for streamers
Flashes your Hue lights on Streamlabs alerts (follows, subs, bits, raids, donations). It installs with one import on a Pelican panel, no code needed.

---

### 🖥️ Setup & homelab

- **PC:** Ryzen 7 9800X3D · RTX 4060 Ti · 32 GB DDR5-6000
- **Gear:** WLMouse Beast X Pro · Wooting 60HE+ · ASUS VG259QM 280 Hz · Røde PodMic + GoXLR Mini
- **Homelab:** Ubuntu Server 24.04 running Docker, Pelican (game servers like Palworld and an ATM10 Minecraft server), NGINX and Cloudflare Tunnels

### 🏁 Off the keyboard

- Turbocharging and tuning first-gen NA Miatas on a standalone ECU
- Also playing Satisfactory, Arc Raiders, Where Winds Meet, Clash Royale, Melvor Idle and Cookie Clicker, plus Wii homebrew
