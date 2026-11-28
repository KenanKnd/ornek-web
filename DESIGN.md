---
name: Kinetic Playground
colors:
  surface: '#fcf9f2'
  surface-dim: '#dcdad3'
  surface-bright: '#fcf9f2'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3ec'
  surface-container: '#f0eee7'
  surface-container-high: '#ebe8e1'
  surface-container-highest: '#e5e2db'
  on-surface: '#1c1c18'
  on-surface-variant: '#5b4039'
  inverse-surface: '#31312c'
  inverse-on-surface: '#f3f0e9'
  outline: '#907067'
  outline-variant: '#e4beb4'
  surface-tint: '#b02f00'
  primary: '#b02f00'
  on-primary: '#ffffff'
  primary-container: '#ff5722'
  on-primary-container: '#541200'
  inverse-primary: '#ffb5a0'
  secondary: '#545f73'
  on-secondary: '#ffffff'
  secondary-container: '#d5e0f8'
  on-secondary-container: '#586377'
  tertiary: '#006c49'
  on-tertiary: '#ffffff'
  tertiary-container: '#00a572'
  on-tertiary-container: '#00311f'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbd1'
  primary-fixed-dim: '#ffb5a0'
  on-primary-fixed: '#3b0900'
  on-primary-fixed-variant: '#862200'
  secondary-fixed: '#d8e3fb'
  secondary-fixed-dim: '#bcc7de'
  on-secondary-fixed: '#111c2d'
  on-secondary-fixed-variant: '#3c475a'
  tertiary-fixed: '#6ffbbe'
  tertiary-fixed-dim: '#4edea3'
  on-tertiary-fixed: '#002113'
  on-tertiary-fixed-variant: '#005236'
  background: '#fcf9f2'
  on-background: '#1c1c18'
  surface-variant: '#e5e2db'
typography:
  display-xl:
    fontFamily: Space Grotesk
    fontSize: 56px
    fontWeight: '700'
    lineHeight: 64px
    letterSpacing: -0.03em
  display-xl-mobile:
    fontFamily: Space Grotesk
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Space Grotesk
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Space Grotesk
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 15px
    fontWeight: '500'
    lineHeight: 22px
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 18px
  label-arcade:
    fontFamily: Space Grotesk
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.1em
  label-code:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.02em
  label-hud:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '700'
    lineHeight: 14px
    letterSpacing: 0.08em
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  gutter: 1rem
  gutter-desktop: 1.5rem
  margin: 1rem
  margin-tablet: 1.5rem
  margin-desktop: 2.5rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

This design system channels the warmth, tactile optimism, and engineering craft of an interactive 3D physics playground. It is built for creative engineering portfolios, interactive spatial experiences, and gamified web applications that turn passive viewers into active drivers.

### Aesthetic Foundation
- **Tactile Clay & Studio Warmth:** Rooted in warm paper-clay neutrals rather than sterile digital whites, bathed in diffuse, soft studio ambient light.
- **Physical Game HUD:** Floating, lightweight telemetry interfaces that mimic an arcade dashboard—speedometers, sector markers, control badges, and sound synthesisers—without sacrificing digital ergonomics.
- **Low-Poly Playfulness:** Geometric precision balanced by bulbous, tactile pill-shaped components, extruded micro-elevation, and vibrant automotive-racing accent points.
- **Kinetic Feedback:** Every interaction feels mechanically spring-loaded, physics-aware, and responsive to keyboard driving primitives (WASD, Space, Arrow controls).

## Colors

The color system captures a sunny clay isometric terrain crossed by asphalt race tracks and arcade accents.

- **Primary (`#ff5722` Racing Orange):** The primary kinetic signal. Reserved for vehicle accents, primary interaction points, interactive station triggers, and dynamic HUD telemetry.
- **Secondary (`#1e293b` Dark Charcoal Asphalt):** The grounding infrastructure. Used for high-contrast arcade buttons, crisp typography, asphalt track lines, and high-priority directional indicators.
- **Tertiary (`#10b981` Arcade Green):** Success states, power-up indicators, physics engine active statuses, and unlocked project checkpoints.
- **Electric Blue Accent (`#3b82f6`):** Secondary interactive telemetries, physics debug states, audio frequency active toggles, and informational waypoints.
- **Neutral Clay Canvas (`#f7f4ed` Warm Cream):** The underlying studio floor, providing soft warmth that prevents eye strain and evokes baked paper-clay renders.
- **Neutral Shading (`#e9e4d6` Sandstone Tone):** Subtle rim lighting, pill containers, and inset tactile borders.

## Typography

Typography establishes an immediate dual-presence: an architectural, geometric arcade presence paired with clean, accessible human-centered body text.

- **Headlines (`Space Grotesk`):** Delivers geometric confidence, quirky terminal endings, and bold game-title flair. Headline displays command space with tight tracking and confident weights.
- **Body (`Plus Jakarta Sans`):** Balances geometric headlines with soft, approachable, highly legible sans-serif glyphs that maintain readability against tinted backdrops.
- **HUD & Keyboard Controls (`JetBrains Mono`):** Dedicated to technical data, telemetry (km/h, RPM, coordinates), sector designations, and keyboard keycap badge notation.
- **Arcade Uppercase Accent (`label-arcade`):** Transform to uppercase with expanded letter-spacing to invoke retro game cartridges and dynamic sector titles.

