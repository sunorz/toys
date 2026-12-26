[中文](README.zh-CN.md)

# Take Care of the Moon

A tiny Moon you can press, rub and spin — sink it in water, spin it, tap the ripples and hear it. There is also a jade theme.

**Play online:** https://kkii.site/moon.html

<p>
  <img src="screenshots/moon-theme.jpg" alt="Moon theme" width="49%">
  <img src="screenshots/moon-theme-3d.jpg" alt="Moon theme in 3D" width="49%">
</p>
<p>
  <img src="screenshots/jade-theme.jpg" alt="Jade theme" width="49%">
  <img src="screenshots/jade-theme-3d.jpg" alt="Jade theme in 3D" width="49%">
</p>

## How to play

- **Press and hold the Moon**: it sinks into the water and bounces back when you let go, with a press sound.
- **Drag the Moon** to spin it, with a rolling sound; use two fingers to rotate it horizontally, or the mouse wheel to roll it back and forth.
- **Rub the swim ring** around the Moon to hear friction.
- **Tap the water** to make ripples, with a water-drop sound.
- **Long-press the swim ring** to switch between top view and the 3D front view; in 3D, drag the empty space to orbit the camera.
- **Switch themes** at the top right: the Moon theme and the jade theme (玉汝于成 · Polished to Perfection) — press the jade ball, drag to spin it, rub the gold-foil ring, long-press the ring to change view.
- **Sound** is off by default; tap the music button at the top right to turn it on. On iOS / macOS, also turn off system mute. Theme and sound preferences are saved locally.
- **Guide language** switches between Chinese and English by region.

## Run locally

The deployed page is `index.html` at the repository root (renamed `moon.html` online). Serve it together with `images/`, `audio/` and `vendor/` with any static file server — no build step needed:

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

## Tech

- A single-page `index.html` with Three.js (`vendor/three.module.min.js`); textures and sounds live in `images/` and `audio/`.

© 2026 Sunplace
