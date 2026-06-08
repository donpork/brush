---
name: particle-system
description: >-
  Documents the brush boid particle system: menu controls and their wiring to
  V02SceneData, classic flocking rules, isocontour vs legacy flow modes, pointer
  hover/velocity/activity, click blast, HCT color logic, spawn/lifecycle, and the
  p5 render pipeline. Use when recreating, modifying, or debugging boids in this
  repo or a new prototype.
---

# Particle system (boids)

This skill documents every piece needed to recreate the brush particle system
in another prototype. Source of truth: `src/components/ResizableGrid/boidSketch.ts`,
types in `src/types/grid.ts`, controls and pointer: `ResizableGrid.tsx`,
React mount: `BoidCanvas.tsx`.

---

## 1. Architecture

```
React ResizableGrid
  ├─ useState + handlers → floating controls panel
  ├─ v02DataRef (MutableRefObject<V02SceneData>) — mutated in place, no re-render
  ├─ pointer handlers → lightPos, mouseRawVel*, pointerDown, lastDirection
  └─ measureAndPushScene → containerRects (cell `1-1` = pill arena)

BoidCanvas
  └─ p5 instance from createBoidSketch(dataRef, getHost)
       ├─ offscreen 2D buffer: draw boid lines
       └─ WEBGL post-shader: pill mask + optional label cutout
```

**Coordinate space:** scene space, `(0,0)` = top-left of root element. Boids live
inside `containerRects.get('1-1')` — a pill-shaped (rounded-rect / stadium) cell.

**Pointer gating:** mouse forces and color activity only apply when the pointer is
inside the pill (`v02PillSDF <= 0`). Outside the pill, `effectLx/effectLy = -1`
and `mouseActivityIntensity = 0`.

---

## 2. Runtime data store (`V02SceneData`)

The p5 sketch reads `dataRef.current` every frame. Controls write to the same ref
via change handlers (dual-write: `useState` for UI + `v02DataRef.current.field = v`).

| Field | Written by | Used for |
|-------|-----------|----------|
| `containerRects` | measure loop | Pill bounds (`1-1`), spawn, death, masking |
| `labelRect` | measure loop | Shader cutout over overlay label |
| `lightPos` | pointer move | Cursor position in scene space; `-1,-1` when absent |
| `pointerDown` | pointer down/up/leave | Click repel + blast |
| `mouseRawVelX/Y` | pointer move (delta from prev frame) | Raw pointer velocity |
| `lastDirection` | pointer move (legacy_flow + flow follows pointer) | Global flow direction |
| `themeSeedHex` | seed color control | HCT hue/chroma base for boid colors |
| `invertSpeedProfile` | (fixed `false`, no UI) | Flip center↔edge speed mapping |
| `deathDistancePx` | edge buffer | Kill boids when SDF > this (outside pill) |
| `minLiveBoids` | min live | Respawn target count |
| `v02BoidLength` | stroke width | Line stroke weight |
| `v02BoidLineLength` | boid length | Visual trail length multiplier |
| `v02MovementMode` | movement mode | `'isocontour'` or `'legacy_flow'` |
| `v02EdgeVelocityMultiplier` | edge speed x | Extra speed at pill edge |
| `v02InnerExclusionDepth` | inner exclusion depth | Center dead zone (isocontour) |
| `v02SpawnOuterMarginPx` | outer margin | Spawn band inner edge from wall |
| `v02BlastRadius` | blast radius | Click impulse radius |
| `v02Sep/Align/CohesionRadius` | flocking radii | Neighbor search distances |
| `v02Sep/Align/CohesionWeight` | flocking weights | Steering force multipliers |
| `v02CenterSpeed` | center speed | Speed scale at center (0–2) |
| `v02LifeCycleFrames` | life frames | Max age reference for spawn |
| `v02FlowFollowsPointer` | flow follows pointer | Legacy flow tracks cursor |
| `v02ConstantSpeedAtCenter` | constant speed | Disable distance-based speed |
| `v02ConstantDirectionDeg` | constant direction | Fixed heading when constant speed |
| `mouseAlignRadius/Weight` | mouse align | Match smoothed pointer velocity |
| `mouseAttractRadius/Weight` | mouse attract | Pursue cursor when moving |
| `mouseAccelSensitivity` | accel sensitivity | Boost pursuit on acceleration |
| `mouseMinSpeed` | min speed | Gate align/attract below this speed |
| `mouseDecayRate` | decay time (s) | Perturbation memory fade duration |
| `mouseProximityLerpDown` | proximity down lerp | Proximity fade speed |