## Layout & Spacing

The interface employs a fixed canvas overlay layout that frames an interactive 3D WebGL viewport, paired with fluid nested containers for informational overlays.

- **HUD Grid Anchoring:** The game interface lives on four fixed edge anchor zones:
  - **Top-Left:** Waypoint identifier, current playground sector, and mini-map compass.
  - **Top-Right:** Audio synthesis engine toggle (SFX/Music), quality selector, and full-screen trigger.
  - **Bottom-Left:** Tactile keyboard control legend (WASD / Arrows), interactive collision hints.
  - **Bottom-Right:** Dynamic mechanical speedometer, gear shift indicator, and project interaction prompt.
- **Modal & Drawer Overlays:** Expand from isometric stations into centered or side-docked sliding clay cards that adhere to an 8px modular spacing rhythm.
- **Breakpoints:**
  - **Mobile (< 768px):** Collapses telemetry into a consolidated top pill; keyboard controls swap to touch joystick / virtual thumb buttons. Canvas margins lock to `1rem`.
  - **Tablet (768px – 1024px):** Dual bottom-floating telemetry panels. Outer canvas margin expands to `1.5rem`.
  - **Desktop (> 1024px):** Full four-corner floating HUD array with `2.5rem` safety inset margins to prevent occlusion of central 3D driving focus.

## Elevation & Depth

Visual depth mirrors isometric clay models resting under soft overhead studio softboxes. Rather than utilizing harsh digital drop shadows, elevation is achieved through warm, diffused ambient shadows combined with soft, directional down-weighting.

- **Level 0 (Floor Canvas):** Flat `#f7f4ed` warm cream terrain with subtle geometric grid patterns tinted at 4% charcoal opacity.
- **Level 1 (Docked Trackers & Keycaps):** Inset micro-pill with a physical bottom border: `0 3px 0 0 #e2ded4`, simulating a keycap sitting in a switch housing.
- **Level 2 (HUD Floating Chips):** Subtle translucent clay layer (`rgba(247, 244, 237, 0.92)` backdrop blur `8px`) with an ambient warm shadow (`0 8px 24px -4px rgba(30, 41, 59, 0.08)`) and a crisp `1px` border of `rgba(30, 41, 59, 0.06)`.
- **Level 3 (Interactive Station Modals & Project Cards):** Pronounced tactile lift: `0 16px 36px -8px rgba(30, 41, 59, 0.14), 0 4px 0 0 #e2ded4`.
- **Active State (Press Physics):** Elements physically displace downward by `2px` to `3px` on `:active`, flattening bottom border offsets to deliver instant mechanical feedback.

## Shapes

The shape system embraces bulbous, friendly pill geometries. Organic curvature softens technical telemetry and invites interaction.

- **Pill Primitives (`roundedness: 3`):** Buttons, control badges, telemetry tags, and active audio switches adopt full pill borders (`9999px` / `rounded-full`).
- **Interactive Station Cards:** Built with generous `1.5rem` to `2rem` radii, establishing a sculpted, toy-like tactile object identity.
- **Keyboard Badges (Keycaps):** Rounded squircle capsules (`0.5rem` radius) retaining a geometric block silhouette while remaining soft to the eye.
- **Speedometer Arc & Gauges:** Smooth circular concentric rings with rounded stroke caps that reinforce fluid motion.

## Components

### Buttons & Interactive Keycaps
- **Tactile Key Badges (WASD / Arrows):** Square-proportioned pills (`36x36px`), background `#ffffff`, border `1px solid #e2ded4`, bottom lip `3px solid #d4cebe`. Typographic label in `JetBrains Mono` (`label-code`). Upon keypress, button transforms down `2px` with zero bottom lip.
- **Arcade Action Button:** High-visibility pill coated in `#ff5722` (Racing Orange) with pure white Space Grotesk text. Features a micro top highlight (`rgba(255, 255, 255, 0.25)`) and dark orange bottom bevel (`#e0400b`).

### Floating Game HUD
- **Speedometer Telemetry:** Curved SVG gauge running from 0 to 120, colored dynamically from `#10b981` (Arcade Green) through `#3b82f6` (Electric Blue) to `#ff5722` (Racing Orange) at redline. Central numerical readout rendered in `JetBrains Mono` with small `KM/H` uppercase sub-caption.
- **Sound & Physics Toggle:** Circular pill switch containing dynamic equalizer bars that animate smoothly during audio playback. Toggle acts as a tactile toggle switch with dual-state glow.
- **Map Sector Badge:** Pill badge showing current zone (`SECTOR 01 // PLAYGROUND LAB`), framed in `#1e293b` with a blinking neon green (`#10b981`) ping indicator.

### Project Interactive Stations
- **Station Prompt ("Press SPACE to Enter"):** Floating billboard above 3D meshes translated to screen coordinates; pill-shaped tooltip with subtle floating pulse animation.
- **Project Detail Modal:** Warm clay sheet (`#f7f4ed`) with prominent corner pill close trigger, header tags rendered in `label-arcade`, tech stack tags styled as miniature keycaps, and outbound live demo buttons in high-energy racing orange.

### Input Fields & Controls
- **Search & Filter Pills:** Fully rounded text inputs with sandstone tinted backgrounds (`#ece7dc`), recessed inner shadows, and dynamic orange focus rings with `0 0 0 3px rgba(255, 87, 34, 0.2)`.