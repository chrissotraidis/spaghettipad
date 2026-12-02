# SpaghettiPad

<p align="center">
  <img src="ios/Assets.xcassets/AppIcon.appiconset/AppIcon-1024.png" width="128" height="128" alt="SpaghettiPad app icon: a fork, spaghetti and a checkered flag">
</p>

<p align="center">
  <img alt="iOS and iPadOS 15+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-15%2B-0A84FF?logo=apple">
  <img alt="Metal renderer" src="https://img.shields.io/badge/renderer-Metal-5E5CE6">
  <img alt="SpaghettiKart source port" src="https://img.shields.io/badge/game%20code-SpaghettiKart%20source%20port-FF9F0A">
  <img alt="Physical iPhone and iPad tested" src="https://img.shields.io/badge/physical%20iPhone%20%2F%20iPad-tested-30D158">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Build SpaghettiPad with PadMint" src="https://img.shields.io/badge/PadMint-build%20your%20own-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the SpaghettiPad Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Mario Kart 64 on iPhone and iPad, through the SpaghettiKart source port with native Metal rendering.**
SpaghettiPad brings full-analog touch steering, Bluetooth controller routing
for four players, local multiplayer and optional enhanced texture packs to
Mario Kart 64. Supply your own supported copy of the game.

SpaghettiPad packages the full [SpaghettiKart](https://github.com/HarbourMasters/SpaghettiKart)
source port by Harbour Masters as a native iOS and iPadOS app, on
[libultraship](https://github.com/Kenix3/libultraship) and
[Torch](https://github.com/HarbourMasters/Torch). The touch layout keeps the
controls under your thumbs and the race visible, and its mobile control work
draws on [HarkinianPad](https://github.com/chrissotraidis/harkinianpad). This
repository holds the mobile integration, pinned maintained sources and
reproducible build scripts. It contains no Mario Kart 64, ROM, Nintendo game
assets, playable ROM-derived archive or MK64 Reloaded. The
[source-maintenance handoff](docs/SOURCE_MAINTENANCE.md) records the exact
component pins.

> [!NOTE]
> **AI disclosure:** SpaghettiPad uses substantial AI assistance for code,
> tests, documentation, debugging and maintenance. Some support replies and
> maintenance tasks are automated. There is no audited percentage of
> AI-generated code. Build, test and device records describe what was checked.
> This disclosure concerns SpaghettiPad's workflow, not the authorship of its
> upstream projects.

<a id="get-started"></a>
## Get SpaghettiPad

Releases publish no app. SpaghettiPad is compiled from the SpaghettiKart
decompilation, so each release holds only a PadMint recipe and checksums, and
[PadMint](https://github.com/chrissotraidis/padmint) makes your own copy.

You need an **Apple Silicon Mac (M1 or newer) with full Xcode and its iOS
platform**. The Xcode command-line tools alone are not enough, and Intel Macs
aren't supported build hosts in the recipe. You also need
[Homebrew](https://brew.sh), your own Mario Kart 64 **US 1.0, big-endian
`.z64`** ROM, and AltStore Classic, SideStore or Sideloadly. Install the build
libraries once, in Terminal:

```sh
brew install cmake ninja pkgconf sdl2 glew nlohmann-json libpng libzip \
  tinyxml2 libogg libvorbis opus opusfile sdl2_net ripgrep
```

1. Download [PadMint](https://github.com/chrissotraidis/padmint/releases/latest),
   unzip it and double-click `PadMint.command`.
2. Choose SpaghettiPad. PadMint builds the app from this repository's
   [latest release](https://github.com/chrissotraidis/spaghettipad/releases/latest)
   and saves an unsigned IPA in your Downloads folder.
3. Install the IPA with your sideloading tool, then add your ROM as described
   under [First launch](#first-launch).

Keep your build to yourself.

**No Mac?** You can build the iPhone and iPad app on GitHub's free Mac from
Windows, Linux or any computer with a web browser. Follow
[PadMint's GitHub Cloud Build steps](https://github.com/chrissotraidis/padmint#github-cloud-build-no-mac-needed),
then install the IPA with a sideloading tool such as Sideloadly.

**Updating:** run PadMint again for the newer release and install the new copy
over the old one with the same tool and Apple ID, and your saves stay. Back up
the SpaghettiPad folder in Files first.

### First launch

SpaghettiPad never downloads or bundles game data.

1. Launch SpaghettiPad once so iOS creates its Files-visible folder.
2. Open **Files → On My iPad/iPhone → SpaghettiPad**.
3. Move your supported `.z64` into that folder.
4. Return to SpaghettiPad and tap **Rescan**.
5. Keep the app open while it validates the ROM and creates local
   `mk64.o2r`.
6. Relaunch if instructed, then press the on-screen Start button.

The ROM and generated game archive remain in the app container. They are
ignored by Git and rejected by the repository's app and package audits.

<a id="current-validation"></a>
## Current status

SpaghettiPad 0.2.3 (build 11) is the current release. On a TV or monitor
connected to an iPad, the game now comes up the right way up and fills the
screen, and the TV no longer stays black when the game goes full screen. In
November 2026 it was installed over the previous build on an iPad Pro, with
saves kept, and played on a 1280×720 TV with a controller.

Development builds have been signed, update-installed and played on a physical
iPad and iPhone. On iPad, Files import, `mk64.o2r` loading, touch gameplay,
menus, audio, saves, local multiplayer paths and MK64 Reloaded HD have been
exercised. On an iPhone 14, the customizable phone layout, A hold assist,
safe-area menu placement, texture packs and Grand Prix play have been
exercised.

| Area | Current result |
|---|---|
| Native app | arm64 iPhoneOS and arm64 Simulator builds target iOS/iPadOS 15+ |
| Rendering | Metal rendering works in Simulator and on a physical iPad |
| Game setup | Files-visible supported-ROM import and local `mk64.o2r` loading work |
| Touch | Analog steering and race controls have been exercised on a physical iPad. Full acceptance still requires the documented touch-only Grand Prix |
| Texture packs | MK64 Reloaded HD has been imported, loaded and rendered on a physical iPad. Full-GP performance evidence remains |
| Saves and updates | In-place installs on a physical iPad kept the game archive, texture pack, saves, config and controller and touch preferences byte for byte |
| Controllers | SDL2 stale-handle reconciliation and stable four-port ownership pass deterministic regression tests. Physical Bluetooth, wired, natural-sleep, mapping and multiplayer sessions remain |
| Tilt | Motion-to-stick steering, recentering, touch priority and foreground recalibration pass Simulator tests. Physical feel and a tilt Grand Prix remain |
| Packaging | Hosted checks compile and package the unsigned iPhoneOS app without uploading it. ROM-free does not mean cleared for publication |

Sustained three- and four-player performance and a complete touch-only Grand
Prix also remain open. The [remaining-work ledger](docs/remaining-work.md) and
[physical-device acceptance](docs/HARDWARE_ACCEPTANCE.md) record the proof and
open gates.

## Frequently asked questions

<details>
<summary><strong>Where is the IPA?</strong></summary>

There is no public IPA. SpaghettiPad is compiled from the SpaghettiKart
decompilation, so PadMint builds your own on an Apple Silicon Mac or on
GitHub's free Mac. See [Get SpaghettiPad](#get-started).

</details>

<details>
<summary><strong>Does this repository include Mario Kart 64?</strong></summary>

No. You must provide your own legally acquired supported ROM. Do not open
issues requesting game data, extracted assets, or download links.

</details>

<details>
<summary><strong>Which ROM do I need?</strong></summary>

Mario Kart 64 **US 1.0** as a big-endian `.z64`, SHA-1
`579c48e211ae952530ffc8738709f078d5dd215e`. SpaghettiPad integrates one source
port and can't run other Nintendo 64 games or ROM revisions.

</details>

<details>
<summary><strong>How do the touch controls work?</strong></summary>

The left side puts L and Z above a full-analog stick, which appears wherever
your thumb lands near its spot. The right side has Z and R above A and B, plus
Start and the C buttons. Hold A for 0.65 seconds during a race and lift your
finger to keep accelerating, and tap A again to release it. `•••` stays
reachable when gameplay controls are hidden. **Settings → Controls** has
**Customize Touch Layout** (move, resize from 70% to 150%, hide), **Touch
Controls**, **Legacy Touch Controls** and opt-in tilt steering. Phone and tablet
layouts are saved separately. See [touch controls](docs/TOUCH_CONTROLS.md).

</details>

<details>
<summary><strong>Does it support Bluetooth controllers?</strong></summary>

Yes, through SDL2 with a pinned mapping database and four N64 ports. When a
usable controller owns player 1, the touch controls park while **Settings →
Controls → Auto-hide Touch Controls with Controller** is on, and **Show Touch
Controls** brings them back. Physical Bluetooth, wired, natural-sleep,
full-mapping and multi-controller behavior are still being verified, so support
isn't yet advertised as universal. See [controllers](docs/CONTROLLERS.md) for
the default button layout.

</details>

<details>
<summary><strong>Does local multiplayer work?</strong></summary>

Four-player selection works, and two-player split-screen rendering has been
exercised. Each controller takes the next free player slot in connection
order. Full physical-controller Grand Prix, VS, battle, reconnect and
sustained three- and four-player performance remain open.

</details>

<a id="optional-mods-and-texture-packs"></a>
<details>
<summary><strong>How do I add texture packs and mods?</strong></summary>

SpaghettiPad supports compatible SpaghettiKart `.o2r`, ZIP and unpacked mods,
such as [MK64 Reloaded](https://evilgames.eu/texture-packs/mk64-reloaded.htm)
HD. Copy a pack into **Files → On My iPad/iPhone → SpaghettiPad → mods**, open
**••• → Enhancements → Mods**, tap **Check for New Packs** and enable it. Then
tap **Apply Changes and Close** and reopen the app. Each pack has its own
switch and explains any conflict. Character packs can layer over HD textures.
No texture pack is bundled, downloaded or redistributed by this project. See
[mods and texture packs](docs/MODS.md).

</details>

<details>
<summary><strong>SpaghettiPad crashed at launch or showed a black screen on iOS 27. What now?</strong></summary>

Version 0.2.1 fixed the SDK 27 launch crash and black game image. Rebuild with
PadMint so it uses the latest release, then install over your existing copy.
See the [SDK 27 investigation](docs/IOS27_STARTUP.md).

</details>

<details>
<summary><strong>Does SpaghettiPad require JIT or a jailbreak?</strong></summary>

No. It is a native arm64 source-port build. A sideloaded IPA still requires
normal iOS code signing, but gameplay does not require JIT.

</details>

<details>
<summary><strong>Is this an App Store or TestFlight release?</strong></summary>

No. App Store, TestFlight, AltStore PAL, AltStore Classic and SideStore
distribution have different signing, review, account and regional
requirements. None should be implied until that exact path is published and
tested.

</details>

## Report a problem

[Open an issue](https://github.com/chrissotraidis/spaghettipad/issues/new) with
your device and OS version, the SpaghettiPad version and build, touch or the
controller model you used, any texture packs or mods enabled, and the steps
that led to the problem. If the app closed, attach the reviewed Apple crash
report from **Settings → Privacy & Security → Analytics & Improvements →
Analytics Data**.

Never attach or request game data. That includes ROMs, `mk64.o2r` archives,
texture packs, saves, certificates and provisioning profiles.

## Build and contribute

Development uses an Apple Silicon Mac with full Xcode and the Homebrew
libraries above. The normal compile never reads your ROM. In a clean checkout:

```sh
scripts/check-repo-safety.sh
scripts/build-ios.sh --simulator
```

Signed device builds, packaging and the project map are in the build guide.

[Build instructions](docs/BUILDING.md) · [Source maintenance](docs/SOURCE_MAINTENANCE.md) ·
[Release checklist](docs/RELEASE_CHECKLIST.md) · [Technical debt](docs/TECH_DEBT.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for SpaghettiPad and its sibling projects, such as KartPad, BlueWake
and MeleePad. Ask about setup, building with PadMint and installing, share how
it runs on your device, and hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/spaghettipad/issues)
with your device, its OS version and the steps that led to it.

## License

This is a source-available integration repository, not a single, uniformly
licensed open-source distribution. Each upstream component retains its own
license and copyright. The pinned SpaghettiKart revision has no top-level
license. In [issue #731](https://github.com/HarbourMasters/SpaghettiKart/issues/731),
its maintainer pointed to the mk64 decomp's documented CC0-consent effort and to
the established distribution practice of other Harbour Masters ports.
SpaghettiPad's free, ROM-free recipe follows that community practice, but the
open consent issue is not a formal license for all SpaghettiKart code.
Commercial, paid-access and official-store rights remain unresolved. See
[RIGHTS_AND_LICENSES.md](RIGHTS_AND_LICENSES.md). No project grants rights to
Nintendo material or third-party texture packs.

SpaghettiPad exists because of SpaghettiKart, libultraship, Torch, SDL,
[SDL_GameControllerDB](https://github.com/mdqinc/SDL_GameControllerDB) and their
contributors. [MK64 Reloaded](https://evilgames.eu/texture-packs/mk64-reloaded.htm)
is an independent, optional user-supplied visual pack. All projects,
copyrights and trademarks belong to their respective owners.

## Legal

SpaghettiPad is an unofficial, fan-made project. It is not affiliated with,
endorsed by, or sponsored by Nintendo, Harbour Masters or the MK64 Reloaded
project. Mario Kart 64, Nintendo, Mario and related names and marks are
trademarks of Nintendo (and their respective owners). This repository contains
no game data, ROMs, or extracted assets. To use it, you need your own legally
obtained copy of the game, and you build it yourself on your own machine.
Please don't share game files or builds made from them.
