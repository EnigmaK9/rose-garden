<!--
  Creation Date: 2026-07-20
  Last Modified Date: 2026-07-20
  Description: Mermaid flowcharts for the rose-garden application.
  Author: enigmak9
-->
# Flowcharts

## Application Startup

```mermaid
flowchart TD
    A[Browser loads index.html] --> B[Parse HTML / CSS]
    B --> C[Register error handler]
    C --> D[Load Three.js via importmap]
    D --> E{touch device?}
    E -->|yes| F[lowSpec = true]
    E -->|no| G[lowSpec = false]
    F --> H[Set quality constants]
    G --> H
    H --> I[Create renderer + scene + camera]
    I --> J[Paint canvas textures]
    J --> K[Build sky + sun + lights]
    K --> L[Build terrain + path]
    L --> M[Build tree]
    M --> N[Build rose geometries + instanced meshes]
    N --> O[Place roses via rejection sampling]
    O --> P[Create falling petals]
    P --> Q[Build light shafts + dust motes]
    Q --> R[Setup post-processing composer]
    R --> S[Setup controls: keyboard, touch, gamepad]
    S --> T[Build exercise state machines + discs]
    T --> U[Build UI buttons + quality toggle]
    U --> V[applyQuality]
    V --> W[Start animation loop]
    W --> X[HUD visible, waiting for click]
```

## Main Loop

```mermaid
flowchart TD
    A[requestAnimationFrame] --> B[Compute dt, clamp to 0.1]
    B --> C[Update wind time uniforms]
    C --> D[Poll gamepad]
    D --> E[Tick breathing.update]
    E --> F[Tick pmr.update]
    F --> G[Tick calm.update]
    G --> H{controls locked or pad active?}
    H -->|no| M
    H -->|yes| I[Compute movement vector]
    I --> J[Apply movement + head bob]
    J --> K[Clamp to world bounds]
    K --> L[Set camera Y from heightAt]
    L --> M[Reposition sky to camera]
    M --> N[Update falling petals: fall, flutter, recycle]
    N --> O[Upload petal instance matrices]
    O --> P[Reposition motes to camera]
    P --> Q{lowSpec?}
    Q -->|yes| R[renderer.render scene, camera]
    Q -->|no| S[composer.render]
    R --> A
    S --> A
```

## Exercise: Diaphragmatic Breathing

```mermaid
stateDiagram-v2
    [*] --> Inactive
    Inactive --> Inhale : toggle (B key)
    Inhale --> Hold : 4s elapsed
    Hold --> Exhale : 4s elapsed
    Exhale --> Inhale : 6s elapsed, cycles++
    Inhale --> Inactive : toggle (B key)
    Hold --> Inactive : toggle (B key)
    Exhale --> Inactive : toggle (B key)

    state Inhale {
        [*] --> expanding : disc scales 0.45 → 1.0
    }
    state Hold {
        [*] --> steady : disc stays at 1.0
    }
    state Exhale {
        [*] --> shrinking : disc scales 1.0 → 0.45
    }
```

## Exercise: Progressive Muscle Relaxation

```mermaid
stateDiagram-v2
    [*] --> Inactive
    Inactive --> Tense : toggle (R key)
    Tense --> Release : 5s elapsed
    Release --> Tense : 10s elapsed, next group
    Release --> Complete : all 7 groups done, completed++
    Complete --> Tense : restart cycle
    Tense --> Inactive : toggle (R key)
    Release --> Inactive : toggle (R key)

    state Tense {
        [*] --> disc_shrinks : 1.0 → 0.65, warm → red
    }
    state Release {
        [*] --> disc_expands : 0.65 → 1.0, red → cool blue
    }
```

## Exercise: Anger Calm-Down

```mermaid
stateDiagram-v2
    [*] --> Inactive
    Inactive --> Acknowledge : toggle (C key)
    Acknowledge --> Inhale1 : 7s
    Inhale1 --> Exhale1 : 4s
    Exhale1 --> Inhale2 : 8s
    Inhale2 --> Exhale2 : 4s
    Exhale2 --> Inhale3 : 8s
    Inhale3 --> Exhale3 : 4s
    Exhale3 --> See5 : 8s, "name 5 things you see"
    See5 --> Hear4 : 16s, "name 4 things you hear"
    Hear4 --> Touch3 : 13s, "name 3 things you can touch"
    Touch3 --> Smell2 : 11s, "name 2 things you can smell"
    Smell2 --> Gratitude1 : 9s, "1 thing you are grateful for"
    Gratitude1 --> WalkSlow : 9s
    WalkSlow --> [*] : 11s, auto-toggle off

    note right of Exhale3
        Exhale is 2x the inhale —
        this is what lowers
        physiological arousal
    end note
```

