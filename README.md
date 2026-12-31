<div align="center">
  <img src="./titan-x/logo.svg" alt="TITAN X Logo" width="240" />

  <h1>TITAN X Pro — Aerospace Grade-5 Titanium 3D Flagship</h1>

  <p>
    <strong>An interactive 3D hardware showcase powered by React Three Fiber, Three.js PBR material switching, GSAP video highlights choreography, and ScrollTrigger storytelling at 60 FPS.</strong>
  </p>

  <p>
    <a href="https://annorisfdez.github.io/titan-x/">
      <img src="https://img.shields.io/badge/Live%20Demo-annorisfdez.github.io%2Ftitan--x-2997FF?style=for-the-badge&labelColor=09090B" alt="Live Demo" />
    </a>
    &nbsp;
    <a href="https://github.com/annorisfdez/titan-x">
      <img src="https://img.shields.io/badge/GitHub-annorisfdez%2Ftitan--x-E5DDD0?style=for-the-badge&labelColor=09090B" alt="GitHub Repository" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/React-18-09090B?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 18" />
    <img src="https://img.shields.io/badge/Three.js-R3F%20%2B%20Drei-18181B?style=for-the-badge&logo=threedotjs&logoColor=E5DDD0" alt="Three.js & R3F" />
    <img src="https://img.shields.io/badge/GSAP-ScrollTrigger-09090B?style=for-the-badge&logo=greensock&logoColor=88CE02" alt="GSAP ScrollTrigger" />
    <img src="https://img.shields.io/badge/Vite-5-09090B?style=for-the-badge&logo=vite&logoColor=646CFF" alt="Vite 5" />
    <img src="https://img.shields.io/badge/Tailwind%20CSS-3.4-09090B?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind CSS" />
  </p>
</div>

---

<div align="center">
  <a href="https://annorisfdez.github.io/titan-x/">
    <img src="./titan-x/titan-x-demo.gif" alt="TITAN X Pro interactive 3D walkthrough preview" width="100%" />
  </a>
  <br />
  <sub><em>Live preview recorded from the production WebGL build — <a href="https://annorisfdez.github.io/titan-x/">open the interactive demo</a>.</em></sub>
</div>

---

## What It Does

**TITAN X Pro** is an interactive 3D flagship product landing experience built with **React 18**, **Three.js / React Three Fiber**, **GSAP 3**, and **Vite 5**. It combines full-bleed product video storytelling with a live WebGL hardware inspector where visitors can rotate a `scene.glb` smartphone chassis 360°, switch between four Grade-5 titanium PBR finishes, toggle between `6.1"` and `6.7"` screen sizes, and scroll through a GSAP-choreographed T17 Ultra silicon reveal.

---

## What Problem It Solves

Hardware launch pages often rely on flat static renders or heavy pre-baked turntables that remove user control and fail to convey material craft. **TITAN X Pro** solves this by merging **synchronized HD video highlights** with a **real-time multi-view 3D WebGL canvas** that responds instantaneously to drag gestures, finish selections, and scroll position without leaving the browser.

---

## Who It's For

- **Product designers and hardware brands** seeking a high-craft flagship launch page with interactive 3D inspection.
- **Creative frontend teams** exploring **React Three Fiber `<View.Port />`**, GLTF/PBR material updates, and **GSAP ScrollTrigger** choreography.
- **Small and medium consumer brands** looking to turn flat product photography into memorable, tactile web experiences.

---

## Key Features

- **Interactive 3D Titanium Inspector:** Orbit a full `scene.glb` 3D chassis 360° with damped `OrbitControls` and real-time PBR surface tinting across **Natural**, **Cobalt**, **Ceramic**, and **Obsidian** titanium finishes.
- **Multi-View Size Switcher (`6.1"` & `6.7"`):** Uses `@react-three/drei`'s `<View.Port />` inside a shared R3F canvas to slide smoothly between chassis dimensions via synchronized GSAP timelines.
- **Full-Bleed Titanium Hero Video:** Responsive video staging that swaps cleanly between desktop and mobile aspect ratios on resize.
- **Custom GSAP Video Highlights Carousel:** Four synchronized HD video reels with animated progress indicators, play/pause/replay controls, and automatic slide advancement.
- **Scroll-Scrubbed Forged Titanium Story:** GSAP `ScrollTrigger` scales macro titanium imagery and reveals copy cleanly as visitors scroll through the hardware narrative.
- **T17 Ultra Silicon Showcase:** Framed ray-traced mobile gaming video section pairing chip specs with crisp dark-surface editorial contrast.
- **Deterministic Subpath Deployment:** Built with Vite's `/titan-x/` base configuration so models, textures, and video reels resolve reliably on GitHub Pages with `.nojekyll`.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **UI Framework** | React 18, Vite 5 |
| **3D & WebGL** | Three.js, React Three Fiber (`@react-three/fiber`), `@react-three/drei` |
| **Motion & Choreography** | GSAP 3 (`@gsap/react`, `ScrollTrigger`) |
| **Styling** | Tailwind CSS 3.4, PostCSS, custom dark flagship typography |
| **3D & Media Assets** | GLTF (`scene.glb`), PBR textures, 8 HD MP4 video reels |
| **Hosting** | GitHub Pages (`gh-pages` branch, zero-backend static bundle) |

