# SangKey

**A lightweight Vietnamese input method for macOS, built around a headless typing agent.**

SangKey is a personal development fork derived from [84Key](https://github.com/nghialuong/84Key) and [OpenKey](https://github.com/tuyenvm/OpenKey). Original authorship, third-party notices, and GPLv3 obligations are preserved. This is not the official upstream distribution.

SangKey is a native Vietnamese input method designed so the process that handles
keystrokes 24/7 stays as small as practical:

- **Headless `SangKeyAgent`.** The always-on input process does not link AppKit,
  ServiceManagement, Swift, SwiftUI or Combine.
- **Ephemeral control app.** `SangKey.app` uses AppKit + ServiceManagement only
  while you are changing settings or managing the background agent; you can close
  it and typing continues.
- **C++14 typing engine** with Telex, VNI and Simple Telex.
- **Objective-C++ `CGEventTap`** for low-latency system-wide input.
- **No XPC service, daemon, telemetry or background network client.** The helper
  is a user-session LaunchAgent bundled inside the app and registered with Apple's
  `SMAppService` API.
- **No embedded auto-updater.** Update checks only open GitHub Releases in the browser.
- **Universal packaging target** (`arm64` + `x86_64`) for macOS 14+.
- **Release verification workflow** with source revision provenance, protected Git refs,
  ASan/UBSan gates, immutable action pins, Developer ID signing, Team ID checks,
  Apple notarization and Gatekeeper assessment.

## Architecture

```text
SangKey.app — opened only when needed
AppKit control menu + ServiceManagement
              │
              │ CFPreferences + Darwin notification
              ▼
SangKeyAgent — always running
Foundation + ApplicationServices + Carbon + Security
CGEventTap + Accessibility compatibility paths
              │
              ▼
OpenKey-derived C++ engine
Telex / VNI / English detection
```

The control app and input agent share an explicit preferences domain. There is no
XPC protocol or database between them. CI inspects both final Mach-O binaries;
the always-on agent fails the build if it links AppKit, ServiceManagement,
SwiftUI, Combine or the Swift runtime.

## Footprint

The v0.4 CI gate runs the **actual embedded SangKeyAgent** with the production
English detector corpora and Vietnamese dictionary loaded, while skipping only
the TCC-dependent event tap. Its idle RSS must stay below **30 MiB**. The
architecture was selected after measurement showed the previous AppKit-resident
process dominated idle memory; rewriting the dictionaries would have saved very
little by comparison.

## Privacy

All typing conversion happens locally. SangKey has no account system, analytics,
telemetry SDK, clipboard client, keychain client, background updater or in-process
HTTP client in the input agent.

`SangKeyAgent` needs **System Settings → Privacy & Security → Accessibility**
because a system-wide event-tap input method must observe and synthesize keyboard
events. For password/secure-input contexts, macOS Secure Event Input is the
platform boundary; SangKey does not claim a custom password-field detector.

The control app itself does not process keystrokes. It can open the Accessibility
and Login Items settings pages so you can approve the agent when macOS requires it.

See [`SECURITY.md`](SECURITY.md) for the full threat model.

## Controls

Launch **SangKey.app** when you want to change settings. Its transient menu lets
you:

- enable/disable the background input agent;
- select Vietnamese / English mode;
- select Telex, VNI, Simple Telex 1/2;
- toggle automatic English detection;
- toggle Vietnamese spelling + modern orthography;
- toggle Spotlight and browser/Google Docs compatibility paths;
- open Accessibility or Login Items settings;
- open the GitHub Releases page for a manual update check.

The VI/EN hotkey defaults to **⌃⌘Space**. Choosing **Đóng bảng điều khiển** exits
the AppKit control process; the registered `SangKeyAgent` continues running.
Choosing **Tắt bộ gõ nền** persists that choice, so reopening the control app does
not silently re-enable it.

## Install

Check [GitHub Releases](https://github.com/sangtrx/84Key/releases) for downloadable, signed builds. A source tag or a configured release workflow does not by itself mean a distributable DMG has been published.

When a signed release is available, check for:

- `SangKey-vX.Y.Z.dmg`
- `SHA256SUMS`

The DMG itself also contains:

- `LICENSE.txt`
- `NOTICE.txt`
- `THIRD_PARTY_DATA.txt` with byte-pinned English detector provenance
- `SOURCE.txt` pointing to the exact corresponding-source commit.

After downloading the release files, verify their integrity and notarization before installation:

```sh
shasum -a 256 -c SHA256SUMS
xcrun stapler validate SangKey-vX.Y.Z.dmg
spctl -a -t open --context context:primary-signature SangKey-vX.Y.Z.dmg
```

Then:

1. Drag **SangKey** into `/Applications`.
2. Launch `SangKey.app` once so it can register the bundled background agent.
3. If macOS asks for background-item approval, use **Mở Login Items…** and approve it.
4. Grant **Accessibility** to the SangKey input agent when macOS prompts / shows it
   in Privacy & Security → Accessibility.
5. Close the control panel when finished; the headless agent keeps typing.

Avoid running another event-based Vietnamese input utility at the same time.

## Build

Requirements:

- macOS 14+
- **Xcode 26.6 (build 17F113)** for release-reproducible builds
- XcodeGen 2.46.0

Run the engine/sanitizer/security suite:

```sh
bash core/tests/run_tests.sh
```

Build the app + agent:

```sh
cd platform/macos
xcodegen generate
xcodebuild \
  -project SangKey.xcodeproj \
  -scheme SangKey \
  -configuration Debug \
  CODE_SIGNING_ALLOWED=NO \
  build
```

Create a local package:

```sh
bash tools/package.sh
```

Reproduce the universal release architecture:

```sh
SANGKEY_ARCHS="arm64 x86_64" bash tools/package.sh
```

## Project layout

- `core/engine/` — OpenKey-derived C++ typing engine.
- `core/data/` — byte-pinned CC0 English detector data, SangKey supplement, and the Vietnamese Telex dictionary.
- `core/tests/` — engine, typing simulation, ASan/UBSan and parser tests.
- `platform/macos/Agent/` — always-on headless `SangKeyAgent` + bundled LaunchAgent descriptor.
- `platform/macos/App/SangKeyApp.mm` — ephemeral AppKit/ServiceManagement control menu.
- `platform/macos/HeadlessCompat/` — narrow adapters for three AppKit conveniences inherited by the input bridge.
- `platform/macos/Shared/` — explicit shared preferences + Darwin notification contract.
- `platform/macos/Input/` — Objective-C++ event-tap/input bridge.
- `platform/macos/tests/` — distribution/security/runtime invariants.
- `tools/package.sh` — nested-code signing, local/release packaging and notarization.
- `.github/workflows/` — CI and split-privilege release pipeline.

## Lineage and license

SangKey is an independently branded macOS distribution derived from:

- [`nghialuong/84Key`](https://github.com/nghialuong/84Key)
- [`tuyenvm/OpenKey`](https://github.com/tuyenvm/OpenKey)

Automatic English detection uses byte-pinned CC0 data from
[`dariusk/corpora`](https://github.com/dariusk/corpora) plus a small
SangKey-maintained CC0 supplement. The historical `google-10000-english` payload
is not tracked or distributed by SangKey v0.4; see
[`core/data/ENGLISH_WORDS_PROVENANCE.md`](core/data/ENGLISH_WORDS_PROVENANCE.md).

Upstream attribution is preserved in source files and [`NOTICE`](NOTICE). Because
the typing engine derives from GPLv3-licensed OpenKey, SangKey is distributed
under **GNU GPLv3**. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE).