## Wind Sway Pipeline

```mermaid
flowchart LR
    A[CPU: set time uniform] --> B[Vertex shader: read instanceMatrix]
    B --> C[Extract instance position from matrix column 3]
    C --> D[Compute groundY = heightAt position.xz]
    D --> E["Compute above = max(ip.y + transformed.y * scaleY - groundY, 0)"]
    E --> F[Compute gust from sin time + phase]
    F --> G["bend = sin(time + phase) * gust * above^2"]
    G --> H[Apply bend to transformed.xz]
    H --> I[Standard vertex pipeline continues]
```

## Touch Control State Machine

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Moving : touchstart left half
    Idle --> Looking : touchstart right half
    Moving --> MovingAndLooking : touchstart right half
    Looking --> MovingAndLooking : touchstart left half
    MovingAndLooking --> Looking : touchend move finger
    MovingAndLooking --> Moving : touchend look finger
    Moving --> Idle : touchend move finger
    Looking --> Idle : touchend look finger
    MovingAndLooking --> Idle : touchend both fingers

    state Moving {
        [*] --> drag_joystick : update pad.fwd, pad.strafe, pad.run
    }
    state Looking {
        [*] --> drag_camera : turn(dx, dy) → camera.rotation
    }
```

## Quality Preset Toggle

```mermaid
flowchart TD
    A[Toggle button pressed] --> B{lowSpec?}
    B -->|true| C[lowSpec = false]
    B -->|false| D[lowSpec = true]
    C --> E[pixelRatio = min devicePixelRatio, 2]
    D --> F[pixelRatio = 1]
    E --> G[shadowMap.enabled = true]
    F --> H[shadowMap.enabled = false]
    G --> I[bloomPass.enabled = true]
    H --> J[bloomPass.enabled = false]
    I --> K[shafts.visible = true, motes.visible = true]
    J --> L[shafts.visible = false, motes.visible = false]
    I --> M[rose count = placed roses]
    J --> N[rose count = min 2200, placed]
    I --> O[petal count = FALL_COUNT]
    J --> P[petal count = 120]
    M --> Q[scene.traverse: material.needsUpdate = true]
    N --> Q
    O --> Q
    P --> Q
```

## Viewport Sync

```mermaid
flowchart TD
    A[Event: resize / orientationchange / visualViewport.resize / screen.orientation.change] --> B{syncQueued?}
    B -->|yes| C[skip]
    B -->|no| D[syncQueued = true]
    D --> E[requestAnimationFrame]
    E --> F[Read visualViewport width/height or fallback to innerWidth/innerHeight]
    F --> G[Update camera.aspect + projectionMatrix]
    G --> H[renderer.setSize w, h]
    H --> I[composer.setSize w, h]
    I --> J[recenterJoy]
    J --> K[syncQueued = false]

    A2[orientationchange / screen.orientation.change] --> L[dropTouches]
    L --> M[reset pad, moveId, lookId, joystick]
```

## Rose Placement — Rejection Sampling

```mermaid
flowchart TD
    A[placed = 0, guard = 0] --> B{placed < ROSE_COUNT and guard < ROSE_COUNT * 30?}
    B -->|no| C[Done: set instance counts]
    B -->|yes| D[Random x, z in world disc]
    D --> E{hypot x,z < 9?}
    E -->|yes| B
    E -->|no| F{distToPath < threshold?}
    F -->|yes| B
    F -->|no| G[Compute y = heightAt x,z]
    G --> H[Random height 0.55–1.35, yaw, tilt]
    H --> I[Compose instance matrix for stem]
    I --> J[Compute stem axis, place bloom at tip]
    J --> K[Place leaf at mid-stem]
    K --> L[Set bloom color from palette]
    L --> M[placed++]
    M --> B
```
