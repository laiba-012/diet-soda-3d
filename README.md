# 🥤 Diet Soda — 3D Interactive Web Experience

A high-performance, full-viewport 3D hero landing page & web app built with Vanilla JavaScript, Google `<model-viewer>`, GSAP, and Modern Glassmorphism CSS.

---

## ✨ Features

- **🎮 Real-Time 3D Physics & Tilt:** Interactive 3D soda can rendered via Google `<model-viewer>` with smooth pointer tracking and camera orbit physics.
- **⚡ Choreographed Flavor Switch:**
  - 720° spin with dynamic motion blur.
  - Live PBR base-color texture swapping (Green / Blue) with shader pre-warming.
  - GSAP background radial gradient morph.
  - Berries implode to center -> swap 3D models (Cherry <-> Blueberry) -> explode to dynamic coordinates.
- **🧲 Pointer Repulsion Force-Field:** Real-time distance-based vector math repelling dozens of floating 3D berries from the cursor.
- **🫧 Ambient Effects:** Multi-layer parallax (FG berries, BG berries, leaves) + dynamic rising bubbles engine.
- **📱 Multi-Section SPA Architecture:** Glassmorphism overlay panels for *Ingredients*, *Taste Profile*, *Eco & Sustainability*, *Reviews*, and *Contact Form* without resetting the 3D canvas.

---

## 🛠️ Tech Stack

- **Core:** HTML5, CSS3, Modern JavaScript (ES6+)
- **3D & WebGL:** Google `<model-viewer>` Web Component (GLTF/GLB PBR Rendering)
- **Animation Engine:** GSAP 3.12 (GreenSock Animation Platform)
- **Styling:** Vanilla CSS (Glassmorphism, CSS Custom Property Morphing, Responsive Typography)
- **Assets:** Google Web Fonts (*Galada, Inter, Manrope, Outfit*)
