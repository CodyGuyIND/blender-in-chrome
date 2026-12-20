# 🧊 Blender in Chrome — Free 3D Editor, No Install

A **Blender-style 3D editor that runs fully in Chrome**. No download, no installation, no sign-up — open `index.html` (or the hosted page) and start modelling.

## ▶ Watch the tutorial



https://github.com/user-attachments/assets/a9657dcd-9aab-4965-8f05-736997d06e9c



> **Honest note:** this is **not official Blender**. Blender is a native desktop app; a true Blender-in-browser (WebAssembly) port is experimental and very heavy. This is a lightweight Blender-*style* editor built with [Three.js](https://threejs.org) that gives you the core workflow — viewport, gizmos, outliner, properties, import/export — instantly in a browser tab.

## ✨ Features

- **Viewport** — orbit / zoom / pan, grid + axis helper, shadows, fog
- **Add objects** — Cube, Sphere, Cylinder, Cone, Plane, Torus, Light, Camera
- **Transform gizmo** — Move / Rotate / Scale in the viewport (`G` / `R` / `S`)
- **Properties panel** — position, rotation, scale, color, roughness, metalness
- **Outliner** — object list, click to select, eye toggle to show/hide, double-click to focus
- **Import** — drag & drop **GLB / GLTF / OBJ** files anywhere on the page (auto-centred and scaled)
- **Export GLB** — download your whole scene as a `.glb` for Blender, Unity, Unreal, Godot, Sketchfab, etc.
- **Render PNG** — one-click screenshot render of the viewport
- **Duplicate / Delete** — `Ctrl+D` / `Del`, with **Undo / Redo** (`Ctrl+Z` / `Ctrl+Shift+Z`)
- **Wireframe toggle**, background color picker, grid toggle
- Dark Blender-like UI, works offline after first load (Three.js loads from CDN)

## 🚀 Use it

1. Open `index.html` in Chrome (double-click the file, or host it on GitHub Pages).
2. Click **Cube / Sphere / …** on the left to add objects.
3. Click an object to select it, drag the coloured gizmo arrows to move it.
4. Tweak color / roughness / metalness on the right.
5. **Export GLB** to save your scene, or **Render PNG** for an image.

### Keyboard shortcuts

| Key | Action |
|---|---|
| `G` / `R` / `S` | Move / Rotate / Scale gizmo |
| `Ctrl+D` | Duplicate selected |
| `Del` | Delete selected |
| `Ctrl+Z` / `Ctrl+Shift+Z` | Undo / Redo |
| `Esc` | Deselect |
| Drag / Wheel / Right-drag | Orbit / Zoom / Pan |

## 🛠 Tech

Single `index.html` · [Three.js](https://threejs.org) via CDN import maps · `OrbitControls`, `TransformControls`, `GLTFLoader`, `GLTFExporter`, `OBJLoader`. No build step, no server, your files never leave your computer.

## ❤ Support

Free and open source. If this tool helps you, consider supporting via [GitHub Sponsors](https://github.com/sponsors/CodyGuyIND).

## 📄 License

MIT — see [LICENSE](LICENSE). Not affiliated with the Blender Foundation.
