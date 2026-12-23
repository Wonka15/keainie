# Apple Silicon iPadOS Compatibility Track

**Status: proposal / research only.** This document defines a separate iPadOS direction for Keainie. It does not claim that Keainie currently runs on iPad, that Wine works locally on iPadOS, or that any Windows game has been tested on an iPad.

The first target device for this track is an **M1 iPad**. Mac compatibility results must remain separate from iPad results.

## Why iPad needs its own compatibility layer

An M-series iPad has Apple silicon, but it runs iPadOS rather than macOS. The shared CPU architecture does not make the operating systems interchangeable.

The current Keainie application is a macOS host:
- The desktop app uses AppKit and macOS document/open-with integration.
- The installer and runtime management assume a Mac host with normal process execution and a user-managed filesystem.
- The Wine runtime and its graphics stack are built and tested for macOS.
- The existing graphics results (Metal, DXMT, MoltenVK, and D3D translation) are Mac results, not iPad results.

An iPadOS app cannot simply bundle the current Mac app or launch the existing Mac Wine runtime. iPadOS has a different application sandbox, lifecycle, entitlement model, filesystem access model, and available system frameworks. Any local execution or JIT-based translation design needs a separate technical and policy review before implementation.

## Recommended product direction

Develop this as two related but independent paths.

### 1. Keainie iPad Companion — the practical first milestone

The iPad app is a touch-first companion to a Keainie host running on a Mac. The Mac continues to execute Wine and the Windows application; the iPad provides a native control surface and remote display.

Planned capabilities:
- Discover or pair with a Keainie host on the same trusted local network.
- Show host status, installed environments, running applications, and compatibility notes.
- Start and stop an application through an authenticated host API.
- Stream the host's game window or desktop to the iPad.
- Forward touch gestures, on-screen controls, keyboard input, and supported game-controller input.
- Support iPad keyboard, trackpad, mouse, and external display layouts.
- Offer a clear connection indicator, latency information, reconnect behavior, and a user-controlled disconnect.

Security requirements:
- Pairing must require an explicit approval on the Mac.
- Use authenticated, encrypted connections; do not expose an unauthenticated control port.
- Default to local-network access. No public internet relay is in scope for the first milestone.
- Never transmit passwords or attempt to automate account sign-in.
- Show the user which host is paired and provide a way to revoke pairing.
- Do not silently start applications or capture the iPad screen.

### 2. Native iPadOS compatibility research — a separate experimental track

Investigate whether any Windows compatibility components can run locally within iPadOS constraints. This is not a promise to ship a local Wine port.

Research questions:
- Which parts of `keainie-core` are portable without macOS-specific APIs?
- Can a supported iPadOS app architecture host the required runtime and child-process model?
- What are the current iPadOS rules and entitlements for executable code, JIT, dynamic translation, and downloaded components?
- Which graphics APIs and presentation paths are available to a normal iPadOS app?
- Can a lawful, maintainable Wine-derived runtime be built for iPadOS without depending on unsupported private APIs or bypasses?
- What distribution model is possible under Apple's current platform rules?

If the required execution model is not available to a normal iPadOS app, keep local execution marked unsupported and prioritize Companion mode. Do not weaken platform security or add anti-cheat bypasses to make a test appear to work.

## M1 iPad validation profile

The first device report should identify the exact iPad model, iPadOS version, storage capacity, and available free space. "M1 iPad" alone is not a sufficiently precise test environment.

Record these categories independently:

| Area | What to test | Evidence to record |
|---|---|---|
| Device identity | Exact M1 iPad model and iPadOS build | Settings → General → About |
| Memory and thermal behavior | Companion session stability during a long stream | Session duration, disconnects, thermal warnings, memory-pressure symptoms |
| Network | Same-network discovery, reconnect, Wi-Fi changes | Connection time, bitrate, latency, packet loss if measurable |
| Touch | Tap, drag, multi-touch, configurable on-screen controls | Input mapping and missed-input observations |
| Keyboard and pointer | Hardware keyboard, trackpad, mouse | Key mapping, pointer capture, focus behavior |
| Game controllers | Supported Bluetooth/USB controller | Controller model, mapping, reconnect behavior |
| Display | iPad screen, Stage Manager/external display where supported | Resolution, aspect ratio, scaling, refresh behavior |
| Audio | Streamed game audio and output routing | Delay, dropouts, route changes |
| Battery and heat | 30-minute and 60-minute sessions | Battery change, device temperature observations |
| Accessibility | VoiceOver, pointer settings, larger text, switch control | Features that work and known gaps |

Do not use a Mac's frame rate or GPU benchmark as an iPad performance result. Companion streaming performance and local iPad execution performance are different measurements.

## Suggested implementation phases

| Phase | Deliverable | Exit criteria |
|---|---|---|
| P0 — platform audit | Written iPadOS feasibility and API/entitlement review | No unsupported assumptions about Wine, JIT, or process execution |
| P1 — host protocol | Small authenticated local API on the Mac host | Pair, list environments, report status, revoke pairing |
| P2 — iPad shell | Native iPadOS app with device-aware navigation | Runs on the M1 iPad; accessible touch-first UI |
| P3 — remote session | Display/audio streaming and input forwarding | Stable local-network session with measured latency |
| P4 — usability | Keyboard, pointer, controller, external-display, reconnect testing | Completed M1 device report |
| P5 — local runtime research | Isolated prototype only if platform review supports it | Documented proof of feasibility; otherwise record a clear no-go |

## Compatibility labels

Use these labels in all future reports:

- **Mac native host:** Keainie and Wine run on macOS.
- **iPad companion:** iPad controls or displays a session hosted by a Mac.
- **iPad local research:** an experimental component runs directly on iPadOS.
- **iPad local Windows app:** a Windows application has actually launched and been tested locally on iPadOS.

Never describe an iPad companion session as local iPad Windows compatibility.

## Current status

- Mac Apple silicon support remains the existing project baseline.
- No native iPadOS app is implemented in this repository yet.
- No local Wine runtime or Windows game has been verified on an M-series iPad.
- The proposed first useful iPad deliverable is a secure companion app connected to a Mac host.
- The M1 iPad is the first target for device testing, not evidence of compatibility by itself.

