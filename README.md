<h1 align="center">Liberty City Stories. Rebuilt for PC.</h1>

<h3 align="center">LCS Recomp — Native Vulkan</h3>

<p align="center">
  An independent project towards a complete decompilation and fully native implementation of<br>
  <strong>Grand Theft Auto: Liberty City Stories</strong><br>
  based on the original PlayStation 2 release.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Engine-Native%20C%2B%2B-2878c7?style=flat-square" alt="Native C++">
  <img src="https://img.shields.io/badge/Renderer-Vulkan-A9282C?style=flat-square&logo=vulkan" alt="Vulkan">
  <img src="https://img.shields.io/badge/Status-Internal%20Development-E97132?style=flat-square" alt="Internal Development">
  <img src="https://img.shields.io/badge/Development-Active-2ea44f?style=flat-square" alt="Active Development">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Target-100%25%20Native-2ea44f?style=flat-square" alt="100% Native Target">
  <img src="https://img.shields.io/github/stars/NicoWayne95/lcs-ps2-recomp?style=flat-square" alt="GitHub Stars">
  <img src="https://img.shields.io/github/last-commit/NicoWayne95/lcs-ps2-recomp/native-vulkan?style=flat-square" alt="Last Commit">
</p>

<p align="center">
  <a href="docs/native-vulkan/screenshots/elevated-road-dusk.webp">
    <img src="docs/native-vulkan/screenshots/elevated-road-dusk.webp" width="100%" alt="Liberty City — Native Vulkan">
  </a>
</p>

<p align="center">
  <a href="#project-status"><img src="https://img.shields.io/badge/Explore-Development%20Overview-2878c7?style=for-the-badge"></a>
  <a href="#screenshot-gallery"><img src="https://img.shields.io/badge/View-Screenshots-555555?style=for-the-badge"></a>
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/releases/tag/v0.3.1"><img src="https://img.shields.io/badge/Play-Current%20DX11%20Beta-238636?style=for-the-badge&logo=github"></a>
</p>

<p align="center">
  <a href="#project-status">Project Status</a> ·
  <a href="#engine-architecture">Engine Architecture</a> ·
  <a href="#native-vulkan-rendering">Rendering</a> ·
  <a href="#collision--physics">Physics</a> ·
  <a href="#native-gameplay">Gameplay</a> ·
  <a href="#asset-pipeline">Asset Pipeline</a>
</p>

<p align="center">
  <a href="#modding">Modding</a> ·
  <a href="#pc-features">PC Features</a> ·
  <a href="#performance--validation">Performance</a> ·
  <a href="#screenshot-gallery">Screenshots</a> ·
  <a href="#development-roadmap">Roadmap</a> ·
  <a href="#frequently-asked-questions">FAQ</a>
</p>

---

## Welcome back to Liberty City!

**LCS Recomp — Native Vulkan** represents the next major development direction of LCS Recomp.

Rather than continuing to rely on recompiled PlayStation 2 game code, the project is transitioning towards an independently implemented, fully native PC engine written in C++ and built around Vulkan.

This is not simply a replacement for the existing DirectX 11 renderer.

The objective is to replace the remaining console-specific runtime architecture, memory management, rendering systems and gameplay implementations with modern, native PC equivalents.

The original game serves as the behavioral and visual reference, preserving its identity, atmosphere and gameplay while establishing a significantly more efficient, scalable and extensible technical foundation.

> [!IMPORTANT]
> **Internal Development Preview**
>
> The Native Vulkan build is currently under active development and is not publicly available.
>
> All screenshots presented on this page are captured directly from the internal development build.
>
> The existing DirectX 11 public beta remains available independently.

> [!NOTE]
> **Independent Solo & AI-Assisted Development**
>
> LCS Recomp is developed independently in my spare time.
>
> Claude and locally hosted language models assist with code implementation, technical analysis and debugging. Project architecture, development direction, testing, quality control and final technical responsibility remain mine.

---

## Project Status

<table align="center">
  <tr>
    <td align="center" width="250">
      <strong>Current Public Build</strong><br><br>
      <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/releases/tag/v0.3.1">
        <img src="https://img.shields.io/badge/Version-v0.3.1-238636?style=for-the-badge">
      </a><br><br>
      DirectX 11 Public Beta
    </td>
    <td align="center" width="250">
      <strong>Next-Generation Engine</strong><br><br>
      <img src="https://img.shields.io/badge/Engine-Native%20Vulkan-A9282C?style=for-the-badge"><br><br>
      Standalone Native Engine
    </td>
    <td align="center" width="250">
      <strong>Development Status</strong><br><br>
      <img src="https://img.shields.io/badge/Status-WIP-E97132?style=for-the-badge"><br><br>
      Internal Development
    </td>
  </tr>
</table>

### Decompilation & Native Engine Inventory

<table align="center">
  <tr>
    <td align="center" width="200">
      <h2>5,833</h2>
      Functions Inventoried
    </td>
    <td align="center" width="200">
      <h2>5,248</h2>
      Native Coverage Targets
    </td>
    <td align="center" width="200">
      <h2>569</h2>
      Console-Only Functions
    </td>
    <td align="center" width="200">
      <h2>16</h2>
      Further Classification
    </td>
  </tr>
</table>

The original executable has been systematically analyzed to identify the functions and subsystems that must be covered by the native engine.

Of the 569 console-only functions:

- 418 belong to console-specific libraries.
- 151 belong to the PlayStation 2 movie player.

These functions do not require a direct native PC implementation.

A separate collection of 5,014 translated reference functions is used alongside disassembly to analyze original game behavior.

The translated reference functions are not executed by the standalone native engine.

These numbers represent engineering inventory and coverage targets rather than the percentage of completed gameplay.

### Current Development Snapshot

| Stage | System | Development Status |
| :---: | :--- | :--- |
| E0 | Function inventory | Inventory completed; 16 functions require review |
| E1 | Standalone native runtime | Internal executable built |
| E2 | Asset importer and data loaders | Core loaders implemented and validated |
| E3 | World, rendering, time and weather | Implemented; visual validation ongoing |
| E4 | Collision and object physics | Implemented and internally tested |
| E5 | Player, animation, camera and HUD | Implementation and validation in progress |
| E6 | Native vehicles | Research and initial data analysis |
| E7–E12 | AI, traffic, missions, effects and frontend | Planned |

**Development snapshot:** December 22, 2026.

---

## Engine Architecture

### From Recompilation to a Standalone Native Engine

