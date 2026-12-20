# Gesture3D AI

*A new dimension of interaction.*

A real-time, hand-controlled 3D particle and fire experience that runs in the browser. Shape a molten plasma orb with your hands, conjure a fireball between your palms, charge it with a pinch, and throw it at the screen.

Everything lives in a single file, `index.html` (HTML, CSS and vanilla JavaScript). Three.js and MediaPipe Hand Landmarker load from CDNs. There's no build step.

## Run it locally

Browsers only allow camera access on `https://` or `http://localhost`, so **don't open the file with a double-click** (`file://`). Serve the folder instead:

```bash
# Python 3
python3 -m http.server 8000
# or Node
npx serve .
```

Then open **http://localhost:8000** in a current Chrome, Edge, Firefox or Safari and press **Start Camera**. Any static HTTPS host (GitHub Pages, Netlify and so on) also works.

The first start downloads about 8 MB: the MediaPipe WASM runtime and the hand model. Video never leaves your machine.

## How to play

| Gesture | What happens |
|---|---|
| One hand in view | The sphere follows your palm. |
| Twist / tilt your wrist | The sphere rotates with your hand. |
| Pinch (thumb + index) | Particles are pulled toward your fingertips. An open hand pushes them away. |
| Show 1–5 fingers | Colour: blue, purple, cyan, orange, white-gold. |
| Two hands | Move them apart to expand the sphere, or together to compress and brighten it. |
| Bring both hands close together (palms facing is fastest) | Embers gather between your hands as they get closer. Hold them close for about half a second and a fireball ignites between your palms and follows them. |
| **Spread all five fingers** (either hand) | Charges the fireball and blasts it at the screen automatically when the ring is full. This is the easiest way to blast. |
| Pinch and hold (either hand) | Charges the fireball. The ring fills and the flames intensify. |
| Release the pinch at ≥ 90% | The fireball is **ready**. Releasing below the threshold just returns to the normal fireball. |
| Push a hand quickly toward the screen | Throws the fireball at the camera, which fills the screen with an explosion. Then the particles reform. |

Tips:
- Keep your hands about 40–80 cm from the camera, in even light.
- While the fireball is ready, the bottom-left text shows a live **throw confidence**. A short, fast push toward the lens (or out of frame, toward the lens) launches it. Slow drifts and sideways moves do not.
- Keyboard: `Space` ignites a fireball right away, `Enter` blasts it, `F` fullscreen, `R` reset, `B` camera background, `M` mute.

## Controls

At the bottom right: **Start/Stop Camera**, **Camera BG** (mirrored webcam as the full-screen background), **Reset**, **Fullscreen**, **Sound**, and **Settings**. Settings has volume, explosion duration, quality (Adaptive / High / Reduced), hand-landmark overlay, camera preview, camera picker and stream restart.

At the top right you get the camera status, which hands are tracked with their confidence, the interaction mode, the measured FPS, and the measured MediaPipe inference time per frame with its delegate (GPU/CPU).

## How it works

- **Rendering:** Three.js `WebGLRenderer` with a transparent canvas over a dark gradient or the webcam video. `EffectComposer` runs a render pass, then a custom distortion/explosion shader pass, then `UnrealBloomPass`, then an ACES output pass.
- **Molten plasma orb:** the centrepiece is a noise-displaced sphere with domain-warped lava and plasma shading, glowing veins and a flaring corona. It dents or bulges toward your hand, takes the finger-count colours, and melts into the fireball. The 3,000-particle system below still drives the simulation but is hidden.
- **Particle sphere (hidden):** exactly 3,000 particles in a Fibonacci distribution. All motion is computed in a GLSL vertex shader: simplex-noise turbulence, differential swirl, hand attraction and repulsion, orbit around the fireball, explosion and reform. Each particle also draws 4 time-delayed ghost samples, which make up the trails.
- **Fire:** a noise-displaced core, a procedural fbm flame billboard, a glow, and a shader charge ring. GPU particle emitters for flames, sparks, smoke and embers write only birth data on the CPU, through a ring buffer with partial buffer uploads.
- **Extra fire FX:** plasma lightning arcs jump between the fireball and your fingertips while charging. A fire vortex spins around the core, your fingertips burn, and flames creep in from the screen edges as the charge builds.
- **Explosion:** a full-screen procedural fire shader with a white-orange flash, an expanding fireball, a shockwave refraction ring, heat haze, chromatic aberration and late smoke. On top of that come ember/spark/smoke bursts, bloom and camera shake. The duration can be set in Settings.
- **Tracking:** MediaPipe Hand Landmarker (VIDEO mode, 2 hands, all 21 landmarks). It uses the GPU delegate and falls back to CPU. Results are mapped through the same "cover + mirror" transform as the video, so effects line up with your real hands. A One Euro filter smooths them.
- **State machine:** `IDLE → SINGLE_HAND / TWO_HAND → FIRE_GENERATING → FIRE_CHARGING → FIRE_READY → FIRE_THROWING → FIRE_IMPACT → RECOVERY`. Exactly one state is active at a time, with cooldowns after recovery.
- **Throw detection:** combines the hand's apparent size growth (depth toward the camera), growth rate, monotonic motion, palm displacement and gesture duration (70–480 ms) into a confidence score. Motion history is cleared when the fireball becomes ready, so releasing the pinch never counts as a throw.
- **Audio:** procedural Web Audio for ignition, fire crackle, the charging hum, the launch whoosh, the explosion and particle shimmers. Nothing plays before your first click.
- **Resilience:** clear messages and recovery buttons for denied permission, no camera, a busy camera, a disconnected or stalled camera, MediaPipe load or inference failures (it rebuilds on CPU), missing WebGL, and WebGL context loss. Adaptive quality lowers the pixel ratio, trails, bloom and emission rates when FPS stays under 30.

## Troubleshooting

- **"Camera needs a secure page"**: serve over `http://localhost` or HTTPS (see above).
- **Low FPS**: choose *Reduced* quality in Settings. If the GPU delegate misbehaves on your machine, add `?delegate=cpu` to the URL.
- **Nothing loads**: the page needs `cdn.jsdelivr.net` (Three.js and MediaPipe) and `storage.googleapis.com` (hand model). Ad and script blockers can block these.
