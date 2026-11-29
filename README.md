<p align="center">
  <img src="assets/banner.svg" alt="Catz · Developer & owner of Far Beyond LLC" width="100%"/>
</p>

<p align="center">
  <a href="https://farbeyond.dev"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3200&pause=900&color=FF7AC6&center=true&vCenter=true&width=720&lines=Rust+game+servers+that+hot-reload+plugins;Roblox+games+in+server-authoritative+Luau;Multi-POV+VOD+review+for+esports+coaches;A+Valorant+recorder+in+pure+Rust;Performance+first.+Test+everything.+Ship+it." alt="Typing intro"/></a>
</p>

<img src="assets/sec_about.svg" alt="About" width="100%"/>

Developer and owner of **[Far Beyond LLC](https://farbeyond.dev)**, an independent game studio in the US. On my own projects I build Roblox games, Valorant and esports tooling, and streaming tools.

<p align="center">
  <img src="https://skillicons.dev/icons?i=rust,py,lua,js,nodejs,html,css,cpp,unreal&theme=dark" alt="Rust · Python · Luau · JavaScript/Node · HTML/CSS · C++ (Unreal Engine)"/>
  <br/>
  <img src="https://skillicons.dev/icons?i=qt,cloudflare,sqlite,discord,docker,ubuntu,nginx,githubactions,linux&theme=dark" alt="Tools"/>
</p>

<img src="assets/sec_fb.svg" alt="Far Beyond LLC" width="100%"/>

I own the studio, and the team builds these projects together. I helped start Stars Beyond and Horizon, and two other devs handle the day-to-day work.

<table>
<tr>
<td width="50%" valign="top">

### 🚀 [Stars Beyond](https://stars-beyond.com)
![](https://img.shields.io/badge/In_development-Unreal_Engine_5-ff7ac6?style=flat-square&labelColor=0b0618)

A multiplayer space game. Every ship is built from up to hundreds of thousands of parts that crews build, repair and lose in battle, live, while the ship flies.

<sub>✦ 100,000s of parts per ship</sub>


</td>
<td width="50%" valign="top">

### 🌐 [Horizon](https://horizon.farbeyond.dev/)
![](https://img.shields.io/badge/Open_source-Rust_·_Apache_2.0-5dffb0?style=flat-square&labelColor=0b0618)

A high-performance game server in Rust. Game logic runs in plugins that hot-reload without a restart, and GORC replicates by distance and relevance.

<sub>✦ Hot-reload, no restart</sub>


</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧭 Atlas
![](https://img.shields.io/badge/Far_Beyond-Rust-8f7bff?style=flat-square&labelColor=0b0618)

The routing layer in front of Horizon. It handles encrypted connections and moves players between regions.

<sub>✦ Moves players between regions</sub>


</td>
<td width="50%" valign="top">

### ⛰️ TerraForge
![](https://img.shields.io/badge/Far_Beyond-C%2B%2B_·_Unreal_Engine-8f7bff?style=flat-square&labelColor=0b0618)

Procedural voxel terrain for Unreal Engine, in C++.

<sub>✦ Procedural voxels</sub>


</td>
</tr>
</table>

<img src="assets/sec_proj.svg" alt="Projects" width="100%"/>

<table>
<tr>
<td width="50%" valign="top">

### 🎬 [Voddy](https://voddy.app)
![](https://img.shields.io/badge/Private_alpha-Python_%2B_Rust-ffd27a?style=flat-square&labelColor=0b0618)

Multi-POV VOD review for esports coaches. Plays every player's POV of a match side by side, synced by the game's own audio, so five recordings line up in about 2 seconds.

<sub>✦ 5 POVs synced in ~2 s</sub>

<details>
<summary><b>More</b></summary>

- GPU video playback, notes and drawings on the timeline, clip export that combines POVs into one WebM/MP4, HLS stream links, and teams with shared games, reviews and invites
- Python + PySide6 (Qt) on top of a Rust engine (PyO3) for decoding, audio, sync maths and encoding. The server is a Cloudflare Worker with D1 and Durable Objects
- Installer, GitHub Actions releases, and a CI check that keeps the bundle LGPL-clean
- Media handling is moving from PyAV to Rust, with each port tested against the old code sample for sample and packet for packet

</details>

</td>
<td width="50%" valign="top">

### 🔴 Recorder
![](https://img.shields.io/badge/Private-Pure_Rust-8a8fa8?style=flat-square&labelColor=0b0618)

A Valorant screen recorder in pure Rust. 1080p60 with separate audio tracks (game, mic, Discord, desktop). No ffmpeg and no C/C++ libraries.

<sub>✦ ~4% of one CPU core</sub>

<details>
<summary><b>More</b></summary>

- NVENC, AMF and QuickSync through hand-written Rust bindings. Pixels never leave the GPU, with no measurable effect on game performance
- Crash-safe: it writes MKV as it records (at most 1 s lost) and makes an MP4 copy at the end
- It never touches the game process, so it's safe with Vanguard anti-cheat

</details>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🕳️ Feed the Black Hole
![](https://img.shields.io/badge/Private_for_now-Roblox_·_Luau-8a8fa8?style=flat-square&labelColor=0b0618)

A Roblox idle game. Pick up shapes with a magnet, throw them into a hole (aiming is a skill), and grow a real 3D black hole with the mass you feed it.

<sub>✦ 7 upgrade trees</sub>

<details>
<summary><b>More</b></summary>

- 7 upgrade trees, drones, rebirth and a Rebirth Shop, Shiny / Rainbow / Cosmic variants, pets, a claw machine, and room themes you can try before you buy
- Global leaderboards, live friend masses and a weekly community black hole
- Server-authoritative Luau, with Python balance simulators re-run before any price change
- Showpiece: a ray-traced accretion disk with gravitational lensing

</details>

</td>
<td width="50%" valign="top">

### 🏡 Pop Town
![](https://img.shields.io/badge/With_beebaloopy-Roblox-ff7ac6?style=flat-square&labelColor=0b0618)

A cozy social game on Roblox. Plots and houses, furniture, fishing, cooking, cars, jobs and events. I build it together with my co-developer beebaloopy.

<sub>✦ Houses, fishing, cooking, cars</sub>


</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🤖 [CatzBot 2.0](https://bot.farbeyond.dev/)
![](https://img.shields.io/badge/Private-Node_22_·_discord.js-8a8fa8?style=flat-square&labelColor=0b0618)

A multi-server Discord bot. Server logging, Twitch live alerts, Valorant patch notes, and a scrim scheduler with RSVPs and Google Calendar sync.

<sub>✦ Scrims + Google Calendar</sub>

<details>
<summary><b>More</b></summary>

- Per-server settings, optional premium and a web dashboard
- Node 22, discord.js, Express and SQLite, with tests and CI

</details>

</td>
<td width="50%" valign="top">

### 💡 [Hue Lights](https://github.com/CatzPop/Hue-Lights)
![](https://img.shields.io/badge/Public-Streamlabs_·_Philips_Hue-5dffb0?style=flat-square&labelColor=0b0618)

Philips Hue alerts for streamers. Flashes your Hue lights on Streamlabs alerts (follows, subs, bits, raids, donations). It installs with one import on a Pelican panel, no code needed.

<sub>✦ One import, no code</sub>


</td>
</tr>
</table>

<img src="assets/sec_setup.svg" alt="Setup" width="100%"/>

| | |
|---|---|
| **PC** | Ryzen 7 9800X3D · RTX 4060 Ti · 32 GB DDR5-6000 |
| **Gear** | WLMouse Beast X Pro · Wooting 60HE+ · ASUS VG259QM 280 Hz · Røde PodMic + GoXLR Mini |
| **Homelab** | Ubuntu Server 24.04 running Docker, Pelican (game servers like Palworld and an ATM10 Minecraft server), NGINX and Cloudflare Tunnels |