---

## Live Demo

Explore the live interactive experience here: **[https://annorisfdez.github.io/titan-x/](https://annorisfdez.github.io/titan-x/)**

**What to try:**
1. Watch the **Highlights Carousel** progress pills auto-advance, then pause, switch slides, or replay any clip manually.
2. Grab the **3D titanium model**, orbit it 360°, and switch between **Natural, Cobalt, Ceramic, and Obsidian** finishes while toggling **`6.1"` vs `6.7"`**.
3. Scroll through **Forged in Titanium** and the **T17 Ultra Silicon** showcase to experience the scrubbed `ScrollTrigger` camera and scale transitions.

---

## How to Install & Run Locally

The repository uses a **two-branch topology**: `main` holds the showcase documentation and captured media, while `gh-pages` serves the compiled Vite 5 production bundle.

### Option 1 — Run the deployed static build locally (quickest)

```bash
git clone --branch gh-pages https://github.com/annorisfdez/titan-x.git
cd titan-x
npx serve .
```

### Option 2 — Serve locally with a Vite source workspace

If you have the full source branch locally (`package.json`, `src/`, `vite.config.js`), install dependencies and launch Vite:

```bash
npm install
npm run dev
```

Open the local URL printed by your server (`http://localhost:3000` or `http://localhost:5173`) to inspect the interactive 3D build.

---

## Key Screenshots

### Live Website Walkthrough

| Hero Video & Kinetic Entrance (`1440×900`) | GSAP Video Highlights Carousel |
| :---: | :---: |
| <img src="./titan-x/01-hero-titanium.png" alt="TITAN X Hero Video" width="420" /> | <img src="./titan-x/02-highlights-carousel.png" alt="TITAN X Highlights Carousel" width="420" /> |

| 3D Titanium Model Inspector | Forged in Titanium Macro Story |
| :---: | :---: |
| <img src="./titan-x/03-3d-titanium-model.png" alt="TITAN X 3D Titanium Model Inspector" width="420" /> | <img src="./titan-x/04-forged-titanium.png" alt="TITAN X Forged in Titanium" width="420" /> |

| T17 Ultra Silicon Showcase | Mobile Responsive View (`390×844`) |
| :---: | :---: |
| <img src="./titan-x/05-t17-ultra-silicon.png" alt="TITAN X T17 Ultra Silicon" width="420" /> | <img src="./titan-x/06-mobile-responsive.png" alt="TITAN X Mobile Responsive View" width="240" /> |

---

## What I Learned Building It

- **Shared-canvas multi-view 3D:** Using `@react-three/drei`'s `<View.Port />` lets multiple interactive camera rigs share one WebGL context without triggering browser context limits.
- **PBR material state updates:** Traversing GLTF meshes safely to recolor titanium finishes while preserving glass, lens, and display emissive materials.
- **Coordinating video playback with GSAP:** Syncing HTML5 `<video>` elements with custom progress-pill timelines, slide resets, and replay states without race conditions.
- **Subpath-safe asset bundling:** Structuring Vite's `base` path and `public/` assets so heavy `.glb` models and MP4 reels load cleanly under `/titan-x/`.

---

## Project Status & Future Improvements

**Current status:** Live, responsive, and deployed on GitHub Pages (`gh-pages` branch) with Playwright-verified WebGL rendering across desktop (`1440×900`) and mobile (`390×844`) viewports.

**Planned improvements:**
- Publish the full modular **source tree** alongside release tags for easier community inspection.
- Add **studio environment lighting presets** (`Studio`, `Rim Dark`, `Warm Daylight`) inside the 3D inspector.
- Expand **keyboard shortcuts and `prefers-reduced-motion` fallbacks** for carousel controls and scroll reveals.
- Optimize mobile **video bitrate adaptation** for faster first-frame load on cellular connections.
