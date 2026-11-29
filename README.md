# 🎄 ASCII Christmas Tree — Golden Starlight Edition

A cinematic rotating 3D Christmas tree built from thousands of glowing ASCII characters. Built with pure HTML5, CSS3, and JavaScript — zero external dependencies.

> *"A winter night, written in light"*

---

## ✨ Features

- **Custom Software 3D Engine**: Uses an internal monospaced grid projection system paired with a Z-buffer (`Float32Array`) to render true 3D character occlusion directly on an HTML5 `<canvas>`.
- **Procedural Geometry**:
  - **30,000 Pine Needles**: Procedurally generated conical envelope with stepped, drooping fir branch tiers and realistic frost distribution.
  - **3D Satin Ribbon**: A continuous 4.35-revolution helical ribbon with glowing gold edges and ruby core.
  - **Fairy LEDs & Glass Baubles**: 116 spiraling LEDs and 68 glass baubles with specular reflections and pulsing neon halos.
  - **Petite Voxel Gifts**: Three 3D gift boxes voxelized at character spacing, complete with lids, cross-ribbons, and character bows.
  - **Rotating Golden Star**: Raycasted 5-point polygon star with simultaneous 3D yaw and face roll, surrounded by orbiting stardust.
- **Narrative Animation Timeline**:
  1. `01` — **Frost Grows into Green**: Organic frost wave materializes the pine tree.
  2. `02` — **A Ribbon of Gold**: A glowing comet weaves the satin ribbon around the foliage.
  3. `03` — **A Thousand Tiny Lights**: LEDs and baubles ignite across the branches.
  4. `04` — **Three Little Gifts**: Gift boxes reveal with subtle elastic bounce.
  5. `05` — **The Golden Star Awakens**: An ascending comet sparks the rotating crown star.
  6. `06` — **All is Bright**: Seamless endless rotation with gentle snow and light sweeps.
- **Interactive Controls**:
  - `Space` — Pause / Resume animation
  - `R` — Replay animation from beginning
  - Mouse / Touch movement — Dynamic camera parallax
  - Developer API exposed under `window.ASCIIChristmas` (e.g. `ASCIIChristmas.seek(17.5)`)
- **Accessible & Performant**:
  - Respects `prefers-reduced-motion`
  - Clamped DPR (1.5 max) and FPS targeting (35 FPS) for smooth performance across mobile and desktop.

---

## 🚀 Getting Started

No build tools, bundlers, or package managers required!

1. Clone the repository:
   ```bash
   git clone https://github.com/pabitralenka07/Christmas_tree.git
   cd Christmas_tree
   ```
2. Open `index.html` in your favorite browser:
   - On macOS: `open index.html`
   - Or simply double-click `index.html`

---

## 🌐 Deploy to GitHub Pages

To make it live on the web:
1. Go to your repository settings on GitHub (`Settings` > `Pages`).
2. Under **Build and deployment**, select `Deploy from a branch`.
3. Choose the `main` branch and `/ (root)` folder, then click **Save**.
4. Your site will be live at:
   ```
   https://pabitralenka07.github.io/Christmas_tree/
   ```

---

## 📜 License

Distributed under the MIT License.
