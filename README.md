<div align="center">

### Hey, I'm yrbane

**Systems engineer & open source developer**

I build operating systems, terminals, audio toys, and tools that keep your machines quiet and your data yours.

![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css3&logoColor=white)

[Systems & Security](#systems--security) · [Desktop & Dev Tools](#desktop--dev-tools) · [Audio & Visuals](#audio--visuals) · [Web & Utilities](#web--utilities)

</div>

---

<sub>🕹️ Click any screenshot to open the live demo or project page.</sub>

## Systems & Security

### <img src="https://yrbane.github.io/logos/silex.svg" alt="" width="24" height="24" align="absmiddle"> 🪨⚡ Silex

A capability-based operating system written from scratch in Rust, UEFI-only, built from fourteen modular stones.

[<img src="https://yrbane.github.io/shots/silex.webp" alt="Silex desktop showing the Réglages network panel on the left and Terminal on the right" width="100%">](https://silex-forge.github.io/)

- Microkernel with on-demand timers isolating drivers, storage, networking, and desktop services.
- Encrypted storage with private folders, recovery key, key rotation, and auto-hidden passphrases.
- Desktop suite with Fichiers, Notes, Réglages, Moniteur, Matériel, Cancel-first dialogs, and optional GPU rendering.
- Terminal with built-in Nacre file commands (`ls`, `cat`, `cp`, `mv`, `rm`, `mkdir`…), isolated and wiped on lock.
- Networking stack with Ethernet, WPA2 Wi-Fi, silent closed-port filtering, and strict TLS 1.3.
- Self-hosted Rust compiler toolchain (Pyrite) capable of building the Basalte kernel inside Silex.

[Project site](https://silex-forge.github.io/) · [Organisation](https://github.com/silex-forge) · [Repository](https://github.com/silex-forge/silex) · [v0.63.0](https://github.com/silex-forge/silex/releases/tag/v0.63.0) · [Galet vs. GRUB](https://silex-forge.github.io/en/#galet-grub)

#### 🪨 The Silex stones

| | Stone | Role | Version |
| :---: | :--- | :--- | :--- |
| <img src="https://yrbane.github.io/logos/basalte.svg" alt="" width="20" height="20"> | [Basalte](https://github.com/silex-forge/basalte) | Capability-based multi-core microkernel | [v0.44.1](https://github.com/silex-forge/basalte/releases/tag/v0.44.1) |
| <img src="https://yrbane.github.io/logos/galet.svg" alt="" width="20" height="20"> | [Galet](https://github.com/silex-forge/galet) | Graphical UEFI Rust bootloader | [v0.11.2](https://github.com/silex-forge/galet/releases/tag/v0.11.2) |
| <img src="https://yrbane.github.io/logos/quartz.svg" alt="" width="20" height="20"> | [Quartz](https://github.com/silex-forge/quartz) | Confined user-space hardware drivers | [v0.51.1](https://github.com/silex-forge/quartz/releases/tag/v0.51.1) |
| <img src="https://yrbane.github.io/logos/jaspe.svg" alt="" width="20" height="20"> | [Jaspe](https://github.com/silex-forge/jaspe) | CPU graphics toolkit and desktop | [v0.89.0](https://github.com/silex-forge/jaspe/releases/tag/v0.89.0) |
| <img src="https://yrbane.github.io/logos/opale.svg" alt="" width="20" height="20"> | [Opale](https://silex-forge.github.io/en/#opale) | GPU rendering and compositing scene | [Integrated, optional](https://silex-forge.github.io/en/#opale) |
| <img src="https://yrbane.github.io/logos/ardoise.svg" alt="" width="20" height="20"> | [Ardoise](https://github.com/silex-forge/ardoise) | Encrypted copy-on-write file system | [v0.22.0](https://github.com/silex-forge/ardoise/releases/tag/v0.22.0) |
| <img src="https://yrbane.github.io/logos/geode.svg" alt="" width="20" height="20"> | [Géode](https://github.com/silex-forge/geode) | Signed Merkle-tree app packages | [v0.5.1](https://github.com/silex-forge/geode/releases/tag/v0.5.1) |
| <img src="https://yrbane.github.io/logos/pyrite.svg" alt="" width="20" height="20"> | [Pyrite](https://github.com/silex-forge/pyrite) | Libc-free Rust compiler toolchain | [v0.20.1](https://github.com/silex-forge/pyrite/releases/tag/v0.20.1) |
| <img src="https://yrbane.github.io/logos/obsidienne.svg" alt="" width="20" height="20"> | [Obsidienne](https://github.com/silex-forge/obsidienne) | Isolated system password vault | [v0.2.12](https://github.com/silex-forge/obsidienne/releases/tag/v0.2.12) |
| <img src="https://yrbane.github.io/logos/onyx.svg" alt="" width="20" height="20"> | [Onyx](https://github.com/silex-forge/onyx) | Pure-Rust shared cryptography layer | [v0.18.0](https://github.com/silex-forge/onyx/releases/tag/v0.18.0) |
| <img src="https://yrbane.github.io/logos/tourmaline.svg" alt="" width="20" height="20"> | [Tourmaline](https://github.com/silex-forge/tourmaline) | Network stack, firewall, TLS 1.3 | [v0.14.0](https://github.com/silex-forge/tourmaline/releases/tag/v0.14.0) |
| <img src="https://yrbane.github.io/logos/gres.svg" alt="" width="20" height="20"> | [Grès](https://github.com/silex-forge/gres) | Shared zero-dependency building blocks | [v0.7.0](https://github.com/silex-forge/gres/releases/tag/v0.7.0) |
| <img src="https://yrbane.github.io/logos/citrine.svg" alt="" width="20" height="20"> | [Citrine](https://github.com/silex-forge/citrine) | Sandboxed JavaScript engine (from Lumen) | [citrine-v0.1.3 · In preparation](https://github.com/silex-forge/citrine/releases/tag/citrine-v0.1.3) |
| <img src="https://yrbane.github.io/logos/silex.svg" alt="" width="20" height="20"> | [silex-forge.github.io](https://silex-forge.github.io/) | Bilingual official project website | [Live site](https://silex-forge.github.io/) |

<details>
<summary>Screenshots of the stones & project site</summary>

<br>

[<img src="https://yrbane.github.io/shots/silex-pierres.webp" alt="Silex architecture overview showing the fourteen stones and their roles" width="100%">](https://silex-forge.github.io/)

[<img src="https://yrbane.github.io/shots/silex-site.webp" alt="Official Silex website overview showing the fourteen stones" width="100%">](https://silex-forge.github.io/)

[<img src="https://yrbane.github.io/shots/basalte.webp" alt="Basalte overview card: IOMMU confinement, guarded graphics memory derivation, and 10 µs on-demand timers" width="100%">](https://github.com/silex-forge/basalte)

[<img src="https://yrbane.github.io/shots/galet.webp" alt="Galet graphical boot menu displaying the Silex logo, screen mode, and key help" width="100%">](https://github.com/silex-forge/galet)

[<img src="https://yrbane.github.io/shots/jaspe.webp" alt="Jaspe rendering the Fichiers explorer and À propos window on the Silex desktop" width="100%">](https://github.com/silex-forge/jaspe)

</details>

---

### 🐱🔐 Miaou

Peer-to-peer, post-quantum instant messaging with zero central server.

[<img src="https://yrbane.github.io/shots/miaou.webp" alt="Miaou desktop app showing conversations, encrypted message bubbles, a shared image, and a quoted reply" width="100%">](https://github.com/yrbane/miaou)

- PQXDH handshake (X25519 + ML-KEM-768) followed by a Double Ratchet with forward secrecy.
- Traffic routed over the encrypted Yggdrasil mesh (QUIC + TLS) with a Kademlia DHT for profiles.
- Blind relays and Reed-Solomon erasure coding keep messages deliverable while recipients are offline.
- Local SQLCipher keystore with zeroized keys in memory.
- Two interoperable clients on one Rust core: a WeeChat-style TUI and a Tauri v2 + Svelte 5 desktop app.

[Repository](https://github.com/yrbane/miaou) · [Releases](https://github.com/yrbane/miaou/releases)

---

### 🛡️ SysWall

An application-level firewall for Linux — the Little Snitch experience, native and open source.

[<img src="https://yrbane.github.io/shots/syswall.webp" alt="SysWall desktop interface showing live outbound connections and process rules" width="100%">](https://github.com/yrbane/SysWall)

- Intercepts every new connection via nftables + NFQUEUE and attributes it to its process using eBPF.
- Prompts to allow, block, snooze, or create persistent rules from a Tauri desktop app.
- Live connection monitor, connection history, learning mode, and anti-lockout kill-switch.
- Sandboxed systemd daemon speaking gRPC over a `SO_PEERCRED`-hardened Unix socket.

[Repository](https://github.com/yrbane/SysWall) · [Latest release](https://github.com/yrbane/SysWall/releases/latest)

---

### 🧅 torall

One click in the GNOME top bar routes all of your machine's traffic through Tor.

[<img src="https://yrbane.github.io/shots/torall.webp" alt="torall dashboard showing a world map with the three relays of the active Tor circuit" width="100%">](https://github.com/yrbane/torall)

- Transparent nftables routing, fail-closed by design so DNS, UDP, and IPv6 cannot leak.
- Local web dashboard mapping your active relay circuit on a world map.
- Pick exit countries by clicking the map and switch IP in one click.
- Built-in circuit latency probe to find a faster path across GNOME 45 to 51.

[Repository](https://github.com/yrbane/torall) · [Release v1.2.0](https://github.com/yrbane/torall/releases/tag/v1.2.0)

---

### 📱🛡️ LacheMoiLaGrappe

Open-source anti-telemarketer shield for Android with zero tracking.

[<img src="https://yrbane.github.io/shots/lachemoilagrappe.webp" alt="LacheMoiLaGrappe Android screen showing active call-blocking rules" width="100%">](https://yrbane.github.io/LacheMoiLaGrappe/)

- Smart call filtering that silently blocks known telemarketing prefixes.
- Bounces unwanted calls from abroad while always letting your contacts through.
- Free, lightweight, and 100% local with no telemetry or remote servers.

[Project page](https://yrbane.github.io/LacheMoiLaGrappe/) · [Repository](https://github.com/yrbane/LacheMoiLaGrappe) · [Release v1.3.0](https://github.com/yrbane/LacheMoiLaGrappe/releases/tag/v1.3.0)

---

### 🐧 debian13-admin

Bootstrap, hardening, and multi-domain management toolkit for Debian 13 servers.

[<img src="https://yrbane.github.io/shots/debian13-admin.webp" alt="debian13-admin documentation showing server hardening and domain commands" width="100%">](https://yrbane.github.io/debian13-admin/)

- Zero-dependency Bash scripts to provision and lock down a fresh Debian 13 host.
- Automates firewall rules, fail2ban, SSH hardening, and Let's Encrypt TLS certificates.
- Manages multiple domains and DNS records through the OVH API.

[Docs](https://yrbane.github.io/debian13-admin/) · [Repository](https://github.com/yrbane/debian13-admin)

---

## Desktop & Dev Tools

### 🦀🖥️ rustty

A GPU-accelerated terminal in Rust with tabs, splits, images, and a plain TOML config.

[<img src="https://yrbane.github.io/shots/rustty.webp" alt="rustty window with custom title bar, two colored tabs, and split panes with colored headers" width="100%">](https://github.com/yrbane/rustty)

- Real close buttons on tabs, color swatches, and Terminator-style drag-and-drop pane splitting.
- Live text reflow on resize, per-pane font zoom, hot-reloaded TOML config, and right-click menus.
- Inline images via the kitty graphics protocol (PNG, JPEG, GIF, WebP) that scroll with your text.
- Clickable OSC 8 hyperlinks, WCAG contrast floor (`minimum_contrast`), and blurred close modals.
- GPU-drawn spell-check tooltips when paired with `ortho`, plus a custom title bar with quick actions.

[Repository](https://github.com/yrbane/rustty) · [Releases](https://github.com/yrbane/rustty/releases)

---

### ✍️ ortho

Live spelling and grammar underlines directly inside your terminal prompt, powered by local LanguageTool.

[<img src="https://yrbane.github.io/shots/ortho.webp" alt="ortho inside rustty showing red spelling and blue grammar underlines with a correction tooltip" width="100%">](https://github.com/yrbane/claude-ortho)

- Underlines typos in red and grammar slips in blue as you type, starting LanguageTool on demand.
- Ignores code snippets, URLs, file paths, and identifiers while keeping everything 100% local.
- Hover an underlined word in `rustty` to open a GPU tooltip and fix it in one click.

[Repository](https://github.com/yrbane/claude-ortho)

---

### 🐑🐈 RustyPet

Desktop pet for GNOME Shell on Wayland — a Rust port of the classic eSheep and Neko screenmates.

[<img src="https://yrbane.github.io/shots/rustypet.webp" alt="RustyPet sheep family walking across windows with parachute, rocket, umbrella, and lambs" width="100%">](https://github.com/yrbane/rustypet)

- Sheep drop from the sky, walk across window roofs, fly rockets, pop umbrellas, and nap.
- Multi-pet engine where a ewe wanders in with two lambs trotting behind.
- Grab pets with the mouse, hear quiet bleats, and pick from all 28 original pets.
- Split cleanly into a D-Bus Rust daemon and a lightweight GNOME Shell extension.

[Repository](https://github.com/yrbane/rustypet) · [Latest release](https://github.com/yrbane/rustypet/releases/latest)

---

### 📋 cp

A modern GNU-compatible `cp` replacement written in Rust for fast local file copies.

[<img src="https://yrbane.github.io/shots/cp.webp" alt="cp documentation page highlighting zero-copy and parallel directory copy features" width="100%">](https://yrbane.github.io/cp/)

- Zero-copy I/O and copy-on-write reflinks whenever the filesystem supports them.
- Parallel directory traversal to saturate fast NVMe drives.
- Preserves sparse files cleanly without inflating disk usage.

[Docs](https://yrbane.github.io/cp/) · [Repository](https://github.com/yrbane/cp)

---

### ⌨️🖱️ multishiva

Share a single keyboard and mouse seamlessly across Linux, macOS, and Windows over your LAN.

- Move your cursor across screen edges to switch machines instantly.
- Cross-platform Rust implementation with low-latency local networking.
- Keeps multi-OS desks clutter-free without any hardware switch.

[Repository](https://github.com/yrbane/multishiva)

---

## Audio & Visuals

### 🌄 cor-ex-machina-horizon

A self-contained HTML music visualizer where every mountain ridge *is* the loudness curve of your track.

[<img src="https://yrbane.github.io/shots/cor-ex-machina-horizon.webp" alt="cor-ex-machina-horizon generative parallax landscape driven by audio loudness" width="100%">](https://yrbane.github.io/cor-ex-machina-horizon/)

- Four generative biomes: shoreline with reflections, mountain valley, bustling city, and ocean floor.
- Day/night cycles, shifting weather, and 45 ambient visitors from whales to trams and UFOs.
- Drop your own audio tracks into the playlist to watch fresh ridges rise and cache automatically.
- Custom transport bar built with `potard` inside one zero-dependency HTML file.

[Live demo](https://yrbane.github.io/cor-ex-machina-horizon/) · [Repository](https://github.com/yrbane/cor-ex-machina-horizon) · [Release v1.9.3](https://github.com/yrbane/cor-ex-machina-horizon/releases/tag/v1.9.3)

---

### 〰️ Oscillo

A real-time stereo audio oscilloscope in Rust inspired by the Mordax DATA Eurorack module.

[<img src="https://yrbane.github.io/shots/oscillo.webp" alt="Oscillo displaying real-time stereo audio waveforms at 60 FPS" width="100%">](https://github.com/yrbane/oscillo)

- Cross-platform audio capture (WASAPI, CoreAudio, ALSA) rendered at 60 FPS with `egui`.
- Lock-free ring buffer between audio and UI with zero allocations on the audio thread.
- Overlay, Split, and XY (Lissajous) modes with scope-grade level, edge, and single-shot triggers.
- Per-channel gain and offset with persistent settings.

[Repository](https://github.com/yrbane/oscillo) · [Latest release](https://github.com/yrbane/oscillo/releases/latest)

---

### 🥁🪟 make it drum.exe

Drop any sound — a door slam, a voice, a pan — and carve a 20-pad drum kit out of it in your browser.

[<img src="https://yrbane.github.io/shots/makeitdrum.webp" alt="make it drum.exe Windows XP styled interface with 20 procedural percussion pads" width="100%">](https://yrbane.github.io/makeItDrum/)

- Created with [Saiya Geez](https://beacons.ai/saiyageez) as a single zero-dependency HTML file.
- Procedural Web Audio engine (folding, saturation, comb, phasing, bitcrush, reverb) generates variations per click.
- Play from your keyboard or MIDI pads (notes 36–55) and sequence 20 × 16 patterns with MIDI clock out.
- Save kits locally, export `.kit.zip`, Ableton Drum Racks (`.adg`), SFZ, or push straight into Live.

[Live demo](https://yrbane.github.io/makeItDrum/) · [Repository](https://github.com/yrbane/makeItDrum) · [Latest release](https://github.com/yrbane/makeItDrum/releases/latest)

---

### 🥁🎹 make it drum — kit player

The VST3, CLAP, and AU instrument plugin that plays exported `make it drum` kits in your DAW.

[<img src="https://yrbane.github.io/shots/makeitdrum-plugin.webp" alt="make it drum kit player plugin showing the kit selector and 20 percussion slots" width="100%">](https://github.com/yrbane/makeItDrum-plugin)

- Drop `.kit.zip` archives into `~/Documents/makeitdrum/kits/` and trigger all 20 pads on GM notes 36–55.
- Hot-swap kits from a dropdown with the active kit embedded straight inside your DAW preset.
- 20 one-shot voices built in Rust + `nih-plug` with zero audio-thread allocations.
- Builds for Linux, Windows, and macOS universal (including Audio Unit for Logic Pro and GarageBand).

[Repository](https://github.com/yrbane/makeItDrum-plugin) · [Latest release](https://github.com/yrbane/makeItDrum-plugin/releases/latest)

---

### 🎛️ youtubator

A full DJ mixer in the browser whose decks load YouTube videos or local audio files.

[<img src="https://yrbane.github.io/shots/youtubator.webp" alt="youtubator browser DJ mixer with dual decks, waveforms, EQ knobs, and automix panel" width="100%">](https://yrbane.github.io/youtubator/)

- Customizable automix with harmonic mixing, bass swap, and selectable fade curves.
- Auto beatmatch, 3-band EQ, beat-locked loops, and live scrolling waveforms.
- Supports hardware MIDI controllers and installs as a standalone PWA.

[Live demo](https://yrbane.github.io/youtubator/) · [Repository](https://github.com/yrbane/youtubator)

---

### 📺 WebGlitch

A browser extension that bends and glitches live web pages with audio input or a MIDI controller.

[<img src="https://yrbane.github.io/shots/webglitch.webp" alt="WebGlitch extension panel mapping audio levels and MIDI CC to live CSS glitch effects" width="100%">](https://github.com/yrbane/WebGlitch)

- Maps real-time audio energy and MIDI CC messages straight to CSS variables.
- One-click MIDI CC learn and reusable effect snippets.
- Saves per-site glitch presets so your favorite visuals are ready on reload.

[Repository](https://github.com/yrbane/WebGlitch) · [Latest release](https://github.com/yrbane/WebGlitch/releases/latest)

---

### 🎚️ potard

Ableton and Traktor-inspired audio controls packaged as zero-dependency Web Components.

[<img src="https://yrbane.github.io/shots/potard.webp" alt="potard interactive demo showing rotary knobs, faders, crossfader, and mix sliders" width="100%">](https://yrbane.github.io/potard/)

- Rotary knobs, vertical and horizontal faders, arrow sliders, and crossfaders.
- Constant-sum mix groups ideal for splitting budgets, wet/dry balances, or skill points.
- Framework-agnostic custom elements with zero external dependencies.

[Interactive docs](https://yrbane.github.io/potard/) · [Repository](https://github.com/yrbane/potard) · [Release v0.3.0](https://github.com/yrbane/potard/releases/tag/v0.3.0)

---

### ᛚ tuner

A chromatic browser tuner built for analog synths, completely local and zero-dependency.

[<img src="https://yrbane.github.io/shots/tuner.webp" alt="tuner showing note LA1 at +1 cent in bright green with needle and VU meter" width="100%">](https://tuner.nethttp.net)

- Mic autocorrelation renders a giant note readout, cents offset, needle, and unambiguous color cues.
- Median and hysteresis filtering eliminates jitter on raw oscillator waveforms.
- Sensitivity knob and VU meter powered by `potard`; no audio ever leaves your browser.

[Tune now](https://tuner.nethttp.net) · [Repository](https://github.com/yrbane/tuner)

---

### 🔺 geo3d

Generative 3D wireframe polyhedra floating in your browser with zero dependencies.

[<img src="https://yrbane.github.io/shots/geo3d.webp" alt="geo3d rendering a glowing wireframe polyhedron" width="100%">](https://yrbane.github.io/geo3d/)

- Seven classic polyhedra rendered across eight curated color palettes.
- Random mode and URL parameters to share or bookmark specific combinations.
- Pure vanilla JavaScript and Canvas with zero external libraries.

[Live demo](https://yrbane.github.io/geo3d/) · [Repository](https://github.com/yrbane/geo3d)

---

## Web & Utilities

### ♟️ Matora

Learn to play chess on a WebGL board: a ten-chapter course, a built-in opponent, then 78 lines you can replay move by move.

[<img src="https://yrbane.github.io/shots/matora.webp" alt="Matora showing a 3D chessboard on the smothered mate next to the checkmate library" width="100%">](https://yrbane.github.io/matora/)

- Ten chapters from naming a square to basic endgames, with capture drills and puzzles you solve on the board.
- Play against an opponent computed in your browser: three levels, take-backs and arrow hints.
- Library of 78 openings, traps, mates, tactics, and endgames in French, English, Spanish, and German.

[Website](https://yrbane.github.io/matora/) · [Launch the app](https://yrbane.github.io/matora/app/) · [Repository](https://github.com/yrbane/matora) · [Release v1.0.2](https://github.com/yrbane/matora/releases/tag/v1.0.2)

---

### 🧩 Cubora

Learn to solve the Rubik's Cube on a WebGL cube: a guided course, then 138 algorithms you can replay move by move.

[<img src="https://yrbane.github.io/shots/cubora.webp" alt="Cubora showing a 3D cube next to the PLL algorithm library with the T permutation loaded" width="100%">](https://yrbane.github.io/cubora/)

- Ten-chapter beginner course ending with a guided solve of your own scramble.
- Beginner, F2L, OLL, PLL, and pattern algorithms you can step through move by move on the 3D cube.
- Drag a sticker to turn a face; French, English, Spanish and German; no account, no tracking.

[Website](https://yrbane.github.io/cubora/) · [Launch the app](https://yrbane.github.io/cubora/app/) · [Repository](https://github.com/yrbane/cubora) · [Release v1.2.0](https://github.com/yrbane/cubora/releases/tag/v1.2.0)

---

### 📰 Veilleur

A free, algorithm-free news aggregator combining RSS feeds and scraped web pages in one clean stream.

[<img src="https://yrbane.github.io/shots/veilleur.webp" alt="Veilleur news feed displaying sections, trending topics, keyword tags, star ratings, and favorites" width="100%">](https://news.nethttp.net)

- Paste any site URL to auto-discover its feed, plus Open Graph thumbnails cached locally.
- Automatic five-keyword extraction, trending topics, full-text search with highlights, and JSON/CSV export.
- In-place reader, read-it-later queue, 1–5 star ratings, favorites, and community reading streaks.
- Offline-capable PWA with Web Push alerts, morning email digests, 2FA, and an admin dashboard.

[Live site](https://news.nethttp.net)

---

### 📝 micro-blog-static

A self-hosted static blog generator backed by SQLite and a lightweight PHP admin interface.

[<img src="https://yrbane.github.io/shots/micro-blog-static.webp" alt="micro-blog-static live blog showing articles, search, and custom article styling" width="100%">](https://nethttp.net)

- Weighted inverted-index full-text search, date archives, breadcrumbs, and outgoing webmentions.
- Responsive WebP/LQIP media pipeline and bespoke per-article themes.
- Scheduled publishing, TOTP 2FA, encrypted backups, and a hardened Content Security Policy.

[Live demo](https://nethttp.net)

---

### 🐱 minoupix

One name, one cat, forever — a deterministic Rust pixel-art cat generator and 210-cat genesis gallery.

[<img src="https://yrbane.github.io/shots/minoupix.webp" alt="minoupix.com genesis home page displaying a grid of 210 animated pixel-art cats" width="100%">](https://minoupix.com)

- Hashes any name into a seed selecting from 29 coats, 12 moods, 36 accessories, and rarity ornaments.
- Animated GIFs with blinking winks, jingling bells, twinkling stars, beating hearts, and crawling snails.
- 210-cat genesis collection on Base with IPFS metadata and individual pages in 11 languages.

[Live site](https://minoupix.com)

---

### 👁️ okulist

Offline-first visual self-screening in your browser with credit-card calibration and webcam distance tracking.

[<img src="https://yrbane.github.io/shots/okulist.webp" alt="okulist showing red and green duochrome screening bars above the calibration screen" width="100%">](https://yrbane.github.io/okulist/)

- 14 indicative screenings: Landolt acuity, duochrome, astigmatism, contrast, color, and Amsler grid.
- Screen scale calibration via credit-card reference plus measured gamma for accurate Weber contrast.
- Optional local FaceMesh webcam distance tracking and session history with trend charts.
- Suggests matching macOS accessibility settings in one single-file vanilla JS PWA.

[Live demo](https://yrbane.github.io/okulist/) · [Repository](https://github.com/yrbane/okulist)

---

### 🎵 music-sorter

An automatic Rust music library organizer that tags, deduplicates, and re-sorts collections safely.

[<img src="https://yrbane.github.io/shots/music-sorter.webp" alt="music-sorter terminal output organizing albums with MusicBrainz and AcoustID tags" width="100%">](https://github.com/yrbane/music-sorter/releases/latest)

- Matches tracks via MusicBrainz, AcoustID, and Discogs with compilation detection and tag sanitizing.
- Acoustic deduplication keeps the highest-quality file and quarantines uncertain items in `_review`.
- Fully reversible rollback, safe in-place re-sorting, and SQLite caching for fast re-runs.

[Repository](https://github.com/yrbane/music-sorter) · [Release v0.7.0](https://github.com/yrbane/music-sorter/releases/latest)

---

### 📸 photo-sort

A fast Rust EXIF photo organizer with deduplication, tagging, and a built-in web gallery.

[<img src="https://yrbane.github.io/shots/photo-sort.webp" alt="photo-sort documentation showing EXIF sorting and web gallery features" width="100%">](https://yrbane.github.io/photo-sort/)

- Sorts photo libraries automatically by EXIF capture date and metadata.
- Eliminates exact duplicates using fast BLAKE3 hashing.
- Serves a browsable local web gallery with tag management and a REST API.

[Docs](https://yrbane.github.io/photo-sort/) · [Repository](https://github.com/yrbane/photo-sort)

---

### 🌘 lunar-aurora

A native-first CSS framework with 30 themes, OKLCH colors, embedded fonts, and zero Node dependencies.

[<img src="https://yrbane.github.io/shots/lunar-aurora.webp" alt="lunar-aurora showcase displaying OKLCH themes and native CSS components" width="100%">](https://yrbane.github.io/lunar-aurora/)

- Built around modern native CSS: OKLCH palettes, `light-dark()`, and CSS nesting.
- Ships 30 light and dark themes with AA text contrast and self-contained embedded fonts.
- Compiled by a dependency-free Rust builder that also generates its documentation site.

[Live demo](https://yrbane.github.io/lunar-aurora/) · [Docs](https://yrbane.github.io/lunar-aurora/docs/) · [Repository](https://github.com/yrbane/lunar-aurora) · [Release v2.8.0](https://github.com/yrbane/lunar-aurora/releases/tag/v2.8.0)

---

### 🧱 boilerplate

A zero-dependency static site starter that ships accessible, fast, and tracker-free out of the box.

[<img src="https://yrbane.github.io/shots/boilerplate.webp" alt="boilerplate starter template showing clean light and dark layout" width="100%">](https://github.com/yrbane/boilerplate)

- Flash-free light and dark themes powered by `lunar-aurora`.
- Pre-wired legal pages, offline fallback page, and a strict Content Security Policy.
- Enforces page weight budgets and AA contrast with zero third-party scripts or trackers.

[Repository](https://github.com/yrbane/boilerplate) · [Release v0.6.1](https://github.com/yrbane/boilerplate/releases/tag/v0.6.1)

---

### 🔮 mystical-runic

Ancient symbols for modern web magic — a runic template engine written in Rust.

- Renders templates using a custom runic syntax with fast Rust parsing.
- Lightweight, playful engine designed for creative web projects.
- Most starred repository on this profile.

[Repository](https://github.com/yrbane/mystical-runic)

---

<div align="center">

<img src="https://github-readme-streak-stats.herokuapp.com?user=yrbane&theme=tokyonight&hide_border=true&background=0A1628&ring=DC5C3B&fire=DC5C3B&currStreakLabel=6BDBDB&sideLabels=6BDBDB&dates=64748B&currStreakNum=E2E8F0&sideNums=E2E8F0" width="500" alt="GitHub contribution streak stats" />

<br><br>

<sub>

[Silex](https://silex-forge.github.io/) · [Miaou](https://github.com/yrbane/miaou) · [rustty](https://github.com/yrbane/rustty) · [ortho](https://github.com/yrbane/claude-ortho) · [micro-blog-static](https://nethttp.net) · [SysWall](https://github.com/yrbane/SysWall) · [youtubator](https://yrbane.github.io/youtubator/) · [Veilleur](https://news.nethttp.net) · [music-sorter](https://github.com/yrbane/music-sorter) · [debian13-admin](https://yrbane.github.io/debian13-admin/) · [geo3d](https://yrbane.github.io/geo3d/) · [All repos](https://github.com/yrbane?tab=repositories)

</sub>

</div>
