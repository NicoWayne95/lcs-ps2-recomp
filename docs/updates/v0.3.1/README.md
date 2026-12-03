<p align="center">
  <img src="screenshots/LCS_Recomp_Update.png" alt="LCS Recomp Update" width="100%">
</p>

<h1 align="center">LCS Recomp v0.3.1</h1>

<h3 align="center">Native Engine & PC Experience Update</h3>

<p align="center">
  Rebuilding the technology underneath Liberty City Stories for modern PC hardware.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v0.3.1-2878c7?style=flat-square" alt="Version 0.3.1">
  <img src="https://img.shields.io/badge/Status-Development%20Preview-E97132?style=flat-square" alt="Development Preview">
  <img src="https://img.shields.io/badge/Development-Active-2ea44f?style=flat-square" alt="Active Development">
</p>

<p align="center">
  <a href="../../../README.md"><strong>Main Repository</strong></a> ·
  <a href="../README.md">Update History</a> ·
  <a href="../../FEATURES.md">PC Features</a> ·
  <a href="../../GALLERY.md">Screenshot Gallery</a>
</p>

<p align="center">
  <a href="#highlights">Highlights</a> · <a href="#native-engine-development">Native Engine</a> · <a href="#world-distance">World Distance</a> · <a href="#keyboard--mouse">Controls</a> · <a href="#hd-texture-packs">HD Textures</a> · <a href="#in-game-settings">Menus</a><br>
  <a href="#performance">Performance</a> · <a href="#gameplay--extras">Gameplay</a> · <a href="#screenshot-gallery">Gallery</a> · <a href="#future-development">Roadmap</a> · <a href="#credits">Credits</a>
</p>

> [!IMPORTANT]
> **Development preview — not released yet.** Some changes still require in-game verification.
>
> **AI-assisted development:** As already stated at the top of my GitHub repository, this is a solo project that I work on in my spare time with the assistance of local AI models and Claude. I make the decisions, come up with the concepts for new implementations, decide how systems should be rebuilt and what does or doesn't make it into the project. AI primarily assists me with the coding. It's a tool, not a magic button that spits out a fully working PC port of a PS2 game. There's still a ridiculous amount of debugging, testing, reverse engineering and technical work involved.

## Highlights

I've been working on v0.3.1 over the past few days, and the update has become quite a bit bigger than I originally planned. A lot of the work has gone into rebuilding parts of the game from scratch, removing PS2 hardware dependencies and replacing them with native PC implementations.

- Native world rendering with up to **2,500 meters of world distance**
- Completely rebuilt native keyboard and mouse controls
- Crouching support
- Native widescreen and ultrawide support from 4:3 to 48:9
- Native pathfinding, collision calculations and texture processing
- Native loading of world geometry directly from the game files
- Extended HD texture support, including world textures
- Major performance improvements across the city
- Reworked RAM and VRAM management
- Automatic AMD X3D and Intel P-Core detection
- Completely expanded in-game settings menu
- Fully customizable keyboard and mouse bindings
- PC-style keyboard cheats
- 240 FPS limiter and proper uncapped mode
- Free camera and lossless screenshots
- Optional blue beta Police and Enforcer vehicles
- Expanded performance and debugging overlay
- Custom boot movies
- Numerous gameplay and high-FPS timing fixes

## Native Engine Development

I think it's important to explain what I mean when I talk about native implementations, especially since this is becoming a much bigger part of the project.

Static recompilation allows us to translate the original PS2 executable into code that runs on a modern PC. However, that doesn't automatically remove the game's dependency on PS2 hardware. A lot of the original game code still expects PS2-specific memory layouts, graphics commands, hardware behaviour and processing capabilities.

What I've been doing is taking individual parts of the game, analyzing how they work and rebuilding them using our own native game code. By own game code, I mean newly implemented functions and systems specifically written for this project, not just automatically translated PS2 code or modifications to a few existing values.

A simplified example would be:

- **Old:** Game logic → PS2 graphics commands → PS2 hardware processing → PC renderer
- **New:** Game logic → Our own native implementation → PC GPU

The idea is to *gradually* get rid of these intermediate steps and hardware dependencies wherever possible. This allows us to use modern hardware more efficiently, but it also gives us much more freedom when implementing new features.

