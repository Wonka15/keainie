# Keainie

**An open-source compatibility-layer manager for running Windows games and applications on Apple silicon Macs.** Requires macOS 15 or later.

Keainie manages isolated Wine environments and the supporting components needed to run Windows software on your Mac. It does not include or require a copy of Microsoft Windows or a Windows license.

**Language:** English (this README) · [简体中文](README.zh-CN.md)

## Highlights

- **No Windows installation required.** Keainie uses Wine, an open-source implementation of Windows APIs. Graphics can be translated to Apple's Metal API.
- **One isolated environment per application or game.** Settings and files stay separated, so environments do not interfere with one another.
- **Apple silicon optimizations.** Includes Metal graphics support, msync, native Retina-resolution handling, and performance-focused configuration. See the compatibility notes for measured results.
- **Command-line and AI-agent support.** Commands support `--json`; `keainie mcp` starts a local Model Context Protocol (MCP) server that tools such as Claude can use to inspect and manage Keainie.
- **No bundled third-party binaries.** Wine and other components are downloaded from their respective sources. Keainie also builds its own Wine runtime from publicly available CrossOver LGPL source code, with patches and build scripts included in this repository.

See [docs/LEGAL.md](docs/LEGAL.md) for licensing and attribution details.

> “Windows” and “DirectX” are trademarks of Microsoft. This project is independent and is not affiliated with or endorsed by Microsoft.

## Installation

Open Terminal and run:

```bash
curl -fsSL https://raw.githubusercontent.com/Wonka15/keainie/main/scripts/install.sh | sh
```

The installer checks that your Mac uses Apple silicon and macOS 15 or later, downloads the prebuilt Keainie app, verifies its SHA-256 checksum, and installs the default Wine runtime. Xcode, Rust, and an administrator password are not required for this installation. Run the same command again to update.

Installation details: [scripts/install.sh](scripts/install.sh), [ADR 0076](docs/adr/0076-one-line-install-and-icon.md), and [ADR 0106](docs/adr/0106-install-downloads-prebuilt-app.md).

**Gatekeeper note:** The published app is locally signed, not signed with an Apple Developer ID. Installing with the command above is supported. If you download and extract the app through a browser, macOS may block it.

To build and install from source, use the developer instructions below.

## Display and resolution

- For the best fullscreen experience, choose **Fullscreen Windowed** (also called borderless fullscreen) in the game's video settings. It fills the display while keeping the display resolution stable.
- Exclusive fullscreen may switch the display to a lower resolution in some games. If the display does not recover after quitting, force-quit the game with Option-Command-Escape and restore the resolution in **System Settings → Displays**.
- Avoid ordinary windowed mode at the same resolution as your display; the title bar can push part of the game window off-screen.
- To adjust image quality and interface scaling, hold Option while double-clicking a game launcher in Applications/Keainie, change the quality setting, and then launch the game.

More details: [fullscreen findings](docs/adr/0080-fullscreen-findings.md) and [launcher settings](docs/adr/0077-launcher-settings-before-launch.md).

## Game controllers

USB and Bluetooth controllers are supported alongside keyboard and mouse input.

PlayStation controllers (DualShock 4 and DualSense) default to Xbox/XInput mapping for broad game compatibility. For games with native DualSense support, you can pass the controller through directly:

```bash
keainie env set <environment> --gamepad raw
```

Switch back to XInput with `--gamepad xinput`. The change takes effect the next time the environment is launched. See [ADR 0086](docs/adr/0086-gamepad-mode.md).

## Background processes

After a game closes, Wine helper processes may remain active for about 30 seconds. This allows another program in the same environment to start faster. The idle processes use approximately 100 MB of memory and around 2% CPU while waiting.

To disable this behavior:

```bash
keainie env set <environment> --linger 0
```

See [ADR 0210](docs/adr/0210-keep-the-session-30-seconds.md).

## Current status

Keainie is in **early development**. The project has demonstrated installation of Wine, isolated environment creation, and launching both 64-bit and 32-bit Windows applications.

The following results have been reported by the project. Unless otherwise stated, testing has been performed on a single M2 Max Mac. See the [compatibility table](docs/compat.md) for the runtime, machine, and test details.