---

## 3. Menu controls → boids wiring

Floating panel in `ResizableGrid.tsx` (toggle: "hide controls" / "show controls").

### Global

| UI label | Default (useState) | V02SceneData field | Boid effect |
|----------|-------------------|-------------------|-------------|
| edge buffer (px) | 3 | `deathDistancePx` | Remove boid when pill SDF > value |
| min live | 2000 | `minLiveBoids` | Respawn up to this count (48/frame max) |
| movement mode | isocontour | `v02MovementMode` | Switches steering architecture (see §5) |
| seed color | `#1c2e87` | `themeSeedHex` | HCT base for boid stroke colors |
| pill bg color | `#220a02` | `pillBgHex` | Cell background (shader, not boids) |
| debug | off | — | Grid outlines only |

### Boids

| UI label | Default | Field | Boid effect |
|----------|---------|-------|-------------|
| flow follows pointer | on | `v02FlowFollowsPointer` | Legacy flow: `lastDirection` = center→cursor |
| constant speed (center rate) | on | `v02ConstantSpeedAtCenter` | Speed scale fixed at `v02CenterSpeed` |
| constant direction (deg) | 135 | `v02ConstantDirectionDeg` | When constant speed: heading from degrees (0° = up, CW) |
| edge speed x | 0 | `v02EdgeVelocityMultiplier` | Extra speed boost toward pill edge |
| inner exclusion depth | 200 | `v02InnerExclusionDepth` | Isocontour: repel from center zone |
| outer margin | 2 | `v02SpawnOuterMarginPx` | Spawn annulus inner bound from wall |
| blast radius | 130 | `v02BlastRadius` | Click radial impulse radius |
| center speed | 0.3 | `v02CenterSpeed` | Speed scale at center / constant speed value |
| life frames | 400 | `v02LifeCycleFrames` | Spawn `maxAge` and age randomization |
| stroke width | 2 | `v02BoidLength` | p5 `strokeWeight` |
| boid length | 6 | `v02BoidLineLength` | Line half-length = `speed * boidLineLength * 0.5` |

### Flocking

| UI label | Default | Field | Boid effect |
|----------|---------|-------|-------------|
| sep radius | 80 | `v02SepRadius` | Separation neighbor distance |
| align radius | 44 | `v02AlignRadius` | Alignment neighbor distance |
| cohesion radius | 60 | `v02CohesionRadius` | Cohesion neighbor distance |
| sep weight | 1.2 | `v02SepWeight` | Separation force multiplier |
| align weight | 1.8 | `v02AlignWeight` | Alignment force multiplier |
| cohesion weight | 0.8 | `v02CohesionWeight` | Cohesion force multiplier |

### Mouse

| UI label | Default | Field | Boid effect |
|----------|---------|-------|-------------|
| align radius | 160 | `mouseAlignRadius` | Steer toward smoothed pointer velocity |
| attract radius | 180 | `mouseAttractRadius` | Pursue cursor + proximity color halo |
| align weight | 2 | `mouseAlignWeight` | Strength of velocity alignment |
| attract weight | 4 | `mouseAttractWeight` | Strength of cursor pursuit |
| accel sensitivity | 2 | `mouseAccelSensitivity` | Pursuit boost from pointer acceleration |
| min speed | 0.3 | `mouseMinSpeed` | Below this: no align/attract (hover still colors) |
| decay time (s) | 0.1 | `mouseDecayRate` | Perturbation memory fade (0.001–4) |
| proximity down lerp | 0.1 | `mouseProximityLerpDown` | How fast proximityFraction decays (0.001–1) |

**Note:** `v02DataRef` initial values in the `useRef` initializer may differ from
`useState` defaults until the user touches a control. On recreation, sync both on init.

---

## 4. Boid entity

