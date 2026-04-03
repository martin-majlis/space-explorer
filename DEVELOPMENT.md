# Space Explorer — Development Documentation

A browser-based solar system exploration game playable on desktop, tablet, and phone.
The entire game lives in a **single file**: `index.html` (~1250 lines of HTML, CSS, and JavaScript).

---

## Table of Contents

1. [Project Structure](#1-project-structure)
2. [Architecture Overview](#2-architecture-overview)
3. [Physics System](#3-physics-system)
   - 3.1 [Coordinate System and Units](#31-coordinate-system-and-units)
   - 3.2 [Planet Positions](#32-planet-positions)
   - 3.3 [Spacecraft Gravity](#33-spacecraft-gravity)
   - 3.4 [Velocity Verlet Integration](#34-velocity-verlet-integration)
   - 3.5 [Gravity Assists (Slingshots)](#35-gravity-assists-slingshots)
   - 3.6 [Launch Velocity](#36-launch-velocity)
   - 3.7 [Sphere of Influence](#37-sphere-of-influence)
4. [Trajectory Prediction](#4-trajectory-prediction)
5. [Rendering Pipeline](#5-rendering-pipeline)
   - 5.1 [Coordinate Transform](#51-coordinate-transform)
   - 5.2 [Drawing Order](#52-drawing-order)
   - 5.3 [Camera System](#53-camera-system)
6. [Game State Machine](#6-game-state-machine)
7. [Assistance System](#7-assistance-system)
8. [UI and Panels](#8-ui-and-panels)
9. [Input Handling](#9-input-handling)
10. [Main Loop](#10-main-loop)
11. [Celestial Body Data Reference](#11-celestial-body-data-reference)
12. [How to Extend the Game](#12-how-to-extend-the-game)

---

## 1. Project Structure

```
space-explorer/
├── index.html        ← The entire game (HTML + CSS + JS)
├── DEVELOPMENT.md    ← This file
├── README.md
└── LICENSE
```

Everything is in one file to make it trivially deployable — just open `index.html` in any browser. No build step, no server, no dependencies.

The file is organised into clearly labelled sections inside the `<script>` tag:

```
CONSTANTS          → Physical constants and tuning values
CELESTIAL BODIES   → Data table for all planets, Moon, Sun
STARS              → Static background star positions
CANVAS             → Canvas element reference, resize handler
GAME STATE         → The single global state object S
COORDINATE TRANSFORMS → w2s() and s2w() world↔screen helpers
PHYSICS            → bPos, grav, stepV, predictTraj, soiR, launchVel, returnVel
CAMERA             → lerpCam, fitZoom, camForMission
RENDERING          → All draw*() functions and render()
GAME LOGIC         → selectMission, doLaunch, simulate, checkArrivals, checkSOI, refreshTraj
HUD UPDATE         → updateHUD()
UI PANELS          → showSel, showCfg, showFly, showArrived, showModal, buildLevelBtns, syncEnergyUI
INPUT HANDLERS     → Event listeners for sliders, buttons, mouse, touch
MAIN LOOP          → loop()
INIT               → resize(), showSel(), requestAnimationFrame()
```

---

## 2. Architecture Overview

The game uses a **single mutable state object** (`S`) that holds everything — the spacecraft position, camera, current phase, energy setting, etc. Every frame, the main loop reads from `S`, advances the simulation, and draws the current state to a `<canvas>` element.

```
┌─────────────────────────────────────────────────────┐
│                   requestAnimationFrame              │
│                         loop()                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐  │
│  │ simulate │  │ refreshTraj│  │    render()      │  │
│  │ (physics)│  │(preview)  │  │  (draw canvas)   │  │
│  └──────────┘  └──────────┘  └──────────────────┘  │
│       ↕               ↕              ↕              │
│  ┌─────────────────────────────────────────────┐    │
│  │              Global State  S                │    │
│  │  phase, target, ship {x,y,vx,vy}, trail,   │    │
│  │  cam {x,y,zoom}, traj[], energy, tScl ...  │    │
│  └─────────────────────────────────────────────┘    │
│       ↑                                             │
│  User input (sliders, buttons, touch/mouse)         │
└─────────────────────────────────────────────────────┘
```

There is intentionally **no class hierarchy**. State is plain objects and arrays. Functions read and write `S` directly. This is simpler to follow for a small game than an object-oriented design.

---

## 3. Physics System

### 3.1 Coordinate System and Units

All physics calculations use **astronomical units** and **years**:

| Quantity | Unit | Explanation |
|---|---|---|
| Distance | AU (astronomical unit) | 1 AU = Earth–Sun distance ≈ 150 million km |
| Time | years | 1 year = Earth orbital period |
| Mass | solar masses | Sun = 1.0, Earth = 3×10⁻⁶ |
| Velocity | AU/year | Earth moves at 2π AU/year ≈ 6.28 AU/yr ≈ 29.8 km/s |

Using AU and years gives a very clean gravitational constant. Newton's law of gravitation states:

```
F = G * m1 * m2 / r²
```

In SI units G = 6.674×10⁻¹¹. But in AU/year units, a body with mass 1 M☉ at 1 AU produces an acceleration that keeps Earth in a circular orbit with period 1 year. Working this out mathematically gives:

```javascript
const G = 4 * Math.PI * Math.PI;  // AU³/year² per solar mass
```

This is called the **Gaussian gravitational constant** and is a well-known fact in orbital mechanics. It eliminates enormous numbers from all calculations.

Earth's orbital speed:
```javascript
const V_E = 2 * Math.PI;  // ≈ 6.283 AU/year
```
Because Earth travels 2π AU (circumference of a 1 AU circle) in 1 year.

The **y-axis points upward** in world space (standard maths convention), but the canvas y-axis points downward. The coordinate transform functions handle this flip.

---

### 3.2 Planet Positions

Planets are placed on **circular orbits** (no eccentricity) because:
1. It is accurate enough for a game.
2. It lets us compute a planet's position at any time `t` with simple trigonometry — no iterative solving needed.

```javascript
function bPos(b, t) {
  if (!b.orb) return {x:0, y:0};   // Sun is at the origin
  const a = b.a0 + 2*Math.PI * t / b.per;
  let x = b.orb * Math.cos(a);
  let y = b.orb * Math.sin(a);
  if (b.par) {                       // Moon orbits Earth, not the Sun
    const pp = bPos(B[b.par], t);
    x += pp.x; y += pp.y;
  }
  return {x, y};
}
```

- `b.a0` — starting angle (radians) at `t = 0`. Different for each planet so they start in realistic positions, not all lined up.
- `b.per` — orbital period (years). Earth = 1.0, Jupiter = 11.862, etc.
- `b.orb` — orbital radius (AU). Earth = 1.0, Neptune = 30.069.
- The angle advances linearly: `angle = a0 + 2π * t / period`.

The **Moon** has `par: 'earth'`, so its position is computed relative to Earth's current position and then added. This is recursive: `bPos(moon, t)` calls `bPos(earth, t)` internally.

This function is **pure** — it takes time `t` and returns a position without modifying any state. This makes it safe to call repeatedly for trajectory prediction at future times.

---

### 3.3 Spacecraft Gravity

The spacecraft experiences gravitational pull from **every body** in the solar system simultaneously. This is called **N-body gravity**:

```javascript
function grav(x, y, t) {
  let ax=0, ay=0;
  for (const b of BD) {              // loop over all 10 bodies
    const p = bPos(b, t);
    const dx=p.x-x, dy=p.y-y;
    const r2 = dx*dx + dy*dy;
    if (r2 < 1e-10) continue;        // avoid division by zero if exactly on body
    const r = Math.sqrt(r2);
    const a = G * b.mass / r2;       // acceleration magnitude = GM/r²
    ax += a*dx/r;                    // x-component of acceleration
    ay += a*dy/r;                    // y-component of acceleration
  }
  return {ax, ay};
}
```

Breaking down the vector math:
- `dx, dy` — vector from spacecraft to body (positive = body is to the right/above)
- `r2` — squared distance (avoids a sqrt for the check)
- `r` — actual distance
- `a = G*mass/r²` — magnitude of gravitational acceleration toward that body (Newton's law)
- `a*dx/r, a*dy/r` — components of that acceleration in x and y directions (unit vector `(dx/r, dy/r)` scaled by magnitude `a`)

All bodies contribute to `ax` and `ay`, which are summed up. The Sun dominates (mass = 1.0), but when the spacecraft passes close to Jupiter (mass ≈ 0.001), Jupiter's gravity can significantly deflect it.

Note: **planets do NOT affect each other** in this simulation. Each planet follows its pre-calculated circular orbit regardless of what other planets do. Only the spacecraft is affected by N-body gravity. This is physically approximate but completely fine for a game.

---

### 3.4 Velocity Verlet Integration

The spacecraft state is `{x, y, vx, vy}` — position and velocity in AU and AU/year.

Every simulation step, we advance time by a small `dt` (in years) using **Velocity Verlet integration**:

```javascript
function stepV(s, dt, t) {
  const {ax:a0x, ay:a0y} = grav(s.x, s.y, t);          // acceleration now
  s.x += s.vx*dt + 0.5*a0x*dt*dt;                       // update position
  s.y += s.vy*dt + 0.5*a0y*dt*dt;
  const {ax:a1x, ay:a1y} = grav(s.x, s.y, t+dt);        // acceleration at new pos
  s.vx += 0.5*(a0x+a1x)*dt;                             // update velocity with average
  s.vy += 0.5*(a0y+a1y)*dt;
}
```

Why Velocity Verlet and not simple Euler (`vx += ax*dt; x += vx*dt`)?

**Simple Euler** is first-order: it uses only the current acceleration to update position. This causes orbits to slowly spiral outward over many steps — energy is not conserved.

**Velocity Verlet** is second-order: it uses the average of the acceleration at the start and end of the step. This conserves energy much better, keeping orbits stable. The equations are:

```
x(t+dt) = x(t) + v(t)*dt + ½*a(t)*dt²
v(t+dt) = v(t) + ½*(a(t) + a(t+dt))*dt
```

To control accuracy, the step size `dt` is kept small. In `simulate()`:

```javascript
const dtSim  = dtReal * S.tScl;                              // sim years this frame
const nSteps = Math.min(200, Math.max(20, Math.ceil(dtSim / MAX_DT)));
const dt     = dtSim / nSteps;
```

`MAX_DT = 0.003` years ≈ 1.1 days. So even when the time scale is fast, each individual physics step never exceeds ~1 day of simulated time, keeping the simulation accurate enough for gravity assists near planets.

---

### 3.5 Gravity Assists (Slingshots)

Gravity assists are **not special-cased**. They emerge naturally from the physics.

When the spacecraft passes near a planet, `grav()` adds a large acceleration toward that planet during those close-approach steps. This deflects the spacecraft's trajectory. Depending on the geometry:

- If the spacecraft **passes behind the planet** (relative to the planet's orbital motion), it gains kinetic energy from the planet — a gravity assist boost.
- If it **passes in front**, it loses energy.

In reality this transfers a tiny amount of momentum from the planet to the spacecraft (or vice versa), but since planets are on fixed circular orbits in this simulation, we simply ignore that. The spacecraft's velocity change is still physically correct.

The `⚡ GRAVITY ASSIST` indicator appears when `checkSOI()` detects that the spacecraft has entered a planet's sphere of influence (see §3.7). This is purely visual — the physics continues unchanged.

---

### 3.6 Launch Velocity

The energy slider (0–100%) maps to a **delta-v** (change in velocity) applied at launch:

```javascript
function launchVel(energy, ep) {
  const ang = Math.atan2(ep.y, ep.x);         // Earth's current angle around Sun
  const px = -Math.sin(ang), py = Math.cos(ang);  // prograde unit vector
  const v = V_E + (energy - 0.5) * MAX_DV;    // total speed
  return { vx: v*px, vy: v*py };
}
```

**Prograde direction**: Earth moves counter-clockwise around the Sun. At angle `θ`, Earth's position is `(cos θ, sin θ)`. The direction perpendicular to this, pointing in the direction of orbital motion, is `(-sin θ, cos θ)`. The spacecraft is always launched in this tangential direction.

**Speed formula**:
- At energy = 0.5 (slider centre): `v = V_E + 0 = 6.283 AU/yr`. The spacecraft has exactly Earth's orbital velocity. It stays in Earth's orbit.
- At energy > 0.5 (prograde boost): spacecraft moves faster than Earth → orbit expands → reaches outer planets.
- At energy < 0.5 (retrograde, reducing speed): spacecraft moves slower → orbit shrinks → reaches inner planets.

`MAX_DV = 15 AU/yr` ≈ 71 km/s. Full prograde (energy=1.0) gives +7.5 AU/yr above Earth's speed; full retrograde gives -7.5 AU/yr.

**Why this approach?** In reality, rockets burn in multiple directions and at multiple times. Here we simplify to one burn at launch, always tangential to Earth's orbit. The player controls only the magnitude. Timing (when Earth and target are aligned) provides the directional control implicitly.

For the **return trip**, `returnVel()` works similarly but starts from the target planet's orbital speed at its distance:

```javascript
const orbV = body.orb > 0 ? Math.sqrt(G / body.orb) : V_E;
const v = orbV + (energy - 0.5) * MAX_DV;
```

`sqrt(G/r)` is the circular orbital velocity at distance `r` from the Sun — the speed a planet naturally moves at that distance.

The **Moon** is a special case. Its `orb` value (0.00257 AU) is its distance from Earth, not the Sun. Using `sqrt(G/0.00257)` would give a wrong (way too high) velocity. Instead, `returnVel()` for the Moon computes the Moon's actual heliocentric velocity numerically and then adds a small kick toward Earth:

```javascript
const DT = 0.0001;
const p0 = bPos(body, S.t);
const p1 = bPos(body, S.t + DT);
const vmx = (p1.x - p0.x) / DT;   // finite difference → Moon's velocity
const vmy = (p1.y - p0.y) / DT;
// ... then add kick toward Earth
```

This gives the spacecraft the Moon's current heliocentric velocity, then nudges it toward Earth.

---

### 3.7 Sphere of Influence

The **sphere of influence (SOI)** of a planet is the region where that planet's gravity dominates over the Sun's. The formula used is:

```javascript
function soiR(b) {
  if (!b.orb) return Infinity;    // Sun's SOI is the whole solar system
  return b.orb * Math.pow(b.mass, 0.4);
}
```

This is a simplified version of the exact formula `a * (m/M)^(2/5)` where `a` is the semi-major axis, `m` the planet mass, `M` the Sun mass. The exact formula would be `b.orb * Math.pow(b.mass / 1.0, 2/5)` — since Sun mass is 1.0 in our units, this simplifies to `b.orb * b.mass^0.4`.

The SOI is used for two purposes:
1. **Visual**: dotted circles drawn around planets in assistance mode.
2. **Gravity assist detection**: `checkSOI()` tests whether the spacecraft is inside any planet's SOI and shows the `⚡ GRAVITY ASSIST` label.

```javascript
function checkSOI() {
  let newSOI = null;
  for (const b of BD) {
    if (b.id==='sun' || b.id==='earth') continue;  // skip these
    const soi = soiR(b);
    const pos = bPos(b, S.t);
    const dx = S.ship.x - pos.x, dy = S.ship.y - pos.y;
    if (dx*dx + dy*dy < soi*soi) { newSOI = b.id; break; }
  }
  if (newSOI !== S.soiBody) {
    if (newSOI) S.soiFlash = 1;   // trigger flash animation on entry
    S.soiBody = newSOI;
  }
  if (S.soiFlash > 0) S.soiFlash = Math.max(0, S.soiFlash - 0.016);
}
```

`soiFlash` counts down from 1 → 0 each frame, creating a fading ring animation around the ship when it enters a new SOI.

---

## 4. Trajectory Prediction

Before launching, the game shows a **dotted preview line** of where the spacecraft would go. This is computed by `predictTraj()`, which runs the same Verlet physics in a temporary copy without affecting real state:

```javascript
function predictTraj(x0, y0, vx0, vy0, t0, years, steps) {
  const pts = [];
  let x=x0, y=y0, vx=vx0, vy=vy0, t=t0;
  const dt = years / steps;
  const skip = Math.max(1, Math.floor(steps/160));  // only store ~160 points for drawing
  for (let i=0; i<steps; i++) {
    // ... same Verlet step ...
    if (i % skip === 0) pts.push({x, y, t});
    if (x*x + y*y < 0.0004) break;   // stop if ship hits Sun
  }
  return pts;
}
```

- **`years`**: how far ahead to predict. Inner planets: 2–4 years; Neptune: 180 years.
- **`steps`**: number of integration steps. More steps for outer planets (up to 2400) where gravity assists need time to develop.
- **`skip`**: only 1 in every `skip` points is stored for drawing (otherwise we'd store thousands of points, slowing down rendering).

Each stored point includes its **simulation time** `t`. This is crucial for `checkOnCourse()`:

```javascript
function checkOnCourse(pts, tid) {
  const cap2 = (B[tid].cap * 2.5) ** 2;
  for (const p of pts) {
    const tp = bPos(B[tid], p.t);          // where is the TARGET at this moment?
    const dx = p.x - tp.x, dy = p.y - tp.y;
    if (dx*dx + dy*dy < cap2) return true; // close enough = on course!
  }
  return false;
}
```

At each point in the predicted trajectory, we check where the **target planet will be at that same future time**. If the spacecraft ever gets within 2.5× the capture radius of the target's future position, we declare it "on course" and show the green `LAUNCH NOW!` indicator.

**Throttling**: trajectory prediction runs every frame but is expensive for outer planets (2400 steps × 10 body calculations = 24,000 gravity evaluations). To avoid recalculating more than necessary:

```javascript
function refreshTraj(now) {
  if (!S.trajDirty && (now - S.lastTraj) < 85) return;  // max ~12 updates/sec
  // ...
}
```

`S.trajDirty` is set to `true` whenever the energy slider changes (the trajectory would be different). Otherwise, we recalculate at most every 85 ms. During the configure phase, planets move slowly (at 0.018 sim-years/real-second, Earth takes ~55 real seconds per orbit), so the trajectory changes slowly — 12 recalculations per second is more than enough.

---

## 5. Rendering Pipeline

### 5.1 Coordinate Transform

The game uses two coordinate spaces:

- **World space**: AU, y-axis up, Sun at (0,0). Used for all physics.
- **Screen space**: pixels, y-axis down, canvas centre is the camera focus point.

`w2s` (world to screen):
```javascript
function w2s(wx, wy) {
  return {
    px: cv.width/2  + (wx - S.cam.x) * S.cam.zoom,  // x: right is positive in both
    py: cv.height/2 - (wy - S.cam.y) * S.cam.zoom,  // y: FLIPPED (minus sign)
  };
}
```

`s2w` (screen to world — used for future click-to-select feature):
```javascript
function s2w(px, py) {
  return {
    x:  (px - cv.width/2)  / S.cam.zoom + S.cam.x,
    y: -(py - cv.height/2) / S.cam.zoom + S.cam.y,  // y: FLIPPED again
  };
}
```

`S.cam.zoom` is pixels per AU. At zoom=40, Earth (1 AU from Sun) appears 40 pixels from centre. At zoom=25000 (Moon mission), Earth's Moon (0.00257 AU away) appears 64 pixels from Earth — visible!

---

### 5.2 Drawing Order

`render()` draws everything in a specific back-to-front order (painter's algorithm):

```
1. Clear canvas (black background)
2. drawStars()         — parallax background stars
3. drawOrbit()         — faint orbit circles for each planet
4. drawSOICircles()    — dashed SOI boundaries (assist mode only)
5. drawTrajPreview()   — dotted predicted trajectory (configure phase only)
6. drawBody()          — each planet: glow, disc, rings (Saturn), labels
7. drawShip()          — trail, glow, ship triangle, exhaust flicker
8. drawGravityAssist() — ⚡ label and highlighted SOI circle (flight phase)
9. drawLaunchIndicator() — LAUNCH NOW! / WAIT ring on Earth (configure phase)
```

**Stars** use a parallax trick to suggest depth:
```javascript
const {px,py} = w2s(s.x * 0.038, s.y * 0.038);  // multiply coords by 0.038
```
Stars are stored in a large virtual space but their position is divided by ~26 when projecting. As the camera moves, stars shift 26× slower than planets — creating the illusion of distant background stars.

**Planet glow** uses `createRadialGradient` to paint a soft bloom around each planet:
```javascript
const gr = ctx.createRadialGradient(px, py, 0, px, py, glowR);
gr.addColorStop(0, b.glo + '99');  // '99' = hex for 60% opacity
gr.addColorStop(1, b.glo + '00');  // '00' = hex for 0% opacity (transparent)
```

**Ship orientation**: the ship triangle is rotated to point in the direction of travel:
```javascript
const ang = Math.atan2(-S.ship.vy, S.ship.vx);  // note: -vy because screen y is flipped
ctx.translate(px, py);
ctx.rotate(ang);
// draw triangle pointing right (in local coords)
ctx.moveTo(9, 0); ctx.lineTo(-6, -4); ctx.lineTo(-6, 4);
```

**Trail**: drawn as many short line segments with increasing alpha:
```javascript
for (let i=1; i<n; i++) {
  const a = (i/n) * 0.72;  // early points nearly invisible, recent points more visible
  ctx.strokeStyle = `rgba(90,180,255,${a})`;
  // draw segment from trail[i-1] to trail[i]
}
```

**Pulse animations** (target rings, launch indicator) use `Math.sin(Date.now() * frequency)` to produce a smooth oscillation based on real wall-clock time, independent of simulation speed.

---

### 5.3 Camera System

The camera has both a **current position** (`S.cam`) and a **target position** (`S.camTgt`). Each frame, the camera smoothly interpolates toward the target:

```javascript
function lerpCam(dt) {
  const k = Math.min(1, dt * 5.5);     // interpolation factor, ~5.5× per second
  S.cam.x    += (S.camTgt.x    - S.cam.x)    * k;
  S.cam.y    += (S.camTgt.y    - S.cam.y)    * k;
  S.cam.zoom += (S.camTgt.zoom - S.cam.zoom) * k;
}
```

This is called **exponential smoothing** (or lerp — linear interpolation). Each frame, the camera moves `k` of the remaining distance to the target. At k=0.3 per 60fps frame, the camera reaches ~99% of the way in ~0.25 seconds — a smooth glide.

**Automatic zoom** (`fitZoom`): when a mission is selected, the camera is positioned and zoomed to show both Earth and the target planet:

```javascript
function camForMission(tid) {
  const zoom = fitZoom(tid);
  const tp = bPos(B[tid], S.t);
  const ep = bPos(B.earth, S.t);
  S.camTgt = { x:(ep.x+tp.x)/2, y:(ep.y+tp.y)/2, zoom };
  S.cam = {...S.camTgt};   // snap immediately (no smooth transition at mission start)
}
```

For the Moon, the zoom is set very high (≈39,000 px/AU) so the 0.00257 AU Earth-Moon distance fills the screen. For Neptune, the zoom is very low (≈5 px/AU) to fit the 30 AU distance.

**Camera follow**: during flight, `S.follow = true` causes the camera target to track the spacecraft each frame:
```javascript
if (S.follow && S.ship) {
  S.camTgt.x = S.ship.x;
  S.camTgt.y = S.ship.y;
}
```

---

## 6. Game State Machine

The game moves through a sequence of **phases** stored in `S.phase`:

```
┌─────────┐  pick planet  ┌───────────┐  LAUNCH  ┌────────┐
│ select  │ ────────────► │ configure │ ────────► │ flying │
└─────────┘               └───────────┘           └────────┘
     ▲                          ▲                      │
     │ NEXT MISSION              │ YES→RETURN           │ arrives at target
     │                          │                      ▼
┌──────────┐   return trip  ┌─────────┐          ┌─────────┐
│ complete │ ◄────────────  │returning│ ◄──────── │ arrived │
└──────────┘                └─────────┘  LAUNCH   └─────────┘
                                                       │ NO→STAY
                                                       ▼
                                                  ┌─────────┐
                                                  │ select  │
                                                  └─────────┘
```

There is also a `gameover` phase reached when the spacecraft escapes the solar system (distance > 220 AU) or crashes into the Sun.

`S.ret` (boolean) is used to distinguish the return leg from the forward leg. Both use `'configure'` → `'flying'` state transitions, but `doLaunch()` and `refreshTraj()` check `S.ret` to decide which body to launch from and which body to aim for.

---

## 7. Assistance System

When `S.assist = true`, several overlays help the player:

1. **Energy hint marker** (`syncEnergyUI`): A green `▼ OPTIMAL` label is positioned above the slider at the pre-calculated optimal energy percentage for each target. For example, Mars has `eh: 0.56` so the marker appears at 56% on the slider.

2. **Trajectory preview** (`drawTrajPreview`): A dotted line showing the predicted path. Green when on course, orange when not.

3. **Launch Now indicator** (`drawLaunchIndicator`): A pulsing ring drawn around the launch planet. Shows:
   - Green pulsing ring + "LAUNCH NOW!" when `S.onCourse = true`
   - Orange dashed ring + "WAIT OR ADJUST" when `S.onCourse = false`

4. **SOI circles** (`drawSOICircles`): Faint dashed circles showing the gravitational sphere of influence of major planets. These help players understand where gravity assists can occur.

5. **Gravity assist label** (`drawGravityAssist`): When the spacecraft is inside a planet's SOI during flight, a golden `⚡ GRAVITY ASSIST` label appears near the spacecraft.

The `onCourse` flag is set by `checkOnCourse()` which runs as part of `refreshTraj()`. The trajectory prediction naturally includes the effect of gravity assists, so the "LAUNCH NOW" indicator becomes green when the spacecraft would naturally slingshot past Jupiter toward Saturn, for example.

Assistance can be toggled off for advanced players via the ASSISTANCE toggle. When off: the hint marker hides, the trajectory preview still shows (but the launch indicator does not), and the SOI circles hide.

---

## 8. UI and Panels

The bottom panel contains three mutually exclusive sub-panels, each shown/hidden by setting `display: flex` or `display: none`:

| Panel ID | Phase | Contents |
|---|---|---|
| `#sel` | `select` | Grid of destination buttons |
| `#cfg` | `configure` | Energy slider, LAUNCH button, ASSISTANCE toggle |
| `#fly` | `flying` / `returning` | Time scale slider, SHIP/SYS/ABORT buttons |

Panel switching functions (`showSel`, `showCfg`, `showFly`) always:
1. Set the correct `display` style on each panel.
2. Update text labels (`#ctitle`, `#ftitle`).
3. Update the hint bar at the bottom of the canvas.

The **modal** (`#modal`) overlays the entire screen for important events: arrival, mission complete, game over. `showModal(title, text, buttons)` dynamically creates buttons inside `#mbtns`. Each button has a `fn` callback to execute on click.

`buildLevelBtns()` dynamically creates one button per target planet, coloured with the planet's colour and marked with ✓ if already completed. This is called when returning to the level select screen.

---

## 9. Input Handling

### Mouse

| Event | Handler |
|---|---|
| `mousedown` | Start dragging: record start position and camera start position |
| `mousemove` | If dragging: update `S.cam` based on delta from drag start, also update `S.camTgt` |
| `mouseup`, `mouseleave` | Stop dragging |
| `wheel` | Zoom in/out by ±15–18%, update `S.cam.zoom` and `S.camTgt.zoom` |

The mouse moves the camera in world space. Delta in pixels is divided by zoom to convert to world units:
```javascript
S.cam.x = S.dragC.x - (e.clientX - S.dragP.x) / S.cam.zoom;
```

### Touch (Mobile/Tablet)

| Fingers | Behaviour |
|---|---|
| 1 finger | Pan (same as mouse drag) |
| 2 fingers | Pinch to zoom |

The pinch zoom stores the initial pinch distance (`S.pinchD0`) and initial zoom (`S.pinchZ0`). Current zoom is proportional to current pinch distance:
```javascript
S.cam.zoom = S.pinchZ0 * currentDist / S.pinchD0;
```

All touch events call `e.preventDefault()` to stop the browser from scrolling or zooming the page. The canvas has `touch-action: none` in CSS as well, which tells the browser to not handle these touches natively.

### Sliders

The energy slider and time scale slider both use the `input` event (fires continuously while dragging, not just on release). The time scale slider uses a **logarithmic mapping**:

```javascript
// slider 0–100 maps logarithmically to 0.001–20 years/second
const lo = Math.log10(0.001), hi = Math.log10(20);
S.tScl = Math.pow(10, lo + v*(hi-lo));
```

This gives equal visual space to each decade (0.001–0.01, 0.01–0.1, 0.1–1, 1–20) even though the numbers vary by a factor of 20,000. A linear slider would make the lower end (needed for Moon missions) impossible to use precisely.

---

## 10. Main Loop

```javascript
function loop(ts) {
  const dt = Math.min((ts - last)/1000, 0.05);  // real seconds since last frame, capped at 50ms
  last = ts;

  if (S.phase === 'flying' || S.phase === 'returning') {
    simulate(dt);      // advance physics
  } else {
    S.t += dt * 0.018; // slow planet motion in menus (0.018 sim-yrs/real-sec)
  }

  if (S.phase === 'configure') refreshTraj(ts);  // update trajectory preview

  if (S.follow && S.ship) {                       // camera tracking
    S.camTgt.x = S.ship.x;
    S.camTgt.y = S.ship.y;
  }
  lerpCam(dt);

  render();
  updateHUD();

  requestAnimationFrame(loop);  // request next frame
}
```

`requestAnimationFrame` (rAF) calls `loop` approximately 60 times per second, synchronised with the display refresh rate. The browser pauses rAF when the tab is in the background, which is why `dt` is capped at 50ms — to prevent the simulation from jumping forward a huge amount if the tab was backgrounded for a while.

The slow planet motion (`dt * 0.018`) during non-flight phases lets players watch the planets move and see alignment windows forming. At 0.018 sim-years/real-second, Earth completes one orbit in ≈55 real seconds — fast enough to see but slow enough to understand.

---

## 11. Celestial Body Data Reference

Each entry in the `BD` array has these fields:

| Field | Type | Description |
|---|---|---|
| `id` | string | Unique key, used as reference (e.g. `B['mars']`) |
| `name` | string | Display name |
| `mass` | number | Mass in solar masses (Sun = 1.0) |
| `orb` | number | Orbital radius in AU (0 = Sun, at origin) |
| `per` | number | Orbital period in years (0 = Sun, doesn't orbit) |
| `a0` | number | Starting angle at t=0 in radians |
| `par` | string\|null | Parent body id (Moon → 'earth'), null for Sun-orbiting bodies |
| `col` | string | CSS colour for the disc |
| `glo` | string | CSS colour for the glow gradient |
| `sz` | number | Display radius in pixels |
| `rings` | boolean | Whether to draw Saturn-style rings |
| `tgt` | boolean | Whether this appears in the level select menu |
| `cap` | number | Capture/arrival radius in AU |
| `eh` | number\|null | Energy hint (0–1), position of the green ▼ marker |
| `py` | number\|null | Prediction years: how far ahead to compute trajectory preview |
| `ts` | number\|null | Default time scale (years/second) for this mission |
| `df` | string\|null | Difficulty rating shown in mission title |
| `hint` | string\|null | Strategy hint shown in configure panel |

**Tuning the energy hints** (`eh`): These are based on Hohmann transfer delta-v calculations. For a transfer from Earth (1 AU) to a target at radius `r`:

```
Δv = sqrt(G/1.0) * (sqrt(2r/(1+r)) - 1)     for outer planets (r > 1)
Δv = sqrt(G/1.0) * (sqrt(2r/(1+r)) - 1)     for inner planets (r < 1, gives negative Δv)
```

Then `eh = 0.5 + Δv / MAX_DV`. At slider centre (50%), delta-v is zero — spacecraft stays in Earth's orbit.

---

## 12. How to Extend the Game

### Adding a new destination

Add an entry to the `BD` array:

```javascript
{ id:'ceres', name:'Ceres', mass:4.7e-10, orb:2.77, per:4.60,  a0:1.8,  par:null,
  col:'#887766', glo:'#887766', sz:3, rings:false,
  tgt:true, cap:0.03, eh:0.59, py:6, ts:0.1, df:'★★☆☆☆',
  hint:'Asteroid belt target between Mars and Jupiter.' },
```

And add `B['ceres']` by adding it to `BD` — the `BD.forEach(b => B[b.id] = b)` line handles the lookup table automatically. It will automatically appear in the level select screen.

### Changing physics accuracy

- Increase `MAX_DT` (e.g. to 0.005) for faster but less accurate simulation — use for testing.
- Decrease `MAX_DT` (e.g. to 0.001) for more accurate gravity assists — more CPU usage.
- Increase trajectory `steps` per target for more accurate previews of outer planet paths.

### Adding visual effects

In `render()`, add a new `drawX()` call after the ship is drawn. Use `ctx.save()` / `ctx.restore()` to avoid accidentally affecting later draw calls.

### Making missions harder/easier

- Increase `cap` to make a planet easier to hit (larger capture zone).
- Decrease `cap` to require more precision.
- Adjust `eh` to move the hint marker. Setting `eh: null` removes the marker for that planet.

### Saving progress

`S.done` is a `Set` of completed mission IDs but is not persisted across page reloads. To add persistence:

```javascript
// on mission complete, save to localStorage:
localStorage.setItem('spaceExplorerDone', JSON.stringify([...S.done]));

// on load, restore:
const saved = localStorage.getItem('spaceExplorerDone');
if (saved) JSON.parse(saved).forEach(id => S.done.add(id));
```

Place the restore code just before the `requestAnimationFrame(loop)` call at the bottom.

### Splitting into multiple files

If the game grows, the natural split is:
- `physics.js` — `bPos`, `grav`, `stepV`, `predictTraj`, `soiR`, `launchVel`, `returnVel`
- `render.js` — all `draw*` functions and `render()`
- `camera.js` — `lerpCam`, `fitZoom`, `camForMission`, `w2s`, `s2w`
- `ui.js` — `showSel`, `showCfg`, `showFly`, `showArrived`, `showModal`, `buildLevelBtns`, `syncEnergyUI`, `updateHUD`
- `game.js` — `selectMission`, `doLaunch`, `simulate`, `checkArrivals`, `checkSOI`, `refreshTraj`
- `data.js` — `BD`, `STARS` constants
- `main.js` — `S`, `loop`, event listeners, init

Each file would use ES modules (`export`/`import`) and the HTML would load `main.js` with `<script type="module" src="main.js">`.
