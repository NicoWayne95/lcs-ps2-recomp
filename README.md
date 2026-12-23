<h1 align="center">Liberty City Stories. Recompiled for PC.</h1>

<p align="center">
  <img src="LCS_recomp2.png" alt="LCS Recomp — Unofficial Concept Artwork" width="320">
</p>

<p align="center">
  An unofficial native PC recompilation of<br>
  <strong>Grand Theft Auto: Liberty City Stories</strong><br>
  based on the original PlayStation 2 release.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows%20x64-0078D4?style=flat-square" alt="Windows x64">
  <img src="https://img.shields.io/badge/Renderer-DirectX%2011-0078D4?style=flat-square" alt="DirectX 11">
  <img src="https://img.shields.io/badge/Status-Public%20Beta-E97132?style=flat-square" alt="Public Beta">
  <img src="https://img.shields.io/badge/Development-Active-2ea44f?style=flat-square" alt="Active Development">
</p>

<p align="center">
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/releases/latest">
    <img src="https://img.shields.io/github/v/release/NicoWayne95/lcs-ps2-recomp?style=flat-square&label=Latest%20Release" alt="Latest Release">
  </a>
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/commits/main/">
    <img src="https://img.shields.io/github/last-commit/NicoWayne95/lcs-ps2-recomp/main?style=flat-square&label=Last%20Commit" alt="Last Commit">
  </a>
  <img src="https://img.shields.io/github/downloads/NicoWayne95/lcs-ps2-recomp/total?style=flat-square&label=Downloads" alt="Downloads">
  <img src="https://img.shields.io/github/stars/NicoWayne95/lcs-ps2-recomp?style=flat-square&label=Stars" alt="Stars">
  <img src="https://img.shields.io/github/issues/NicoWayne95/lcs-ps2-recomp?style=flat-square&label=Open%20Issues" alt="Open Issues">
</p>

<p align="center">
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/releases/latest">
    <img src="https://img.shields.io/badge/Download-Latest%20Release-238636?style=for-the-badge&logo=github" alt="Download Latest Release">
  </a>
  <a href="#installation">
    <img src="https://img.shields.io/badge/Getting%20Started-Installation-2878c7?style=for-the-badge" alt="Installation Guide">
  </a>
</p>

<p align="center">
  <a href="#project-status">Project Status</a> ·
  <a href="#latest-release">Latest Release</a> ·
  <a href="#development">Development</a> ·
  <a href="#features">Features</a> ·
  <a href="#performance">Performance</a>
</p>

<p align="center">
  <a href="#screenshots">Screenshots</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="#community">Community</a> ·
  <a href="#credits">Credits</a>
</p>

---
## The Next Chapter — Native Vulkan

> [!IMPORTANT]
> **My full development focus has now shifted to the Native Vulkan build.**
>
> The goal is a 100% native implementation of Liberty City Stories, based on complete decompilation and a Vulkan renderer, rather than continuing to extend the existing PS2 recompilation runtime.
>
> This is not simply a transition from DirectX 11 to Vulkan. It represents a fundamental redevelopment of the game's underlying architecture, engine systems and rendering pipeline.
>
> The current DirectX 11 public beta remains available for download. Bug fixes and maintenance updates may still be released as needed, but all major new features, architectural improvements and long-term development are now focused on Native Vulkan.

<p align="center">
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/tree/native-vulkan">
    <img src="https://img.shields.io/badge/Explore-Native%20Vulkan%20Development-2878c7?style=for-the-badge&logo=github" alt="Native Vulkan Development">
  </a>
</p>

---

### Current Development Focus

| Development Area | Priority | Status |
| :--- | :---: | :--- |
| Fully native game implementation | Primary | Active development |
| Native Vulkan renderer | Primary | Active development |
| Complete decompilation | Primary | Development goal |
| Native world rendering and streaming | High | Native implementation |
| Visibility, culling and LOD systems | High | Native implementation |
| Gameplay and engine systems | High | Native implementation |
| PC-style game directory | High | Planned |
| IMG-based asset management | High | Planned |
| Native Modloader and modding support | High | Planned |
| Cross-platform launcher | Medium | Planned |
| Native HDR rendering | Long-term | Planned |
| DirectX 11 public beta | Maintenance | Bug fixes as needed |

> [!NOTE]
> The Native Vulkan build is currently under active development and is not yet available as a public release.
>
> No release date has been announced.

---

## Welcome back to Liberty City!

**LCS Recomp** brings the PlayStation 2 version of Grand Theft Auto: Liberty City Stories to PC through static recompilation and a custom native runtime.

The project aims to preserve the original game's atmosphere, gameplay and visual identity while introducing optional enhancements for modern PC hardware.

Experience Liberty City with higher rendering resolutions, improved performance, modern input options, configurable graphics settings and optional HD texture replacements.

> [!IMPORTANT]
> **Independent Solo Development**
>
> LCS Recomp is an independent fan project developed and maintained in my spare time.
>
> I define the project's direction, technical architecture, features, development priorities and implementation strategies.