- **Windows Steam:** Sign-in and game installation have been tested; games can be launched from the Mac-side launcher.
- **Counter-Strike 2:** Reached the main menu. A complete playable match has not been verified. Online anti-cheat testing is intentionally out of scope.
- **Zenless Zone Zero:** The game rendered, but its anti-cheat driver failed to load and the game closed. It is currently not playable; Keainie does not attempt to bypass anti-cheat.
- **Direct3D 11:** Tested through DXMT and Metal on both 64-bit and 32-bit applications.
- **Direct3D 12:** Experimental. The project's own D3D12-to-Metal path has been tested in one game at low settings; compatibility with other games is unknown.
- **Wine runtimes:** The project can install pinned runtime versions and verify their SHA-256 checksums.
- **Media support:** GStreamer enables tested MP4 (H.264/AAC) and WMV decoding in supported runtime configurations.
- **Retina and DPI:** New environments can use display-aware Retina and DPI settings.
- **MCP server:** The local stdio server provides 12 tools for inspecting and managing Keainie environments.

For the detailed feature matrix, benchmarks, limitations, and test notes, see [docs/compat.md](docs/compat.md), [docs/research](docs/research/), and the [project roadmap](docs/ROADMAP.md).

## Known limitations and safety

- **Kernel-level anti-cheat games are not supported.** Keainie will not bypass anti-cheat systems.
- **Direct3D 12 support is experimental.** Successful testing in one title does not guarantee that other games will work.
- **Some x64 software depends on Rosetta 2.** Apple has announced changes to Rosetta availability in a future macOS release; a long-term alternative is being researched.
- **Wine is not a security sandbox.** Windows applications can access files available to your macOS user. New environments avoid mapping the entire Mac disk as the Windows `Z:` drive, but this is not a security boundary. Only run software you trust.
- **Not every Windows application is compatible.** Some programs require a full Windows installation. A future optional virtual-machine approach would require your own Windows license.

## Apple Silicon iPadOS (M1 and later)

Keainie is currently a **macOS application**. An M-series iPad also uses Apple silicon, but it runs iPadOS and cannot use the existing Mac app and Wine runtime as-is. **Native iPadOS support and local Windows-game compatibility have not been implemented or verified.**

The planned iPad direction is a touch-first **Keainie iPad Companion**: a native iPad app that pairs securely with a Mac running Keainie, then provides remote controls and a streamed display while the Mac runs Wine. A separate research track will investigate whether any local runtime components can be supported on iPadOS within Apple's platform rules.

The first hardware target for this work is an M1 iPad. See the [Apple Silicon iPadOS compatibility plan](docs/ipados-compatibility.md) for the proposed architecture, security requirements, test matrix, and milestones. Mac benchmark results must not be presented as iPad results.

## Build from source (developers)

A Rust toolchain is required:

```bash
git clone https://github.com/Wonka15/keainie.git ~/keainie
cd ~/keainie
cargo install --path crates/keainie --locked
keainie doctor
```

To install the macOS app integration (Xcode Command Line Tools required):

```bash
cd ~/keainie
scripts/build-app.sh --install
```

This enables opening supported Windows files from Finder with Keainie. See [AGENTS.md](AGENTS.md) for agent and development instructions, and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the architecture overview.

## Help and contributing

- **Report a bug or request a feature:** [Open an issue](https://github.com/Wonka15/keainie/issues). Include the affected application and, when possible, a diagnostic report generated from the Keainie app or with `keainie diagnose`. Review the report before sharing it.
- **Test additional Apple silicon Macs:** The project has primarily been tested on M2 Max. Hardware reports from M1, M2, M3, and later systems are welcome. Follow the instructions in [docs/m3-plus.md](docs/m3-plus.md) and the [hardware test issue template](https://github.com/Wonka15/keainie/issues/new?template=hardware-report.yml).
- **Contribute code:** Read [AGENTS.md](AGENTS.md). Technical decisions are documented in [docs/adr](docs/adr/README.md).

## License

MIT. See [LICENSE](LICENSE).
