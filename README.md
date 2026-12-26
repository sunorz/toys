[中文](README.zh-CN.md)

# 🌕 Take Care of the Moon

**The Moon has had a long day. Press it. Rub it. Spin it. Sink it in the water and watch it bounce back.**

No goals, no score, no timer, no fail state — just a pocket-sized fidget toy that lives in your browser tab. One minute with it and your shoulders drop two centimetres.

[![▶ Play online](https://img.shields.io/badge/%E2%96%B6_Play_online-kkii.site%2Fmoon.html-2ea44f?style=for-the-badge)](https://kkii.site/moon.html)
[![GitHub stars](https://img.shields.io/github/stars/sunorz/toys?style=for-the-badge&color=f5c518)](https://github.com/sunorz/toys/stargazers)

<p>
  <img src="screenshots/moon-theme.jpg" alt="Moon theme" width="49%">
  <img src="screenshots/moon-theme-3d.jpg" alt="Moon theme in 3D" width="49%">
</p>
<p>
  <img src="screenshots/jade-theme.jpg" alt="Jade theme" width="49%">
  <img src="screenshots/jade-theme-3d.jpg" alt="Jade theme in 3D" width="49%">
</p>

## Why you'll keep the tab open

- 🫧 **It's tactile.** Press and hold — the Moon sinks into the water and springs back when you let go. Drag to spin it, rub the swim ring, tap the surface for ripples. Every gesture answers with motion *and* sound: pressing, rolling, friction, water drops.
- 🎧 **It's quiet by default.** Sound starts off; one tap turns it into a tiny ASMR desk toy. Your theme and sound choices are remembered.
- 🌓 **Two toys in one.** The Moon theme is all bubbles, clownfish and a swim ring with stickers. Flip the switch and it becomes 玉汝于成 (*Polished to Perfection*) — a jade ball in a gold-foil ring, made to be rubbed and turned like a piece of wenwan (文玩) in your palm.
- 🔄 **Flat or 3D, your call.** Long-press the ring to lift the scene into a 3D tank you can orbit — duck, seagulls and all.
- 📱 **Zero install.** No download, no account, no build step. It runs on phone and desktop, in any modern browser.

## How to play

| Gesture | What happens |
|---|---|
| Press and hold the Moon | It sinks into the water, then bounces back with a soft press sound |
| Drag the Moon | Spins it, with a rolling sound (two fingers rotate horizontally; mouse wheel rolls it back and forth) |
| Rub the swim ring | Friction sound, like worrying a bead |
| Tap the water | Ripples and a water-drop sound |
| Long-press the ring | Switches between top view and the 3D front view; in 3D, drag empty space to orbit |
| Top-right buttons | Switch Moon / jade theme, toggle sound, open the guide (Chinese / English by region) |

> On iOS / macOS, also turn off the system mute switch if you hear nothing.

## Run locally

The deployed page is `index.html` at the repository root (renamed `moon.html` online). Serve it together with `images/`, `audio/` and `vendor/` with any static file server — no build step needed:

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

## Tech

- A single-page `index.html` with Three.js (`vendor/three.module.min.js`); textures and sounds live in `images/` and `audio/`.

## ⭐ Enjoyed it?

A star costs you one click and tells the Moon it is loved. It also helps other stressed humans find their way here.

**More tiny worlds by Sunplace:** [✨ NightSky](https://github.com/sunorz/NightSky) — tonight's real Moon phase over a procedural starfield.

© 2026 Sunplace