> [!NOTE]
> **AI-Assisted Development**
>
> This project uses **Anthropic's Claude** and local language models as development tools to accelerate code implementation.
>
> - **My responsibilities:** Project planning, technical concepts, architectural decisions, problem-solving, feature design, optimization strategies, code review, testing and release management.
> - **AI assistance:** Writing, modifying and analyzing code based on my technical requirements and instructions.
>
> I decide what is implemented, changed, redesigned or removed, and how existing systems should be improved. No architectural, technical or project-related decisions are delegated to AI.
>
> AI is a tool used to accelerate development, not an autonomous developer. The project's direction, creative and technical decisions, quality control and final responsibility remain entirely mine.

> [!WARNING]
> LCS Recomp is currently in **Public Beta**.
>
> Bugs, crashes, compatibility issues and incomplete features may still occur.
>
> You must provide your own supported PlayStation 2 game ISO. Original game files are not included.

---

## <a id="project-status"></a>Project Status


<div align="center">

<table>
  <tr>
    <td align="center" valign="top" width="240">
      <strong>Latest Public Release</strong>
      <br><br>
      <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/releases/latest">
        <img src="https://img.shields.io/github/v/release/NicoWayne95/lcs-ps2-recomp?style=for-the-badge&label=Version&color=2ea44f" alt="Latest Release">
      </a>
      <br><br>
      Available for download
    </td>
    <td align="center" valign="top" width="240">
      <strong>Current Development</strong>
      <br><br>
      <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/tree/native-vulkan">
  <img src="https://img.shields.io/badge/Development-Native%20Vulkan-2878c7?style=for-the-badge" alt="Native Vulkan Development">
</a>
      <br><br>
      Internal development build
    </td>
    <td align="center" valign="top" width="240">
      <strong>Project Activity</strong>
      <br><br>
      <img src="https://img.shields.io/badge/Development-Active-2ea44f?style=for-the-badge" alt="Active Development">
      <br><br>
      Continuous improvements
    </td>
  </tr>
</table>

</div>


### Current Development Focus

| Development Area | Priority | Status |
| :--- | :---: | :--- |
| Performance optimization | High | Ongoing |
| Stability and compatibility | High | Ongoing |
| Memory management | High | Planned |
| Mouse aiming accuracy | High | Investigating |
| PC menu improvements | High | Development build |
| Launcher redesign | Medium | Planned |
| Extended world draw distance | Medium | Planned |
| Native HDR rendering | Long-term | Planned |

<p align="center">
  <a href="#development"><strong>Development Activity</strong></a> ·
  <a href="#roadmap"><strong>Project Roadmap</strong></a> ·
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/issues"><strong>Issue Tracker</strong></a>
</p>

---

## <a id="latest-release"></a>Latest Public Release

<p align="center">
  <img src="docs/updates/v0.3.1/screenshots/LCs_Recomp.png" width="100%" alt="LCS Recomp v0.3.1 — Holiday Update">
</p>

<h3 align="center">v0.3.1 — Holiday Update</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Released-December%2022%2C%202026-555555?style=flat-square" alt="Release Date">
  <img src="https://img.shields.io/badge/Status-Available-2ea44f?style=flat-square" alt="Available">
</p>

**Welcome back to Liberty City!**

Just in time for the holidays, LCS Recomp v0.3.1 introduces the biggest update yet: extended world draw distances, native widescreen and ultrawide support, completely rebuilt keyboard and mouse controls, significant performance improvements and a wide range of new PC features.

This update also marks a major milestone in the project and lays the groundwork for the next phase of native development.

### Update Highlights

| Graphics & Rendering | Gameplay & Controls |
| :--- | :--- |
| Extended world distance up to 2,500 meters | Completely rebuilt native keyboard and mouse controls |
| Adjustable LOD distance up to 300% | Fully customizable in-game key bindings |
| Native widescreen and ultrawide up to 48:9 | Crouching support |
| Native world geometry rendering | PC-style keyboard cheats |
| Expanded HD world texture support | Mouse-controlled map navigation |
| Customizable HUD layouts | Improved high-FPS gameplay |
| Expanded graphics and display settings | 240 FPS limiter and uncapped frame rates |

| Performance & Technology | PC Features & Customization |
| :--- | :--- |
| Native traffic pathfinding | Built-in trainer |
| Native collision calculations for supported paths | Free camera with controller support |
| Native texture lookup and processing | Redesigned Recomp overlay |
| Optimized CPU and GPU workloads | 13 selectable overlay themes |
| Improved model and texture caching | Custom startup movies |
| Improved frame pacing | Lossless PNG screenshots |
| Reduced PS2 hardware dependencies | Optional blue beta Police and Enforcer vehicles |

### Extended World Distance

The new native world rendering path allows supported static geometry to remain visible at considerably greater distances. The following comparisons show the difference in building detail, bridge construction, vegetation and distant skyline visibility across six matching viewpoints, during daylight, sunset and nighttime.

