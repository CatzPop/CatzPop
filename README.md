<p align="center">
  <img src="assets/banner.svg" alt="CatzPop · Developer & owner of Far Beyond LLC" width="100%"/>
</p>

<p align="center">
  <a href="https://farbeyond.dev"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3200&pause=900&color=FF7AC6&center=true&vCenter=true&width=720&lines=Rust+game+servers+that+hot-reload+plugins;Roblox+games+with+ray-traced+black+holes;Multi-POV+VOD+review+for+esports+coaches;A+Valorant+recorder+in+pure+Rust;Performance+first.+Test+everything.+Ship+it." alt="Typing intro"/></a>
</p>

<p align="center">
  <a href="https://farbeyond.dev"><img src="https://img.shields.io/badge/Far_Beyond_LLC-farbeyond.dev-8f7bff?style=for-the-badge&labelColor=0b0618" alt="Far Beyond LLC"/></a>
  <a href="https://stars-beyond.com"><img src="https://img.shields.io/badge/Stars_Beyond-in_development-ff7ac6?style=for-the-badge&logo=unrealengine&logoColor=white&labelColor=0b0618" alt="Stars Beyond"/></a>
  <a href="https://voddy.app"><img src="https://img.shields.io/badge/Voddy-private_alpha-ffd27a?style=for-the-badge&labelColor=0b0618" alt="Voddy"/></a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=CatzPop&label=profile+views&color=8f7bff&style=flat-square" alt="Profile views"/>
</p>

---

## 🌌 Hi, I'm CatzPop