| Technology | Current DX11 Recompilation | Native Vulkan Engine |
| :--- | :--- | :--- |
| Game execution | Recompiled PS2 game code | Native C++ implementation |
| Graphics API | DirectX 11 | Vulkan |
| Runtime | Recompilation and native replacements | Standalone native engine |
| Hardware dependencies | Remaining PS2-oriented execution paths | No console hardware execution |
| Memory architecture | Guest-memory-dependent systems | Independent native structures |
| Game timing | Original timing with native corrections | Fixed-step simulation |
| Rendering | Integrated into legacy runtime | Independent Vulkan renderer |
| Asset loading | Existing ISO preparation workflow | Native PC asset pipeline |
| World geometry | Native rendering with legacy dependencies | Unified resident world geometry |
| Multithreading | Existing runtime optimizations | Native job system |
| Modding | Existing texture replacement support | Native VFS and Modloader architecture |
| Hardware compatibility | Windows x64, AVX/AVX2 builds | Broader compatibility as a development goal |

The standalone internal engine, currently known as `LCSengine.exe`, was built at approximately **7.5 MB**, without PS2Recomp, the PS2 runtime or generated game code.

The intended final executable name is `LCSrecomp.exe`.

Remaining format-specific and historical graphics dependencies are scheduled for removal during the final native-engine cleanup.

### Core Technologies

<p align="center">
  <img src="https://img.shields.io/badge/C++-Native%20Engine-00599C?style=for-the-badge&logo=cplusplus">
  <img src="https://img.shields.io/badge/Vulkan-Graphics%20API-A9282C?style=for-the-badge&logo=vulkan">
  <img src="https://img.shields.io/badge/SDL3-Platform%20Layer-2878c7?style=for-the-badge">
  <img src="https://img.shields.io/badge/Rust-Asset%20Importer-000000?style=for-the-badge&logo=rust">
</p>

| Component | Technology |
| :--- | :--- |
| Engine | Native C++ |
| Graphics API | Vulkan |
| Platform layer | SDL3 |
| Asset importer | Rust |
| Simulation | Fixed-step game loop |
| Default simulation rate | 120 Hz |
| Rendering | Independent, interpolated presentation |
| Multithreading | Native job system |
| Collision acceleration | Bounding Volume Hierarchy (BVH) |
| Asset storage | IMG VER2 archive |
| File access | Memory-mapped Virtual File System |
| Texture format | Native DDS representation |
| Audio format | 16-bit PCM WAV |

### Core Design Principles

<table align="center">
  <tr>
    <td valign="top" width="400">
      <h3>Native Runtime & Simulation</h3>
      <ul>
        <li>Independent game initialization</li>
        <li>SDL3 platform layer</li>
        <li>120 Hz fixed-step simulation</li>
        <li>Interpolated rendering</li>
        <li>Native vector and matrix mathematics</li>
        <li>Multicore job system</li>
        <li>Data-oriented memory architecture</li>
        <li>Independent native game state</li>
      </ul>
    </td>
    <td valign="top" width="400">
      <h3>Rendering & Data</h3>
      <ul>
        <li>Dedicated Vulkan rendering interface</li>
        <li>Unified resident world geometry</li>
        <li>Shared GPU buffers</li>
        <li>Indirect world submission</li>
        <li>Native model and texture formats</li>
        <li>Memory-mapped asset archives</li>
        <li>Native Virtual File System</li>
        <li>Diagnostic and profiling tools</li>
      </ul>
    </td>
  </tr>
</table>

### Console-Specific Dependencies

The native engine is designed to eliminate the need for:

- Recompiled Emotion Engine code.
- Recompiled Vector Unit code.
- Guest register contexts.
- PS2 kernel simulation.
- PS2 thread scheduler simulation.
- Guest memory addressing.
- Console-specific object pool limitations.
- GS, VU, DMA and VIF execution.
- IPU, IOP and SPU2 runtime simulation.
- PS2 memory card simulation.
- Legacy runtime fallback mechanisms.

Unimplemented native systems remain explicitly incomplete rather than falling back to recompiled game code.

### Engine Subsystems

| Layer | Responsibility |
| :--- | :--- |
| Platform | Window management, timing, input and platform services |
| Core | Memory, mathematics, jobs and diagnostics |
| Rendering | Vulkan resources, world rendering, models, water, sky and effects |
| Data | Asset import, native formats and file access |
| World | Map geometry, zones, visibility, time and weather |
| Physics | Collision, rigid bodies, contacts and vehicle dynamics |
| Entities | Player, pedestrians, vehicles, objects and pickups |
| AI | Population, pathfinding, traffic and police behavior |
| Animation | Skeletal animation, blending, skinning and root motion |
| Gameplay | Player state, rules, weapons and mission logic |
| Scripting | Native SCM interpreter |
| Camera | Native follow camera, free camera and gameplay modes |
| Audio | Sound effects, music, radio and positional audio |
| Interface | HUD, radar, frontend and configuration |
| Save System | Native savegame management |

Advanced GPU-driven rendering, bindless resources and asynchronous workloads are architectural objectives. Their complete implementation is subject to ongoing development.

---

## Native Vulkan Rendering

<p align="center">
  <a href="docs/native-vulkan/screenshots/arena-at-sunset.webp">
    <img src="docs/native-vulkan/screenshots/arena-at-sunset.webp" width="100%" alt="Native Vulkan World Rendering">
  </a>
</p>

The native rendering system is being developed independently from the original PlayStation 2 rendering architecture.

Instead of relying on the original console sector-loading and rendering behavior, Liberty City is prepared in native formats and processed through a unified world-rendering pipeline.

### Unified World Rendering

| Component | Technical Implementation |
| :--- | :--- |
| World structure | Unified city containing all three islands |
| Underground | Integrated and controlled through tunnel zones |
| Geometry | Native triangle-list representations |
| GPU buffers | Shared vertex, index and instance buffers |
| Submission | Indirect rendering submission per pass |
| Memory | Resident, deduplicated world resources |
| Visibility | Native visibility selection |
| LOD | Explicit hierarchical replacement relationships |
| Time-based objects | Native time-window visibility |
| Environment changes | Conditional object and geometry swaps |
| Interior visibility | Area-dependent visibility rules |

### World Geometry Statistics

<table align="center">
  <tr>
    <td align="center" width="250">
      <h2>120 MB</h2>
      Unique World Geometry
    </td>
    <td align="center" width="250">
      <h2>146 MB</h2>
      Unique World Textures
    </td>
    <td align="center" width="250">
      <h2>3,611</h2>
      Consolidated Duplicates
    </td>
  </tr>
</table>

| Resource | Documented Result |
| :--- | ---: |
| Unique world geometry | Approx. 120 MB |
| Unique world textures | Approx. 146 MB |
| Level datasets | 4 |
| Consolidated cross-island duplicates | 3,611 |
| Removed foreign-island scenery entries | 78 |
| Removed secondary geometry versions | 118 |
| Large terrain pieces | 214 |
| Placed world objects | 2,750 |
| Referenced placed-object models | 86 |
| Unique underground pieces | 60 |
| Internal full-map HQ distance setting | 1,250 m |

