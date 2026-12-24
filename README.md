<div align="center">

<br>

### Hey, I'm Seb

**Systems engineer & open source developer**

I build tools that harden servers, replace core utilities, and make the web more secure. blablabla

<br>

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css3&logoColor=white)

<br>

</div>

---

### Featured projects

<sub>🕹️ Everything with a screenshot is a **live demo** — click the pictures!</sub>

<table>
<tr>
<td colspan="2" valign="top">

**[Miaou](https://github.com/yrbane/miaou)** 🐱🔐
Peer-to-peer, **post-quantum** instant messaging with no central server. Every conversation starts with a **PQXDH** handshake (X25519 + ML-KEM-768, Ed25519-signed) and then runs on a **Double Ratchet** — forward secrecy, zeroized keys, sessions and prekeys persisted in a **SQLCipher** keystore. Traffic rides the encrypted **Yggdrasil** mesh (QUIC + TLS), a **Kademlia DHT** publishes profiles and key bundles, blind relays and **Reed-Solomon** erasure coding keep messages alive while the recipient is offline 😴. Two clients on one 19-crate core that talk to each other end-to-end encrypted: a WeeChat-style **TUI** and a **Tauri v2 + Svelte 5** desktop app with replies, reactions, edits, image sharing, groups and a built-in terminal. Strict TDD, 790+ tests including an end-to-end run on a simulated network, zero clippy warnings 🦀. **[Releases](https://github.com/yrbane/miaou/releases)**

[<img src="https://yrbane.github.io/shots/miaou.webp" alt="Miaou desktop client — conversation list, end-to-end encrypted bubbles, a shared image, a quoted reply and the E2EE badge" width="100%">](https://github.com/yrbane/miaou)

`rust` `pqxdh` `double-ratchet` `ml-kem` `yggdrasil` `tauri` `svelte` `tdd`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[rustty](https://github.com/yrbane/rustty)** 🦀🖥️
A GPU terminal emulator in Rust, inspired by kitty — but with the things I always wanted: tabs with a **real ✕ close button** (hover and all), horizontal/vertical **splits** that open right in your current directory, background **opacity**, and a plain **TOML** config. Five pure crates so far, built strictly TDD: VT emulation with scrollback (`vte`), tab/split layout tree (proptest invariants), config, pty (`portable-pty`) and a **wgpu** renderer — fonts via `fontdb` + `swash`, procedural box-drawing & powerline glyphs, glyph atlas, and **pixel-exact golden images rendered off-screen in CI on Linux (lavapipe), macOS and Windows**. The window is here too: tabs you can rename and color (or let it pick random vivid colors), draggable split bars with **live text reflow**, per-pane font zoom (ctrl+wheel), hot-reloaded config with remappable shortcuts, **right-click menus** on the terminal, tabs and pane headers, **Terminator-style drag and drop** 🖱️ (each pane of a split tab gets a header in its split's color — grab it and drop the pane anywhere, even in another tab; reorder tabs with the mouse, pick tab colors from a swatch 🎨), **images right in the terminal** 🖼️ (kitty graphics protocol — `rustty img photo.jpg` or `rustty img https://…`, PNG/JPEG/GIF/WebP, scrolling with the text), **spell-check tooltips** ✍️ (hover a word that a program underlined — say, the **[ortho](https://github.com/yrbane/claude-ortho)** mod that red/blue-underlines typos and grammar slips right in Claude Code's prompt — and a little GPU-drawn popup asks a local LanguageTool for suggestions; click one and the mod fixes the word in your draft), a **home-made title bar** 🪟 (Material icons, double-click the title to rename the window, a color swatch for the bar whose “Default” entry writes it to the TOML without touching the rest of the file, a settings button that opens the config in your editor and a folder button that opens the cwd), **clickable hyperlinks** 🔗 (OSC 8 from `ls --hyperlink`, `gcc` and friends: hover and the whole link underlines, even across a wrapped line, a tooltip shows the target after 400 ms, ctrl+click — or plain click, your TOML's call — opens it in your browser; shift on top when vim owns the mouse, and only the URL schemes you allow), a **readable-text floor** 🔆 (`minimum_contrast`: the dim grey lines Claude Code loves are lifted to a real WCAG contrast ratio, translucency over a white page accounted for), **A− / A+ buttons** in the title bar for the active pane's font, **blurred confirmation modals** ✨ (close a pane, tab or window while a program still runs and the whole window blurs and darkens behind a crisp box with Cancel / Close — Enter, Escape or a click), and a crab icon everywhere — all of it **measured and tuned** ⚡ (LTO build a third smaller, parsing ~2× faster, live reflow of a 10 000-line history 4× faster, zero GPU objects created per frame, no function over 100 lines — the numbers live in `docs/perf.md`). `cargo install` and go. 890+ tests. **[Releases](https://github.com/yrbane/rustty/releases)**

[<img src="https://yrbane.github.io/shots/rustty.webp" alt="rustty — the crab mascot next to a window composed off-screen by the renderer: home-made title bar with Material icons and traffic-light buttons, two tabs (one blue), two panes under their colored headers" width="100%">](https://github.com/yrbane/rustty)

`rust` `terminal` `wgpu` `gpu` `vt100` `tdd`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<img src="https://yrbane.github.io/logos/silex.svg" alt="" width="28" height="28" align="absmiddle"> **[Silex](https://github.com/silex-forge/silex)** 🪨⚡<br><sub>System</sub>
An operating system written from scratch in Rust — a **capability-based microkernel**, UEFI only, zero legacy layers — that **already boots to its desktop on a real machine**! On a commercial laptop (earlier key, one machine tested so far): graphical desktop in 800 × 600, **Matériel** hardware inventory, **Fichiers** file explorer in memory, **USB mouse**, and clean **power off**. In **0.47.0** under a VM (QEMU + OVMF), additionally: **`virtio-gpu` display** (MSI-X interrupts, double buffering, IOMMU-attached scanout, hardware cursor, live resizing, crash recovery back to the firmware screen), **persistent files and settings with encryption at rest activated from the desktop** on a dedicated NVMe test partition (`silex-essai`, plus read-only Linux ext4 inspection) — passphrase and one-time recovery key via Ardoise 0.21.6 and Jaspe 0.72.2, crash-safe across all five activation steps, **Réglages › Sécurité** to change the passphrase, renew the recovery key or lock the volume on demand (with exponential backoff after wrong attempts, `reglagesd` forgetting loaded settings and `reseau` dropping stored Wi-Fi passphrases on lock, and non-eliminable secret wiping across the desktop and `ardoised`'s heap), **per-client quotas**, **per-service private folders** enforced by kernel-tagged endpoints, and **startup volume diagnostics** distinguishing absent, refused (with kernel-log reason), locked or mute partitions with a banner on refusal/lock, **confirmed power off**, **exact PCI class and per-chip isolation** per driver, **`boot-entry:`** scoped boot-image access (no service holds the whole boot image anymore), **shutdown deadlines** (`call_until` so a wedged driver cannot block power off), **Fichiers** with copy/cut/paste and navigation history, **Réglages** (all 14 categories) and its **Réseau** panel, **Moniteur** wired to live kernel metrics (`stats`: per-core CPU, memory, interrupts, IPC, live process list), **Terminal** connected read-only to the kernel log (`log-read`), **Notes** saving atomically and warning before losing modified text, networking over `virtio-net` (DHCP, DNS, TCP, **HTTPS/TLS 1.3** probe with **strict CRL revocation** verified on the test image — any refused, missing or foreign CRL fails configuration before opening a connection, future-dated lists are rejected, and `reseau` caps loaded CRLs at 128 KiB to stay inside its 4 MiB heap; the shipped image carries no HTTPS client yet — idle CPU cost measured under KVM, and automatic driver-crash port recovery proven on the host) and **WPA2 Wi-Fi** tested with a real card passed through to QEMU on an earlier build (plus a second Wi-Fi driver service that stops cleanly when its card is absent; its firmware is not shipped in the image), **IOMMU DMA isolation**, **Galet 0.11.0** (301 KB, all four audit batches closed, native resolution up to 3,840 × 2,400 without dropping below the firmware mode, dressed menu, errors explained in French), a verified **`dependances.toml`** manifest with atomic test-key staging, and **Pyrite 0.20.1** building a byte-for-byte reproducible, codegen-checked Basalte kernel inside Silex that boots on 4 cores. Honest limits: nothing newer (disk, persistent files and settings, encryption at rest, `virtio-gpu`, network, HTTPS/CRL, direct Wi-Fi on real hardware, Terminal, Moniteur, Pyrite, Galet 0.11.0) has run directly on real hardware yet; locking the volume is not a screen lock (already-open windows stay visible) and secret wiping is not proven under QEMU or real hardware; no shell or PTY yet (Terminal shows the kernel log read-only), no out-of-process desktop apps yet, public CRLs not downloaded, network driver recovery proven on the host only, no ready-to-install binary, and the screen stayed at 800 × 600 on the tested machine. Assembled from twelve stones — see below and the **[project site](https://silex-forge.github.io/)**.

[<img src="https://yrbane.github.io/shots/silex.webp" alt="Silex — QEMU VM captures of the desktop: Réglages (Réseau panel, connected over virtio-net) on the left, Terminal on the right (earlier echo session)" width="100%">](https://silex-forge.github.io/)

Latest release: [v0.47.0](https://github.com/silex-forge/silex/releases/tag/v0.47.0) · **[Project site](https://silex-forge.github.io/)**

`rust` `os` `microkernel` `uefi` `no_std` `tdd`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 🪨 Silex and its stones
Silex is split into projects named after stones, each with its own repository, test bench and changelog: **Basalte** (kernel), **Galet** (boot loader), **Quartz** (drivers), **Jaspe** (graphics toolkit), **Ardoise** (file system), **Géode** (app directory), **Pyrite** (compiler), **Obsidienne** (password vault), **Onyx** (shared cryptography), **Tourmaline** (network) and **Grès** (shared building blocks), all gathered in the [silex-forge](https://github.com/silex-forge) organisation and presented on [silex-forge.github.io](https://silex-forge.github.io/). Twelve stones in all, each with its own test bench and changelog.

[<img src="https://yrbane.github.io/shots/silex-pierres.webp" alt="Silex and its stones: Silex 0.47.0 assembles Basalte (kernel), Galet (boot loader), Quartz (drivers), Jaspe (graphics toolkit), Ardoise (file system), Géode (app directory), Pyrite (compiler), Obsidienne (password vault), Onyx (shared cryptography), Tourmaline (network) and Grès (shared building blocks)" width="100%">](https://silex-forge.github.io/)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<img src="https://yrbane.github.io/logos/silex.svg" alt="" width="28" height="28" align="absmiddle"> **[silex-forge.github.io](https://silex-forge.github.io/)** 🌐<br><sub>Project site</sub>
The **official Silex website** (French and English): honest status separating real-hardware results from VM-only features, screenshots of the desktop and Galet 0.11.0, an honest **[Galet vs. GRUB](https://silex-forge.github.io/en/#galet-grub)** comparison table, the stones, architecture diagram, roadmap and direct release links. **[Live site](https://silex-forge.github.io/)**

[<img src="https://yrbane.github.io/shots/silex-site.webp" alt="silex-forge.github.io in dark theme — Silex 0.47.0 project overview, status and stones" width="100%">](https://silex-forge.github.io/)

`html` `css` `static-site` `fr-en`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<img src="https://yrbane.github.io/logos/basalte.svg" alt="" width="28" height="28" align="absmiddle"> **[Basalte](https://github.com/silex-forge/basalte)** 🌋<br><sub>Kernel</sub>
The **kernel** of Silex: a capability-based microkernel written from scratch in Rust (x86_64, UEFI). Memory, scheduling, messages and capabilities only — drivers, files and the desktop run in isolated processes supervised by `init`. In **0.33.0**: **multi-core SMP scheduling** across all booted cores (per-core queues, work stealing, cross-core TLB invalidation, **per-core interrupt routing** with generation-tagged interrupt gates), **IOMMU DMA isolation and interrupt remapping** (each device can only touch its own DMA memory, with domain page tables charged to the owning memory account and freed on last detach), on-demand DMA blocks and pinned pages, **256 KiB guarded kernel stacks per core** (plus 64 KiB guarded IST stacks, named stack-overflow panics, and in-place kernel init independent of compiler frame sizes), **up to 32 capabilities per service**, **W^X enforcement** and an **ABI security audit with 4-core ABI fuzzing** (all audit findings closed), **call deadlines** (`call_until`, so a wedged driver cannot freeze callers or shutdown), read-only **`log-read`** (`log_read`) and **`stats`** (`stats_read` + `process_name` for per-core CPU, memory and process-list monitoring), **`boot-entry:`** read-only single-entry boot-image windows with exact byte length (plus shared read-only executable boot images projected without copying), shared wall-clock time, **SMBIOS tables** handed as a sealed read-only copy (`smbios` capability), service logging (`log`), **ACPI power off** (`power`, verified on a commercial laptop on an earlier build), GOP screen traces, host-independent relative benchmarks, and 121 QEMU scenarios. *Nothing newer than the earlier laptop build has run on real hardware.*

[<img src="https://yrbane.github.io/shots/basalte.webp" alt="Basalte — overview card of the v0.33.0 capability microkernel: Capacités & IOMMU, Multi-cœurs & IPC, Mesures & journal" width="100%">](https://github.com/silex-forge/basalte)

Latest release: [v0.33.0](https://github.com/silex-forge/basalte/releases/tag/v0.33.0)

`rust` `os` `microkernel` `capabilities` `uefi` `no_std`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<img src="https://yrbane.github.io/logos/galet.svg" alt="" width="28" height="28" align="absmiddle"> **[Galet](https://github.com/silex-forge/galet)** 🪨➡️<br><sub>Bootloader</sub>
A **301 KB UEFI x86_64 bootloader in Rust — zero C** — that replaces GRUB for booting Silex. Graphical boot menu drawn by Jaspe with Silex's logo, chain-loading (Windows, Linux…), loading Basalte and recovering the preserved kernel log to `\silex\dmesg.log`. In **0.11.0**: picks the panel's **native resolution** up to 3,840 × 2,400 across all GOP outputs (checking all EDID handles and ignoring interlaced modes) **without ever dropping below the firmware's mode** (and retries if a mode is refused), **dressed menu** showing screen mode, reason and key help, manual mode selection with the arrow keys, Escape safe mode, **loading errors explained in French**, full screen diagnostic report, verified SMBIOS entry point handed to the kernel, and **all four audit batches closed** (exact menu arena sizing, uncached screen window in kernel page tables, `CR4.PGE` TLB flush on kernel jump, EDK2-compatible `Boot####` path comparison, `kernel.elf` read once, allocation-free menu dressing, single-timer wait, split modules and 60 QEMU scenarios) — plus an honest **[Galet vs. GRUB](https://silex-forge.github.io/en/#galet-grub)** comparison table on the project site. *Real QEMU capture below; 0.11.0 has not yet been tested on real hardware.* Unsigned: Secure Boot must be turned off.

[<img src="https://yrbane.github.io/shots/galet.webp" alt="Galet — real QEMU VM capture (2,560 × 1,600) of the dressed boot menu: Silex — démarrage panel with Silex, its logo and Silex — diagnostic, screen mode and key help below" width="100%">](https://github.com/silex-forge/galet)

Latest release: [v0.11.0](https://github.com/silex-forge/galet/releases/tag/v0.11.0) · **[Galet vs. GRUB](https://silex-forge.github.io/en/#galet-grub)**

`rust` `uefi` `bootloader` `no_std`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<img src="https://yrbane.github.io/logos/quartz.svg" alt="" width="28" height="28" align="absmiddle"> **[Quartz](https://github.com/silex-forge/quartz)** 🔮<br><sub>Drivers</sub>
The **user-space drivers** of Silex: one confined process per driver, pure logic with zero third-party dependencies. In **0.39.1**: device manager (`quartz-devmgr`) holding the hardware roots alone and granting **exact PCI class and per-chip rights** (`chip_rights` table read via `boot-entry:`) per driver so wired and Wi-Fi drivers can never claim each other's card, **bounded inter-service call deadlines** (`call_until`), hardware inventory (`quartz-inventory`) holding **no hardware capabilities** (querying `quartz-devmgr` via a dedicated list right), **PS/2** and **USB xHCI** drivers (keyboard and mouse — two xHCI controllers and a working USB mouse verified on a commercial laptop on an earlier build; xHCI now stops and resets its controllers before exiting), plus under QEMU only: an **NVMe** driver (`quartz-nvmed`) behind separate read-only (`quartz-diskd`) and test-partition write (`quartz-partd`) relays, a **`virtio-net`** network driver (`quartz-netd`), a **shared 802.11 station crate** (`quartz-80211`), a **WPA2 Wi-Fi** driver (tested with a real card passed through to QEMU on an earlier build, with clean radio shutdown before power off and reading only its firmware entry via **`boot-entry:`**), a **second Wi-Fi driver** (milestone J3: hostile `.ucode` firmware and PNVM parsing, v2 DMA boot context with exact DMA arena sizing, loading firmware up to `ALIVE`, handing over the SKU's PNVM, reading NVM, bands, chains and MAC address, acknowledging the reset handshake and returning the card — verified against a simulated card on the host and on a real card passed through to QEMU via Quartz's VFIO bench, and exiting cleanly with code 0 when no card is present), **IOMMU-confined DMA** per device, a **`virtio-gpu` 2D display driver** (`quartz-gpud`) on **MSI-X interrupts** (idle without polling) with **double buffering**, IOMMU-attached scanout, hardware cursor, live resolution changes, and **crash recovery** (falling back to the firmware screen if the driver dies and seamlessly resuming after `init` restarts it), and 725 mutation tests sharded across five CI slices. Honest limits: NVMe, `virtio-net`, `virtio-gpu`, IOMMU and `boot-entry:` firmware windows have only run under QEMU; Wi-Fi drivers have only run with real cards passed through to QEMU, not directly on real hardware booted into Silex (and the second Wi-Fi driver stops after firmware initialization and NVM/MAC readout — no scanning, radio transmission or association yet); no real GPU driver, no USB hubs, no touchpad.

Latest release: [v0.39.1](https://github.com/silex-forge/quartz/releases/tag/v0.39.1)

`rust` `drivers` `virtio-gpu` `wifi` `nvme` `virtio-net` `usb-xhci` `iommu` `no_std` `miri`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<img src="https://yrbane.github.io/logos/jaspe.svg" alt="" width="28" height="28" align="absmiddle"> **[Jaspe](https://github.com/silex-forge/jaspe)** 💎<br><sub>Interface</sub>
The **graphics toolkit** of Silex, rendered on the **CPU**, and its design system (“cut stone”): `no_std` crates, zero third-party dependencies, and `forbid(unsafe_code)` everywhere except three documented volatile-wipe blocks in `jaspe-wipe`. In **0.72.2**, Jaspe draws the **complete Silex desktop**: full-screen launcher, Alt-Tab, integer scaling (×1/×2/×3), keyboard-only window management, **shared clipboard** across Fichiers, Notes, Réglages and Terminal (never copying from masked fields), **`jaspe-gpu`** display output driver interface (`virtio-gpu` presentation, hardware cursor, live resize and fallback to the firmware framebuffer on driver crash), **Fichiers** explorer (`F2` renames, **copy/cut/paste** with rollback on error, Back/Forward history, `Ctrl+H` hidden files, distinct quota, read-only, locked-volume and `NoEntropy` errors), **Matériel** inventory (named PCI functions), **Notes** opening and saving files and asking before losing modified text, **Terminal** built on **`jaspe-vt`** (`no_std`, zero-`unsafe`, zero-dependency VT/xterm emulator derived from `rustty-vt`, with JetBrains Mono, 2,000-line scrollback, selection and copy/paste — wired into Silex 0.47.0 as a read-only kernel-log view, no PTY or shell yet), **Moniteur** system monitor built on **`jaspe-charts`** (CPU total and per-core, stacked memory, network, disk, interrupts and IPC charts, sortable process list with sparklines and quota bars, 60 s / 5 min / 1 h histories, accessible 8-color data palette, non-overlapping labels and value badges, full keyboard and mouse navigation, wired into Silex 0.47.0 via `MetricsSource`), **system-signed Unlock, Security and Power-off confirmation dialogs** (non-blocking `Keys::start`/`poll` with 60 s deadline, passphrase and recovery-key entry, `FilesError::Locked`, `ClientRequest::PowerOff` restricted to system surfaces, and **non-eliminable secret wiping** via `jaspe-wipe` — fixed-capacity secret fields that never reallocate, shaped layouts and shown secret text wiped on type/remove/drop, and window buffers zeroed on close or resize), plus **Réglages** with all **14 categories** (including **Sécurité** to change the passphrase, renew the recovery key or lock the volume), live search, a schema-validated settings store (`jaspe-reglages`, reloading on volume unlock without overwriting the file with defaults and applying theme, accent, scale and keyboard layout immediately), a network panel (`jaspe-reseau`) with masked secret fields, and the out-of-process display protocol **`jaspe-wire`** (Réglages, the network and security panels, Unlock, Power-off confirmation, `jaspe-gpu`, Terminal and Moniteur are wired into Silex 0.47.0 under QEMU; `jaspe-wire` is tested on the host and not yet wired into Silex 0.47.0; transient shaping buffers, glyph/kerning caches, window-switcher previews and the platform framebuffer are not wiped, and none of the wiping or desktop features have been proven on real hardware). Visual effects (transparency, blur) wait for the future GPU renderer. *The image below is a real QEMU VM capture of Jaspe rendering Silex's desktop, no longer a mockup.*

[<img src="https://yrbane.github.io/shots/jaspe.webp" alt="Jaspe — real QEMU VM capture of Fichiers (silex-essai persistent partition, essai.txt selected) over À propos on the Silex desktop" width="100%">](https://github.com/silex-forge/jaspe)

Latest release: [v0.72.2](https://github.com/silex-forge/jaspe/releases/tag/v0.72.2)

`rust` `gui` `desktop` `cpu-rendering` `no_std`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<img src="https://yrbane.github.io/logos/ardoise.svg" alt="" width="28" height="28" align="absmiddle"> **[Ardoise](https://github.com/silex-forge/ardoise)** 🪧<br><sub>Files</sub>
The **file system** of Silex: copy-on-write tree, CRC32C in every parent pointer, every image treated as hostile. In **0.21.6** (under QEMU only, wired into Silex 0.47.0): isolated `ardoised` service (`SFS1` protocol) mounting or formatting the dedicated **`silex-essai` NVMe test partition** through Quartz's write relay (falling back to an 8 MiB in-memory volume when absent), **encryption at rest** using **Onyx 0.17.0** — per-domain XChaCha20-Poly1305 sealed contents and **encrypted directory entry names** covering both private folders and `home`, Argon2id (64 MiB, heap peak measured, cleanly refused with `Limit` on out-of-memory without altering the volume) passphrase + HKDF recovery key, key rotation, lock/unlock, full-partition zeroing on activation with **crash-safe step-by-step activation and post-cut admission** (no client byte is ever written in the clear regardless of where a cut occurs, unverified clients get `Denied`, unlock re-admits clients before replying and relocks on fatal commit failure, `NoEntropy` is surfaced distinctly), **non-eliminable secret and heap wiping** (`ardoise_proto::wipe` wipes client secret buffers on every path, `WipeOnFree` wipes every freed heap block in `ardoised` at +7% measured under KVM, and locking destroys the keyring whose Onyx `Key32` keys zeroize on drop; stack copies, RNG state and kernel message pages remain unproven; sizes, entry counts, timestamps, 32-byte-rounded name lengths, same-directory name-hash equality and offline rollback remain known limits), **staged atomic writes** (`stage`/`install`/`abandon`), **server-side copy** (up to 1 MiB per call, quota-checked), **space/quota reporting**, **UTC creation and modification timestamps**, single-pass extent loading for large files, crash-safe **recursive directory removal** (`remove_tree`) and **directory version counters**, **read-only ext4** service (`ext4d`) reading an NVMe disk through Quartz's read-only relay, **subtree-confined derived handles**, **per-client private folders** enforced by kernel-tagged endpoint identity, **per-client byte and object quotas with reserved room** for private service domains so filling `home` cannot block network or settings from saving, and a verified **`dependances.toml`** manifest. No real disk has been read or written yet.

Latest release: [v0.21.6](https://github.com/silex-forge/ardoise/releases/tag/v0.21.6)

`rust` `filesystem` `copy-on-write` `ext4-ro` `no_std`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<img src="https://yrbane.github.io/logos/geode.svg" alt="" width="28" height="28" align="absmiddle"> **[Géode](https://github.com/silex-forge/geode)** 💠<br><sub>Applications</sub>
The **app directory** of Silex, so that installing an app is safe by construction — nothing runs unverified, nothing is granted unaccepted. Every file of a package is a “crystal” addressed by its hash (Merkle tree). Built so far (in **0.5.1**): the canonical format, the app card, the deterministic `.geode` package, a `geode check/pack/inspect` tool, home-made fuzzing, and **signatures with a chain of trust** — the client refuses each known attack on package repositories, one test per attack (Ed25519 only for now). Repository and client are still to do: Géode installs nothing yet. App store and system updates are planned, designed, not built.

Latest release: [v0.5.1](https://github.com/silex-forge/geode/releases/tag/v0.5.1)

`rust` `packages` `merkle` `fuzzing` `no_std`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<img src="https://yrbane.github.io/logos/pyrite.svg" alt="" width="28" height="28" align="absmiddle"> **[Pyrite](https://github.com/silex-forge/pyrite)** 🔥<br><sub>Compiler</sub>
The **Rust compiler** of Silex — so that Silex compiles Silex. In **0.20.1** (under QEMU only, never on real hardware): a working **`libc`-free Rust toolchain** targeting Silex — `std` ported to Silex, `rustc` with **Cranelift** (now with **shared stack frames** via MIR liveness coloring: −24% total stack frames on the Basalte kernel, −46% stack used on secondary cores), the **`wild`** linker, home-made `silex-as` assembler (16/32/64-bit, including Basalte's SMP trampoline), and **`sbuild`** (native `Cargo.toml`/`Cargo.lock` planner, capability-sandboxed `build.rs` scripts, Onyx SHA-256 fingerprints, quota-aware parallelism). Inside Silex under QEMU, **`sbuild` builds the entire Basalte kernel** (`basalte-kernel`, 25 units, linked by `wild` directly against `linker.ld`) **byte-for-byte identically to the host Cranelift build** (`repro`), passes **`check-codegen`** (zero writes to MMX/SSE/AVX/x87/`MXCSR`, zero red-zone accesses, and W^X ELF segment checks), **boots on 4 cores** under QEMU (thanks to Basalte's 256 KiB guarded per-core stacks; release kernels still use LLVM) and runs `init` to completion — as well as building and running kernel crate unit tests (`basalte-frame-alloc`, `basalte-cap`). Also includes a verified **`dependances.toml`** manifest, a non-blocking **multi-core allocator scaling check** (flagging Basalte's single-lock process heap on 4 cores), and a **resumable toolchain quality gate** (tested on throwaway repos, not yet run on a full toolchain gate). Full OS and toolchain self-hosting remain ahead.

Latest release: [v0.20.1](https://github.com/silex-forge/pyrite/releases/tag/v0.20.1)

`rust` `compiler` `cranelift` `wild` `sbuild` `no-libc`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<img src="https://yrbane.github.io/logos/obsidienne.svg" alt="" width="28" height="28" align="absmiddle"> **[Obsidienne](https://github.com/silex-forge/obsidienne)** 🖤<br><sub>Vault</sub>
The **password vault** of Silex: a service, `vaultd`, that **no application can read**. An app asks for a fill-in, the user picks the entry in a window drawn by the system, and only the chosen secret leaves, once, to the app or site it is bound to. In **0.2.12** (on the host): byte-specified format v1, switched to **Onyx 0.13.0**, locking that erases keys, inactivity auto-lock and ticket-gated settings. Nothing installs on Silex yet.

Latest release: [v0.2.12](https://github.com/silex-forge/obsidienne/releases/tag/v0.2.12)

`rust` `password-manager` `cryptography` `design`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<img src="https://yrbane.github.io/logos/onyx.svg" alt="" width="28" height="28" align="absmiddle"> **[Onyx](https://github.com/silex-forge/onyx)** 🔏<br><sub>Cryptography</sub>
The **shared cryptography layer** of Silex. Onyx is the stone seals were carved in: it seals, derives and verifies for the whole system. Authenticated encryption, key derivation, Argon2id, SHA-256 and strict Ed25519 signatures, behind an interface that rules out the classic blunders: a nonce is used only once (reusing it does not compile), domain separation is mandatory, keys erase themselves. In **0.17.0**: **TLS 1.3 primitives** (X25519, counted nonces, AES-GCM, ChaCha20-Poly1305, ECDSA/RSA verification), **`onyx-rustls`** (`no_std` + `alloc`, `forbid(unsafe_code)` `rustls` provider), **in-place detached AEAD** (`seal_detached` / `open_detached`, wiping the buffer on authentication failure) and a 2× faster stack wipe. **Rust only, not a line of C**, checked with `cargo tree`. Two independent reviews found flaws in it, all fixed (up to 0.13.0). And said plainly: **no published audit** — neither of Onyx nor of the crates it wraps at the versions it uses; an audit is required before any 1.0, it is not a production-ready library.

Latest release: [v0.17.0](https://github.com/silex-forge/onyx/releases/tag/v0.17.0)

`rust` `cryptography` `no-c` `no_std` `not-yet-audited`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<img src="https://yrbane.github.io/logos/tourmaline.svg" alt="" width="28" height="28" align="absmiddle"> **[Tourmaline](https://github.com/silex-forge/tourmaline)** 📡<br><sub>Network</sub>
The **network stack** of Silex: Ethernet and Wi-Fi interface manager, connection profiles, state machine, **WPA2-Personal**, IP layer (`smoltcp`: DHCPv4, DNS, TCP client) and **TLS 1.3** client (`tourmaline-tls`, `rustls` over `onyx-rustls`). All crates are `no_std` + `alloc` with zero `unsafe`; the `reseau` service lives in Silex and card drivers live in Quartz. In **0.9.1** (on the host, and under QEMU via `reseau` over `virtio-net` in Silex 0.47.0 for DHCP, DNS, TCP, HTTPS/TLS 1.3 and strict CRL revocation on the test image; public CRLs are not downloaded yet): **hardened CRL revocation** (`RevocationLists`, `client_config_with_revocation`) with explicit `RevocationPolicy` (`Strict` or `Lenient`, no default) where any refused, duplicate, overlapping or future-dated CRL fails configuration or the handshake before any application data crosses, typed refusal reasons, bounded inputs, fatal TLS alerts on refusal, and **counted-allocator heap measurements** for full CRL configuration and TLS sessions; WPA2-Personal verifies the MIC on received bytes and retains the replay counter only after a verified MIC. Never run directly on real hardware booted into Silex.

Latest release: [v0.9.1](https://github.com/silex-forge/tourmaline/releases/tag/v0.9.1)

`rust` `network` `tls-1.3` `wpa2` `no_std`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<img src="https://yrbane.github.io/logos/gres.svg" alt="" width="28" height="28" align="absmiddle"> **[Grès](https://github.com/silex-forge/gres)** 🧱<br><sub>Building blocks</sub>
The **shared building blocks** at the very bottom of Silex: one crate per topic, **zero third-party dependencies** and zero dependencies on any other Silex project, zero C, `no_std`, allocation-free by default and zero `unsafe` — every byte read (disk, wire, firmware) is treated as hostile. In **0.6.1** (on the host and bare `x86_64-unknown-none` target): provides `gres-crc32` (bitwise IEEE 802.3 CRC-32), `gres-gpt` (allocation-free GPT partition table reader, ~2.9 KiB of code), `gres-secu` (safe hostile-data parsing) and **`gres-pty`** (allocation-free, zero-`unsafe` user-space pseudo-terminal protocol, line discipline and capability-tagged client session model, with `rustc-dep-of-std` support alongside `gres-secu`), plus host-only — never shipped — `gres-essai` (deterministic hostile-data test helpers), the shared QEMU test bench `gres-banc`, **`gres-dependances`** (single `dependances.toml` manifest and CLI tool enforcing full-SHA git pins, SPDX license checks, and flagging duplicate revisions or duplicate selectors for the same revision in `Cargo.lock`), and the shared quality gate and mutation runner (`outils/porte.py`, `outils/mutants.py`, pre-fetching locked registry crates once before running mutants offline). Not yet run on real hardware.

Latest release: [v0.6.1](https://github.com/silex-forge/gres/releases/tag/v0.6.1)

`rust` `no_std` `gpt` `crc32` `pty` `miri`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[ortho](https://github.com/yrbane/claude-ortho)** ✍️🤖
A **Claude Code mod** that spell-checks what you type: as you write in the prompt box, typos get a **red** underline and grammar slips a **blue** one, courtesy of a **local LanguageTool** server the mod starts on demand — code, URLs, paths and identifiers are left alone, and nothing ever leaves your machine. The text sent to Claude is never changed. Inside **[rustty](https://github.com/yrbane/rustty)**, hover an underlined word and a GPU-drawn tooltip offers the corrections; **one click fixes the word** in your draft. Built TDD on the engine's testing kit (mocked clock and network). `/plugin install ortho --marketplace yrbane/claude-ortho` and you're set.

[<img src="https://yrbane.github.io/shots/ortho.webp" alt="ortho inside rustty: Claude Code's prompt with red (spelling) and blue (grammar) underlines, and the correction tooltip open over « poulle » offering poule, poulie, poulet" width="100%">](https://github.com/yrbane/claude-ortho)

`typescript` `claude-code` `mod` `languagetool` `tdd`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[cor-ex-machina-horizon](https://yrbane.github.io/cor-ex-machina-horizon/)** 🌄
A landscape that *is* the music — one self-contained HTML file. Every ridge is the loudness curve of the set at a different time scale, scrolling in true parallax; the sun and moon take turns, weather rolls through, and 45 kinds of things pass by (a banner plane, a whale, a UFO, a tram, an anglerfish…). Four scenes on one engine: a shoreline with rippling reflections, a mountain valley (green, desert, snow), a city (modern, old town, neon) with real crowds — ten car models, eight kinds of pedestrians, never two alike on screen — and the ocean floor (reef, kelp forest, abyss) teeming with fourteen kinds of fish and, once in a while, a whale as wide as the screen — biomes alternate, and the scene switches with every new track. Drop your own tracks in the playlist and the mountains rise as you listen, then get cached for next time. Transport bar built with [potard](https://github.com/yrbane/potard). 90 tests, TDD. **[Live demo](https://yrbane.github.io/cor-ex-machina-horizon/)** · **[v1.9.3](https://github.com/yrbane/cor-ex-machina-horizon/releases/tag/v1.9.3)**

[<img src="https://yrbane.github.io/shots/cor-ex-machina-horizon.webp" alt="cor-ex-machina-horizon screenshot" width="100%">](https://yrbane.github.io/cor-ex-machina-horizon/)

`javascript` `canvas` `web-audio` `generative` `music-visualizer`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[Veilleur](https://news.nethttp.net)** 📰
A free news aggregator — your sentinel of information. Paste a site address and the feed is **discovered automatically** (protocol too). RSS feeds and scraped HTML pages in **one feed, no algorithm**: five extracted keywords per article (no ML, no API), trending topics, sections, read/unread, read-it-later and an in-place reader, 1–5 star ratings, favorites, full-text search with highlighting, JSON/CSV export. Community: suggested sources, most-loved articles, opt-in leaderboard with levels, badges and reading streaks. **Web Push** after each sync, a morning e-mail digest, and it installs as a **PWA** that works offline. **Admin dashboard** inside the settings page: anonymous stats, 30-day charts, sortable account and source tables. Articles without a feed image get one from their page (Open Graph). Local image cache, 2FA, a session that stays open for weeks across tabs and survives parallel refreshes, self-updating client, password reset by e-mail link, 709 tests.

[<img src="https://yrbane.github.io/shots/veilleur.webp" alt="Veilleur screenshot — news feed styled with Lunar Aurora: sections, trending topics, keywords, filters, ratings and favorites" width="100%">](https://news.nethttp.net)

`typescript` `fastify` `rss` `bullmq` `web-components` `lunar-aurora` `pwa` `web-push` `tdd`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[micro-blog-static](https://nethttp.net)** 📝
Static blog generator with a PHP admin — full-text search (weighted inverted index), date archives, responsive WebP/LQIP media, scheduled publishing, TOTP 2FA, encrypted backups, outgoing webmentions, auto breadcrumbs, an AI assistant (Claude API) and a hardened CSP. Ships bespoke per-article themes (an interactive cost calculator included). TDD, PHPStan L5, CI + atomic deploy. **[Live demo](https://nethttp.net)**

[<img src="https://yrbane.github.io/shots/micro-blog-static.webp" alt="micro-blog-static screenshot" width="100%">](https://nethttp.net)

`php` `static-site-generator` `sqlite` `blog` `self-hosted`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[minoupix](https://minoupix.com)** 🐱
One name, one cat. Forever. — a Rust generator of kawaii pixel-art cat heads, 100% deterministic and offline: the name is hashed into a seed, the seed draws everything (29 coats, 12 moods, 36 accessories, rarity ornaments), and the same name always yields the exact same cat. GIFs are alive: blinking with a wink sparkle, jingling bell, twinkling stars, beating hearts, floating Zzz, a snail that actually crawls. Now an NFT collection — the **210-cat genesis** (from Bastet to Ziggy) lives on **Base**, metadata pinned on IPFS with verifiable on-chain freeze, and the whole genesis is browsable at **[minoupix.com](https://minoupix.com)** — every cat with its own page in 11 languages. 354 tests, TDD all the way. **[Live site](https://minoupix.com)**

[<img src="https://yrbane.github.io/shots/minoupix.webp" alt="minoupix.com — the genesis home page, a grid of 210 animated pixel-art cats" width="100%">](https://minoupix.com)

`rust` `pixel-art` `deterministic` `nft` `base` `ipfs`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[SysWall](https://github.com/yrbane/SysWall)** 🛡️
Application-level firewall for Linux — the Little Snitch experience, native and open source. Intercepts every new connection with **nftables + NFQUEUE**, attributes it to the owning process via **eBPF**, and prompts you to allow / block / snooze / make-a-rule from a **Tauri** desktop app. Live connection monitor, audit journal, learning mode, kill-switch with anti-lockout. Rust **hexagonal architecture** (domain/app/infra/daemon), gRPC over a `SO_PEERCRED`-hardened Unix socket, systemd-sandboxed unit. TDD, fuzzing + proptest, green CI, one-command install. **[Latest release](https://github.com/yrbane/SysWall/releases/latest)**

[<img src="https://yrbane.github.io/shots/syswall.webp" alt="SysWall screenshot" width="100%">](https://github.com/yrbane/SysWall)

`rust` `linux` `firewall` `nftables` `ebpf` `tauri`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[Oscillo](https://github.com/yrbane/oscillo)** 〰️
Real-time stereo audio oscilloscope in Rust — the **Mordax DATA** spirit on your desktop. Cross-platform capture with **cpal** (WASAPI / CoreAudio / ALSA), **egui** rendering at 60 FPS, and a **lock-free ring buffer** between the audio callback and the UI — zero allocation in the hot path. Overlay / Split / **XY (Lissajous)** display modes, scope-grade trigger (level, edge, single-shot), per-channel gain & offset, persistent settings. Feed it two oscillators, switch to XY, and *watch* a perfect fifth draw itself. MIT. **[Latest release](https://github.com/yrbane/oscillo/releases/latest)**

[<img src="https://yrbane.github.io/shots/oscillo.webp" alt="Oscillo screenshot — real-time stereo waveforms" width="100%">](https://github.com/yrbane/oscillo)

`rust` `audio` `dsp` `egui` `oscilloscope` `real-time`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[okulist](https://yrbane.github.io/okulist/)** 👁️
Visual self-screening in your browser — acuity (Landolt rings), duochrome, astigmatism, contrast sensitivity, near vision, color vision, Amsler grid, digital eye strain, 14 tests in all. Screen calibration via a credit card reference + measured gamma (proper Weber contrast, sub-pixel vernier rendering), optional webcam distance tracking (FaceMesh, 100% local, nothing leaves the browser), session history with acuity trend graphs. Wraps up with the macOS accessibility settings your results actually suggest. Clearly labeled indicative, not diagnostic. Offline-first PWA, single-file vanilla JS. **[Live demo](https://yrbane.github.io/okulist/)**

[<img src="https://yrbane.github.io/shots/okulist.webp" alt="okulist screenshot — red/green duochrome test bars above the calibration screen" width="100%">](https://yrbane.github.io/okulist/)

`javascript` `accessibility` `vision` `pwa` `canvas`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[make it drum.exe](https://yrbane.github.io/makeItDrum/)** 🥁🪟
A project by **[Masao « Saiya Geez »](https://beacons.ai/saiyageez)**. Drop **any sound** — a door slam, a voice, a pan — and get a **kit of 20 wildly different percussions**, carved out of your sample by a procedural Web Audio engine (folding, saturation, comb, phasing, bitcrush, reverb). Hover to hear, click for a new variation, **play it from your keyboard or any MIDI pad (notes 36–55)**, **program a 20 × 16 step pattern with MIDI out + clock**, **save kits in the browser and hot-swap them**, export a `.kit.zip` (20 `.wav` + `kit.json`) straight into the VST3 / CLAP plugin below, or an **Ableton Drum Rack (`.adg`) + SFZ** in one click, or **send it straight into Live** through a tiny local companion + Remote Script. One HTML file, zero dependency, Windows XP vibes. **[Live demo](https://yrbane.github.io/makeItDrum/)** · **[Latest release](https://github.com/yrbane/makeItDrum/releases/latest)**

[<img src="https://yrbane.github.io/shots/makeitdrum.webp" alt="make it drum screenshot" width="100%">](https://yrbane.github.io/makeItDrum/)

`javascript` `web-audio` `drum-machine` `sampler` `single-file`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[make it drum — kit player](https://github.com/yrbane/makeItDrum-plugin)** 🥁🎹
The **VST3 / CLAP / AU instrument** for make it drum kits. Export a kit from the page, drop the `.zip` in `~/Documents/makeitdrum/kits/`, and play its **20 percussions from any MIDI keyboard or pad** (GM notes 36–55). Hot-swap kits from a selectbox, kit embedded in the preset, 20 one-shot voices, zero allocation on the audio thread. Rust + nih-plug, builds for Linux, Windows (Live under Wine included) and macOS universal, with an Audio Unit for Logic Pro and GarageBand. **[Latest release](https://github.com/yrbane/makeItDrum-plugin/releases/latest)**

[<img src="https://yrbane.github.io/shots/makeitdrum-plugin.webp" alt="make it drum kit player screenshot" width="100%">](https://github.com/yrbane/makeItDrum-plugin)

`rust` `vst3` `clap` `au` `nih-plug` `midi` `sampler`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[youtubator](https://yrbane.github.io/youtubator/)** 🎛️
DJ mixer in the browser — decks are YouTube players **or local files**. Customizable **automix** (harmonic mixing, bass swap, fade curves), auto beatmatch, 3-band EQ, beat-locked loops, waveforms, MIDI, PWA. **[Live demo](https://yrbane.github.io/youtubator/)**

[<img src="https://yrbane.github.io/shots/youtubator.webp" alt="youtubator screenshot" width="100%">](https://yrbane.github.io/youtubator/)

`typescript` `web-audio` `dj` `beatmatch` `svelte`

</td>
<td width="50%" valign="top">

**[WebGlitch](https://github.com/yrbane/WebGlitch)** 📺
Browser extension that bends web pages with sound or a MIDI controller — audio and CC drive CSS variables in real time. CC learn, per-site presets, effect snippets. **[Latest release](https://github.com/yrbane/WebGlitch/releases/latest)**

[<img src="https://yrbane.github.io/shots/webglitch.webp" alt="WebGlitch screenshot" width="100%">](https://github.com/yrbane/WebGlitch)

`typescript` `web-audio` `css` `glitch` `extension`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[RustyPet](https://github.com/yrbane/rustypet)** 🐑🐈
Desktop pet for GNOME Shell on Wayland — a Rust port of the legendary eSheep/Neko screenmates. The sheep drops from the sky, lands on your windows, strolls across their roofs… then dances, smokes, flies like Superman, rockets away, pops an umbrella under his personal rain cloud (or gets soaked), and trips on acid 🕶️🚀🌧️. He falls in love — a ewe walks in, two lambs trot behind (**multi-pet** engine) — you can **grab him with the mouse**, and he **bleats, quietly**. Pure engine testable without a display (95+ tests, deterministic replay by seed), D-Bus daemon + GNOME extension, all 28 original pets supported. TDD all the way. **[Latest release](https://github.com/yrbane/rustypet/releases/latest)**

[<img src="https://yrbane.github.io/shots/rustypet.webp" alt="RustyPet screenshot — the whole sheep family: superman, parachute, rocket, umbrella, the ewe in love and the lambs" width="100%">](https://github.com/yrbane/rustypet)

`rust` `gnome-shell` `wayland` `d-bus` `desktop-pet`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[potard](https://github.com/yrbane/potard)**
Ableton/Traktor-style audio controls as Web Components — knobs, faders, arrow sliders, crossfader… and constant-sum mix groups to split a budget or skill points 🎚️ Zero deps. **[Interactive docs](https://yrbane.github.io/potard/)** · **[v0.3.0](https://github.com/yrbane/potard/releases/tag/v0.3.0)**

[<img src="https://yrbane.github.io/shots/potard.webp" alt="potard screenshot" width="100%">](https://yrbane.github.io/potard/)

`typescript` `web-components` `ui`

</td>
<td width="50%" valign="top">

**[mystical-runic](https://github.com/yrbane/mystical-runic)** 🔮
Ancient Symbols for Modern Web Magic — runic template engine in Rust. Most starred here.

`rust` `templating` `runes`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[torall](https://github.com/yrbane/torall)** 🧅
One click in the GNOME top bar and **all** your machine's traffic goes through Tor. Transparent **nftables** routing, fail-closed by design — DNS, UDP and IPv6 can't leak. New in 1.1: a local dashboard that **maps the route your data takes** 🗺️, lets you pick exit countries by clicking the map, switch IP in one click, and explains every setting. New in 1.2: ⚡ a **speed test** that times your circuit and hunts for a faster path. GNOME 45 → 51 · **[v1.2.0](https://github.com/yrbane/torall/releases/tag/v1.2.0)**

[<img src="https://yrbane.github.io/shots/torall.webp" alt="torall dashboard — world map with the three relays of the current Tor circuit" width="100%">](https://github.com/yrbane/torall)

`gnome-shell` `tor` `nftables` `privacy`

</td>
<td width="50%" valign="top">

**[cp](https://github.com/yrbane/cp)**
Modern GNU-compatible `cp` in Rust — zero-copy I/O, parallel directory copy, sparse files, reflink.

[<img src="https://yrbane.github.io/shots/cp.webp" alt="cp docs screenshot" width="100%">](https://yrbane.github.io/cp/)

`rust` `cli` `unix` `zero-copy`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[multishiva](https://github.com/yrbane/multishiva)**
Share one keyboard & mouse across Linux, macOS, Windows on LAN.

`rust` `kvm` `cross-platform` `network`

</td>
<td width="50%" valign="top">

**[debian13-admin](https://github.com/yrbane/debian13-admin)**
Bootstrap, hardening & multi-domain management for Debian 13. 477 tests, zero deps.

[<img src="https://yrbane.github.io/shots/debian13-admin.webp" alt="debian13-admin docs screenshot" width="100%">](https://yrbane.github.io/debian13-admin/)

`bash` `security` `ovh-api` `fail2ban` `letsencrypt`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[photo-sort](https://github.com/yrbane/photo-sort)**
EXIF photo sorter, BLAKE3 dedup, web gallery, tags, REST server.

[<img src="https://yrbane.github.io/shots/photo-sort.webp" alt="photo-sort docs screenshot" width="100%">](https://yrbane.github.io/photo-sort/)

`rust` `exif` `gallery` `blake3`

</td>
<td width="50%" valign="top">

**[lunar-aurora](https://github.com/yrbane/lunar-aurora)**
Native-first CSS framework 🌘 — OKLCH colors, `light-dark()`, nesting, 30 themes with AA text contrast tested on each, embedded fonts. No Node, no third-party request, built by a dependency-free Rust tool 🦀 that also generates [its docs](https://yrbane.github.io/lunar-aurora/docs/) and checks every link ([v2.8.0](https://github.com/yrbane/lunar-aurora/releases/tag/v2.8.0)).

[<img src="https://yrbane.github.io/shots/lunar-aurora.webp" alt="lunar-aurora screenshot" width="100%">](https://yrbane.github.io/lunar-aurora/)

`css` `framework` `modern-css` `rust` `zero-dependency`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[music-sorter](https://github.com/yrbane/music-sorter)** 🎵
Automatic music library organizer — MusicBrainz, AcoustID & Discogs tagging, reliable compilation detection, tag sanitizing (artist hidden in title, catalog prefixes, stray `.wav`), acoustic dedup keeping the best quality, `_review` quarantine, fully reversible rollback, safe in-place re-sort. Rust + rayon, SQLite-cached, blazing on re-runs. **[Latest release](https://github.com/yrbane/music-sorter/releases/latest)** 🆕 v0.7.0

[<img src="https://yrbane.github.io/shots/music-sorter.webp" alt="music-sorter screenshot" width="100%">](https://github.com/yrbane/music-sorter/releases/latest)

`rust` `musicbrainz` `acoustid` `discogs`

</td>
<td width="50%" valign="top">

**[tuner](https://github.com/yrbane/tuner)** ᛚ
Chromatic tuner in the browser, built for analog synths — mic → autocorrelation → giant note, cents offset, needle, unambiguous colors. Median + hysteresis anti-jitter, SENS knob, VU meter (powered by [potard](https://github.com/yrbane/potard)). Zero deps, no sound ever leaves the browser. **[Tune now](https://tuner.nethttp.net)**

[<img src="https://yrbane.github.io/shots/tuner.webp" alt="tuner screenshot — LA1 at +1 cent, all green" width="100%">](https://tuner.nethttp.net)

`javascript` `web-audio` `autocorrelation` `synths`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[LacheMoiLaGrappe](https://github.com/yrbane/LacheMoiLaGrappe)** 🛡️
Anti-telemarketer shield for Android — smart call filtering, now bouncing calls from abroad too 🌍 (contacts excepted), open source, free, zero tracking. **[Project page](https://yrbane.github.io/LacheMoiLaGrappe/)** · **[v1.3.0](https://github.com/yrbane/LacheMoiLaGrappe/releases/tag/v1.3.0)**

[<img src="https://yrbane.github.io/shots/lachemoilagrappe.webp" alt="LacheMoiLaGrappe screenshot" width="100%">](https://yrbane.github.io/LacheMoiLaGrappe/)

`kotlin` `android` `privacy`

</td>
<td width="50%" valign="top">

**[geo3d](https://github.com/yrbane/geo3d)** 🔺
Generative 3D wireframe animation — 7 polyhedra, 8 palettes, random mode, URL params. Zero deps. **[Live demo](https://yrbane.github.io/geo3d/)**

[<img src="https://yrbane.github.io/shots/geo3d.webp" alt="geo3d screenshot" width="100%">](https://yrbane.github.io/geo3d/)

`javascript` `3d` `generative` `wireframe`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[boilerplate](https://github.com/yrbane/boilerplate)** 🧱
Static site starter that ticks the boxes — flash-free light/dark theme, legal pages, offline page, strict CSP, weight budgets and AA contrast measured on every build. No third-party tool, no tracker, built with [lunar-aurora](https://github.com/yrbane/lunar-aurora) ([v0.6.1](https://github.com/yrbane/boilerplate/releases/tag/v0.6.1)).

[<img src="https://yrbane.github.io/shots/boilerplate.webp" alt="boilerplate screenshot" width="100%">](https://github.com/yrbane/boilerplate)

`html` `css` `accessibility` `privacy` `zero-dependency`

</td>
<td width="50%" valign="top">
</td>
</tr>
</table>

---

<div align="center">

<img src="https://github-readme-streak-stats.herokuapp.com?user=yrbane&theme=tokyonight&hide_border=true&background=0A1628&ring=DC5C3B&fire=DC5C3B&currStreakLabel=6BDBDB&sideLabels=6BDBDB&dates=64748B&currStreakNum=E2E8F0&sideNums=E2E8F0" width="500" />

<br><br>

<sub>

[Miaou](https://github.com/yrbane/miaou) · [rustty](https://github.com/yrbane/rustty) · [ortho](https://github.com/yrbane/claude-ortho) · [micro-blog-static](https://nethttp.net) · [SysWall](https://github.com/yrbane/SysWall) · [youtubator](https://yrbane.github.io/youtubator/) · [veilleur](https://news.nethttp.net) · [music-sorter](https://github.com/yrbane/music-sorter) · [debian13-admin](https://yrbane.github.io/debian13-admin/) · [geo3d](https://yrbane.github.io/geo3d/) · [GitHub](https://github.com/yrbane?tab=repositories)

</sub>

</div>
