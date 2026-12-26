Build a complete, self-contained single-file `index.html` (HTML + CSS + JavaScript using Three.js from CDN, no external assets or game engine) for an interactive 3D Christmas village web app called **"TheLazyVillage"**.

### Visual Style & Atmosphere
- Low-poly stylized winter village set in a snowy valley surrounded by pine-covered mountains and falling snow particles.
- Warm glowing windows, string lights around the central Christmas tree, streetlamps, and soft shadows.
- Top-left subtle branding overlay: **"TheLazyVillage"** with the tagline *"doing nothing is doing enough"*.
- Clean glassmorphic floating bottom dock with icons/labels and active-state highlighting.

### World & Interactive Elements
1. **Drop-In Village Animation**: On load (and when resetting/replaying), buildings, trees, lamps, and props drop into place sequentially with a smooth bounce/easing animation.
2. **Central Tree Square**: Large decorated Christmas tree with ornaments, star topper, glowing garlands, and surrounding gift boxes.
3. **Ice Skating Rink**: Reflective/icy rink with animated skaters. Support **raycasting drag-to-pick-up and throw/fling** physics so the user can grab a skater, lift them, and toss them across the ice/snow.
4. **Christmas Market & Carousel**: Striped red-and-white rotating carousel and cozy market stalls with awnings and warm lights.
5. **Mountain Cable Car**: Gondolas moving along cables up and down the snowy slope.
6. **Santa's Sleigh Mode**: Red sleigh with reindeer flying over the village along a smooth spline/orbit path.
7. **Walk Mode**: Ground-level exploration mode through the snowy streets with WASD/Arrow keys + mouse drag look, plus a compact top-left **"← Back to the village"** button, **Day/Night** toggle, and **Fullscreen** button.

### Camera & Controls Dock
- Bottom bar actions/presets:
  - `Do nothing` (idle zen camera / subtle auto-drift, no forced action)
  - `Village` (overview)
  - `Rink` (focus on skaters & grab/throw)
  - `Tree Square`
  - `Market`
  - `Cable Car`
  - `Sleigh` (ride/follow Santa)
  - `Walk` (street-level navigation)
  - `Night` / `Day` lighting toggle (switches sky dome, directional/ambient light, snow contrast, and window/lamp emissive intensity)
  - `Full screen` (`requestFullscreen` fallback handling)

### Technical Requirements
- Single `index.html` using ES module imports or UMD build of `three` + `OrbitControls`.
- Smooth `requestAnimationFrame` loop with delta time, responsive resize handling, and clean disposal/state transitions between camera modes.
- Include brief in-code comments so sections (terrain, props, skaters physics, camera presets) are easy to customize.