The memory figures describe deduplicated world resources, not total process memory or GPU memory consumption.

### Native Level of Detail

The original world data contains overlapping geometry, replacement models and sector-dependent visibility relationships.

The native engine reconstructs these relationships through explicit LOD trees.

- Detailed geometry and its replacement models are selected independently.
- Parent and replacement geometry must not overlap.
- Large terrain pieces remain visible where required.
- LOD cycles and invalid relationships are checked.
- Underground geometry is controlled by tunnel zones.
- Time-dependent objects are evaluated using explicit visibility windows.
- Placed objects retain model-specific visibility distances.
- Distance-based object fading is implemented independently of the original time-based fade.

### Lighting, Sky & Weather

| System | Implementation |
| :--- | :--- |
| Timecycle | Native time and weather processing |
| Lighting | Imported timecycle lighting data |
| Sky | Native sky rendering |
| Low clouds | 12 placements |
| Rotating clouds | 37 entries |
| Stars | 9 |
| Sun | Native sun and corona rendering |
| Lens flare | 7 elements |
| Sun occlusion | Collision-based visibility |
| Fog | Native distance and weather-dependent behavior |
| Water | Native water grid, currents and waves |
| Water reflection | Sun reflection |
| Damage models | Variants available for 920 placed objects |
| Character shadows | Projected shadow geometry aligned with ground |
| Advanced effects | Further development planned |

### Rendering Examples

<table align="center">
  <tr>
    <td align="center"><strong>Golden Hour</strong></td>
    <td align="center"><strong>Moonlit Downtown</strong></td>
  </tr>
  <tr>
    <td><a href="docs/native-vulkan/screenshots/bridge-golden-hour.webp"><img src="docs/native-vulkan/screenshots/bridge-golden-hour.webp" width="480"></a></td>
    <td><a href="docs/native-vulkan/screenshots/moonlit-downtown.webp"><img src="docs/native-vulkan/screenshots/moonlit-downtown.webp" width="480"></a></td>
  </tr>
  <tr>
    <td align="center"><strong>Misty Waterfront</strong></td>
    <td align="center"><strong>Night Searchlights</strong></td>
  </tr>
  <tr>
    <td><a href="docs/native-vulkan/screenshots/misty-waterfront.webp"><img src="docs/native-vulkan/screenshots/misty-waterfront.webp" width="480"></a></td>
    <td><a href="docs/native-vulkan/screenshots/searchlights-night.webp"><img src="docs/native-vulkan/screenshots/searchlights-night.webp" width="480"></a></td>
  </tr>
</table>

### Improvements Over Legacy Runtime Behavior

| Previous Issue | Native Engine Approach |
| :--- | :--- |
| Overlapping construction geometry | Conditional visibility and geometry swaps |
| Overlapping LOD geometry | Explicit LOD relationships |
| Dark road artifacts and missing geometry | Independent geometry selection |
| Incorrect time-switched objects | Explicit time-window rules |
| World flickering in fog and rain | Consistent draw-distance and fog behavior |
| Frame-rate-dependent lightning | Time-based weather event processing |
| Frame-rate-dependent gameplay | Independent fixed-step simulation |

The first five items are documented as addressed during E3 development. Full interactive regression testing remains necessary.

---

## Collision & Physics

The collision and physics system is implemented as an independent native subsystem using imported collision data and modern spatial acceleration.

<table align="center">
  <tr>
    <td align="center" width="250">
      <h2>3,648</h2>
      Imported Collision Models
    </td>
    <td align="center" width="250">
      <h2>5,496</h2>
      Static Collision Bodies
    </td>
    <td align="center" width="250">
      <h2>188,616</h2>
      Runtime Collision Triangles
    </td>
  </tr>
</table>

### Collision World

| Component | Technical Result |
| :--- | ---: |
| Imported collision models | 3,648 |
| Source collision triangles | 160,529 |
| Runtime static bodies | 5,496 |
| Runtime collision triangles | 188,616 |
| Object physics definitions | 115 |
| Models associated with physics properties | 243 |
| Placed objects with collision bodies | 2,740 |
| Placed objects without collision | 10 |
| Surface groups | 6 |
| Surface interaction matrix | 6 × 6 |

### Native Physics Features

<table align="center">
  <tr>
    <td valign="top" width="400">
      <h3>Collision & Spatial Processing</h3>
      <ul>
        <li>Bounding Volume Hierarchy acceleration</li>
        <li>Exact triangle collision queries</li>
        <li>Sphere and box collision</li>
        <li>World raycasting</li>
        <li>Native rigid-body interactions</li>
        <li>Contact resolution</li>
        <li>Parallel collision-group processing</li>
      </ul>
    </td>
    <td valign="top" width="400">
      <h3>Physical Simulation</h3>
      <ul>
        <li>Mass and rotational mass</li>
        <li>Air resistance</li>
        <li>Friction and elasticity</li>
        <li>Buoyancy</li>
        <li>Surface-dependent grip</li>
        <li>Object damage and detachment</li>
        <li>Interpolated dynamic transforms</li>
      </ul>
    </td>
  </tr>
</table>

Additional stability measures address tunneling, deeply penetrating bodies and contact correction.

Movement substeps are limited relative to the smallest relevant collision sphere.

### Collision Validation

| Validation | Result |
| :--- | :--- |
| Runtime collision ray comparisons | 2,000 matching results |
| Random native collision-format BVH queries | 1,460 matching results |
| Navigation waypoints on collision ground | 5,507 of 5,519 |
| Single-thread vs. multithread processing | Identical results in documented test |
| Object physics stress processing | Approx. 0.20–0.29 ms per step |

Three documented stress tests reported no objects tunneling through collision surfaces. A small number of objects passed through gaps already present in the original collision data.

Debris, glass effects and full gameplay-event audio remain part of later development stages.

---

## Native Gameplay

### Animation System

The native animation engine imports skeletal animation data and processes character poses independently from the original runtime.

<table align="center">
  <tr>
    <td align="center" width="250">
      <h2>540</h2>
      Animation Clips
    </td>
    <td align="center" width="250">
      <h2>13,128</h2>
      Animation Sequences
    </td>
    <td align="center" width="250">
      <h2>177</h2>
      Skinned Character Models
    </td>
  </tr>
</table>

| Component | Current Inventory |
| :--- | ---: |
| Total animation clips | 540 |
| Gameplay animations | 444 |
| Cutscene animations | 96 |
| Animation sequences | 13,128 |
| Animation groups | 84 |
| Referenced group animations | 519 |
| Skinned character models | 177 |

### Animation Features

