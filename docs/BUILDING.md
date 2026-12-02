# Build SpaghettiPad for iOS and iPadOS

SpaghettiPad consumes pinned maintained SpaghettiKart and libultraship source
branches plus unmodified Torch. See [source maintenance](SOURCE_MAINTENANCE.md)
for exact pins and update instructions. Local changes are rejected rather
than reset. The unmodified oracle has its own ignored source checkout.

## Install options

| Option | Status | What to do |
|---|---|---|
| Make your own IPA with PadMint | **Available** | On an Apple Silicon Mac with Xcode, or on [GitHub's free Mac](https://github.com/chrissotraidis/padmint#github-cloud-build-no-mac-needed) without one, [PadMint](https://github.com/chrissotraidis/padmint/releases/latest) builds SpaghettiPad from this repository's latest release and saves an unsigned IPA. Install it with AltStore Classic, SideStore or Sideloadly. See [Get started](../README.md#get-started). |
| Local iPhone/iPad build | **Available now** | Build and sign with your own Apple development team by following this guide. |
| Simulator | **Available now** | Use it for development and UI testing. It cannot replace physical-device acceptance. |
| App Store / TestFlight | **Not announced** | No App Store listing or public TestFlight exists. |

## Requirements

- an Apple Silicon Mac (M1 or newer) with full Xcode, its iOS platform and command-line tools
- [Homebrew](https://brew.sh)
- for physical-device installation: an Apple development team, a unique bundle
  identifier, and a registered iPhone or iPad
- for gameplay after installation: your own legally acquired Mario Kart 64
  US 1.0 big-endian `.z64`

The supported ROM has SHA-1:

```text
579c48e211ae952530ffc8738709f078d5dd215e
```

The PadMint recipe declares only `macos-arm64` as an experimental build host.
Windows, Linux, Intel Macs and phone-only builds are not currently supported by
that recipe. PadMint's Windows/Linux iOS support for KartPad does not extend to
SpaghettiPad. Sideloading an existing IPA and compiling one are separate steps.

Install the host build dependencies:

```sh
brew install cmake ninja pkgconf sdl2 glew nlohmann-json libpng \
  libzip tinyxml2 libogg libvorbis opus opusfile sdl2_net ripgrep
```

ROMs, `mk64.o2r`, imported texture packs, signing material, apps, and IPAs are
ignored local data. Never add them to Git.

## One-command build

From a clean SpaghettiPad checkout:

```sh
git clone https://github.com/chrissotraidis/spaghettipad.git
cd spaghettipad

scripts/build-ios.sh --simulator
```

The wrapper fetches the pinned sources, generates the ROM-free
`spaghetti.o2r`, verifies maintained source pins, configures Xcode, and builds
the arm64 Simulator app. A ROM is not a build input.

Build the unsigned arm64 device product with:

```sh
scripts/build-ios.sh --device
```

The result is `build-ios/Release-iphoneos/SpaghettiPad.app`. The wrapper audits
its platform, minimum OS, architecture, resources, clean archive content hash,
controller database hash, game-data boundary, and signing state. The content
hash covers every sorted path and its uncompressed bytes while ignoring
Torch's build-time ZIP timestamps.

## Version and identity

The defaults come from [`version.json`](../version.json):

| Field | Value |
|---|---|
| App version | `0.2.3` |
| Build number | `11` |
| Bundle identifier | `com.chrissotraidis.spaghettipad` |
| Minimum OS | iOS/iPadOS 15.0 |

Override them only for a deliberate build:

```sh
SPAGHETTIPAD_VERSION=0.2.1 \
SPAGHETTIPAD_BUILD_NUMBER=8 \
BUNDLE_ID=com.yourname.spaghettipad \
scripts/build-ios.sh --device
```

Versions must use numeric `major.minor.patch` form. Build numbers must be
positive integers.

## Sign for a physical device

Supply the development-team identifier shown in Xcode and a bundle identifier
you control:

```sh
DEVELOPMENT_TEAM=ABCDE12345 \
BUNDLE_ID=com.yourname.spaghettipad \
scripts/build-ios.sh --device
```

If automatic signing needs to register the device or create a profile, open
`build-ios/Spaghettify.xcodeproj`, select the `Spaghettify` scheme and your
device, then confirm the team under Signing & Capabilities.

Keep that bundle identifier unchanged for later update installs so iOS can
retain the app container. Before sharing a source snapshot or build, follow the
[release checklist](RELEASE_CHECKLIST.md).

On the Mac paired with the device, follow the
[physical-device acceptance workflow](HARDWARE_ACCEPTANCE.md) to install the
signed app and capture the Phase 6 ten-minute boot evidence.

Package a clean unsigned developer artifact:

```sh
scripts/package-ios.sh
```

This default command requires an unsigned app and refuses signed input.
The result is a personal-use build, not a cleared public download. Removing
the ROM and signing does not remove compiled game code. Hosted CI runs the
build, packaging and signing-rejection checks but does not upload this IPA.
Maintainers may explicitly require a valid signature and embedded profile
when packaging a locally signed app:

```sh
REQUIRE_SIGNED=1 scripts/package-ios.sh
```

Both modes reject Simulator products, ROMs, `mk64*.o2r`, `.otr`, a changed
`spaghetti.o2r`, and stale signing material. Signed mode also requires an
unexpired, decodable provisioning profile whose team and application
identifier authorize the signed bundle. The IPA carries the project rights
notice, discovered third-party licenses, and the pinned controller database's
Zlib notice.

The pinned SpaghettiKart revision has no top-level license. Upstream
[issue #731](https://github.com/HarbourMasters/SpaghettiKart/issues/731)
points to the mk64 decomp's open CC0-consent effort and the established
ROM-free binary practice of other Harbour Masters ports. That evidence supports
this free community preview, but an unsigned artifact does not create a formal
license or clear paid, commercial, App Store/TestFlight, or other official-store
distribution. Review [RIGHTS_AND_LICENSES.md](../RIGHTS_AND_LICENSES.md) before
redistributing a build.

## First launch

Launch SpaghettiPad once, then place your legally acquired supported ROM in
the Files-visible SpaghettiPad folder and return to the app. Extraction happens
inside the app container. The generated `mk64.o2r` remains local and is never
part of a build or published IPA.

Maintainers may instead use `scripts/generate-port-archive.sh` to create a
local `ref/mk64.o2r`, then copy that archive into the installed app's
Files-visible folder. `ref/` is ignored local storage. Never commit or upload
its contents.

Physical-device acceptance remains separate from a successful build. See the
[live proof queue](remaining-work.md) for the exact open hardware checks.

## Reproducible and ROM-free

```mermaid
flowchart LR
    A["SpaghettiPad scripts"] --> B["Pinned maintained source graph"]
    B --> D["ROM-free iOS app or unsigned IPA"]
    E["Your supported ROM"] --> F["Files-visible app folder"]
    D --> G["On-device validation and extraction"]
    F --> G
    G --> H["Local mk64.o2r and gameplay"]
    I["Optional user-supplied texture pack"] --> J["Files-visible mods folder"]
    J --> H
```

The normal compile never reads your ROM. `scripts/build-ios.sh` fetches exact
maintained source revisions, verifies clean inputs, generates the ROM-free
`spaghetti.o2r` through the separate oracle, and builds the app. Your game data
is introduced only after installation. The packager also rejects imported
texture packs and unexpected port archive contents. Version 0.2.1 build 8's
local validation hashes and hardware results are in
[SDK 27 validation](IOS27_STARTUP.md).

## Project map

| Path | Purpose |
|---|---|
| [`scripts/build-ios.sh`](../scripts/build-ios.sh) | Complete Simulator or device build |
| [`scripts/generate-port-archive.sh`](../scripts/generate-port-archive.sh) | Local-only ROM validation and `mk64.o2r` generation |
| [`scripts/package-ios.sh`](../scripts/package-ios.sh) | Audited unsigned/signed IPA packaging |
| [`scripts/check-repo-safety.sh`](../scripts/check-repo-safety.sh) | Tracked-asset, history, patch, script, and documentation gate |
| [`patches/`](../patches/) | Historical patch mapping; ordinary builds use maintained source commits |
| [`docs/BUILDING.md`](BUILDING.md) | Full build, signing, and package-audit guide |
| [`docs/INSTALL_IPA.md`](INSTALL_IPA.md) | Unsigned developer-preview installation boundary |
| [`docs/CONTROLLERS.md`](CONTROLLERS.md) | Controller ownership, default layout and local multiplayer |
| [`docs/TOUCH_CONTROLS.md`](TOUCH_CONTROLS.md) | Touch layout, editor and A hold assist |
| [`docs/MODS.md`](MODS.md) | Mods and texture packs |
| [`docs/HARDWARE_ACCEPTANCE.md`](HARDWARE_ACCEPTANCE.md) | Physical-device validation workflow |
| [`docs/RELEASE_CHECKLIST.md`](RELEASE_CHECKLIST.md) | Source and IPA publication gates |
| [`docs/remaining-work.md`](remaining-work.md) | Evidence ledger and remaining gates |
| [`RIGHTS_AND_LICENSES.md`](../RIGHTS_AND_LICENSES.md) | Project, upstream, and game-data rights boundary |

Generated source trees, builds, artifacts, ROMs, ROM-derived archives, texture
packs, device evidence, and signing identifiers are ignored and must never be
committed.
