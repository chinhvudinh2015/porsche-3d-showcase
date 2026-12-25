# Porsche 3D Showcase

An interactive, dark-luxury 3D automotive showcase featuring iconic Porsche models: **911 GT3 RS**, **911 Turbo S**, **Taycan Turbo GT**, **718 Cayman GT4 RS**, and **918 Spyder**.

Built with real-time photoreal 3D rendering, procedural geometry & materials, scroll-driven animations, and an interactive **Anatomy Explorer** for inspecting the engine, chassis, and interior.

## Key Features

- **Interactive 3D Car Selector:** Rotating circular turntable carousel with drag, inertia, keyboard, and scroll-wheel navigation.
- **Full Anatomy Explorer:** Switch seamlessly between 6 technical modes:
  - **Exterior:** Photoreal PBR materials with studio softbox lighting and design hotspots.
  - **X-Ray:** Custom GLSL fresnel wireframe with color-coded internal systems and scanline sweep.
  - **Exploded View:** Scroll/slider-controlled separation of body panels, powertrain, suspension, and interior parts.
  - **Engine:** Real-time animated internals (flat-six boxer, twin-turbo, V8 hybrid, and dual EV motors) with RPM control and cutaway toggle.
  - **Interior:** First-person 360° cockpit view with interactive controls and live gauge cluster.
  - **Cutaway:** Draggable clipping plane for cross-sectional inspection.
- **360° Configurator:** Customize paint finishes, wheel styles, and brake caliper colors with live pricing updates.
- **Photo Mode:** Progressive path-traced rendering via `three-gpu-pathtracer` for high-quality stills.

## Tech Stack

- **Framework:** Next.js 14 (App Router), TypeScript, Tailwind CSS
- **3D Engine:** Three.js, React Three Fiber, `@react-three/drei`, `@react-three/postprocessing`
- **Geometry & Rendering:** `three-bvh-csg`, `three-gpu-pathtracer`
- **Animation:** GSAP (ScrollTrigger, Draggable, InertiaPlugin), Lenis, Framer Motion
- **Audio:** Web Audio API (synthesized engine RPM sound)

## Getting Started

```bash
# Install dependencies
npm install

# Run the development server
npm run dev
