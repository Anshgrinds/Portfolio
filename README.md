# Ansh Jha — Interactive 3D Developer & Designer Portfolio

> **Live Site:** **[anshgrinds.github.io/Portfolio](https://anshgrinds.github.io/Portfolio/)**

[![Live Demo](https://img.shields.io/badge/Live%20Site-GitHub%20Pages-10b981?logo=githubpages&logoColor=white)](https://anshgrinds.github.io/Portfolio/)
[![Three.js](https://img.shields.io/badge/3D%20WebGL-Three.js-black?logo=threedotjs)](https://threejs.org/)
[![GSAP](https://img.shields.io/badge/Motion-GSAP%20%2B%20ScrollTrigger-88CE02)](https://gsap.com/)
[![Assets](https://img.shields.io/badge/Blender%20Sources-GitHub%20Releases-f59e0b?logo=blender&logoColor=white)](https://github.com/Anshgrinds/Portfolio/releases/tag/blender-assets)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

![Interactive 3D Portfolio Preview](docs/preview.png)

A framework-free, interactive personal portfolio built with **HTML, CSS, vanilla JavaScript, Three.js (WebGL), and GSAP** — showcasing multidisciplinary work across software engineering, interactive web apps, brand design, and 3D Blender environments. Downloadable `.blend` source files are hosted via [GitHub Releases](https://github.com/Anshgrinds/Portfolio/releases/tag/blender-assets), and gallery renders are served as lazy-loaded WebP assets.

---

## Highlights

- **Interactive Three.js WebGL Hero & Spatial UI:** Real-time 3D WebGL canvas (`#hero-three-canvas`), wireframe icosahedron & glowing core visuals, ambient pointer glow tracking, and spatial 3D card tilt.
- **GSAP + ScrollTrigger Motion:** Smooth scroll progress indicator, reveal choreography, and lightbox gallery previews for high-resolution brand and 3D artwork.
- **Multidisciplinary Showcase:**
  - **Software & Interactive Web:** Chess AI Coach, AnshFinds storefront, responsive web builds.
  - **3D Environments & Motion (Blender 5.2):** Solar System, Glacial Landscape, Abandoned Museum, Forest Hut, and commercial renders.
  - **Brand Identity & Design:** Custom logos, visual systems, and print-ready assets.
- **Zero Build Step:** Pure static HTML/CSS/JS deployed directly via GitHub Pages for instant load and easy customization.

---

## Project Structure

```text
Portfolio/
├── index.html          # Main portfolio layout & sections
├── style.css           # Design tokens, responsive grid & visual styling
├── script.js           # Lightbox modal, clipboard copy, navigation & interactivity
├── animations.js       # Three.js WebGL scenes & GSAP ScrollTrigger choreography
├── design-system/      # Visual design system documentation & styles
├── assets/             # Project thumbnails, UI previews & Blender 3D renders
├── logo.svg / logo.png # Personal AJ brand mark
└── Profile.jpeg        # Portrait asset
```

---

## Run Locally

No build tools or dependencies required — serve the directory with any static server:

```bash
git clone https://github.com/Anshgrinds/Portfolio.git
cd Portfolio
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

---

## Connect

- **Portfolio:** [anshgrinds.github.io/Portfolio](https://anshgrinds.github.io/Portfolio/)
- **GitHub:** [@Anshgrinds](https://github.com/Anshgrinds)
- **Fiverr:** [fiverr.com/s/qD77kgV](https://www.fiverr.com/s/qD77kgV)
- **Email:** `anshgrind@gmail.com`

---

## License

Licensed under the [MIT License](LICENSE).