- Native skeletal hierarchy.
- Character pose matrices.
- Native model skinning.
- Animation playback.
- Clip blending and crossfading.
- Root-motion extraction.
- Frame-rate-independent animation processing.
- Shared character skeleton binding.

Cutscene-specific motion, additional bone tracks and advanced AI/IK integration remain under development.

### Animation Validation

| Movement | Measured Speed |
| :--- | ---: |
| Walking | 1.26 m/s |
| Running | 5.16 m/s |
| Sprinting | 8.76 m/s |

Movement results remained consistent in the documented tests at 60 and 120 simulation steps per second.

Average tested animation processing was approximately **1 µs per character per simulation step**.

### Player & Camera Systems

<table align="center">
  <tr>
    <td valign="top" width="400">
      <h3>Native Player</h3>
      <ul>
        <li>Native keyboard movement</li>
        <li>Direct mouse input</li>
        <li>Controller support</li>
        <li>Analog movement</li>
        <li>Walking, running and sprinting</li>
        <li>Stamina and braking</li>
        <li>Jumping and crouching</li>
        <li>Ground and step collision</li>
        <li>Movable-object interaction</li>
        <li>Falling and landing</li>
        <li>Fall damage and drowning</li>
        <li>Death and hospital respawn</li>
      </ul>
    </td>
    <td valign="top" width="400">
      <h3>Native Camera</h3>
      <ul>
        <li>Third-person follow camera</li>
        <li>Three camera distances</li>
        <li>Direct mouse rotation</li>
        <li>Look-back behavior</li>
        <li>Camera collision detection</li>
        <li>Wall avoidance</li>
        <li>Timed follow-camera return</li>
        <li>Free-camera mode</li>
        <li>Native camera interpolation</li>
        <li>0.1 m near-plane setting</li>
        <li>Native character presentation</li>
      </ul>
    </td>
  </tr>
</table>

### Player Movement Validation

| Measurement | Result |
| :--- | ---: |
| Walking speed | 1.30 m/s |
| Running speed | 5.29 m/s |
| Sprinting speed | 8.88 m/s |
| Braking distance | 1.83 m |
| Jump height | 0.82 m |
| Automated movement scenarios | 3,311 |

The movement system was tested at:

- 30 simulation steps/s
- 60 simulation steps/s
- 120 simulation steps/s
- 240 simulation steps/s

The documented movement results remained consistent across these simulation frequencies.

Full interactive player validation and combat functionality are still in development.

### HUD & Radar

| Component | Current Status |
| :--- | :--- |
| UI coordinate space | Original 480 × 272 reference layout |
| Fonts | 3 imported font styles |
| Health | Native player state |
| Armor | Native player state |
| Money | Native player state and delayed counter |
| Wanted level | Native state and HUD display |
| Weapon indicator | Basic weapon/fist display |
| Clock | Native time system |
| Radar | 64 radar tiles |
| Radar clipping | Circular map geometry |
| Radar markers | Compass and player marker |
| District names | 28 validated labels |
| HUD configuration | Position, visibility and font size |
| Radar validation | 3,060 tested positions |

Remaining work includes aiming reticles, ammunition, mission markers, vehicle names, speed-dependent radar range, prompts and subtitles.

### Native Vehicles — E6

Native vehicle implementation is the next major gameplay development stage.

<table align="center">
  <tr>
    <td align="center" width="350">
      <h2>87</h2>
      Vehicle Model Definitions
    </td>
    <td align="center" width="350">
      <h2>81</h2>
      Handling Records
    </td>
  </tr>
</table>

The analyzed vehicle data includes:

- Vehicle mass.
- Center of mass.
- Traction.
- Drag.
- Transmission and gears.
- Acceleration.
- Braking.
- Steering.
- Suspension.
- Buoyancy.
- Damage parameters.
- Vehicle model hierarchy.
- Vehicle parts.
- Paint information.
- Wheel-related data.

Planned vehicle categories include:

- Cars and trucks.
- Motorcycles.
- Boats.
- Helicopters and aircraft.
- Trains.
- Ferries.

> [!NOTE]
> A fully functional native vehicle system is not yet available in the current development snapshot.

---

## Asset Pipeline

One of the most significant architectural changes is the complete separation between original PlayStation 2 game data and the native PC engine.

The native importer prepares the required game data locally from a supported, user-provided original disc image.

### Native Preparation Workflow

| Step | Description |
| :---: | :--- |
| 1 | User provides a supported original PS2 ISO |
| 2 | Rust-based extraction and conversion |
| 3 | Creation of PC-oriented asset formats |
| 4 | Native IMG archive generation |
| 5 | Structural validation and import reports |
| 6 | Native engine loads prepared PC data |
| 7 | Optional file overrides through the native VFS |

<p align="center">
  <img src="https://img.shields.io/badge/Supported%20Disc-USA%20%2F%20NTSC--U-2878c7?style=for-the-badge">
  <img src="https://img.shields.io/badge/Serial-SLUS--21423-555555?style=for-the-badge">
</p>

### PC Game Directory Structure

The new directory layout is inspired by the established structure of classic Grand Theft Auto PC releases.

```text
LCS/
│
├── LCSrecomp.exe
├── lcs.ini
├── import.txt
│
├── models/
│   └── gtalcs.img
│
├── data/
│   ├── maps/
│   ├── train/
│   ├── game.dat
│   ├── objects.txt
│   ├── zones.txt
│   ├── looks.txt
│   ├── water.txt
│   ├── sky.txt
│   ├── anim_groups.txt
│   └── fonts.txt
│
├── scripts/
│   └── main.scm
│
├── text/
│   └── english.txt
│
├── audio/
│   ├── sounds.txt
│   └── streams.txt
│
├── movies/
├── mods/
│   └── order.txt
│
└── Screenshots/
```

This represents the documented prepared-file layout and intended executable naming. Additional data exports and format conversions remain under development.

### Imported Asset Inventory

<table align="center">
  <tr>
    <td align="center" width="200">
      <h2>3,660</h2>
      Model Definitions
    </td>
    <td align="center" width="200">
      <h2>3,135</h2>
      Textures
    </td>
    <td align="center" width="200">
      <h2>10,339</h2>
      Map Placements
    </td>
    <td align="center" width="200">
      <h2>5,719?</h2>
      Text Inventory
    </td>
  </tr>
</table>