```ts
interface Boid {
  x, y: number           // position
  vx, vy: number          // velocity
  ax, ay: number          // acceleration (reset each frame)
  age: number             // frames alive
  maxAge: number          // random around lifeCycleFrames
  disruption: number      // 0–1 mouse force intensity this frame
  proximityFraction: number // 0–1 smoothed hover proximity
  perturbationDecay: number // 0–1 color/memory trail
  headingX, headingY: number // smoothed draw direction
  sepStrength, alignStrength, cohesionStrength: number // 0–1 (stored, not used in color)
  colorR, colorG, colorB: number // smoothed RGB (-1 = unset)
  blastFrames: number     // post-click damping frames
}
```

Spawn: `INITIAL_BOIDS = 80` on first frame, then maintain `minLiveBoids` via
`v02SpawnUpToMinimum` (batch 48/frame, cap `MAX_BOIDS_HARD = 10000`).

Each spawn gets random age in `[0, lifeCycleFrames)` and
`maxAge = lifeCycleFrames * (0.75 + random * 0.5)`.

Initial velocity: base direction ± `SPAWN_JITTER_ANGLE` (0.45 rad),
speed `SPAWN_SPEED_BASE * (0.7 + random * 0.6)`.

---

## 5. Movement modes

### `isocontour` (default)

Boids orbit the pill wall on concentric paths.

1. **Orbit force** (`ORBIT_WEIGHT = 0.65`): tangent to pill gradient at boid position.
   Clockwise (`ORBIT_CLOCKWISE = true`): tangent = `(-gy, gx)`.
2. **Inner repel** (`INNER_REPEL_FORCE = 1.25`): when SDF < `-innerExclusionDepth`,
   push along outward gradient with quadratic strength.
3. **Wall repel** (`WALL_REPEL_*`): within 10px of wall, exponential push inward.
4. **Spawn**: random point in annulus between `-outerMargin` and `-innerExclusionDepth` SDF.

### `legacy_flow`

Uniform flow in `activeDirX/Y` direction.

1. **Flow force** (`FLOW_WEIGHT = 0.4`): steer toward `(dirX, dirY)` at max speed.
2. **Direction source:**
   - If `v02ConstantSpeedAtCenter`: `(sin(deg), -cos(deg))` from `v02ConstantDirectionDeg`.
   - Else: `lastDirection` (updated by React when `v02FlowFollowsPointer` and mode is legacy_flow).
3. **Spawn**: random point anywhere inside pill.

Both modes still run classic flocking (§6) on top.

---

## 6. Flocking rules

Spatial hash (`v02BuildSpatialHash`) with cell size = max of all radii.
Check 3×3 neighboring buckets, cap `MAX_NEIGHBORS_PER_BOID = 36`.

For each boid, accumulate neighbors within three radii (from controls):

| Rule | Radius field | Force computation |
|------|-------------|-------------------|
| **Separation** | `v02SepRadius` | Sum `(dx/d)/d` away from neighbors; steer toward avg at maxSpeed |
| **Alignment** | `v02AlignRadius` | Average neighbor velocity; steer to match |
| **Cohesion** | `v02CohesionRadius` | Steer toward neighbor centroid |

Each rule: desired velocity minus current → `v02LimitMag(..., maxForce)` →
multiply by weight → add to `ax, ay`.

`maxSpeed = MAX_SPEED_BASE (2.8) * speedScale`
`maxForce = MAX_FORCE_BASE (0.075) * (0.22 + 0.78 * speedScale)`

After all forces, velocity is **renormalized to fixed magnitude**:
`V02_FIXED_SPEED (2.688) * speedScale` — boids always move at constant speed unless
in `blastFrames` (click impulse).

### Speed scale (`v02PointerSpeedScale`)

Maps cursor distance from pill center to speed multiplier:

- If `v02ConstantSpeedAtCenter`: return `v02CenterSpeed`.
- If no pointer: return `1`.
- `distance01` = cursor distance / center-to-edge distance, with deadzone
  `POINTER_CENTER_DEADZONE = 0.28` at center.
- Smoothstep remap; optionally inverted via `invertSpeedProfile`.
- `scale = centerSpeed + (1 - centerSpeed) * eased + eased * edgeVelocityMultiplier`.

---

## 7. Pointer hover, velocity, and activity

### React layer (each pointermove)

```ts
lightPos = { x: clientX - rootLeft, y: clientY - rootTop }
mouseRawVelX/Y = lightPos - prevLightPos  // 0 on first frame
// legacy_flow + flowFollowsPointer → lastDirection = normalize(cursor - cellCenter)
```

