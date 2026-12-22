<h1 align="center">LCS Recomp — Native Vulkan</h1>

<p align="center">
  <strong>The next chapter of Liberty City Stories on PC.</strong><br>
  Toward 100% decompilation and a fully native game runtime.
</p>

<p align="center">
  <a href="docs/native-vulkan/screenshots/elevated-road-dusk.webp">
    <img src="docs/native-vulkan/screenshots/elevated-road-dusk.webp" alt="Liberty City waterfront at dusk — Native Vulkan development build" width="100%">
  </a>
</p>

<p align="center">
  <strong>Native C++ · Vulkan · Work in progress</strong>
</p>

<p align="center">
  <a href="#development-direction">Development Direction</a> ·
  <a href="#current-progress">Current Progress</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#screenshot-gallery">Screenshot Gallery</a>
</p>

<p align="center">
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/tree/main">Current Recomp Project</a> ·
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/releases/latest">Download Current Public Beta</a> ·
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/discussions">Community Discussions</a>
</p>

---

> [!IMPORTANT]
> This branch is a development showcase for the new native Vulkan implementation. It is not a downloadable or fully playable Vulkan release. The existing DirectX 11 recompilation remains available on [main](https://github.com/NicoWayne95/lcs-ps2-recomp/tree/main).

## Development Direction

After v0.3.1, my main focus is the transition from the existing static recompilation approach to **100% decompilation and a fully native C++ implementation powered by Vulkan**.

This is not simply a DirectX 11-to-Vulkan renderer swap. The original PS2-specific execution paths are being studied and replaced with native implementations. The aim is to remove unnecessary overhead and build a more maintainable foundation for modern hardware, while preserving the original gameplay, missions, atmosphere and visual identity.

| | Current public beta | Native Vulkan project |
| :--- | :--- | :--- |
| Rendering | DirectX 11 | Native Vulkan renderer |
| Game execution | Static recompilation plus native systems | Complete native C++ implementation (goal) |
| PC features | Existing PC enhancements | Designed around native PC features |
| Asset layout | Current ISO preparation workflow | PC-style directory structure and IMG archives (planned) |
| Mod support | Existing texture replacement support | Dedicated Modloader and extensible asset workflow (planned) |
| Platforms | Windows x64 | Windows, with Linux/macOS runtime compatibility to be investigated |

## Current Progress

<p align="center">
  <a href="docs/native-vulkan/screenshots/arena-at-sunset.webp">
    <img src="docs/native-vulkan/screenshots/arena-at-sunset.webp" alt="Early Vulkan world rendering at sunset" width="100%">
  </a>
</p>

The new renderer is already running internally. The screenshots in this showcase were captured directly in the development build on **December 22, 2026**.

They demonstrate the current world-rendering work across streets, bridges, vegetation and city geometry under different lighting and atmospheric conditions, including daylight, sunset and nighttime.

The visible frame-rate overlay in some captures is an early development measurement of the scene being rendered. There is still substantial work ahead on the complete native game implementation.

> [!NOTE]
> These captures are from an unfinished development build, not a fully playable game or a controlled benchmark. The FPS shown in individual screenshots must not be interpreted as expected gameplay performance or minimum hardware requirements. Final performance and compatibility remain to be tested.

## Roadmap

### Native engine and performance

- Continue toward complete decompilation and native implementation of the original engine and gameplay systems.
- Build a native Vulkan rendering pipeline designed for efficient CPU and GPU workloads.
- Improve world streaming, visibility management, draw distance and resource handling.
- Develop reliable high-frame-rate behavior, native input and modern display support.
- Investigate older and low-end hardware compatibility independently of the current beta's AVX requirements.

### PC game structure and modding

- Adopt a PC-style game directory inspired by classic GTA PC releases.
- Reorganize user-provided game assets into IMG archives.
- Build a dedicated Modloader for flexible asset replacement and future mod support.

### Launcher and platform compatibility

- Build a lightweight cross-platform launcher for Windows, Linux and macOS.
- Investigate native runtime compatibility on Linux and macOS separately from launcher compatibility.
- Retain a clear workflow for preparing the game using a legally obtained supported copy.

The existing recompilation remains available, and maintenance fixes may still be released. The milestones above describe priorities rather than release commitments or completed features.

---

## Screenshot Gallery

All 20 screenshots were captured in the current internal Vulkan build. Click any image to open it at its original 2048 × 1152 resolution.

### Daylight & city detail

| **Bridge construction at golden hour** | **Misty waterfront and distant skyline** |
| :---: | :---: |
| [![Bridge construction at golden hour](docs/native-vulkan/screenshots/bridge-golden-hour.webp)](docs/native-vulkan/screenshots/bridge-golden-hour.webp) | [![Misty waterfront and distant skyline](docs/native-vulkan/screenshots/misty-waterfront.webp)](docs/native-vulkan/screenshots/misty-waterfront.webp) |

| **Chinatown gateway** | **Residential street in daylight** |
| :---: | :---: |
| [![Chinatown gateway](docs/native-vulkan/screenshots/chinatown.webp)](docs/native-vulkan/screenshots/chinatown.webp) | [![Residential street in daylight](docs/native-vulkan/screenshots/residential-street.webp)](docs/native-vulkan/screenshots/residential-street.webp) |

| **City avenue in daylight** | **Industrial road and power pylons** |
| :---: | :---: |
| [![City avenue in daylight](docs/native-vulkan/screenshots/city-avenue.webp)](docs/native-vulkan/screenshots/city-avenue.webp) | [![Industrial road and power pylons](docs/native-vulkan/screenshots/industrial-daylight.webp)](docs/native-vulkan/screenshots/industrial-daylight.webp) |

### Sunset & twilight

| **Elevated road and bridge at dusk** | **Curve sign and city sunset** |
| :---: | :---: |
| [![Elevated road and bridge at dusk](docs/native-vulkan/screenshots/elevated-road-dusk.webp)](docs/native-vulkan/screenshots/elevated-road-dusk.webp) | [![Curve sign and city sunset](docs/native-vulkan/screenshots/curve-at-sunset.webp)](docs/native-vulkan/screenshots/curve-at-sunset.webp) |

| **Arena and searchlights at sunset** | **Downtown towers against an orange sky** |
| :---: | :---: |
| [![Arena and searchlights at sunset](docs/native-vulkan/screenshots/arena-at-sunset.webp)](docs/native-vulkan/screenshots/arena-at-sunset.webp) | [![Downtown towers against an orange sky](docs/native-vulkan/screenshots/downtown-orange-sky.webp)](docs/native-vulkan/screenshots/downtown-orange-sky.webp) |

| **Callahan Bridge approach** | **Street-level view of glass towers** |
| :---: | :---: |
| [![Callahan Bridge approach](docs/native-vulkan/screenshots/callahan-approach.webp)](docs/native-vulkan/screenshots/callahan-approach.webp) | [![Street-level view of glass towers](docs/native-vulkan/screenshots/street-level-towers.webp)](docs/native-vulkan/screenshots/street-level-towers.webp) |

### Liberty City at twilight & night

| **Moonlit downtown avenue** | **Moon over the downtown skyline** |
| :---: | :---: |
| [![Moonlit downtown avenue](docs/native-vulkan/screenshots/moonlit-downtown.webp)](docs/native-vulkan/screenshots/moonlit-downtown.webp) | [![Moon over the downtown skyline](docs/native-vulkan/screenshots/night-skyline.webp)](docs/native-vulkan/screenshots/night-skyline.webp) |

| **Waterfront and lift bridge at night** | **Moonlit plaza and stars** |
| :---: | :---: |
| [![Waterfront and lift bridge at night](docs/native-vulkan/screenshots/waterfront-night.webp)](docs/native-vulkan/screenshots/waterfront-night.webp) | [![Moonlit plaza and stars](docs/native-vulkan/screenshots/moonlit-plaza.webp)](docs/native-vulkan/screenshots/moonlit-plaza.webp) |

| **Searchlights under green night clouds** | **Office district at night** |
| :---: | :---: |
| [![Searchlights under green night clouds](docs/native-vulkan/screenshots/searchlights-night.webp)](docs/native-vulkan/screenshots/searchlights-night.webp) | [![Office district at night](docs/native-vulkan/screenshots/office-district-night.webp)](docs/native-vulkan/screenshots/office-district-night.webp) |

| **Industrial district under night clouds** | **Skyscrapers at twilight** |
| :---: | :---: |
| [![Industrial district under night clouds](docs/native-vulkan/screenshots/industrial-night.webp)](docs/native-vulkan/screenshots/industrial-night.webp) | [![Skyscrapers at twilight](docs/native-vulkan/screenshots/skyscrapers-twilight.webp)](docs/native-vulkan/screenshots/skyscrapers-twilight.webp) |

---

## Frequently Asked Questions

**Is this a new version of v0.3.1?**

No. The existing public beta is based on static recompilation and DirectX 11. The Native Vulkan project is a separate development direction focused on complete native implementation.

**Can I download it yet?**

Not at the moment. The current public beta is available from the [release page](https://github.com/NicoWayne95/lcs-ps2-recomp/releases/latest). This branch documents the new project's development.

**Will it run faster on my PC?**

Reducing CPU and GPU overhead is a major goal. Improved support for lower-end hardware is also being investigated, but no particular frame rate or hardware configuration is guaranteed.

**Will it support mods?**

A native Modloader and a PC-style directory structure with IMG archives are planned.

**When will it be released?**

There is no release date. I want to validate the native game systems and their interaction properly before publishing a playable build.

## Independent Development

LCS Recomp is an independently maintained solo fan project developed in my spare time. AI-assisted development tools support implementation and debugging; project direction, architecture, testing, and release decisions remain my responsibility.

This project builds on the work documented in the [main project's credits](https://github.com/NicoWayne95/lcs-ps2-recomp/tree/main#credits).

## Legal Notice

This is an unofficial fan development project and is not affiliated with or endorsed by Rockstar Games, Take-Two Interactive, Sony or any other rights holder. Original game content and trademarks belong to their respective owners. No original game ISO or distributable original game asset archive is provided. Users must supply their own legally obtained supported copy of the game.

<p align="center">
  <strong>See you in Liberty City.</strong>
</p>