| Asset Type | Documented Count |
| :--- | ---: |
| Model definitions | 3,660 |
| Map placements | 10,339 |
| Model files | 689 |
| Model vertices | 1,029,562 |
| Atomic models | 350 |
| Skinned character models | 177 |
| Hierarchical clump models | 162 |
| Texture dictionaries | 603 |
| Textures | 3,135 |
| Collision models | 3,648 |
| Collision triangles | 160,529 |
| Animation clips | 540 |
| Animation sequences | 13,128 |
| World level and sector files | 4,336 |
| Source world instances | Approx. 698,000 |
| Navigation nodes | 5,519 |
| Car path nodes | 2,196 |
| Path network connections | 11,510 |
| Car links | 2,302 |
| Text tables | 91 |
| English text strings | 5,759 |
| Sound effects | 5,661 |
| Stream references | 65 |
| Unique audio streams | 56 |
| Navigation zones | 36 |
| Information zones | 35 |
| Map zones | 104 |

The source world-instance count includes repeated sector data and does not represent the number of unique active world objects.

### Model Definition Inventory

| Model Type | Count |
| :--- | ---: |
| Ordinary objects | 3,367 |
| Time-controlled objects | 52 |
| Weapon definitions | 37 |
| Hierarchical definitions | 10 |
| Vehicle definitions | 87 |
| Pedestrian definitions | 107 |
| **Total** | **3,660** |

### Map Placement Inventory

| Placement Type | Count |
| :--- | ---: |
| Buildings | 6,370 |
| Roads and treadable entries | 1,219 |
| Placed objects | 2,750 |
| **Total** | **10,339** |

Currently, 553 model definitions have positively identified names. The remaining 3,107 use numeric placeholder names until a validated name source is available.

### Native Asset Formats

| Format | Purpose | Characteristics |
| :--- | :--- | :--- |
| IMG VER2 | Asset archive | Named entries, indexed storage, 2 KB sector alignment |
| MDL / LMDL | Models | Static, skinned and hierarchical meshes |
| TXD / LTXD | Textures | Native DDS representation and mip levels |
| COL / LCOL | Collision | Spheres, boxes, triangles and BVH |
| IFP / LANM | Animation | Skeletal sequences and animation timelines |
| LVL / SEC / LWLD | World | Geometry, placement, textures and visibility |
| NOD / LNOD | Navigation | Nodes, connections, lanes and flags |
| IDE / IPL | Map data | Model definitions and placements |
| UTF-8 | Text | Original keys and formatting tokens |
| WAV | Audio | 16-bit PCM with original sampling rates |
| SCM | Missions | Original script data for the future native interpreter |

The IMG archive uses a familiar container structure, but its native payloads are project-specific PC representations.

Full binary compatibility with asset formats from other GTA PC releases is not implied.

### Texture Processing

The native texture importer preserves the original decoded texture data and existing mip levels.

- Native DDS representation.
- RGBA8 sRGB-compatible texture data.
- Original texture dimensions.
- Existing mip levels.
- Original alpha information.
- Texture metadata.
- PCSX2-compatible texture identification metadata.
- No automatically generated HD replacement textures.

| Texture Validation | Result |
| :--- | :--- |
| Evaluated texture hashes | 2,917 matching results |
| Texture layout comparison | Approx. 4.7 million matching pixels |

The existing texture identification provides a technical foundation for optional HD texture pack compatibility.

Complete replacement-texture runtime validation remains necessary.

### Native Audio Import

Original audio is converted locally to 16-bit PCM WAV without resampling or filtering.

| Audio Resource | Count |
| :--- | ---: |
| Sound effects | 5,661 |
| Looped sound effects | 137 |
| Unique streams | 56 |
| Stream references | 65 |

The importer preserves relevant sound numbering, duration and loop metadata.

Original 32 kHz radio, news and cutscene stream data is retained. Identical-channel streams may be stored as mono.

The audio-output foundation exists, while full radio, gameplay-event sound and positional audio are scheduled for subsequent development.

### Native Text Import

The original game's text resources are converted into PC-accessible text files.

- 91 imported text tables.
- 5,759 English text strings.
- Original text keys.
- Original formatting tokens.
- UTF-8 representation.
- Structural and content validation.

---

## Modding

<p align="center">
  <img src="https://img.shields.io/badge/Architecture-Modloader-2878c7?style=for-the-badge">
  <img src="https://img.shields.io/badge/Assets-IMG%20VER2-555555?style=for-the-badge">
  <img src="https://img.shields.io/badge/File%20System-Native%20VFS-238636?style=for-the-badge">
</p>

Native modding support is a central objective of the new engine.

Instead of restricting modifications to the original PlayStation 2 data structure, the native engine introduces a PC-oriented asset pipeline and Virtual File System.

### Virtual File System

| Feature | Development Status |
| :--- | :--- |
| IMG archive access | Implemented and tested |
| Memory-mapped archive | Implemented |
| Concurrent read access | Implemented |
| Loose-file overrides | Tested |
| Dedicated mod directories | Implemented |
| Custom mod load order | Implemented |
| Disabled mod entries | Supported |
| Default alphabetical order | Supported |
| Original archive preservation | Supported |

The native VFS maps the prepared archive once and exposes its contents through a common file-access layer.

Mod files can override prepared game data without permanently modifying the original archive.

### Planned Modding Capabilities

<table align="center">
  <tr>
    <td valign="top" width="400">
      <h3>Visual & Asset Modding</h3>
      <ul>
        <li>HD texture replacement</li>
        <li>Native model replacement</li>
        <li>Custom vehicles</li>
        <li>Custom pedestrian models</li>
        <li>Map modifications</li>
        <li>Object modifications</li>
        <li>Animation modifications</li>
        <li>Audio replacement</li>
      </ul>
    </td>
    <td valign="top" width="400">
      <h3>Gameplay & Mod Management</h3>
      <ul>
        <li>Gameplay data modifications</li>
        <li>Vehicle handling modifications</li>
        <li>Custom scripts</li>
        <li>Dedicated Modloader</li>
        <li>Separate mod directories</li>
        <li>Mod load-order management</li>
        <li>Non-destructive file overrides</li>
      </ul>
    </td>
  </tr>
</table>

Runtime-wide support depends on the completion of the corresponding native engine subsystems.

### Development Tools

| Tool | Purpose |
| :--- | :--- |
| IMG Tool | Inspect, extract, package and replace archive entries |
| TXD Tool | Convert native textures to DDS/PNG and back |
| MDL Tool | Export and import models using glTF 2.0 GLB |
| VFS Test | Verify mod priority, overrides and file resolution |
| Import Verifier | Validate imported geometry and asset references |

### Model Conversion Validation

<p align="center">
  <strong>689 / 689 Native Model Round-Trips</strong><br>
  <img src="https://img.shields.io/badge/Round--Trip%20Validation-100%25%20Passed-238636?style=for-the-badge">
</p>

All 689 native model files completed a documented byte-for-byte round-trip through the model conversion tools.

Unmodified texture dictionary repack tests also matched the corresponding native source files.

Individual public releases of these development tools have not yet been announced.

---

## PC Features

### Native Input & Presentation

