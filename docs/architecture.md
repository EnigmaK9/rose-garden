<!--
  Creation Date: 2026-07-20
  Last Modified Date: 2026-07-20
  Description: Architecture document for the rose-garden Three.js application.
  Author: enigmak9
-->
# Architecture

## Overview

The application is a single-file first-person experience built on Three.js
0.169, loaded via ES importmaps from unpkg. No bundler, no package manager, no
build step. The entire scene — geometry, textures, shaders, and controls — is
defined in one `index.html` (~1220 lines).

## Design Principles

1. **Zero external assets**. Every texture is painted on an HTML Canvas at
   runtime (`paint()` helper). No PNG, JPG, or GLTF files beyond the ambient
   audio loop.
2. **Single file**. The whole app ships as one HTML document. This keeps
   deployment trivial (any HTTP server) and avoids the toolchain overhead that
   a meditative toy should not carry.
3. **Phone-first quality preset**. Phones default to a light preset (fewer
   roses, no shadows, no post-processing). The preset can be toggled at
   runtime.
4. **Procedural everything**. Terrain, sky, tree, roses, and falling petals are
   all generated algorithmically. Nothing is hand-placed except the tree at the
   origin.

## Module Graph

```
index.html
  ├── Three.js (unpkg importmap)
  │   ├── three.module.js
  │   ├── controls/PointerLockControls.js
  │   ├── utils/BufferGeometryUtils.js        — mergeGeometries
  │   └── postprocessing/
  │       ├── EffectComposer.js
  │       ├── RenderPass.js
  │       ├── UnrealBloomPass.js
  │       ├── ShaderPass.js
  │       └── OutputPass.js
  ├── audio/rose-garden.mp3                    — <audio> element
  └── (no other files)
```

## System Layers

### 1. Scene Setup (lines 98–129)

Constants for quality tiers (`ROSE_COUNT`, `GROUND_SEGMENTS`,
`FALL_COUNT`) are chosen before construction. The renderer, scene, and
camera are initialized. `heightAt(x, z)` — a Gaussian — is the single
source of truth for terrain elevation.

### 2. Canvas Textures (lines 132–229)

The `paint(size, drawFn, repeat)` helper creates a canvas, calls a
drawing function, and returns a `THREE.CanvasTexture`. Five textures are
painted:

| Texture | Size | Description |
|---|---|---|
| `grassTex` | 512 | Green base with soil mottling and blade strokes |
| `gravelTex` | 512 | Pebbles with scattered fallen petals |
| `barkTex` | 512 | Vertical fissures on brown wood |
| `leafTex` | 512 | Overlapping elliptical leaf shapes |
| `petalTex` | 256 | Veined petals with gradient from dark base to pale edge |

### 3. Sky (lines 232–286)

A large inverted sphere with a custom `ShaderMaterial`. The fragment shader
blends `top` (blue) to `bottom` (warm horizon), layers three octaves of
hash-based noise for clouds, applies a tight sun halo (`pow(d, 160)`), and
burns the horizon to pale gold. A directional light and hemisphere light
match the sun color. A `CircleGeometry` disc renders the visible sun.

### 4. Terrain and Path (lines 288–352)

The ground is a `PlaneGeometry` whose Z is displaced by `heightAt` plus a
cheap ripple (`Math.sin`). A `CatmullRomCurve3` defines the looping path.
The path mesh is a ribbon built from `getSpacedPoints`, with each vertex
raised to terrain height. `distToPath(x, z)` is used during rose placement
to keep flowers off the gravel.

### 5. Tree (lines 356–461)

Recursive branching (`grow()`): starting from the origin, each branch
produces 2–3 children with randomized spread and taper. All branch
cylinders are merged via `mergeGeometries` into one trunk mesh. Tip
positions feed into canopy blob generation: noise-deformed icosahedra
merged into one canopy mesh. A carved-name ring sits on the trunk, facing
the path approach.

### 6. Rose Instancing (lines 464–597)

**Geometry**: one petal is a `PlaneGeometry` warped sideways (cup) and
backward (curl). Three whorls of petals around a central cone bud are
merged into one `bloomGeo`. A stem cylinder and a cupped leaf are separate
geometries.

**Wind sway**: a custom `onBeforeCompile` hook injects a `time` uniform and
replaces the `begin_vertex` block. Sway amplitude is `above²` (height above
terrain squared), so the bend is zero at ground level and grows upward.
The same phase offset (`ip.x * 0.7 + ip.z * 0.5`) keeps stem, bloom, and
leaf of one plant coherent.