| Scene | Standard Draw Distance | Extended Native World Distance |
| :--- | :---: | :---: |
| **Bridge Construction** | [![Bridge Construction — Standard](docs/updates/v0.3.1/screenshots/draw-distance-comparison/bridge-construction-standard.webp)](docs/updates/v0.3.1/screenshots/draw-distance-comparison/bridge-construction-standard.webp) | [![Bridge Construction — Extended](docs/updates/v0.3.1/screenshots/draw-distance-comparison/bridge-construction-extended.webp)](docs/updates/v0.3.1/screenshots/draw-distance-comparison/bridge-construction-extended.webp) |
| **Waterfront Road at Sunset** | [![Waterfront Road at Sunset — Standard](docs/updates/v0.3.1/screenshots/draw-distance-comparison/waterfront-road-sunset-standard.webp)](docs/updates/v0.3.1/screenshots/draw-distance-comparison/waterfront-road-sunset-standard.webp) | [![Waterfront Road at Sunset — Extended](docs/updates/v0.3.1/screenshots/draw-distance-comparison/waterfront-road-sunset-extended.webp)](docs/updates/v0.3.1/screenshots/draw-distance-comparison/waterfront-road-sunset-extended.webp) |
| **Harbour Skyline at Sunset** | [![Harbour Skyline at Sunset — Standard](docs/updates/v0.3.1/screenshots/draw-distance-comparison/harbour-skyline-sunset-standard.webp)](docs/updates/v0.3.1/screenshots/draw-distance-comparison/harbour-skyline-sunset-standard.webp) | [![Harbour Skyline at Sunset — Extended](docs/updates/v0.3.1/screenshots/draw-distance-comparison/harbour-skyline-sunset-extended.webp)](docs/updates/v0.3.1/screenshots/draw-distance-comparison/harbour-skyline-sunset-extended.webp) |
| **Hillside Waterfront at Night** | [![Hillside Waterfront at Night — Standard](docs/updates/v0.3.1/screenshots/draw-distance-comparison/hillside-waterfront-night-standard.webp)](docs/updates/v0.3.1/screenshots/draw-distance-comparison/hillside-waterfront-night-standard.webp) | [![Hillside Waterfront at Night — Extended](docs/updates/v0.3.1/screenshots/draw-distance-comparison/hillside-waterfront-night-extended.webp)](docs/updates/v0.3.1/screenshots/draw-distance-comparison/hillside-waterfront-night-extended.webp) |
| **City Skyline at Night** | [![City Skyline at Night — Standard](docs/updates/v0.3.1/screenshots/draw-distance-comparison/city-skyline-night-standard.webp)](docs/updates/v0.3.1/screenshots/draw-distance-comparison/city-skyline-night-standard.webp) | [![City Skyline at Night — Extended](docs/updates/v0.3.1/screenshots/draw-distance-comparison/city-skyline-night-extended.webp)](docs/updates/v0.3.1/screenshots/draw-distance-comparison/city-skyline-night-extended.webp) |
| **Elevated Road** | [![Elevated Road — Standard](docs/updates/v0.3.1/screenshots/draw-distance-comparison/elevated-road-standard.webp)](docs/updates/v0.3.1/screenshots/draw-distance-comparison/elevated-road-standard.webp) | [![Elevated Road — Extended](docs/updates/v0.3.1/screenshots/draw-distance-comparison/elevated-road-extended.webp)](docs/updates/v0.3.1/screenshots/draw-distance-comparison/elevated-road-extended.webp) |

*Screenshots captured from matching viewpoints. Traffic, pedestrians and other changing world effects may differ between captures. Click any image to view it in full resolution.*

<p align="center">
  <a href="docs/updates/v0.3.1/README.md">
    <img src="https://img.shields.io/badge/Explore-Update%20Showcase-2878c7?style=for-the-badge" alt="Update Showcase">
  </a>
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/releases/tag/v0.3.1">
    <img src="https://img.shields.io/badge/View-Full%20Patch%20Notes-2878c7?style=for-the-badge&logo=github" alt="Full Patch Notes">
  </a>
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/releases/latest">
    <img src="https://img.shields.io/badge/Download-Latest%20Release-238636?style=for-the-badge&logo=github" alt="Download Latest Release">
  </a>
</p>

> [!IMPORTANT]
> v0.3.1 remains a Public Beta. Some features require further testing, particularly extended world rendering, ultrawide configurations and gameplay timing at high frame rates.

> [!TIP]
> Already have LCS Recomp installed? Back up your savegames and follow the update instructions provided with the latest release.

**Happy Holidays and enjoy your return to Liberty City!**

---

## <a id="development"></a>Development Activity

### The Next Chapter — Fully Native Development

v0.3.1 marks the final major update built around the current development approach. Future major development will focus on **100% decompilation and a fully native game implementation**, with maintenance and bug fixes for the existing beta still possible.

Static recompilation has provided the foundation for bringing Liberty City Stories to PC. The next phase focuses on understanding the remaining game systems and replacing PS2-specific processing and hardware dependencies with native implementations designed for modern platforms.

