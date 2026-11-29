<div align="center">

# 🎄 ASCII Christmas Tree — Golden Starlight Edition ✨

<p align="center">
  <strong>A cinematic, rotating 3D Christmas tree built from thousands of glowing ASCII characters.</strong><br>
  <em>Pure HTML5, CSS3, and JavaScript — 100% dependency-free.</em>
</p>

[![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg?style=for-the-badge)](LICENSE)
[![Pure Vanilla JS](https://img.shields.io/badge/Vanilla-JS%20%2F%20HTML5-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](index.html)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-0-success?style=for-the-badge)](#-zero-dependencies)
[![Live Demo](https://img.shields.io/badge/Demo-Live%20on%20GitHub%20Pages-ff69b4?style=for-the-badge&logo=github)](https://pabitralenka07.github.io/Christmas_tree/)

```text
               ★
              / \
             / * \
            / * @ \
           / * @ * \
          / @ * @ * \
         / * @ * @ * \
             | |
            [🎁] [🎁]
```

> *"A winter night, written in light."*

[Explore Live Demo](https://pabitralenka07.github.io/Christmas_tree/) · [Report Bug](https://github.com/pabitralenka07/Christmas_tree/issues) · [Request Feature](https://github.com/pabitralenka07/Christmas_tree/issues)

</div>

---

## 📖 Table of Contents

- [🌟 Overview](#-overview)
- [✨ Key Features](#-key-features)
- [🎬 The 6 Narrative Animation Stages](#-the-6-narrative-animation-stages)
- [🛠️ How It Works (Under the Hood)](#️-how-it-works-under-the-hood)
- [🎮 Interactive Controls](#-interactive-controls)
- [🎨 Color Palette](#-color-palette)
- [🚀 Quick Start](#-quick-start)
- [🌐 Free Deployment (GitHub Pages)](#-free-deployment-github-pages)
- [⚡ Performance & Accessibility](#-performance--accessibility)
- [📄 License](#-license)

---

## 🌟 Overview

**ASCII Christmas Tree** is a standalone, lightweight (~41 KB) web art experiment. It renders an evergreen Christmas tree, complete with a helical satin ribbon, sparkling baubles, voxelized gift boxes, snowfall, and an illuminated rotating 5-point crown star.

Unlike standard 3D web applications, it does **not** rely on WebGL, Three.js, Canvas SVG shaders, or external fonts. Every single pine needle, ribbon seam, light flare, and snowflake is projected onto an internal character grid and drawn as true monospaced ASCII glyphs with depth occlusion and bloom lighting.

---

## ✨ Key Features

- 🌲 **30,000 Procedural Pine Needles**: Generated using conical tapering and natural sinusoidal branch drooping algorithms.
- 🎗️ **3D Multi-Lane Satin Ribbon**: A continuous 4.35-revolution helical ribbon threading smoothly around the foliage with gleaming golden borders.
- 🔮 **Glowing Glass Baubles & Fairy LEDs**:
  - 116 spiraling LED pearls executing an animated chase pattern.
  - 68 glass baubles featuring specular highlights, shadows, and neon pulse halos.
- 🎁 **Three Petite Voxel Gifts**: Carefully proportioned voxelized boxes with crisp lid frames, ribbon bands, and ASCII bow loops.
- ⭐ **Rotating Golden Star**: Raycasted 5-point polygon star exhibiting simultaneous 3D yaw and face roll, surrounded by 120 orbiting stardust particles.
- ❄️ **Multilayer Atmospheric Snowfall**: 295 individual snowflakes rendered across three independent depth planes with randomized drift and wind simulation.
- 🌌 **Zero Dependencies**: Pure vanilla web standards (`HTML5 Canvas 2D`, `CSS3`, `ES6+`). No build pipelines, NPM installs, or CDNs required.

---

## 🎬 The 6 Narrative Animation Stages

The experience follows a carefully choreographed cinematic timeline:

```
[01. Awakening] ──> [02. Ribbon] ──> [03. Lights] ──> [04. Gifts] ──> [05. Star] ──> [06. Infinite Loop]
    (0.0s)             (6.0s)           (8.65s)          (11.15s)        (13.15s)          (17.35s+)
```

| Stage | Timing | Title | Visual Choreography |
|---|---|---|---|
| **`01`** | `0.00s – 6.00s` | **Frost Grows into Green** | The cylinder trunk appears, followed by an organic frost wave sweeping upward that blossoms into emerald needles. |
| **`02`** | `6.00s – 8.65s` | **A Ribbon of Gold** | A bright golden comet spiraling upward stitches a 3D red and champagne ribbon around the tree. |
| **`03`** | `8.65s – 11.15s` | **A Thousand Tiny Lights** | Fairy LED chase lights ignite along the ribbon path, followed by multi-colored glowing glass baubles. |
| **`04`** | `11.15s – 13.15s` | **Three Little Gifts** | Three petite voxel gift boxes reveal at the base of the tree with an elastic spring animation. |
| **`05`** | `13.15s – 17.35s` | **The Golden Star Awakens** | An ascending comet rockets to the crown, bursting into an ignition ring that forms the rotating 5-point golden star. |
| **`06`** | `17.35s+` | **All is Bright** | The complete tree rotates endlessly; the *"Merry Christmas"* title fades in with recurring specular light sweeps. |

---

## 🛠️ How It Works (Under the Hood)

### 1. Software 3D Projection & Z-Buffer
The engine maps world-space coordinates `(x, y, z)` to screen coordinates using an orthographic camera matrix with subtle perspective foreshortening:

```javascript
function project(x, y, z) {
  const tx = x * cosR + z * sinR;
  const tz = z * cosR - x * sinR;
  const f = 1 + tz * 0.023;
  return {
    x: center + tx * scale * f + mouseX * 10 * (y / height),
    y: base - y * scale + tz * 0.092 * scale + mouseY * 6 * (y / height),
    z: tz
  };
}
```

A **Z-Buffer** (`gridDepth = new Float32Array(ncols * nrows)`) resolves occlusion so that closer branches naturally obscure farther ones.

### 2. Two-Pass Glyph Rendering
1. **Color-Batched Base Pass**: Renders the character grid while tracking state changes to minimize `fillStyle` context switches.
2. **Selective Bloom Overlay**: Cells with `gridGlow > 0` are redrawn in a secondary pass utilizing `shadowBlur` and `shadowColor` matching their palette hue for authentic glowing light.

### 3. Deterministic PRNG
The entire tree structure is procedurally generated using an integer-based Linear Congruential / Xorshift PRNG (`seed: 25122026`), ensuring the exact same tree is constructed on every replay without floating-point drift.

---

## 🎮 Interactive Controls

### Keyboard Shortcuts
| Key | Action |
|:---:|---|
| <kbd>Space</kbd> | Toggle **Pause / Resume** |
| <kbd>R</kbd> | **Replay** animation from the beginning |

### Mouse & Touch Parallax
- Move your pointer or drag across the screen to activate gentle **3D camera parallax** and look around the tree.

### Developer Console API
You can control the animation programmatically via DevTools (`F12`):

```javascript
// Seek directly to a specific timestamp (e.g. Stage 5 Star Ignition)
ASCIIChristmas.seek(14.5);

// Pause or Resume
ASCIIChristmas.pause();

// Replay from start
ASCIIChristmas.replay();

// Inspect state
console.log(ASCIIChristmas.time);       // Current animation tick
console.log(ASCIIChristmas.giftCount);  // Number of gifts (3)
console.log(ASCIIChristmas.frame);      // Total frames rendered
```

---

## 🎨 Color Palette

The scene features a hand-curated 24-color retro-festive palette:

| Index | Color Preview | Hex Code | Purpose |
|:---:|:---:|:---:|---|
| `0–5` | 🟩 | `#0b452d` → `#64bb88` | Pine foliage (shadow pine to emerald shimmer) |
| `6–8` | ❄️ | `#bddbd4` → `#fffefa` | Shaded frost, white frost, and growth glow |
| `9–11` | 🔴 | `#88422f` → `#fa6371` | Velvet red ribbon shadow, ruby, red highlight |
| `12–15`| 🟡 | `#9e733e` → `#fff1cf` | Champagne gold, warm gleam, star white gold |
| `16–17`| 🧊 | `#3a82a2` → `#84d9e8` | Glacial blue & icy glow |
| `18–19`| 🌸 | `#af7189` → `#ffd3dd` | Vintage pink & rose glow |
| `20–21`| 🌿 | `#6d938a` → `#cce8d1` | Sage green & mint highlight |
| `22–23`| 📦 | `#a57e54` → `#f0c384` | Gift box cardboard & pale gold ribbon |

---

## 🚀 Quick Start

No build tools, Node.js, or bundlers required!

### Option 1: Direct Browser Launch
1. Clone this repository:
   ```bash
   git clone https://github.com/pabitralenka07/Christmas_tree.git
   cd Christmas_tree
   ```
2. Open `index.html` directly:
   - **macOS**: `open index.html`
   - **Linux**: `xdg-open index.html`
   - **Windows**: `start index.html`

### Option 2: Local HTTP Server (Optional)
```bash
# Using Python
python3 -m http.server 8000

# Using Node (npx)
npx serve .
```
Visit `http://localhost:8000` in your web browser.

---

## 🌐 Free Deployment (GitHub Pages)

You can host this project on GitHub Pages in under 30 seconds:

1. Open your repository on GitHub.
2. Go to **Settings** > **Pages** (in the left sidebar).
3. Under **Build and deployment**:
   - **Source**: Select `Deploy from a branch`
   - **Branch**: Select `main` and folder `/ (root)`
4. Click **Save**.
5. Within 1–2 minutes, your tree will be live at:
   ```
   https://<your-username>.github.io/Christmas_tree/
   ```

---

## ⚡ Performance & Accessibility

- 🔋 **DPR Limiting**: Caps `devicePixelRatio` at `1.5` to prevent mobile devices from rendering excessive pixels while keeping typography pin-sharp.
- 🎯 **Target Framerate (35 FPS)**: Frame-rate throttling prevents GPU/CPU thermal throttling and saves laptop battery.
- ♿ **Motion Sensitivity**: Automatically detects `(prefers-reduced-motion: reduce)` media queries, jumping straight to the static completed tree at `tick = 16`.
- 🏷️ **Accessible HTML**: Includes appropriate ARIA landmarks, roles (`role="img"`), and descriptive accessibility labels.

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use, modify, and distribute it in your own festive projects.

<div align="center">

**Merry Christmas & Happy Holidays! 🎅✨**<br>
*Made with ❤️ and ASCII characters.*

</div>