The recompilation is essentially the foundation we're building upon. My long-term goal is to rebuild more and more of the underlying game systems until we're no longer dependent on the original PS2 hardware architecture. That doesn't mean rewriting the entire game at once or changing what makes Liberty City Stories the game it is. It means gradually replacing the technology underneath it while preserving the original gameplay, missions and assets.

## World Distance

This is probably one of my favourite additions in this update. We now have a newly implemented world rendering system that allows us to render parts of Liberty City far beyond the original PS2 limitations.

Simply increasing the original draw distance wasn't enough because the game doesn't even submit most of the detailed world geometry beyond a certain distance. To get around this, the new implementation reads the original island files directly, extracts the geometry, textures and object positions, and prepares them for rendering on the GPU.

Supported distant world geometry is now rendered without going through the original PS2 VIF, VU and graphics memory pipeline.

Some numbers from the implementation:

- 5,578 parsed geometries
- Approximately 4.13 million parsed vertices
- 58,396 shared GPU geometry batches
- Approximately 77 MB of shared geometry buffers
- Adjustable world distance of up to 2,500 meters

We now also have two independent distance settings:

**LOD Distance:** Controls how far vehicles, pedestrians and other supported objects retain their level of detail.

**World Distance:** Controls how far supported buildings, roads, vegetation and other static world geometry are rendered.

The fog distance and far plane adjust accordingly, and the new renderer also determines whether distant objects are actually large enough to be visible on screen instead of unnecessarily drawing every single object.

### Before / After

Click any screenshot to open the full-resolution original. The comparisons use matching camera positions; traffic and lighting may vary between captures.

#### Harbour and distant city

| Original Draw Distance | Extended Native World Distance |
| :---: | :---: |
| [![Original Draw Distance](screenshots/world-distance-harbour-original.png)](screenshots/world-distance-harbour-original.png) | [![Extended Native World Distance](screenshots/world-distance-harbour-extended.png)](screenshots/world-distance-harbour-extended.png) |

#### Waterfront skyline

| Original Draw Distance | Extended Native World Distance |
| :---: | :---: |
| [![Original Draw Distance](screenshots/world-distance-skyline-original.png)](screenshots/world-distance-skyline-original.png) | [![Extended Native World Distance](screenshots/world-distance-skyline-extended.png)](screenshots/world-distance-skyline-extended.png) |

#### Bridge construction

| Original Draw Distance | Extended Native World Distance |
| :---: | :---: |
| [![Original Draw Distance](screenshots/world-distance-construction-original.png)](screenshots/world-distance-construction-original.png) | [![Extended Native World Distance](screenshots/world-distance-construction-extended.png)](screenshots/world-distance-construction-extended.png) |

#### Industrial district

| Original Draw Distance | Extended Native World Distance |
| :---: | :---: |
| [![Original Draw Distance](screenshots/world-distance-industrial-original.png)](screenshots/world-distance-industrial-original.png) | [![Extended Native World Distance](screenshots/world-distance-industrial-extended.png)](screenshots/world-distance-industrial-extended.png) |

#### Street-level view

| Original Draw Distance | Extended Native World Distance |
| :---: | :---: |
| [![Original Draw Distance](screenshots/world-distance-street-original.png)](screenshots/world-distance-street-original.png) | [![Extended Native World Distance](screenshots/world-distance-street-extended.png)](screenshots/world-distance-street-extended.png) |

#### Bridge and waterfront

| Original Draw Distance | Extended Native World Distance |
| :---: | :---: |
| [![Original Draw Distance](screenshots/world-distance-bridge-original.png)](screenshots/world-distance-bridge-original.png) | [![Extended Native World Distance](screenshots/world-distance-bridge-extended.png)](screenshots/world-distance-bridge-extended.png) |

#### Shoreside Vale

| Original Draw Distance | Extended Native World Distance |
| :---: | :---: |
| [![Original Draw Distance](screenshots/world-distance-shoreside-original.png)](screenshots/world-distance-shoreside-original.png) | [![Extended Native World Distance](screenshots/world-distance-shoreside-extended.png)](screenshots/world-distance-shoreside-extended.png) |