The goal is to preserve the original gameplay, missions and visual identity while building a more maintainable, extensible PC runtime.

| Development Area | Direction |
| :--- | :--- |
| Decompilation | Analyze and document the remaining original game functions |
| Native Game Code | Implement remaining gameplay and engine systems as native PC code |
| Rendering | Reduce remaining PS2-specific graphics processing and dependencies |
| Game Directory | Adopt a PC-style game directory inspired by classic GTA PC releases |
| Asset Management | Reorganize user-provided game assets into IMG archives |
| Modding | Develop a native Modloader and an extensible modding workflow |
| Launcher | Build a new, lightweight cross-platform launcher |
| Platforms | Lay the groundwork for future Linux and macOS runtime support |

> [!NOTE]
> These are development goals, not features of v0.3.1 or confirmed release commitments. The current version still uses recompiled PS2 game code alongside native systems. A cross-platform launcher does not imply native game runtime support on every platform.

<p align="center">
  <a href="#roadmap"><strong>Development Roadmap</strong></a> ·
  <a href="docs/updates/v0.3.1/README.md">v0.3.1 Showcase</a> ·
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/commits/main/">Repository Activity</a> ·
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/discussions">Discussions</a>
</p>

---

## <a id="features"></a>Key Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Graphics & Display</h3>
      <ul>
        <li>DirectX 11 rendering</li>
        <li>Original PS2 resolution and scalable internal resolution</li>
        <li>Native aspect ratios from 4:3 to 48:9</li>
        <li>World draw distance up to 2,500 m</li>
        <li>Adjustable LOD distance</li>
        <li>SMAA, SMAA 2X and SMAA 4X</li>
        <li>16× anisotropic filtering</li>
        <li>Configurable reflections, trails, glow and HDR output</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>Performance & Gameplay</h3>
      <ul>
        <li>Open-world gameplay, original missions and cutscenes</li>
        <li>240 FPS frame limiter and uncapped mode</li>
        <li>Native pathfinding and supported collision calculations</li>
        <li>Native world geometry and texture processing</li>
        <li>Improved particle and gameplay timing</li>
        <li>Optimized frame pacing and resource management</li>
        <li>Crouching support and PC-style keyboard cheats</li>
        <li>Local savegames and backups</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Controls & Input</h3>
      <ul>
        <li>Rebuilt native keyboard and mouse input</li>
        <li>38 configurable on-foot and vehicle actions</li>
        <li>Up to three bindings per action</li>
        <li>Separate mouse aiming sensitivity</li>
        <li>Dynamic input prompts and mouse-driven map navigation</li>
        <li>Mouse wheel weapon selection, radio switching and scope zoom</li>
        <li>Xbox and PlayStation controller support</li>
        <li>Adjustable aim stick sensitivity and rumble</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>PC Enhancements</h3>
      <ul>
        <li>Expanded in-game settings menu</li>
        <li>HD HUD and world texture pack compatibility</li>
        <li>Three customizable HUD layouts</li>
        <li>Built-in trainer and free camera</li>
        <li>13 Recomp overlay themes</li>
        <li>Compact FPS display and performance diagnostics</li>
        <li>Lossless PNG screenshots</li>
        <li>Custom boot movies and optional beta police vehicles</li>
      </ul>
    </td>
  </tr>
</table>

<p align="center">
  <a href="docs/FEATURES.md">
    <img src="https://img.shields.io/badge/Explore-PC%20Features%20%26%20Settings-2878c7?style=for-the-badge" alt="Explore PC Features">
  </a>
</p>

<details>
<summary><strong>In-Game Settings & Controls</strong></summary>

| Menu | Options |
| :--- | :--- |
| Screen Settings | Resolution, monitor, display mode, aspect ratio, synchronization, frame limiter and brightness |
| Graphic Settings | Draw distance, anti-aliasing, texture filtering, reflections, trails and glow |
| HDR Settings | Paper white, peak brightness, highlights, highlight start and saturation |
| Interface Settings | HUD visibility and layout, text size, subtitles |
| Controller Setup | Layout, inversion, prompts, aim stick sensitivity and rumble |
| Keyboard & Mouse | On-foot and vehicle bindings, mouse sensitivity and separate aiming sensitivity |
| Extras | HD textures, Beta Police Cars and Body Follows Aim |

Display categories include Restore Defaults. Settings are persisted in `lcs.ini`.

</details>

<details>
<summary><strong>HD Texture Pack Support</strong></summary>

Compatible PCSX2 texture replacements can be loaded directly by LCS Recomp, without PCSX2 installed. v0.3.1 expands support to world textures, including supported geometry in the native renderer.

- PNG and DDS (BC1, BC2, BC3 and BC7), including embedded DDS mipmaps.
- Original hash-based texture filenames must be kept intact.
- PNG takes priority when both formats exist for the same texture hash.
- HD textures can be enabled or disabled during gameplay via **Display → Extras → HD Textures**.

Place the replacement files in:

```text
game/
├── lcs.ini
└── textures/
    └── SLUS-21423/
        └── replacements/
            └── ...
```

