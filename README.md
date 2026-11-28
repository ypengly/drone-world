# 🚁 DRONE WORLD

<div align="center">

**Developer: Pengly**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-3D-black?style=for-the-badge&logo=three.js&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![WebGL](https://img.shields.io/badge/WebGL-Rendered-990000?style=for-the-badge&logo=webgl&logoColor=white)
![Single File](https://img.shields.io/badge/Single_File-HTML-4CAF50?style=for-the-badge)
![Static Host](https://img.shields.io/badge/Deploy-Static_Host-22C55E?style=for-the-badge)
![CDN](https://img.shields.io/badge/Dependencies-CDN_Only-8B5CF6?style=for-the-badge)
![Photo Mode](https://img.shields.io/badge/Mode-Photo-FFB454?style=for-the-badge)

**A 3D drone flying experience in the browser.**

*Fly · Hover · Turn · Boost · Take photos*

[🚀 Run It](#-run-it) • [🎮 Controls](#-controls) • [🌐 Host It](#-host-it) • [🏗️ Architecture](#️-architecture)

</div>

---

## 📖 Overview

**DRONE WORLD** is a **3D drone flying experience** that runs in the browser.

### Core Idea

> **One file. One library. The whole sky.**
>
> **Three.js loads from a CDN** — **everything else is yours to explore.**

### The Flight Experience

```mermaid
flowchart LR
    Open["🌐 Open<br/>index.html"] --> Load["📥 Load<br/>Three.js<br/><em>CDN on first load</em>"]
    Load --> Fly["🚁 Fly<br/>WASD · E/Q · Z/X"]
    Fly --> Boost["⚡ Boost<br/>Shift"]
    Fly --> Hover["🛸 Hover<br/>Space"]
    Fly --> Camera["🎥 Cycle camera<br/>C"]
    Fly --> Photo["📸 Take photo<br/>P"]
    Fly --> Pause["⏸️ Pause<br/>Esc"]
    Pause --> Fly

    style Open fill:#61DAFB,color:#000
    style Load fill:#8B5CF6,color:#fff
    style Fly fill:#000,color:#fff
    style Boost fill:#FF6B6B,color:#fff
    style Hover fill:#0EA5E9,color:#fff
    style Camera fill:#22C55E,color:#fff
    style Photo fill:#FFB454,color:#000
    style Pause fill:#0f3460,color:#fff
```

---

## 🚀 Run It

### 1. Open in a Browser

**Open `index.html`** in any modern browser.

### 2. Requirements

> ⚠️ **Needs internet** — **Three.js loads from cdnjs** on first load.

---

## 🎮 Controls

<div align="center">

| Key | Action |
|:---:|--------|
| **W A S D** | **Move** |
| **E / Q** | **Up / Down** |
| **Z / X** *or* **Mouse Drag** | **Turn** |
| **Shift** | **Boost** |
| **Space** | **Hover** |
| **C** | **Camera** |
| **P** | **Photo** |
| **R** | **Reset** |
| **Esc** | **Pause** |

</div>

---

## 🌐 Host It

> **Upload this folder to any static host.**

<div align="center">

| Host | Method |
|:----:|--------|
| **Vercel** | Drag and drop or CLI |
| **Netlify** | Drag and drop |
| **Any static host** | Upload the folder |

</div>

> ✅ **No build step. No server. No configuration.**

---

## 🏗️ Architecture

### System Overview

```mermaid
flowchart TB
    subgraph FILE["📄 index.html — The Entire Game"]
        direction TB

        subgraph RENDER["🎨 Rendering"]
            ThreeJS["Three.js<br/><em>CDN load</em>"]
            Scene["3D Scene<br/>world · drone"]
            Camera["Camera modes<br/>C to cycle"]
        end

        subgraph FLIGHT["🚁 Flight"]
            Movement["WASD movement"]
            Vertical["E/Q up/down"]
            Turn["Z/X or mouse drag<br/>turn"]
            Boost["Shift<br/>boost"]
            Hover["Space<br/>hover"]
        end

        subgraph EXTRAS["✨ Extras"]
            Photo["📸 Photo mode<br/>P"]
            Reset["🔄 Reset<br/>R"]
            Pause["⏸️ Pause<br/>Esc"]
        end
    end

    RENDER --> FLIGHT
    FLIGHT --> EXTRAS

    style FILE fill:#1e293b,color:#fff
    style RENDER fill:#000,color:#fff
    style FLIGHT fill:#8B5CF6,color:#fff
    style EXTRAS fill:#FFB454,color:#000
```

### Design Principles

<div align="center">

| Principle | Implementation |
|:---------:|---------------|
| **📄 One file, zero build** | **The whole game is `index.html`** — **no build step, no bundler, no server** |
| **🌐 CDN dependency** | **Three.js loads from cdnjs** — **no local copies to maintain** |
| **🚁 Full flight controls** | **Move, ascend, descend, turn, boost, hover** — **not just WASD** |
| **📸 Photo mode** | **Capture the moment with `P`** |
| **🌐 Deploy anywhere** | **Upload the folder to any static host** — **Vercel, Netlify, or anything else** |
| **🔄 Reset and pause** | **`R` to reset · `Esc` to pause** |

</div>

---

## 🗺️ Roadmap

### ✅ Current

- [x] Single-file 3D drone flying game
- [x] Three.js rendered 3D world
- [x] **WASD movement**
- [x] **E / Q ascend and descend**
- [x] **Z / X or mouse drag to turn**
- [x] **Shift boost**
- [x] **Space hover**
- [x] **C camera cycle**
- [x] **P photo mode**
- [x] **R reset**
- [x] **Esc pause**
- [x] **Three.js loaded from cdnjs**
- [x] **Deployable to any static host** — Vercel, Netlify, and others
- [x] **No build step, no server**

### 🔜 Future Ideas

- [ ] **Mobile touch controls** — on-screen joystick and buttons
- [ ] **Gamepad support**
- [ ] **Additional camera modes** — FPV, cinematic, orbit
- [ ] **Save photo captures** — download as PNG
- [ ] **Flight recording and replay**
- [ ] **Multiple drone models** — customizable skins
- [ ] **Time-of-day and weather** — sunrise, sunset, rain
- [ ] **Obstacles and challenges** — rings to fly through
- [ ] **Sound and music** — synthesized with Web Audio
- [ ] **Offline support** — bundle Three.js locally

---

## 🤝 Contributing

Contributions are welcome. Please:

1. Fork the repository
2. **Keep it single-file** — no external build step, no bundler
3. **Keep it CDN-first** — Three.js stays external
4. **Preserve the full flight controls** — move, ascend, descend, turn, boost, hover
5. **Keep photo mode working**
6. **Keep it working from `file://`** — no server requirement
7. **Keep it deployable to any static host**
8. **Test in Chrome, Edge, and Firefox** before submitting
9. Submit a Pull Request

### Guidelines

- **Never require a backend** — the game must work from `index.html`
- **Never add a local dependency** — no `node_modules`, no bundler output
- **Never break the flight controls** — they're the core of the experience
- **Never remove photo mode**
- **Never present a stub as a feature**

---

## 📜 License

MIT — see [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgments

- **Three.js** — for making 3D flight possible in the browser
- **Every drone pilot who's ever wanted to fly without leaving their desk** — this one's for you

---

<div align="center">

### 🚁 FLY. HOVER. BOOST. SNAP.

**A 3D drone flying experience in the browser.**

**One file. One library. The whole sky.**

<br>

> 🌐 **Three.js loads from cdnjs on first load.**

<br>

### Developer: Pengly

<br>

⭐ If DRONE WORLD lifted you off the ground, consider giving it a star.

<br>

[⬆ Back to Top](#-drone-world)

</div>
