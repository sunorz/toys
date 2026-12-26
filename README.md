# 照顾月亮 · Take Care of the Moon

一个可以按压、揉搓、旋转的小月亮。把它沉进水里、转一转、点一点水面，听按压声、摩擦声和水滴声。还有一套文玩玉石主题。

A tiny Moon you can press, rub and spin — sink it in water, spin it, tap the ripples and hear it. There is also a jade theme.

**在线玩 / Play online:** https://kkii.site/moon.html

![照顾月亮 / Take Care of the Moon](images/moon-surface.jpg)

## 玩法

- **按住月亮**：它会沉进水里，松手弹回来，伴有按压声。
- **拖动月亮**：转着它玩，伴有滚动声；双指可以水平旋转，鼠标滚轮可以前后滚动。
- **搓游泳圈**：摩擦月亮周围的游泳圈，听摩擦声。
- **点水面**：泛起涟漪，伴有水滴声。
- **长按游泳圈**：在俯视与 3D 正视图之间切换；3D 视图里拖动空白处可环绕旋转镜头。
- **换主题**：右上角切换月亮主题与文玩玉石主题（玉汝于成 · Polished to Perfection）——按住玉球、拖动旋转、搓金箔环、长按金箔环切换视角。
- **声音**：默认静音，点右上角音乐按钮打开；iOS / macOS 还需要关掉系统静音。主题与声音偏好保存在本地。
- **指南语言**：按地区自动切换中文 / 英文。

## How to play

- **Press and hold the Moon**: it sinks into the water and bounces back when you let go, with a press sound.
- **Drag the Moon** to spin it, with a rolling sound; use two fingers to rotate it horizontally, or the mouse wheel to roll it back and forth.
- **Rub the swim ring** around the Moon to hear friction.
- **Tap the water** to make ripples, with a water-drop sound.
- **Long-press the swim ring** to switch between top view and the 3D front view; in 3D, drag the empty space to orbit the camera.
- **Switch themes** at the top right: the Moon theme and the jade theme (玉汝于成 · Polished to Perfection) — press the jade ball, drag to spin it, rub the gold-foil ring, long-press the ring to change view.
- **Sound** is off by default; tap the music button at the top right to turn it on. On iOS / macOS, also turn off system mute. Theme and sound preferences are saved locally.
- **Guide language** switches between Chinese and English by region.

## 本地运行 / Run locally

部署的页面就是仓库根目录的 `index.html`（线上改名为 `moon.html`），连同 `images/`、`audio/`、`vendor/` 一起用任意静态服务器打开即可，不需要构建：

The deployed page is `index.html` at the repository root (renamed `moon.html` online). Serve it together with `images/`, `audio/` and `vendor/` with any static file server — no build step needed:

```bash
python3 -m http.server 8000
# 打开 / open http://localhost:8000/
```

## 技术 / Tech

- 单页 `index.html` + Three.js（`vendor/three.module.min.js`），贴图与音效在 `images/` 与 `audio/`。
- A single-page `index.html` with Three.js (`vendor/three.module.min.js`); textures and sounds live in `images/` and `audio/`.

© 2026 Sunplace

![I create, AI do](i-create-ai-do.png)