Region-suffixed textures and separately supplied mip levels are not yet supported; some pixel fonts retain their original appearance. Texture packs are optional and are not distributed with LCS Recomp.

</details>

<details>
<summary><strong>HDR Output — Stage 1</strong></summary>

Configurable HDR presentation is available on compatible displays. v0.3.1 adds a live SDR preview for comparing the effect of HDR settings.

The current implementation enhances the original SDR presentation. It is not a fully native HDR renderer, and HUD brightness is still affected by HDR. Enabling or disabling HDR output requires a game restart.

</details>

<details>
<summary><strong>Trainer, Free Camera & Recomp Overlay</strong></summary>

| Shortcut | Function |
| :--- | :--- |
| F1 | Help |
| F2 | Video / HUD settings |
| F3 | Trainer |
| F4 | Performance overlay / compact FPS / off |
| F8 | Free camera |
| F9 | Toggle HUD |
| F12 | Lossless PNG screenshot |
| Ctrl + F10 | Developer diagnostics |

The trainer includes vehicle spawning and favorites, weapons, weather, time, wanted level and other gameplay adjustments. Free camera supports mouse and keyboard and compatible controllers. The most recent trainer layout and persistence improvements still require verification.

</details>

<details>
<summary><strong>Native Audio & Video</strong></summary>

Native playback supports the original radio stations, music, sound effects, dialogue, mission and cutscene audio and introductory movies.

Custom startup movies can be placed in the game's `movies/` directory as `Logo.mpg` and `GTAtitles.mpg` (also `.mpeg`). If a replacement cannot be loaded, the original movie is used.

</details>

---

## <a id="performance"></a>Rendering & Performance

v0.3.1 reduces overhead in the remaining PS2-oriented execution paths while expanding the amount of work handled natively by the PC runtime.

### Performance Benchmarks

| Test Scenario | Before | v0.3.1 Development Benchmark |
| :--- | ---: | ---: |
| Portland Tunnel | 47–59 FPS | **130–180 FPS** |
| Busy city scene | 127 FPS | **156 FPS** |
| Red Light District / Pay 'n' Spray | 132–139 FPS | **157–173 FPS** |
| World distance 2,500 m, 200% internal resolution, SMAA | Not available | **174–210 FPS** |

<sub>Internal measurements collected on a Ryzen 9 9950X3D, NVIDIA GeForce RTX 4090 and 64 GB DDR5 system. The Pay 'n' Spray follow-up also had more vehicles on screen. Results describe specific scenes and configurations, not guaranteed performance on all hardware.</sub>

### Resource Management

| Affected Cache | Before | After |
| :--- | ---: | ---: |
| Cached models | 156,000 | **2,485** |
| Cached textures | 9,063 | **3,401** |
| Rigid mesh cache | 490 MB | **5 MB** |

These figures refer to individual resource caches, not total game memory usage. Adaptive RAM/VRAM budgets and background preloading remain subject to further testing.

<details>
<summary><strong>Native Engine Improvements</strong></summary>

- Native path searches reduce traffic-generation overhead.
- Supported sphere and line collision calculations execute natively.
- Cached GPU textures are reused without redundant PS2 texture transfers.
- World geometry is loaded directly from the original island files into shared GPU buffers.
- Native visibility checks, geometry batching and GPU clipping reduce unnecessary rendering.
- Invisible ferry smoke is skipped and particle timing is corrected.
- Cache deduplication and incremental cleanup reduce frame-time spikes.
- PS2 clock synchronization has been improved.
- Detection of AMD X3D cache cores and Intel P-cores is implemented; wider CPU testing is pending.

The extended world renderer currently focuses on supported static geometry on the current island. The original execution paths remain in use where native replacements are not yet ready. Additional near-world rendering, prop visibility, instancing and multithreaded visibility changes require validation.

</details>

<details>
<summary><strong>Historical v0.3.0 Benchmarks</strong></summary>

| Test Scenario | Previous Build | v0.3.0 Development Benchmark |
| :--- | ---: | ---: |
| Portland Police Station — heavy traffic | ~130 FPS | ~210–225 FPS |
| Frame time in the same scene | ~7.5–7.8 ms | ~4.5–4.8 ms |
| Frames exceeding 10 ms in an isolated test | 3.3% | 0.1% |

These historical tests may use different settings and should not be combined with the v0.3.1 benchmarks to calculate a general performance gain.

