[English](README.md)

# 照顾月亮

一个可以按压、揉搓、旋转的小月亮。把它沉进水里、转一转、点一点水面，听按压声、摩擦声和水滴声。还有一套文玩玉石主题。

**在线玩：** https://kkii.site/moon.html

<p>
  <img src="screenshots/moon-theme.jpg" alt="月亮主题" width="49%">
  <img src="screenshots/moon-theme-3d.jpg" alt="月亮主题 3D" width="49%">
</p>
<p>
  <img src="screenshots/jade-theme.jpg" alt="文玩玉石主题" width="49%">
  <img src="screenshots/jade-theme-3d.jpg" alt="文玩玉石主题 3D" width="49%">
</p>

## 玩法

- **按住月亮**：它会沉进水里，松手弹回来，伴有按压声。
- **拖动月亮**：转着它玩，伴有滚动声；双指可以水平旋转，鼠标滚轮可以前后滚动。
- **搓游泳圈**：摩擦月亮周围的游泳圈，听摩擦声。
- **点水面**：泛起涟漪，伴有水滴声。
- **长按游泳圈**：在俯视与 3D 正视图之间切换；3D 视图里拖动空白处可环绕旋转镜头。
- **换主题**：右上角切换月亮主题与文玩玉石主题（玉汝于成 · Polished to Perfection）——按住玉球、拖动旋转、搓金箔环、长按金箔环切换视角。
- **声音**：默认静音，点右上角音乐按钮打开；iOS / macOS 还需要关掉系统静音。主题与声音偏好保存在本地。
- **指南语言**：按地区自动切换中文 / 英文。

## 本地运行

部署的页面就是仓库根目录的 `index.html`（线上改名为 `moon.html`），连同 `images/`、`audio/`、`vendor/` 一起用任意静态服务器打开即可，不需要构建：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000/
```

## 技术

- 单页 `index.html` + Three.js（`vendor/three.module.min.js`），贴图与音效在 `images/` 与 `audio/`。

© 2026 Sunplace