#### Dam and hills

| Original Draw Distance | Extended Native World Distance |
| :---: | :---: |
| [![Original Draw Distance](screenshots/world-distance-dam-original.png)](screenshots/world-distance-dam-original.png) | [![Extended Native World Distance](screenshots/world-distance-dam-extended.png)](screenshots/world-distance-dam-extended.png) |

There are still some limitations. Certain dynamically placed objects, streetlights, traffic lights and bridge components still rely on the original game systems. Extended detailed world rendering currently primarily applies to the island you are on.

## Keyboard & Mouse

The entire keyboard and mouse implementation has been rebuilt. Previously, a lot of keyboard inputs were essentially translated into PS2 controller inputs. That entire translation path has now been removed from the native keyboard and mouse implementation.

The game receives the actual keyboard and mouse actions directly instead of us having to simulate controller buttons or analog stick movements.

The new implementation includes:

- Fully customizable key bindings directly in the game
- Up to three keys per action
- 17 on-foot actions and 21 vehicle actions
- Default controls based on GTA San Andreas PC
- Direct mouse camera controls
- Separate mouse aiming sensitivity
- Dynamic keyboard and mouse button prompts
- Automatic switching between keyboard and controller prompts
- Mouse-controlled map navigation
- Dragging and zooming the map with the mouse
- Right-click waypoint placement
- Mouse wheel weapon and radio station selection
- Smooth mouse wheel scope zoom
- Improved vehicle camera behaviour
- Optional Body Follows Aim setting
- Persistent key bindings stored in `lcs.ini`

Changing a key also changes the corresponding button prompt displayed by the game. Physical controllers retain their separate input implementation and original behaviour.

### On-Foot Controls Preview