Developer and owner of **[Far Beyond LLC](https://farbeyond.dev)**, an independent game studio in the US. On my own projects I build Roblox games, Valorant and esports tooling, and streaming tools.

> **Performance first. Test everything. Actually finish things.**

<p align="center">
  <img src="https://skillicons.dev/icons?i=rust,py,lua,js,nodejs,html,css,cpp,unreal&theme=dark" alt="Rust, Python, Luau, JavaScript, Node, HTML, CSS, C++, Unreal Engine"/>
  <br/>
  <img src="https://skillicons.dev/icons?i=qt,cloudflare,sqlite,discord,docker,ubuntu,nginx,githubactions,linux&theme=dark" alt="Qt, Cloudflare, SQLite, Discord, Docker, Ubuntu, NGINX, GitHub Actions, Linux"/>
</p>

<p align="center"><sub>Rust · Python · Luau · JavaScript/Node · HTML/CSS · C++ (Unreal Engine)</sub></p>

---

## 🎮 Far Beyond LLC

I own the studio, and the team builds these projects together. I helped start Stars Beyond and Horizon, and two other devs handle the day-to-day work.

<table>
<tr>
<td width="50%" valign="top">

### 🚀 [Stars Beyond](https://stars-beyond.com)
![](https://img.shields.io/badge/Unreal_Engine_5-in_development-ff7ac6?style=flat-square&logo=unrealengine&logoColor=white)

A multiplayer space game. Every ship is built from up to **hundreds of thousands of parts** that crews build, repair and lose in battle, live, while the ship flies.

</td>
<td width="50%" valign="top">

### 🌐 Horizon
![](https://img.shields.io/badge/Rust-open_source-dea584?style=flat-square&logo=rust&logoColor=white) ![](https://img.shields.io/badge/license-Apache_2.0-8f7bff?style=flat-square)

A high-performance game server. Game logic runs in plugins that **hot-reload without a restart**, and GORC replicates by distance and relevance.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧭 Atlas
![](https://img.shields.io/badge/Rust-routing_layer-dea584?style=flat-square&logo=rust&logoColor=white)

The routing layer in front of Horizon. It handles encrypted connections and moves players between regions.

</td>
<td width="50%" valign="top">

### ⛰️ TerraForge
![](https://img.shields.io/badge/C++-Unreal_Engine-00599C?style=flat-square&logo=cplusplus&logoColor=white)

Procedural voxel terrain for Unreal Engine.

</td>
</tr>
</table>

---

## 🛠️ Projects

<table>
<tr>
<td width="50%" valign="top">

### 🎬 [Voddy](https://voddy.app)
![](https://img.shields.io/badge/status-private_alpha-ffd27a?style=flat-square) ![](https://img.shields.io/badge/Python_+_Rust-PySide6_·_PyO3-3776AB?style=flat-square&logo=python&logoColor=white)

**Multi-POV VOD review for esports coaches.** Plays every player's POV of a match side by side, synced by the game's own audio. It handles offsets and clock drift, so **five recordings line up in about 2 seconds**.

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
![](https://img.shields.io/badge/status-private-555?style=flat-square) ![](https://img.shields.io/badge/pure-Rust-dea584?style=flat-square&logo=rust&logoColor=white)

**A Valorant screen recorder in pure Rust.** 1080p60 with separate audio tracks (game, mic, Discord, desktop). No ffmpeg and no C/C++ libraries. Uses **about 4% of one CPU core**.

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
![](https://img.shields.io/badge/Roblox-idle_game-00A2FF?style=flat-square&logo=roblox&logoColor=white) ![](https://img.shields.io/badge/status-private_for_now-555?style=flat-square)

Pick up shapes with a magnet, throw them into a hole (aiming is a skill), and grow a **real 3D black hole** with the mass you feed it. Showpiece: a **ray-traced accretion disk with gravitational lensing**.

<details>
<summary><b>More</b></summary>

- 7 upgrade trees, drones, rebirth and a Rebirth Shop, Shiny / Rainbow / Cosmic variants, pets, a claw machine, and room themes you can try before you buy
- Global leaderboards, live friend masses and a weekly community black hole
- Server-authoritative Luau, with Python balance simulators re-run before any price change

</details>

</td>
<td width="50%" valign="top">

### 🏡 Pop Town
![](https://img.shields.io/badge/Roblox-cozy_social-00A2FF?style=flat-square&logo=roblox&logoColor=white)

**A cozy social game on Roblox.** Plots and houses, furniture, fishing, cooking, cars, jobs and events. I build it together with my co-developer **beebaloopy**.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🤖 CatzBot 2.0
![](https://img.shields.io/badge/status-private-555?style=flat-square) ![](https://img.shields.io/badge/discord.js-Node_22-5865F2?style=flat-square&logo=discord&logoColor=white)

**A multi-server Discord bot.** Server logging, Twitch live alerts, Valorant patch notes, and a scrim scheduler with RSVPs and Google Calendar sync.

<details>
<summary><b>More</b></summary>

- Per-server settings, optional premium and a web dashboard
- Node 22, discord.js, Express and SQLite, with tests and CI

</details>

</td>
<td width="50%" valign="top">

### 💡 [Hue Lights](https://github.com/CatzPop/Hue-Lights)
![](https://img.shields.io/badge/Streamlabs-Philips_Hue-ff7ac6?style=flat-square)

**Philips Hue alerts for streamers.** Flashes your Hue lights on Streamlabs alerts (follows, subs, bits, raids, donations). It installs with one import on a Pelican panel, no code needed.

</td>
</tr>
</table>

---

<details>
<summary><h2>🖥️ Setup & homelab</h2></summary>

| | |
|---|---|
| **PC** | Ryzen 7 9800X3D · RTX 4060 Ti · 32 GB DDR5-6000 |
| **Gear** | WLMouse Beast X Pro · Wooting 60HE+ · ASUS VG259QM 280 Hz · Røde PodMic + GoXLR Mini |
| **Homelab** | Ubuntu Server 24.04 running Docker, Pelican (game servers like Palworld and an ATM10 Minecraft server), NGINX and Cloudflare Tunnels |

</details>

<details>
<summary><h2>🏁 Off the keyboard</h2></summary>

- Turbocharging and tuning first-gen NA Miatas on a standalone ECU
- Also playing Satisfactory, Arc Raiders, Where Winds Meet, Clash Royale, Melvor Idle and Cookie Clicker, plus Wii homebrew

</details>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:8f7bff,50:ff7ac6,100:ffd27a&height=120&section=footer" alt="" width="100%"/>
</p>
