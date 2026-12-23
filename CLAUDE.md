# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

ShaderGraphStereo is a visionOS sample app demonstrating stereoscopic image rendering using RealityKit and a ShaderGraph material. It loads left/right image pairs into a `ShaderGraphMaterial` (`StereoMaker.usda`) applied to a plane entity, displaying each eye's texture independently.

## Build & Test

Xcode project, no Makefile. Build via Xcode or `xcodebuild`:

```bash
xcodebuild -project "ShaderGraph Stereo.xcodeproj" -scheme "SG Stereo revised" \
  -destination 'platform=visionOS Simulator,name=Apple Vision Pro' build
```

There are two app targets, each with its own scheme: "SG Stereo revised" and "SG Stereo simple". No tests are configured.

## Architecture

### Data flow
- `StereoPair` — plain struct with `leftImageName`, `rightImageName`, `comment`, `id`; four static examples bundled as asset catalog images
- `ImageViewer` — top-level view; holds `@State var selectedPair: StereoPair`; cycles through pairs via a "Next" button
- `StereoView` — `RealityView`-based view; loads `StereoMaker.usda` ShaderGraphMaterial in the async `make:` closure; applies textures per image pair in `updateStereo`

### Stereo rendering
- `StereoView` loads `ShaderGraphMaterial` named `/Root/StereoImage` from `StereoMaker.usda` (local RealityKitContent package)
- Sets `LeftImage` and `RightImage` parameters with `TextureResource` objects
- Scales a plane `ModelEntity` based on right image aspect ratio
- In `StereoView_revised.swift` only, entity name is set to `imagePair.id`; the `update:` closure early-exits if name matches (avoids redundant reloads on window resize)

### Two versions of `StereoView`
`StereoView_simple.swift` and `StereoView_revised.swift` both define `struct StereoView` on purpose. Each belongs to only one target ("SG Stereo simple" and "SG Stereo revised"), so they do not conflict. The README compares the two; keep both files.

### Dependencies (SPM)
- **RealityKitContent** — local package at `Packages/RealityKitContent/` providing `StereoMaker.usda`

### Deployment target
visionOS 2.2.

## Known Issues & Fix Plan

### Bugs
- **`TextureResource` load blocks render thread** (`StereoView_revised.swift` `updateStereo`): `TextureResource.load(named:)` is the synchronous overload, called from the `update:` closure which runs on the render thread. Move texture loading into a `.task(id: imagePair.id)` modifier using the async overload; store results in `@State var leftTexture` / `@State var rightTexture`; the `update:` closure should only apply already-loaded textures to the material.
- **Aspect ratio inversion for portrait images** (`StereoView_revised.swift:71–73`): the portrait branch sets `planeWidth = planeSideLength * aspectRatio` (too wide) and `planeHeight = planeSideLength` (too short). Should be `planeWidth = planeSideLength / aspectRatio`.

### Dead code in `StereoView_revised.swift`
- `@Environment(\.openWindow) var openWindow` (line 19) — never called
- `GeometryReader { geometry in` wrapper (lines 25, 45) — `geometry` never referenced; causes greedy layout expansion
- `let _ = Self._printChanges()` (line 29) — debug API, logs to stdout on every body evaluation; remove before shipping
- `@State private var leftTexture` / `@State private var rightTexture` (lines 16–17) — declared but never assigned (local `let` constants shadow them in `updateStereo`); wire them up as part of the async texture-loading fix or remove

### Texture leak (historical)
- Code comments and the README describe texture leaks when images change. The README reports them fixed as of visionOS 2.2. Cycling images on the visionOS 27.3 simulator (December 2026, ~98 texture loads) showed no growth in either target. Not re-tested on device.
- When measuring in the simulator, watch the `SimMetalHost` process; texture memory does not appear in the app's own footprint.

### Type system gap
- `StereoPair` defines a free `==` operator (line 22) but does not declare `: Equatable` conformance; add `Equatable` to the struct declaration so the type works in generic contexts

### Architecture
- `ImageViewer` cycles pairs via a manual if/else chain — fragile; add a `StereoPair` all-pairs array and index arithmetic instead
- `ShaderGraphMaterial` is loaded per `StereoView` instance; if multiple instances exist it should be cached and shared (only texture parameters change per image)