On leave: `lightPos = (-1,-1)`, velocities zeroed, `pointerDown = false`.

### Sketch layer (each draw)

```ts
smVelX/Y = lerp(prev, mouseRawVelX/Y, 0.38)   // smoothed velocity
mouseSpeed = hypot(smVelX, smVelY)
accelMag = hypot(smVelX - prevSmVelX, smVelY - prevSmVelY)
mouseActivityIntensity = pointerInsidePill ? clamp01(mouseSpeed / 5) : 0
```

### Hover proximity (always when pointer inside pill)

`proximityFraction` tracks quartic falloff from cursor:
- Target: `v02QuarticFalloff(dist, mouseAttractRadius * 1.3)`
- Lerp up: `PROXIMITY_LERP_UP = 0.06` when increasing
- Lerp down: `mouseProximityLerpDown` when decreasing

Hover alone contributes subtle color perturbation even at zero velocity.

### Velocity-gated forces (only when `mouseSpeed > mouseMinSpeed`)

**Pursuit (attract):** within `mouseAttractRadius`, quartic falloff.
```
speedGate = min(mouseSpeed / 6, 1)
urgency = speedGate * (1 + accelMag * mouseAccelSensitivity)
force toward cursor * mouseAttractWeight * falloff * urgency
```

**Align to pointer motion:** within `mouseAlignRadius`, quartic falloff.
Steer toward `smVelX/Y` direction at max speed × `mouseAlignWeight`.

### Disruption and perturbation memory

Each frame per boid:
```
disruption = max(mouse repel, pursuit, align contributions)  // 0–1
rawPerturbation = disruption * 0.72 + proximityFraction * 0.28
if pointer present: rawPerturbation = max(raw, 0.08)  // hover floor
perturbationDecay = max(rawPerturbation, perturbationDecay - 1/(decaySeconds*60))
```

`perturbationDecay` drives color brightness/chroma trails after interaction.

---

## 8. Click interaction

Two behaviors while `pointerDown`:

### Sustained click repel

While held, each frame increments `v02MouseDownFrames`. Repel radius and force grow:

```
repelScale = min(1 + frames * 0.03, 3.2)
repelRadius = min(88 + frames * 1.4, 88 * 2.8)
```

Within radius: push away from cursor, strength `(1 - dist/radius) * 3.4 * repelScale`.

### Click blast (first frame only)

On `justClicked` (transition to down) inside pill:

For each boid within `v02BlastRadius`:
```
falloff = 1 - (dist / blastRadius)²
outDir = normalize(radialOut + tangent * BLAST_TWIST(0.3))  // twisted radial burst
vx/vy = outDir * BLAST_SPEED(22) * falloff
blastFrames = round(BLAST_FRAMES(10) * falloff)
perturbationDecay = 1.0
```

During `blastFrames > 0`: skip normal acceleration; velocity *= 0.82 each frame.

---

## 9. Color logic

Uses `@material/material-color-utilities` HCT. Base: `themeSeedHex` → `seedHct`.

Per boid per frame in `v02DrawAllBoids`:

### Inputs

- `colorPerturbation = perturbationDecay`
- `activityForLuminance = mouseActivityIntensity²` (global pointer speed inside pill)
- `activityForHue = smoothstep(mouseActivityIntensity, 0.18, 1)²`
- `p = colorPerturbation`
- `proximity = proximityFraction`

### HCT target

```
restChroma = max(seedChroma * 0.4, 6)
restTone = 5

tone = min(90, 5 + proximity*10 + p*activityForLuminance*proximity*85)
chromaSignal = max(p, activityForLuminance) * proximity
chroma = min(restChroma + p*18 + proximity*6 + chromaSignal^0.6 * 65, 90)
hueShift = atan2(cursorY - b.y, cursorX - b.x) / π * 20 * (hueSignal^0.6)
         where hueSignal = max(p, activityForHue) * proximity
adjustedHue = seedHue + hueShift
targetRGB = Hct.from(adjustedHue, chroma, tone).toRgb()
```

**Summary:** at rest, boids are very dark (tone 5) with muted chroma. Hover lifts
tone/chroma locally. Fast pointer movement + proximity + perturbation pushes
toward bright (tone up to 90) and saturated colors. Hue shifts toward cursor
direction when active.

### Color smoothing