**Placement**: rejection sampling inside a disc, excluding the tree center
(`radius < 9`) and the path corridor. Each plant gets a random yaw, slight
tilt, and a color from an 8-color palette.

### 7. Falling Petals (lines 600–621)

An `InstancedMesh` of petal geometries. Each petal has state (position,
speed, spin, phase, size). They fall, flutter sideways, and recycle above
the player when they hit the ground. The spawn box follows the camera so
the air always looks full without simulating the entire map.

### 8. Atmosphere Effects (lines 624–671)

- **Light shafts**: four additive cylinders aimed steeply downward near the
  tree, with a gradient texture fading to transparent at the bottom.
- **Dust motes**: 700 `Points` in a box that follows the player, with
  additive blending.

### 9. Post-Processing (lines 673–697)

`EffectComposer` chain: `RenderPass` → `UnrealBloomPass` (threshold 0.85,
only the sun disc passes) → `ShaderPass` (warm multiply + gamma lift +
vignette) → `OutputPass`. On the light preset, the composer is bypassed
entirely and `renderer.render()` is called directly.

### 10. Controls (lines 699–1123)

**Keyboard**: `PointerLockControls` with WASD/arrows and Shift to run.
Height follows terrain + 1.65m eye level, with a head-bob sine.

**Touch**: a virtual joystick (left half of screen) for movement, drag on
the right half for camera rotation. Touch IDs are tracked across
`touchstart`/`touchmove`/`touchend`. On orientation change, all touches
are dropped and the joystick recenters.

**Gamepad**: standard mapping. Left stick for movement, right stick for
look. Edge detection on buttons triggers exercises.

### 11. Therapeutic Exercises (lines 749–904)

Each exercise is a state machine with its own pacing disc (a
`CircleGeometry` + `RingGeometry` attached to the camera).

| Exercise | Key | Disc behavior | State machine |
|---|---|---|---|
| Breathing | B | Expands during inhale, shrinks during exhale, steady during hold | 3-phase cycle: inhale(4s) → hold(4s) → exhale(6s) |
| PMR | R | Shrinks+warm→red during tense, expands+cool→blue during release | 7 groups × 2 phases (5s tense, 10s release) |
| Anger calm | C | Same as breathing for paced cycles, steady for grounding | 13-step sequence: acknowledgment → 3 breath cycles → 5-4-3-2-1 grounding |

Coaching text is displayed in a fixed overlay div at the bottom of the
screen.

### 12. Quality Preset (lines 909–965)

`lowSpec` starts `true` on touch devices. Toggling rebuilds nothing: it
adjusts `pixelRatio`, `shadowMap.enabled`, post-processing bypass, and
instance `count` on the instanced meshes. Button bar is created in JS for
on-screen access to exercises and the quality toggle.

### 13. Viewport Sync (lines 1127–1153)

A debounced `requestAnimationFrame` handler responds to `resize`,
`orientationchange`, `visualViewport.resize`, and
`screen.orientation.change`. On orientation change, all active touches are
dropped so the joystick re-anchors to the new layout.

### 14. Main Loop (lines 1155–1221)

Per frame: update wind time uniforms, poll gamepad, tick exercise state
machines, apply movement (keyboard + gamepad + touch), clamp to world
bounds and tree exclusion zone, apply head bob, update falling petals,
reposition sky and motes to follow camera, render (composer or direct
depending on quality preset).

## Data Flow

```
Input (keyboard/touch/gamepad)
  → pad object / keys set
  → movement applied to controls.object.position
  → position clamped to world bounds
  → camera Y set from heightAt(x, z) + eyeLevel + headBob

Exercise state machines
  → disc scale/color updated
  → coaching text written to DOM overlay

Wind time uniform
  → injected into stem/bloom/leaf vertex shaders
  → per-instance sway computed in GPU

Petals
  → CPU update: fall, flutter, recycle
  → instance matrices uploaded each frame

Post-processing (quality preset only)
  → render scene to render target
  → bloom (sun disc only)
  → warm grade + vignette
  → output to screen
```

## Performance Strategy

- **InstancedMesh** for roses (7500), stems, leaves, and petals — one draw
  call per geometry type.
- **mergeGeometries** for tree branches (24 cylinders → 1 mesh) and canopy
  blobs.
- **Phone preset** halves the rose count, disables shadows and bloom,
  sets `pixelRatio` to 1, and bypasses the composer's render targets.
  These are the four things that exhaust mobile GPU memory.
- **Canvas textures** are generated once at load time; no image decode
  overhead.
- **Frustum culling** is disabled only for petals and motes (they recycle
  into a box around the player, so the culling computation costs more than
  drawing them).