| Feature | Current Status |
| :--- | :--- |
| Keyboard and mouse | Current player controls implemented |
| Controller support | Native input implemented |
| Analog movement | Implemented |
| Mouse camera | Implemented |
| Free camera | Implemented |
| Fullscreen | Internal toggle |
| Resolution control | Internal setting |
| Frame-rate limiter | Internal setting |
| HUD visibility | Configurable |
| HUD position | Configurable |
| Font size | Configurable |
| Screenshot capture | Implemented in SDR |
| Overlay themes | 13 themes |
| Native trainer | Partially implemented |
| Complete frontend | Planned |

### Development Shortcuts

| Shortcut | Function |
| :--- | :--- |
| `F1` | Help |
| `F2` | Video and HUD settings |
| `F3` | Trainer |
| `F4` | Performance overlay |
| `Shift + F4` | CSV performance recording |
| `F5` | Rendering resolution |
| `F6` | Frame-rate limiter |
| `F7` | Trails |
| `F8` | Free camera |
| `F9` | HUD visibility |
| `Ctrl + F10` | Developer interface |
| `F11` | Fullscreen |
| `F12` | Screenshot capture |

### Native Trainer

The internal development trainer currently provides access to supported native engine state.

- Time and weather control.
- Time and weather freezing.
- Game-speed adjustment.
- Teleportation.
- Camera position.
- Player health and armor.
- Money.
- Invulnerability.
- Stamina and movement modifiers.

Entries for unimplemented gameplay systems remain disabled.

### Launcher & Platform Direction

<p align="center">
  <img src="https://img.shields.io/badge/Launcher-Windows-0078D4?style=for-the-badge">
  <img src="https://img.shields.io/badge/Launcher-Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black">
  <img src="https://img.shields.io/badge/Launcher-macOS-000000?style=for-the-badge&logo=apple">
</p>

A new lightweight launcher is planned around the native engine architecture.

The intended launcher platforms are Windows, Linux and macOS.

The launcher is intended to simplify:

- Initial installation and game preparation.
- Local asset extraction.
- Engine configuration.
- Graphics settings.
- Mod management.
- Future update management.

Native game-runtime compatibility must be developed and validated independently for each platform.

Support for processors without AVX and a wider range of Vulkan-capable GPUs remains an investigation target.

Exact minimum system requirements are not yet established.

---

## Performance & Validation

The Native Vulkan engine is designed to significantly reduce unnecessary console-related processing overhead.

Its primary objectives are:

- Lower CPU overhead.
- Efficient GPU submission.
- Reduced redundant asset data.
- Improved memory organization.
- Better multicore utilization.
- Stable frame pacing.
- Independent simulation timing.
- Improved scalability across different hardware configurations.

### Internal Engineering Measurements

<table align="center">
  <tr>
    <td align="center" width="250">
      <h2>~7.5 MB</h2>
      Standalone Executable
    </td>
    <td align="center" width="250">
      <h2>22 ms</h2>
      Asset Loader Validation
    </td>
    <td align="center" width="250">
      <h2>115 ms</h2>
      Initial World Setup
    </td>
  </tr>
</table>

| Measurement | Documented Result |
| :--- | ---: |
| Standalone native executable | Approx. 7.5 MB |
| Asset loader validation, 32 threads | 22 ms |
| Initial four-level city load and LOD setup | 115 ms |
| Initial world visibility selection | 0.05–0.07 ms |
| Unified world visibility selection | 0.12–0.15 ms |
| Static collision world load | 3 ms |
| Collision ray query | Approx. 0.47 µs |
| Object physics stress processing | 0.20–0.29 ms |
| Animation processing | Approx. 1 µs per character/step |
| Player and camera processing | Approx. 3.0 µs per step |
| HUD and radar processing | Approx. 4.3 µs per test image |

These measurements represent isolated internal engineering tests rather than complete gameplay-frame timings.

### Automated Validation

| Test | Documented Result |
| :--- | :--- |
| Asset loading | Imported counts matched |
| Initial world selection | 1,623 cameras × 2 ranges × 4 hours |
| Unified city selection | 1,623 cameras × 3 ranges × 4 hours |
| World selection errors | 0 in documented tests |
| Sky validation | 24 hours × 8 directions |
| Invalid sky sprites | 0 |
| Collision ray comparison | 2,000 matching results |
| Collision BVH comparison | 1,460 matching results |
| Player movement validation | 3,311 scenarios |
| Animation timing | Validated at 60 and 120 steps/s |
| Player timing | Validated at 30, 60, 120 and 240 steps/s |
| Radar positions | 3,060 tested |
| Texture hashes | 2,917 matching results |
| Texture pixels | Approx. 4.7 million matching comparisons |
| Native model round-trips | 689 byte-identical results |

### Early Rendering Performance

<p align="center">
  <a href="docs/native-vulkan/screenshots/industrial-daylight.webp">
    <img src="docs/native-vulkan/screenshots/industrial-daylight.webp" width="100%" alt="Native Vulkan Rendering Performance">
  </a>
</p>


<p align="center">
  <img src="https://img.shields.io/badge/Renderer-Native%20Vulkan-A9282C?style=for-the-badge">
  <img src="https://img.shields.io/badge/Measurement-Early%20Rendering%20Preview-E97132?style=for-the-badge">
</p>

Several internal development screenshots demonstrate rendering performance close to or above 1,000 FPS in specific early rendering scenes.

One industrial daylight capture displays approximately 1,209 FPS.

These initial results are encouraging, particularly considering that the native engine is still under active development.

> [!IMPORTANT]
> These are early rendering measurements, not final gameplay benchmarks.
>
> Complete vehicle simulation, pedestrian AI, traffic, mission logic and other gameplay systems are not yet running in these scenes.
>
> Final performance will be evaluated after additional engine subsystems have been integrated.

---

## Screenshot Gallery

<p align="center">
  <strong>December 22, 2026 — Internal Native Vulkan Development Build</strong>
</p>

<p align="center">
  <a href="docs/native-vulkan/screenshots/night-skyline.webp">
    <img src="docs/native-vulkan/screenshots/night-skyline.webp" width="100%" alt="Liberty City at Night">
  </a>
</p>

<p align="center">
  Liberty City rendered directly by the new native Vulkan engine.<br>
  Click on any screenshot to view its original resolution.
</p>

<h3 align="center">Daylight & City Detail</h3>