First frame: snap to target. After:
```
colorAlpha = targetLuma < currentLuma ? 0.28 : 0.12  // faster darkening
colorRGB = lerp(current, target, colorAlpha)
```

### Draw

- Line along smoothed heading (not raw velocity): half-length `max(1.3, speed * boidLineLength) * 0.5`
- Alpha: `236 * fadeIn * fadeOut` where fadeIn = min(age/20, 1), fadeOut = last 40 frames of life

---

## 10. Lifecycle and bounds

**Death conditions** (boid removed if either):
- `v02PillSDF(x,y) > deathDistancePx` (outside pill + buffer)
- `age > maxAge`

**Respawn:** if count < `minLiveBoids`, add up to 48 boids/frame at annulus or pill per mode.

---

## 11. Render pipeline

1. Simulate → `v02FlockAndFilter` → alive boids
2. Draw lines to offscreen 2D `boidBuffer` (transparent bg)
3. WEBGL fullscreen quad with post-shader:
   - 5-tap blur (currently `uBlurPx = 0`, blur disabled)
   - Pill capsule SDF mask from `uCellRect`
   - Optional label box alpha cutout from `uLabelRect`
4. `BoidCanvas` host sits above shader canvas; both share scene coordinates

---

## 12. Key constants (hardcoded)

| Constant | Value | Role |
|----------|-------|------|
| `MAX_SPEED_BASE` | 2.8 | Speed cap before scale |
| `V02_FIXED_SPEED` | 2.688 | Enforced speed after forces |
| `MAX_FORCE_BASE` | 0.075 | Steering force cap |
| `MOUSE_REPEL_RADIUS` | 88 | Click-hold repel base radius |
| `MOUSE_REPEL_FORCE` | 3.4 | Click-hold repel strength |
| `BLAST_SPEED` | 22 | Click impulse speed |
| `BLAST_FRAMES` | 10 | Click damping duration |
| `BLAST_TWIST` | 0.3 | Tangent mix in blast direction |
| `ORBIT_WEIGHT` | 0.65 | Isocontour tangent force |
| `FLOW_WEIGHT` | 0.4 | Legacy flow force |
| `HEADING_LERP` | 0.18 | Draw direction smoothing |
| `VEL_LERP` | 0.38 | Pointer velocity smoothing |
| `ACTIVITY_SPEED_SCALE` | 5 | mouseSpeed → activity 0–1 |
| `BOID_PEAK_TONE` | 90 | Max HCT tone |
| `SPAWN_BATCH_PER_FRAME` | 48 | Respawn rate |

---

## 13. Recreation checklist

Copy this order when porting to a new prototype:

```
- [ ] Define V02SceneData (or equivalent) ref written by UI + pointer
- [ ] Measure pill rect (containerRects '1-1') in scene space each layout pass
- [ ] Pointer: lightPos, raw velocity delta, pointerDown, optional lastDirection
- [ ] Pill SDF + gradient helpers (spawn, death, isocontour, wall repel)
- [ ] Boid struct with perturbationDecay + proximityFraction + color smoothing
- [ ] Spatial-hash flocking (sep/align/cohesion with configurable radii/weights)
- [ ] Movement mode branch (isocontour orbit+repel vs legacy flow)
- [ ] Pointer speed scale from cursor distance (optional constant override)
- [ ] Mouse: proximity lerp, pursuit, align, click repel, click blast
- [ ] HCT color from seed hex + perturbation/proximity/activity
- [ ] Fixed-speed renormalization after integration
- [ ] Spawn/lifecycle/death + min population maintenance
- [ ] Draw oriented line segments; optional pill-mask post-process
- [ ] Wire floating controls panel → ref fields (see §3 table)
```

### Minimal integration pattern

```ts
// React
const dataRef = useRef<V02SceneData>({ ...defaults })
// on pointer move: dataRef.current.lightPos = scenePos; dataRef.current.mouseRawVelX = dx
// on control change: setState(v); dataRef.current.field = v

// p5
export function createBoidSketch(dataRef, getHost) {
  return (p) => {
    p.draw = () => {
      const d = dataRef.current
      // read d.v02SepRadius, d.lightPos, etc.
      // simulate, draw, post-shader mask
    }
  }
}
```

For grid/canvas coordinate alignment with the pill cell, also read
[dom-grid-webgl-alignment](../dom-grid-webgl-alignment/SKILL.md).