[Full v0.3.0 release notes](https://github.com/NicoWayne95/lcs-ps2-recomp/releases/tag/v0.3.0)

</details>

<details>
<summary><strong>CPU Compatibility</strong></summary>

The existing launcher selects an AVX or AVX2 build according to the supported CPU capabilities. Compatibility and performance on older hardware still require wider testing. The frame-rate limiter now includes 240 FPS and a genuinely uncapped mode; high-FPS gameplay is not fully validated.

</details>

---

## <a id="screenshots"></a>Screenshots

> [!NOTE]
> Screenshots include optional third-party HD HUD texture packs and development builds. Texture packs are not included with LCS Recomp.

### Liberty City

<p align="center">
  <a href="docs/updates/v0.3.1/screenshots/showcase-city-sunset.png">
    <img src="docs/updates/v0.3.1/screenshots/showcase-city-sunset.png" width="100%" alt="Liberty City at sunset">
  </a>
</p>

| Shopping District | Downtown |
| :---: | :---: |
| [![Shopping District](docs/updates/v0.3.1/screenshots/showcase-shopping-district.png)](docs/updates/v0.3.1/screenshots/showcase-shopping-district.png) | [![Downtown](docs/updates/v0.3.1/screenshots/showcase-downtown.png)](docs/updates/v0.3.1/screenshots/showcase-downtown.png) |
| [![Ferry at sunset](docs/updates/v0.3.1/screenshots/showcase-ferry-sunset.png)](docs/updates/v0.3.1/screenshots/showcase-ferry-sunset.png) | [![Pay n Spray](docs/updates/v0.3.1/screenshots/showcase-pay-n-spray.png)](docs/updates/v0.3.1/screenshots/showcase-pay-n-spray.png) |

### PC Features & Settings

| Screen Settings | Graphic Settings |
| :---: | :---: |
| [![Screen Settings](docs/updates/v0.3.1/screenshots/menu-screen-settings.png)](docs/updates/v0.3.1/screenshots/menu-screen-settings.png) | [![Graphic Settings](docs/updates/v0.3.1/screenshots/menu-graphics-settings.png)](docs/updates/v0.3.1/screenshots/menu-graphics-settings.png) |
| [![HDR Settings](docs/updates/v0.3.1/screenshots/menu-hdr-settings.png)](docs/updates/v0.3.1/screenshots/menu-hdr-settings.png) | [![Controller Settings](docs/updates/v0.3.1/screenshots/menu-controller-setup.png)](docs/updates/v0.3.1/screenshots/menu-controller-setup.png) |

<p align="center">
  <a href="docs/GALLERY.md">
    <img src="https://img.shields.io/badge/View-Full%20Screenshot%20Gallery-2878c7?style=for-the-badge" alt="View Full Screenshot Gallery">
  </a>
  <a href="docs/updates/v0.3.1/README.md">
    <img src="https://img.shields.io/badge/View-v0.3.1%20Showcase-2878c7?style=for-the-badge" alt="v0.3.1 Showcase">
  </a>
</p>

---

## <a id="installation"></a>Getting Started

### System Requirements

| Requirement | Details |
| :--- | :--- |
| Operating System | Windows 10 / Windows 11 (64-bit) |
| Graphics API | DirectX 11 |
| CPU | AVX-capable x64 processor |
| CPU Optimization | Automatic AVX / AVX2 selection |
| Game Version | PlayStation 2 — USA / NTSC-U |
| Game ID | SLUS-21423 |
| Required Game Files | Original supported ISO |
| Launcher Runtime | Microsoft Edge WebView2 |
| Internet Connection | Required for initial preparation and updates |

Definitive minimum and recommended CPU, GPU and RAM specifications have not yet been established through broad hardware testing.

> [!IMPORTANT]
> Only the supported USA / NTSC-U PlayStation 2 version is currently supported.
>
> Other regional versions and the PSP release are not supported.

### Quick Installation

1. Download the latest portable release.
2. Extract the archive into a writable folder.
3. Follow the included `START-HERE.txt`.
4. Start the LCS Recomp Launcher.
5. Open the Installation section.
6. Select and validate your original supported PS2 ISO.
7. Choose your installation directory.
8. Select **Prepare game**.
9. After preparation is complete, open Home and select **Play**.

No manual compilation or programming knowledge is required for normal installation.

<p align="center">
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/releases/latest">
    <img src="https://img.shields.io/badge/Download-LCS%20Recomp-238636?style=for-the-badge&logo=github" alt="Download LCS Recomp">
  </a>
</p>

<details>
<summary><strong>Updating an Existing Installation</strong></summary>

<br>

1. Open the existing LCS Recomp Launcher.
2. Check for available updates.
3. Install the latest compatible game update following the release instructions.
4. Allow download, verification and preparation to complete.
5. Start the game normally.

Launcher updates and game updates are separate.

Backing up savegames before major updates is recommended.

</details>

<details>
<summary><strong>Recommended Gameplay Settings</strong></summary>

<br>

| Setting | Recommendation |
| :--- | :--- |
| Frame Rate | 60 FPS as a conservative baseline |
| Input Device | Keyboard & mouse or controller |
| Controller Layout | Classic |
| Resolution | Adjust according to available performance |
| Anti-Aliasing | SMAA |
| Texture Filtering | Adjust according to GPU performance |
| HD Textures | Optional |
| HDR | Optional on compatible displays |

Higher frame rates remain experimental in some gameplay scenarios. If a mission or mechanic behaves unexpectedly, retry at 30 or 60 FPS.

</details>

<details>
<summary><strong>Troubleshooting & Launcher Requirements</strong></summary>

<br>

### Microsoft Edge WebView2

The current launcher requires Microsoft Edge WebView2 Runtime.

If the launcher fails to start or displays an empty window, the runtime may need to be installed.

[Download Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)

### Windows SmartScreen

The distributed executables are not currently Windows code-signed.

Windows may display an unknown publisher warning.

Only download LCS Recomp from the official repository and verify downloaded files before execution.

</details>

---

## Known Issues & Limitations

| Area | Current Limitation |
| :--- | :--- |
| Keyboard & Mouse | Crosshair accuracy and selected camera and scope behavior still require verification |
| High-FPS Gameplay | Some mission timers, animations, physics and gameplay mechanics require further testing |
| World Rendering | Extended detailed geometry primarily covers the current island; dynamic objects and some LOD transitions remain limited |
| Aspect Ratios | 16:9 has been tested; other ratios require further validation |
| Performance | Dense traffic, visible smoke and fire may still limit performance, especially at high internal resolution |
| Memory | Growth during extended free-camera sessions is under investigation |
| HDR | HUD brightness still follows HDR settings; the pipeline is not fully native HDR |
| HD Textures | Region-suffixed files, separate mip levels and some pixel fonts remain unsupported |
| Hardware | Wider CPU and GPU compatibility and CPU-affinity testing are required |
| Rendering | A localized dark road in Staunton remains under investigation |

For current issues and troubleshooting, check the [issue tracker](https://github.com/NicoWayne95/lcs-ps2-recomp/issues). If a gameplay bug occurs at high FPS, test whether it also occurs at 30 or 60 FPS.

<p align="center">
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/issues">
    <img src="https://img.shields.io/badge/View-Known%20Issues-E97132?style=for-the-badge&logo=github" alt="Known Issues">
  </a>
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/issues/new/choose">
    <img src="https://img.shields.io/badge/Report-a%20Bug-555555?style=for-the-badge&logo=github" alt="Report a Bug">
  </a>
</p>

---

## <a id="roadmap"></a>Development Roadmap

<p align="center">
  <img src="docs/features/roadmap-banner.png" width="100%" alt="LCS Recomp Development Roadmap">
</p>

### Phase 1 — Decompilation & Native Engine

- Continue toward complete decompilation and a clean, maintainable native codebase.
- Replace remaining PS2 hardware-dependent execution paths with native implementations.
- Preserve original mission behavior, game logic, rendering accuracy and asset compatibility.
- Rework remaining systems, including vehicle and pedestrian rendering, animation and skinning, dynamic lighting, audio processing and graphics effects.
- Continue profiling, stability testing and support for older hardware.

### Phase 2 — PC Game Structure & Mod Support

- Introduce a directory structure inspired by the original GTA PC releases.
- Reorganize game assets extracted from the user's own supported ISO into IMG archives.
- Implement a native Modloader and improve asset inspection and replacement workflows.
- Support flexible modding while keeping an unmodified baseline available.

### Phase 3 — New Launcher & Platform Support

- Build a lighter launcher with a cleaner interface and streamlined game preparation.
- Improve dependency handling, download and update workflows, progress reporting and recovery.
- Develop a cross-platform launcher for Windows, Linux and macOS.
- Investigate native runtime and renderer support on additional platforms independently of launcher support.

### Ongoing Beta Maintenance

Bug fixes, community feedback, gameplay timing corrections, performance optimization and compatibility testing remain important. Future public maintenance builds of the current beta may be released as needed.

> [!NOTE]
> The phases describe development priorities rather than a fixed schedule. Complete decompilation, a fully native runtime, mod support and platform expansion are goals, not completed features of v0.3.1. No release dates are promised.

---

## <a id="documentation"></a>Documentation & Resources

| Resource | Description |
| :--- | :--- |
| [v0.3.1 Holiday Update](https://github.com/NicoWayne95/lcs-ps2-recomp/releases/tag/v0.3.1) | Latest release and full patch notes |
| [v0.3.1 Showcase](docs/updates/v0.3.1/README.md) | Development screenshots and technical background |
| [PC Feature Showcase](docs/FEATURES.md) | PC controls, display options and enhancements |
| [Screenshot Gallery](docs/GALLERY.md) | Gameplay and visual comparisons |
| [Release History](https://github.com/NicoWayne95/lcs-ps2-recomp/releases) | Previous public builds and release notes |
| [Issue Tracker](https://github.com/NicoWayne95/lcs-ps2-recomp/issues) | Bug reports, compatibility and features |
| [Community Discussions](https://github.com/NicoWayne95/lcs-ps2-recomp/discussions) | Feedback and development discussions |

---

## <a id="community"></a>Community & Feedback

Community testing is one of the most valuable ways to improve LCS Recomp.

I'm particularly interested in real-world performance results on older and mid-range hardware.

### Help Improve LCS Recomp

- Report reproducible bugs.
- Share performance results.
- Test different hardware configurations.
- Report mission and cutscene issues.
- Provide controller compatibility feedback.
- Share screenshots and recordings.
- Suggest technical improvements.

<details>
<summary><strong>Recommended Performance Report Format</strong></summary>

<br>

| Information | Example |
| :--- | :--- |
| Game Version | v0.3.1 |
| CPU | AMD Ryzen 5 5600X |
| GPU | NVIDIA RTX 3060 |
| RAM | 16 GB |
| Windows Version | Windows 11 |
| Resolution | 1920 × 1080 |
| Internal Resolution | 100% |
| FPS Target | 60 FPS |
| Anti-Aliasing | SMAA |
| HD Textures | Disabled |
| HDR | Disabled |
| Average FPS | 65 FPS |
| 1% Low | 42 FPS |
| RAM / VRAM Usage | Measured values |
| Test Location | Portland Police Station |
| Issue | Frame drops in heavy traffic |

Comparisons between releases are especially helpful when using identical graphics settings and test locations.

</details>

<p align="center">
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/discussions">
    <img src="https://img.shields.io/badge/Community-Discussions-2878c7?style=for-the-badge&logo=github" alt="Community Discussions">
  </a>
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/issues">
    <img src="https://img.shields.io/badge/Feedback-Report%20an%20Issue-555555?style=for-the-badge&logo=github" alt="Report an Issue">
  </a>
</p>

---

## Source Code & Development

LCS Recomp builds upon existing open-source recompilation projects and incorporates custom native implementations and runtime improvements. The next development phase aims to progressively replace PS2-dependent systems with thoroughly understood, maintainable native code.

Development priorities include:

- Complete decompilation and native implementation.
- Cleaner code organization and reproducible builds.
- Technical documentation, profiling and practical validation.
- Expanded automated testing and compatibility checks.
- Consistent third-party attribution and separation of copyrighted assets from distributable code.

LCS Recomp remains an independently maintained solo hobby project. AI tools assist with code implementation, research and debugging; project direction, architecture, testing and release decisions remain my responsibility.

---

## <a id="credits"></a>Credits

LCS Recomp builds upon the work of existing open-source projects and their contributors.

| Project | Contribution | License |
| :--- | :--- | :--- |
| [PS2Recomp — ran-j](https://github.com/ran-j/PS2Recomp) | Static PS2 recompilation and foundational runtime | GPL-3.0 |
| [GTA Vice City Stories Recomp — gothamor](https://github.com/gothamor/gta-vcs-recomp) | Technical reference and derived runtime components | GPL-3.0 |
| [HCTP Recomp — BigDaddyJRich](https://github.com/BigDaddyJRich/hctp-recomp) | VU1 recompilation foundation | GPL-3.0 |
| [Kenney Input Prompts](https://kenney.nl/assets/input-prompts) | Controller, keyboard and mouse icon assets | CC0 1.0 |

<details>
<summary><strong>Detailed Third-Party Attribution</strong></summary>

<br>

### PS2Recomp

Provides the static PlayStation 2 recompiler and foundational runtime used by LCS Recomp.

### GTA: Vice City Stories Recomp

Serves as an important technical reference and foundation for LCS Recomp.

Parts of the runtime are derived from this project, including:

- World rendering.
- Native HLE world rendering paths.
- Native audio playback.
- Native movie playback.
- Frame presentation.
- Runtime improvements built on top of PS2Recomp.

### HCTP Recomp

Provides the foundation for the VU1 recompiler used within LCS Recomp.

### Kenney

Provides controller, keyboard and mouse icon assets used by the adaptive input prompt system.

### HD Texture Packs

Some screenshots were captured using optional third-party HD HUD texture packs.

These texture packs are not distributed with LCS Recomp and remain the work of their respective creators.

All incorporated third-party components remain subject to their applicable licenses and copyright notices.

Additional attribution and licensing information can be found in the `NOTICE.txt` and associated license files included with the distribution.

</details>

---

## Legal Notice

LCS Recomp is an unofficial, independent fan development project.

It is not affiliated with, endorsed by or sponsored by Rockstar Games, Rockstar Leeds, Rockstar North, Take-Two Interactive, Sony Interactive Entertainment or Microsoft.

Grand Theft Auto, Liberty City Stories and associated characters, trademarks and copyrighted assets belong to their respective owners.

No ownership of the original game or its assets is claimed.

The cover artwork displayed in this repository is unofficial concept artwork. Any age-rating-style symbol shown is not an official rating for this project.

No original game ISOs or copyrighted Rockstar game assets are included in the distributed game packages.

Users must provide their own legally obtained copy of the supported game.

---

<p align="center">
  <strong>Liberty City Stories. Recompiled for PC.</strong>
</p>

<p align="center">
  Developed independently, in my spare time,<br>
  with the goal of preserving and enhancing the original experience.
</p>

<p align="center">
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/releases/latest">Download</a> ·
  <a href="docs/FEATURES.md">Features</a> ·
  <a href="docs/GALLERY.md">Screenshots</a> ·
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/releases">Updates</a> ·
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/discussions">Community</a>
</p>

<p align="center">
  <strong>See you in Liberty City!</strong>
</p>