<table align="center">
  <tr>
    <td align="center"><strong>Golden Hour</strong></td>
    <td align="center"><strong>Misty Waterfront</strong></td>
  </tr>
  <tr>
    <td><a href="docs/native-vulkan/screenshots/bridge-golden-hour.webp"><img src="docs/native-vulkan/screenshots/bridge-golden-hour.webp" width="480"></a></td>
    <td><a href="docs/native-vulkan/screenshots/misty-waterfront.webp"><img src="docs/native-vulkan/screenshots/misty-waterfront.webp" width="480"></a></td>
  </tr>
  <tr>
    <td align="center"><strong>Chinatown</strong></td>
    <td align="center"><strong>Residential Street</strong></td>
  </tr>
  <tr>
    <td><a href="docs/native-vulkan/screenshots/chinatown.webp"><img src="docs/native-vulkan/screenshots/chinatown.webp" width="480"></a></td>
    <td><a href="docs/native-vulkan/screenshots/residential-street.webp"><img src="docs/native-vulkan/screenshots/residential-street.webp" width="480"></a></td>
  </tr>
  <tr>
    <td align="center"><strong>City Avenue</strong></td>
    <td align="center"><strong>Industrial District</strong></td>
  </tr>
  <tr>
    <td><a href="docs/native-vulkan/screenshots/city-avenue.webp"><img src="docs/native-vulkan/screenshots/city-avenue.webp" width="480"></a></td>
    <td><a href="docs/native-vulkan/screenshots/industrial-daylight.webp"><img src="docs/native-vulkan/screenshots/industrial-daylight.webp" width="480"></a></td>
  </tr>
</table>

<h3 align="center">Sunset & Twilight</h3>

<table align="center">
  <tr>
    <td align="center"><strong>Elevated Road</strong></td>
    <td align="center"><strong>Curve at Sunset</strong></td>
  </tr>
  <tr>
    <td><a href="docs/native-vulkan/screenshots/elevated-road-dusk.webp"><img src="docs/native-vulkan/screenshots/elevated-road-dusk.webp" width="480"></a></td>
    <td><a href="docs/native-vulkan/screenshots/curve-at-sunset.webp"><img src="docs/native-vulkan/screenshots/curve-at-sunset.webp" width="480"></a></td>
  </tr>
  <tr>
    <td align="center"><strong>Arena at Sunset</strong></td>
    <td align="center"><strong>Downtown Orange Sky</strong></td>
  </tr>
  <tr>
    <td><a href="docs/native-vulkan/screenshots/arena-at-sunset.webp"><img src="docs/native-vulkan/screenshots/arena-at-sunset.webp" width="480"></a></td>
    <td><a href="docs/native-vulkan/screenshots/downtown-orange-sky.webp"><img src="docs/native-vulkan/screenshots/downtown-orange-sky.webp" width="480"></a></td>
  </tr>
  <tr>
    <td align="center"><strong>Callahan Bridge Approach</strong></td>
    <td align="center"><strong>Street-Level Towers</strong></td>
  </tr>
  <tr>
    <td><a href="docs/native-vulkan/screenshots/callahan-approach.webp"><img src="docs/native-vulkan/screenshots/callahan-approach.webp" width="480"></a></td>
    <td><a href="docs/native-vulkan/screenshots/street-level-towers.webp"><img src="docs/native-vulkan/screenshots/street-level-towers.webp" width="480"></a></td>
  </tr>
  <tr>
    <td align="center"><strong>Skyscrapers at Twilight</strong></td>
    <td align="center"><strong>Liberty City Skyline</strong></td>
  </tr>
  <tr>
    <td><a href="docs/native-vulkan/screenshots/skyscrapers-twilight.webp"><img src="docs/native-vulkan/screenshots/skyscrapers-twilight.webp" width="480"></a></td>
    <td><a href="docs/native-vulkan/screenshots/night-skyline.webp"><img src="docs/native-vulkan/screenshots/night-skyline.webp" width="480"></a></td>
  </tr>
</table>

<h3 align="center">Liberty City at Night</h3>

<table align="center">
  <tr>
    <td align="center"><strong>Moonlit Downtown</strong></td>
    <td align="center"><strong>Moonlit Plaza</strong></td>
  </tr>
  <tr>
    <td><a href="docs/native-vulkan/screenshots/moonlit-downtown.webp"><img src="docs/native-vulkan/screenshots/moonlit-downtown.webp" width="480"></a></td>
    <td><a href="docs/native-vulkan/screenshots/moonlit-plaza.webp"><img src="docs/native-vulkan/screenshots/moonlit-plaza.webp" width="480"></a></td>
  </tr>
  <tr>
    <td align="center"><strong>Waterfront at Night</strong></td>
    <td align="center"><strong>Searchlights</strong></td>
  </tr>
  <tr>
    <td><a href="docs/native-vulkan/screenshots/waterfront-night.webp"><img src="docs/native-vulkan/screenshots/waterfront-night.webp" width="480"></a></td>
    <td><a href="docs/native-vulkan/screenshots/searchlights-night.webp"><img src="docs/native-vulkan/screenshots/searchlights-night.webp" width="480"></a></td>
  </tr>
  <tr>
    <td align="center"><strong>Office District</strong></td>
    <td align="center"><strong>Industrial District</strong></td>
  </tr>
  <tr>
    <td><a href="docs/native-vulkan/screenshots/office-district-night.webp"><img src="docs/native-vulkan/screenshots/office-district-night.webp" width="480"></a></td>
    <td><a href="docs/native-vulkan/screenshots/industrial-night.webp"><img src="docs/native-vulkan/screenshots/industrial-night.webp" width="480"></a></td>
  </tr>
</table>

---

## Development Roadmap

<p align="center">
  <img src="https://img.shields.io/badge/Development-Active-238636?style=for-the-badge">
  <img src="https://img.shields.io/badge/Release%20Date-TBA-555555?style=for-the-badge">
</p>

### Native Engine Milestones

