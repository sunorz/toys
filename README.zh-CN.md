[English](README.md)

# 🌕 照顾月亮

**月亮今天也累了。按它、搓它、转它，把它沉进水里，再看它弹回来。**

没有目标、没有分数、没有倒计时、不会输——就是一个住在浏览器标签页里的解压小玩具。玩一分钟，肩膀能松下来两厘米。

[![▶ 在线玩](https://img.shields.io/badge/%E2%96%B6_%E5%9C%A8%E7%BA%BF%E7%8E%A9-kkii.site%2Fmoon.html-2ea44f?style=for-the-badge)](https://kkii.site/moon.html)
[![GitHub stars](https://img.shields.io/github/stars/sunorz/toys?style=for-the-badge&color=f5c518)](https://github.com/sunorz/toys/stargazers)

<p>
  <img src="screenshots/moon-theme.jpg" alt="月亮主题" width="49%">
  <img src="screenshots/moon-theme-3d.jpg" alt="月亮主题 3D" width="49%">
</p>
<p>
  <img src="screenshots/jade-theme.jpg" alt="文玩玉石主题" width="49%">
  <img src="screenshots/jade-theme-3d.jpg" alt="文玩玉石主题 3D" width="49%">
</p>

## 为什么你会把这个标签页留着

- 🫧 **手感拉满。** 按住月亮，它沉进水里，松手弹回来；拖动旋转、搓游泳圈、点水面起涟漪。每个动作都有回应——动作加声音：按压声、滚动声、摩擦声、水滴声。
- 🎧 **默认安静。** 声音默认关着，点一下就变成桌面 ASMR 小玩具；主题和声音偏好会记住。
- 🌓 **一个玩具，两种玩法。** 月亮主题是泡泡、小丑鱼和贴满贴纸的游泳圈；一切换，就是「玉汝于成」——金箔环里的玉球，像文玩一样在掌心搓转。
- 🔄 **平面还是 3D，你说了算。** 长按游泳圈，场景升成立体水箱，可以环绕着看——小黄鸭和海鸥都在。
- 📱 **零安装。** 不用下载、不用注册、不用构建，手机和电脑的浏览器都能玩。

## 玩法

| 动作 | 效果 |
|---|---|
| 按住月亮 | 沉进水里，松手弹回，伴有按压声 |
| 拖动月亮 | 旋转，伴有滚动声（双指水平旋转，鼠标滚轮前后滚动） |
| 搓游泳圈 | 摩擦声，像盘一颗珠子 |
| 点水面 | 泛起涟漪，伴有水滴声 |
| 长按游泳圈 | 在俯视与 3D 正视图之间切换；3D 里拖空白处环绕镜头 |
| 右上角按钮 | 切换月亮 / 玉石主题、开关声音、打开指南（按地区自动中英文） |

> iOS / macOS 上如果没声音，记得关掉系统静音。

## 本地运行

部署的页面就是仓库根目录的 `index.html`（线上改名为 `moon.html`），连同 `images/`、`audio/`、`vendor/` 一起用任意静态服务器打开即可，不需要构建：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000/
```

## 技术

- 单页 `index.html` + Three.js（`vendor/three.module.min.js`），贴图与音效在 `images/` 与 `audio/`。

## ⭐ 玩得开心？

点个 Star 只花你一次点击，却能让月亮知道自己被爱着，也能帮其他累了的人找到这里。

**Sunplace 的另一个小世界：** [✨ NightSky 夜空](https://github.com/sunorz/NightSky)——今晚真实的月相，挂在一片程序生成的星空上。

© 2026 Sunplace