[On-Foot Controls Preview – screenshot from the Reddit preview](https://preview.redd.it/gta-liberty-city-stories-recomp-v0-3-1-development-preview-v0-lj9abvr5s45i1.png?width=2560&format=png&auto=webp&s=c732c21238d329b8beeee98452c07eacea945f62)

<!-- When the original is uploaded, replace the link above with:
[![On-Foot Controls Preview](screenshots/keyboard-foot-controls.png)](screenshots/keyboard-foot-controls.png)
-->

### Vehicle Controls Preview

[Vehicle Controls Preview – screenshot from the Reddit preview](https://preview.redd.it/gta-liberty-city-stories-recomp-v0-3-1-development-preview-v0-ro44gce6s45i1.png?width=2560&format=png&auto=webp&s=8a4aee4820e85d61136ed3e17a0fd38763371bdb)

<!-- When the original is uploaded, replace the link above with:
[![Vehicle Controls Preview](screenshots/keyboard-vehicle-controls.png)](screenshots/keyboard-vehicle-controls.png)
-->

### Mouse-Controlled Map

[Mouse-Controlled Map – screenshot from the Reddit preview](https://preview.redd.it/gta-liberty-city-stories-recomp-v0-3-1-development-preview-v0-0ci1ohrbs45i1.png?width=2560&format=png&auto=webp&s=fe21fc53d79ea16b2d0f3a0b3db7b6b4bb4af9aa)

<!-- When the original is uploaded, replace the link above with:
[![Mouse-Controlled Map](screenshots/keyboard-map-navigation.png)](screenshots/keyboard-map-navigation.png)
-->

### Crouching

Another small but nice addition is the ability to crouch. The original PS2 version didn't expose a functional crouching action through its regular controls, so this has been integrated into the new input implementation.

The default keyboard binding is **C**, following the GTA San Andreas PC control layout. The binding can also be changed through the in-game controls menu.

[![Toni crouching](screenshots/gameplay-crouching.png)](screenshots/gameplay-crouching.png)

## Native Widescreen & Ultrawide

The previous widescreen implementation has also been rebuilt. Instead of trying to work around the original game's conflicting widescreen states, I've removed the original widescreen state management and replaced it with a centralized native implementation.

The following aspect ratios are now available:

- AUTO
- 4:3
- 16:9
- 16:10
- 21:9
- 32:9
- 48:9

The HUD can also be positioned independently using three different layouts: 4:3 Area, 16:9 Area and Screen Edges.

This addresses the annoying issue where the HUD and text would randomly change their size and position between 4:3 and 16:9. The radar, subtitles, sniper scopes and projected effects also received improvements.

16:9 has already been tested in-game. The other aspect ratios still require additional testing.

## HD Texture Packs

LCS Recomp already supports compatible PCSX2 texture packs, but with v0.3.1 this support has been expanded to include world textures and the new native world rendering implementation.

This means you can combine higher-resolution community-created textures with the extended world distance, increased internal resolution, texture filtering, anti-aliasing and HDR.

How does it work?

PCSX2 texture packs use filenames containing hashes generated from the original texture data and, where applicable, its colour palette. I've implemented a compatible texture identification and replacement system directly into the LCS Recomp renderer.

When the game encounters a texture, it checks whether a matching replacement exists and uses that texture instead of the original one. The original ISO and game assets remain untouched.

Since the new native world renderer no longer depends on the original PS2 graphics pipeline for supported distant geometry, the texture replacement system also had to be integrated into this new rendering path while preserving compatibility with existing PCSX2 texture hashes.

**You don't need PCSX2 installed. Everything is handled directly by LCS Recomp.**

### What do I need?

- LCS Recomp v0.3.1 installation
- Your own US PS2 copy of GTA Liberty City Stories (SLUS-21423)
- A compatible PCSX2 HD texture pack

### Installation

1. Download a compatible PCSX2 texture pack for GTA Liberty City Stories.
2. Open your LCS Recomp game directory.
3. Extract the replacement textures into `textures\SLUS-21423\replacements`.
4. Keep the original hash-based texture filenames intact.
5. Launch the game and navigate to **Display → Extras → HD Textures**.
6. Enable HD Textures.

```text
game/
├── lcs.ini
└── textures/
    └── SLUS-21423/
        └── replacements/
            └── Your HD texture pack files
```

HD textures can be enabled or disabled during gameplay. If no pack is detected, the menu displays "Not Installed".

### Supported formats

| Format | Status |
|---|---|
| PNG | Supported |
| DDS BC1 | Supported |
| DDS BC2 | Supported |
| DDS BC3 | Supported |
| DDS BC7 | Supported |
| Embedded DDS mipmaps | Supported |
| Region-suffixed textures | Not yet supported |
| Separate mip-level files | Not yet supported |

PNG replacements take priority if both a PNG and DDS file exist for the same texture hash. Not every PCSX2 texture pack is guaranteed to be fully compatible yet. Certain original pixel fonts may also retain their original appearance.

<!-- Optional HD texture comparison: upload screenshots/textures-original.png and screenshots/textures-hd.png, then insert a two-column Markdown table here. -->

## In-Game Settings

I've spent quite a bit of time expanding the original pause menu. Instead of having to configure everything through the launcher or manually edit configuration files, most settings can now be changed directly within the game.

I've tried to keep the original Liberty City Stories menu design while adding the functionality you'd normally expect from a PC game.

The Display menu has been divided into five separate categories: Screen Settings, Graphic Settings, HDR Settings, Interface Settings and Extras.

| Controls | Display |
| :---: | :---: |
| [![Controls](screenshots/menu-controls.png)](screenshots/menu-controls.png) | [![Display](screenshots/menu-display.png)](screenshots/menu-display.png) |

| Screen Settings | Graphic Settings |
| :---: | :---: |
| [![Screen Settings](screenshots/menu-screen-settings.png)](screenshots/menu-screen-settings.png) | [![Graphic Settings](screenshots/menu-graphics-settings.png)](screenshots/menu-graphics-settings.png) |

<details>
<summary>Settings in these menus</summary>

**Screen Settings**

- Internal rendering resolution
- Original PS2 resolution
- Resolution scaling from 50% to 200%, depending on output resolution
- Monitor selection
- Windowed and fullscreen modes
- Aspect ratio
- VRR, VSync and frame synchronization
- Frame limiter
- Brightness

**Graphic Settings**

- Draw distance
- Anti-aliasing
- Texture filtering
- Vehicle reflections
- Reflection resolution
- Trails
- Glow

</details>

| HDR Settings | Interface Settings |
| :---: | :---: |
| [![HDR Settings](screenshots/menu-hdr-settings.png)](screenshots/menu-hdr-settings.png) | [![Interface Settings](screenshots/menu-interface-settings.png)](screenshots/menu-interface-settings.png) |

<details>
<summary>Settings in these menus</summary>

**HDR Settings**

- HDR output
- Paper white
- Peak brightness
- Highlights
- Highlight start
- Saturation

**Interface Settings**

- HUD visibility
- HUD layout
- Text size
- Subtitles

</details>

| Extras | Controller Settings |
| :---: | :---: |
| [![Extras](screenshots/menu-extras.png)](screenshots/menu-extras.png) | [![Controller Settings](screenshots/menu-controller-setup.png)](screenshots/menu-controller-setup.png) |

<details>
<summary>Settings in these menus</summary>

**Extras**

- HD Textures
- Beta Police Cars
- Body Follows Aim

**Controller Settings**

- Controller layout
- Invert look
- Automatic or manually selected button prompts
- Aim stick sensitivity
- Rumble strength

</details>

<details>
<summary>Keyboard and mouse settings / controller layout</summary>

- Fully customizable keyboard bindings
- Separate on-foot and vehicle controls
- Three possible assignments per action
- Mouse sensitivity
- Separate aiming sensitivity
- Restore default controls

[![Controller layout](screenshots/menu-controller-layout.png)](screenshots/menu-controller-layout.png)

All settings are saved in `lcs.ini`.

</details>

## More Native Game Code

The new world renderer and keyboard controls aren't the only things that have been rebuilt. A lot of work has also gone into internal systems that aren't immediately visible when playing the game.

<details>
<summary><strong>Native Pathfinding</strong></summary>

The game's path search function has been replaced with a native implementation. This was particularly important for traffic generation, where the original implementation was performing unnecessary amounts of pathfinding calculations at higher frame rates.

During verification, 1,500 path searches were compared against the original implementation without a single difference. The native path search itself took at most approximately 1.7 milliseconds per second in the measured test.

</details>

<details>
<summary><strong>Native Collision Calculations</strong></summary>

Parts of the original collision system have been rebuilt to run directly on the host CPU instead of going through the PS2's vector processing path. This includes sphere and line intersection calculations against model triangles.

Approximately 255 million offline comparisons and 24 million in-game vector program comparisons were performed on the relevant implementations without observed differences. Certain triangle rejection calculations now take approximately one-third of their previous processing time.

</details>

<details>
<summary><strong>Native Texture Processing</strong></summary>

The original PS2 constantly transfers textures and palettes into its limited graphics memory. In busy parts of the city, this could result in approximately one million texture and palette uploads per second.

The new implementation can identify and reuse textures already available on the GPU without repeatedly processing all of those uploads.

Across two verification runs, 443,466 textures were compared against the original processing path without observed differences.

</details>

<details>
<summary><strong>Native Geometry Processing</strong></summary>

World geometry is now loaded directly from the original island files and stored in large shared GPU buffers. Identical geometry can be reused instead of repeatedly rebuilding and processing individual PS2 geometry packets.

The original rendering paths remain available where required, while more parts of the renderer are progressively being replaced.

</details>

## Performance

I've also spent a considerable amount of time profiling the game and figuring out what's actually causing performance drops. Some of the results have been quite significant.

| Location | Before | v0.3.1 Development Build |
|---|---:|---:|
| Portland Tunnel | 47–59 FPS | 130–180 FPS |
| Busy city scene | 127 FPS | 156 FPS |
| Red Light District / Pay 'n' Spray | 132–139 FPS | 157–173 FPS |

These measurements were taken on my Ryzen 9 9950X3D, RTX 4090 and 64 GB DDR5 system. They're results from specific development tests, not performance guarantees for every PC. The newer Pay 'n' Spray test also had more vehicles on screen.

The Portland Tunnel was particularly interesting because both the CPU and GPU had available performance, yet the game was running at around 50 FPS. It turned out that the emulated PS2 clock and excessive traffic pathfinding calculations were holding everything back.

Another interesting issue was the performance around ferries. At 200% internal resolution, the game was rendering up to 118 full-screen equivalents of smoke in a single frame, even though much of that smoke was no longer visible. Invisible effects are now skipped instead of unnecessarily wasting GPU resources.

Other improvements include reduced texture uploads, reduced geometry processing, more efficient render submission, improved resource caching and reduced cache-related frame spikes.

The frame limiter now also includes 240 FPS, and Uncapped actually means uncapped instead of being limited to 180 FPS.

### AMD X3D & Intel P-Core Detection

Something I noticed while testing on my Ryzen 9 9950X3D was that Windows would occasionally schedule the game on the CCD without 3D V-Cache, resulting in noticeably lower performance.

The game now detects supported dual-CCD X3D processors and selects the cores associated with the larger L3 cache. I've also implemented detection for Intel hybrid processors, allowing the game to select the Performance Cores instead of unnecessarily running on Efficiency Cores.

Additional testing across different AMD and Intel CPU configurations is still required.

### RAM & VRAM Management

Another issue I found during testing was that the renderer was repeatedly storing identical models and textures under different internal identifiers, causing unnecessary memory usage over time.

| Cached Resources | Before | After |
|---|---:|---:|
| Cached models | 156,000 | 2,485 |
| Cached textures | 9,063 | 3,401 |
| Rigid mesh cache | 490 MB | 5 MB |

These numbers refer to the affected resource caches, not the game's total memory consumption.

The new implementation also introduces adaptive RAM and VRAM budgets, resource deduplication, background game-file preloading and more efficient cache cleanup. Instead of releasing thousands of resources in a single frame, cache cleanup can now be distributed across multiple frames.

Memory management is still being worked on, particularly during extended free-camera sessions.

## Gameplay & Extras

### PC-Style Keyboard Cheats

You can now enter cheats by simply typing them during gameplay, just like in the original GTA PC releases. The implementation uses the game's original cheat functionality, so the actual cheat effects remain unchanged.

Some examples:

| Cheat | Effect |
|---|---|
| `THUGTOOLS` | Weapon set 1 |
| `PROTOOLS` | Weapon set 2 |
| `NUTTERTOOLS` | Weapon set 3 |
| `GETWELL` | Full health and vehicle repair |
| `IRONSHIRT` | Full armour |
| `MONEYMONEY` | $250,000 |
| `BIGTANK` | Spawn Rhino |
| `NOMORECOPS` | Never wanted |
| `BIGHEADS` | Big head mode |
| `WATERRIDE` | Cars drive on water |
| `CHROMECARS` | Chrome vehicles |

A total of 38 keyboard cheat words have been implemented. The complete list will be available alongside the release. The original controller cheat combinations remain unchanged.

### Beta Police Cars

The optional blue Police and Enforcer vehicles are now implemented using the game's own vehicle colour system rather than simply recolouring the original textures.

The original vehicle models didn't have the relevant exterior materials registered for colour changes. After analyzing the models and their material structures, the relevant materials are now registered so the game's existing colour system can apply its original blue palette entry.

You can switch between the original dark vehicles and the blue beta-style vehicles directly through **Display → Extras → Beta Police Cars**.

[![Blue beta-inspired Police car](screenshots/beta-police-car-side.png)](screenshots/beta-police-car-side.png)

The Enforcer also supports the blue colour option.

[Original police vehicle – screenshot from the Reddit preview](https://preview.redd.it/gta-liberty-city-stories-recomp-v0-3-1-development-preview-v0-vwnvrbygt45i1.png?width=2560&format=png&auto=webp&s=dde1d1676e6e9eac0496e98624f51b17a3e4d912)

<!-- When the original is uploaded, replace the link above with:
[![Original police vehicle](screenshots/police-car-original.png)](screenshots/police-car-original.png)
-->

### Free Camera & Screenshots

There's now a free camera mode that allows you to fly around Liberty City using either a keyboard and mouse or a controller. You can adjust the movement speed, hide the HUD and optionally have Toni follow the camera while on foot.

This has also been extremely useful for testing the new world renderer and capturing all the draw distance comparisons shown above.

| Key | Function |
|---|---|
| F2 | Debug and Video Overlay |
| F3 | Change Overlay Style |
| F4 | Performance Logging |
| F8 | Free Camera |
| F9 | Toggle HUD |
| F12 | Lossless PNG Screenshot |

Screenshots are saved in the `Screenshots` directory.

### Expanded Performance & Debugging Overlay

The F2 overlay has been expanded significantly. It now includes three separate pages: Overview, Expert and Video.

You can monitor frame times, 1% lows, CPU and rendering thread activity, likely performance bottlenecks, RAM and VRAM usage, cache sizes, memory growth and various rendering statistics. The Video page also provides access to world distance, LOD distance and free camera settings.

### Gameplay & High-FPS Fixes

The original game was designed around 30 FPS, and there are quite a few systems that behave differently when running at substantially higher frame rates. At 240 FPS, for example, certain systems could previously execute eight times as often as originally intended.

I've been going through these systems and adjusting them to preserve their original timing independently of the rendering frame rate.

This includes:

- Traffic generation
- Vehicle smoke and exhaust effects
- Tyre smoke and sparks
- Vehicle fires
- Boat spray
- Rain particles
- Particle growth, rotation and fading
- Particle emission rates
- Selected mission timers and script checks
- Pay 'n' Spray particle effects

The particle system received particularly extensive work, covering all 82 particle types.

Further testing is still being done on mouse aiming accuracy, mission-specific timing and gameplay behaviour at higher frame rates.

### Other Improvements

- Custom boot movie support
- Default text size restored to 100%
- Cleaner game directory structure
- Improved `lcs.ini` configuration file with descriptions of individual settings
- Improved logging and diagnostics
- Removal of unused dependencies
- Numerous smaller fixes throughout the runtime

Custom boot movies can be installed by placing compatible MPEG files in the game's `movies` directory using the filenames `Logo.mpg` and `GTAtitles.mpg`. The `.mpeg` extension is also supported. If a replacement cannot be loaded, the game falls back to the original movie from the ISO.

## Screenshot Gallery

A few more screenshots from development builds. Each camera angle is shown only once.

[![Liberty City at sunset](screenshots/showcase-city-sunset.png)](screenshots/showcase-city-sunset.png)

| Shopping district | Pay n Spray |
| :---: | :---: |
| [![Shopping district](screenshots/showcase-shopping-district.png)](screenshots/showcase-shopping-district.png) | [![Pay n Spray](screenshots/showcase-pay-n-spray.png)](screenshots/showcase-pay-n-spray.png) |

| Ferry at sunset | Downtown |
| :---: | :---: |
| [![Ferry at sunset](screenshots/showcase-ferry-sunset.png)](screenshots/showcase-ferry-sunset.png) | [![Downtown](screenshots/showcase-downtown.png)](screenshots/showcase-downtown.png) |

## Future Development

### New Launcher & Future Linux / macOS Support

I'm also working on a completely new launcher. The original launcher was put together fairly quickly to provide an easy way to build, install and launch the game, but it relies on Windows-specific Microsoft components such as WebView2.

Instead of continuing to build upon that launcher, I'm rebuilding it from scratch with a different architecture.

The new launcher is intended to significantly improve the build process, reduce build times, simplify dependency management and provide a cleaner installation and configuration experience without relying on the same Microsoft components.

This also lays the foundation for future Linux and macOS support. Of course, having a cross-platform launcher doesn't automatically mean the game itself runs natively on those platforms. There are still platform-specific components within the game runtime and renderer that need to be addressed, but getting rid of the Windows-specific launcher dependencies is an important step in that direction.

***The new launcher will launch (lol) later on and not with the next update.***

### Native development roadmap

The main direction of the project is to continue replacing PS2-dependent systems with our own native implementations. There are still a lot of systems that need to be addressed, particularly vehicle and pedestrian rendering, animation and skinning, dynamic lighting, remaining graphics effects, audio processing and parts of the original game logic.

| System | Current Status |
|---|---|
| Keyboard and mouse | Native implementation |
| Widescreen and HUD layout | Native implementation |
| Pathfinding | Native path search implementation |
| Collision calculations | Partially native |
| Texture processing | Partially native |
| World geometry loading | Native implementation |
| Extended world rendering | Native implementation |
| Original static world rendering | Partially native |
| Memory and resource management | Native PC-oriented implementation |
| HD texture replacement | Custom renderer implementation |
| Vehicle rendering | Future development |
| Pedestrian rendering and skinning | Future development |
| Remaining graphics effects | Future development |
| Audio and system dependencies | Future development |
| Remaining PS2-dependent game logic | Long-term goal |
| New launcher | In development |
| Linux and macOS support | Planned |

There's still a long way to go before we can completely remove the original PS2 hardware dependencies, but every native implementation brings us a little closer to that goal.

I don't just want to get Liberty City Stories running on a PC. I want to gradually rebuild the underlying technology so we can actually take advantage of modern hardware and have the freedom to implement features beyond what was originally possible on the PS2.

## Development Status

- Mouse aiming accuracy, selected mission timing and Pay 'n' Spray effects still require in-game verification.
- CPU affinity on additional AMD and Intel systems, non-16:9 aspect ratios and some adaptive cache/preloading changes still require testing.
- Extended free-camera sessions can still exhibit memory growth.

**v0.3.1 is still in development and has not been released yet.** Some of the features shown here still require additional testing, and the final changelog might change before release.

Thanks to everyone who's been testing the project, reporting bugs and following its development. It's been pretty funny seeing my recomp all over the internet lately. :D

**GitHub:** [https://github.com/NicoWayne95/lcs-ps2-recomp](https://github.com/NicoWayne95/lcs-ps2-recomp)

An original US PS2 copy of GTA Liberty City Stories (SLUS-21423) is required. No original game files are distributed with the project.

## Feedback

[Report an issue](https://github.com/NicoWayne95/lcs-ps2-recomp/issues) · [Join the discussion](https://github.com/NicoWayne95/lcs-ps2-recomp/discussions)

## Credits

LCS Recomp builds upon the work of existing open-source projects and their contributors.

| Project | Contribution | License |
| :--- | :--- | :--- |
| [PS2Recomp — ran-j](https://github.com/ran-j/PS2Recomp) | Static PlayStation 2 recompilation and foundational runtime | GPL-3.0 |
| [GTA: Vice City Stories Recomp — gothamor](https://github.com/gothamor/gta-vcs-recomp) | Technical foundation and derived native runtime components | GPL-3.0 |
| [HCTP Recomp — BigDaddyJRich](https://github.com/BigDaddyJRich/hctp-recomp) | VU1 recompilation foundation | GPL-3.0 |
| [Kenney Input Prompts](https://kenney.nl/assets/input-prompts) | Adaptive controller, keyboard and mouse icon assets | CC0 1.0 |

Additional attribution and licensing information can be found in the project's `NOTICE.txt` and associated license files.

HD texture packs remain the work of their respective creators and are not included with LCS Recomp.

Thank you to everyone who has tested previous releases, reported issues, shared performance results and provided constructive feedback.

---

## Continue Exploring

| Resource | Description |
| :--- | :--- |
| [Main Repository](../../../README.md) | Project overview and current development status |
| [Update History](../README.md) | Previous releases and development previews |
| [v0.3.0 Update](../v0.3.0/README.md) | Previous performance and quality-of-life update |
| [PC Feature Showcase](../../FEATURES.md) | Expanded menus and PC configuration |
| [Screenshot Gallery](../../GALLERY.md) | Gameplay screenshots from Liberty City |
| [Repository Activity](https://github.com/NicoWayne95/lcs-ps2-recomp/commits/main/) | Recent public repository changes |
| [GitHub Releases](https://github.com/NicoWayne95/lcs-ps2-recomp/releases) | Available public releases |

---

<p align="center">
  <strong>Liberty City Stories. Recompiled for PC.</strong>
</p>

<p align="center">
  Developed independently, in my spare time,<br>
  with the goal of preserving and enhancing the original experience.
</p>

<p align="center">
  <sub>
    LCS Recomp is an unofficial, independent fan project.<br>
    Not affiliated with Rockstar Games or Take-Two Interactive.
  </sub>
</p>

<p align="center">
  <a href="../../../README.md">Main Repository</a> ·
  <a href="../README.md">Update History</a> ·
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/releases/latest">Latest Public Release</a>
</p>

<p align="center">
  <strong>See you in Liberty City!</strong>
</p>