| Stage | Development Area | Status |
| :---: | :--- | :--- |
| E0 | Function inventory and classification | ![Review](https://img.shields.io/badge/Status-Review-blue?style=flat-square) |
| E1 | Standalone native engine | ![Built](https://img.shields.io/badge/Status-Built-238636?style=flat-square) |
| E2 | Native asset pipeline | ![Core](https://img.shields.io/badge/Status-Core%20Implemented-238636?style=flat-square) |
| E3 | World, rendering, time and weather | ![Validation](https://img.shields.io/badge/Status-Validation-2878c7?style=flat-square) |
| E4 | Collision and physics | ![Tested](https://img.shields.io/badge/Status-Internally%20Tested-238636?style=flat-square) |
| E5 | Player, animation, camera and HUD | ![Progress](https://img.shields.io/badge/Status-In%20Progress-E97132?style=flat-square) |
| E6 | Native vehicle systems | ![Research](https://img.shields.io/badge/Status-Research-E97132?style=flat-square) |
| E7 | Pedestrians, weapons and gameplay AI | ![Planned](https://img.shields.io/badge/Status-Planned-555555?style=flat-square) |
| E8 | Traffic, routing and transport systems | ![Planned](https://img.shields.io/badge/Status-Planned-555555?style=flat-square) |
| E9 | Native SCM interpreter and missions | ![Planned](https://img.shields.io/badge/Status-Planned-555555?style=flat-square) |
| E10 | Audio, particles, lighting and effects | ![Planned](https://img.shields.io/badge/Status-Planned-555555?style=flat-square) |
| E11 | Frontend, configuration and savegames | ![Planned](https://img.shields.io/badge/Status-Planned-555555?style=flat-square) |
| E12 | Final native dependency cleanup and validation | ![Planned](https://img.shields.io/badge/Status-Planned-555555?style=flat-square) |

### Long-Term Objectives

- [ ] Complete native game-system coverage.
- [ ] Eliminate remaining legacy runtime dependencies.
- [ ] Complete native vehicle simulation.
- [ ] Implement native pedestrian AI.
- [ ] Implement native traffic simulation.
- [ ] Complete police and wanted-level behavior.
- [ ] Implement native weapons and combat.
- [ ] Complete native SCM interpretation.
- [ ] Validate original mission progression.
- [ ] Complete radio and gameplay audio.
- [ ] Complete particles and dynamic effects.
- [ ] Complete native frontend and savegame systems.
- [ ] Complete runtime-wide Modloader support.
- [ ] Develop a lightweight cross-platform launcher.
- [ ] Improve low-end hardware compatibility.
- [ ] Investigate additional runtime platforms.
- [ ] Establish reproducible gameplay benchmarks.
- [ ] Validate original gameplay parity.

There is currently no announced release date.

Development progress is measured through native subsystem coverage, functionality, automated validation and original-game behavioral comparison.

---

## Known Limitations

| Area | Current Limitation |
| :--- | :--- |
| World rendering | Further visual and interactive validation |
| Physics | Original collision gaps and remaining dynamic edge cases |
| Player | Further interactive validation and combat |
| Vehicles | Native vehicle implementation incomplete |
| AI and population | Full pedestrian, traffic and police behavior pending |
| Missions | Native SCM interpreter not yet implemented |
| Audio | Complete gameplay-event audio and radio pending |
| Effects | Particles, advanced lighting and dynamic shadows pending |
| HUD | Remaining weapon indicators and mission markers |
| Frontend | Complete settings, menus and subtitles pending |
| Savegames | Native savegame system planned |
| Compatibility | Minimum hardware specifications not established |

---

## Frequently Asked Questions

### Is this simply a Vulkan version of the existing Recomp?

No. The Native Vulkan project is a separate standalone engine direction.

The objective is to replace the remaining recompiled game code and console-specific runtime architecture with native PC implementations.

### Does 100% native mean the game is already completed?

No. The term describes the intended final engine architecture.

Several major gameplay subsystems remain under development.

### Will performance be significantly better?

That is one of the primary goals.

The new engine is designed to eliminate unnecessary console-specific processing overhead and introduce more efficient native rendering, simulation and data management.

The initial internal measurements are encouraging, but final performance requires representative gameplay benchmarks.

### Will modding be supported?

Yes. Native modding is a central development objective.

The project already features a native IMG archive, asset conversion tools and a Virtual File System with mod overrides and load-order management.

Additional modding capabilities will become available as their corresponding engine subsystems are completed.

### Will Linux and macOS be supported?

A cross-platform launcher is planned.

Additional native game-runtime platforms remain subject to development and independent compatibility testing.

### Will older computers be supported?

Broader hardware compatibility is an important objective.

Exact Vulkan requirements, CPU instruction-set requirements and minimum system specifications will be determined through testing.

### Can I download the Native Vulkan build?

Not yet.

The project is currently in internal development.

The existing DirectX 11 beta remains available through the main project.

<p align="center">
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/releases/tag/v0.3.1">
    <img src="https://img.shields.io/badge/Download-LCS%20Recomp%20v0.3.1-238636?style=for-the-badge&logo=github">
  </a>
</p>

---

## Development Philosophy

LCS Recomp is an independently developed solo project.

The objective is not to change the fundamental identity of Liberty City Stories, but to preserve its original experience while establishing a modern technical foundation for native PC execution, performance improvements and long-term modding support.

I define the project architecture, technical direction, development priorities, feature design and release decisions.

Claude and locally hosted language models are used to assist with implementation, analysis and debugging.

Testing, quality control and final technical responsibility remain mine.

---

## Community & Project Links

<table align="center">
  <tr>
    <td align="center" width="250">
      <strong>Main Project</strong><br><br>
      <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/tree/main"><img src="https://img.shields.io/badge/Visit-Main%20Repository-2878c7?style=for-the-badge&logo=github"></a><br><br>
      Existing DX11 Recompilation
    </td>
    <td align="center" width="250">
      <strong>Community</strong><br><br>
      <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/discussions"><img src="https://img.shields.io/badge/Join-Discussions-238636?style=for-the-badge"></a><br><br>
      Feedback and Discussion
    </td>
    <td align="center" width="250">
      <strong>Issue Tracker</strong><br><br>
      <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/issues"><img src="https://img.shields.io/badge/Report-Issues-555555?style=for-the-badge"></a><br><br>
      Bug Reports and Suggestions
    </td>
  </tr>
</table>

---

## Credits & Legal Notice

LCS Recomp is an unofficial, independently developed fan project.

Existing third-party projects and contributors are credited in the [main project's credits](https://github.com/NicoWayne95/lcs-ps2-recomp/tree/main#credits).

Grand Theft Auto, Liberty City Stories and associated trademarks and copyrighted content belong to their respective owners.

This project is not affiliated with or endorsed by Rockstar Games, Rockstar Leeds, Rockstar North, Take-Two Interactive or Sony Interactive Entertainment.

No original game ISO or distributable original game asset archive is included.

Users must provide their own legally obtained, supported copy of the original game. Required game data is imported locally.

Third-party components remain subject to their respective licenses.

---

<p align="center">
  <a href="docs/native-vulkan/screenshots/moonlit-downtown.webp">
    <img src="docs/native-vulkan/screenshots/moonlit-downtown.webp" width="100%" alt="Liberty City">
  </a>
</p>

<h2 align="center">Liberty City Stories. Rebuilt for PC.</h2>

<p align="center">
  Developed independently, in my spare time,<br>
  with the goal of preserving the original experience<br>
  and building a more capable native foundation.
</p>

<p align="center">
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/tree/main">Main Project</a> ·
  <a href="#project-status">Development Status</a> ·
  <a href="#screenshot-gallery">Screenshots</a> ·
  <a href="#development-roadmap">Roadmap</a> ·
  <a href="https://github.com/NicoWayne95/lcs-ps2-recomp/discussions">Community</a>
</p>

<p align="center">
  <strong>See you in Liberty City!</strong>
</p>
