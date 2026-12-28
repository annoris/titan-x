# TITAN X Pro — Architecture & 3D WebGL Engineering

## 1. Deployment Topology

TITAN X Pro uses a **two-branch GitHub showcase architecture**:

- **`main` branch** — Curated portfolio presentation (`README.md`, `ARCHITECTURE.md`, `titan-x/logo.svg`, 6 Playwright-verified screenshots, and `titan-x/titan-x-demo.gif`).
- **`gh-pages` branch** — Self-contained Vite 5 static production bundle deployed at `https://annoris.github.io/titan-x/` with `.nojekyll`.

```mermaid
flowchart TD
    A["React 18 + R3F + Drei + GSAP 3 Source"] --> B["Vite Static Build (base: '/titan-x/')"]
    B --> C["scene.glb 3D Model + 8 HD MP4 Videos + PBR Textures"]
    C --> D["Playwright WebGL QA (1440x900 & 390x844 · 0 Errors)"]
    D --> E["gh-pages Branch (Live Production)"]
```

## 2. Core Technical Highlights

- **Multi-View R3F Canvas (`Model.jsx` & `ModelView.jsx`)**: Uses `@react-three/drei`'s `<View.Port />` to smoothly slide between `6.1"` and `6.7"` 3D chassis models via GSAP while maintaining interactive `OrbitControls` and real-time PBR material recoloring.
- **Deterministic Subpath Loading**: `models/scene.glb` and all Vite-bundled videos/images resolve cleanly under `/titan-x/` with zero external telemetry.
