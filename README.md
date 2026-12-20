<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
    <img src="./assets/header-light.svg" width="100%" alt="朝梦引帆 · @cmyfqwq，一块会眨眼的小屏幕搭着蓝粉白的帆船出海。">
  </picture>
</p>

<p align="center">
  嗨，我是<b>朝梦引帆</b>，一只爱折腾 Android 底层、内核和单片机的小药娘。
</p>
<p align="center">
  🏳️‍⚧️ MtF　·　she/her　·　<a href="https://x.com/cmyfqwq">X 上找我</a>
</p>

## 本来只想少刷几次网盘

等 ROM 更新的时候，我总忍不住点开网盘看一眼。后来干脆拿块 15 元的 ESP8266，写了个 [**rom-watch**](https://github.com/cmyfqwq/rom-watch) 替我盯着网盘和 GitHub Releases。有新包，板子上的灯就亮了，OLED 小屏上还能看到版本号。刷完机，按一下板子上的键就能灭灯。

接着又想给它配块串口屏，做个中文界面。几十个控件挨个点过去太累，我就拆开淘晶驰的 `.HMI` 工程文件，用 Python 批量改控件、写事件，再打包回去。最后把这套脚本整理成了 [**tjc-hmi-toolkit**](https://github.com/cmyfqwq/tjc-hmi-toolkit)，还写了份[文件格式笔记](https://github.com/cmyfqwq/tjc-hmi-toolkit/blob/main/docs/HMI格式说明.md)。

## 手机上也闲不住

**给 Via 补个通行密钥开关**<br>在一些旧版 Android WebView 上，浏览器得主动开启通行密钥支持。我写了个 [LSPosed 模块](https://github.com/cmyfqwq/webauthn-for-webview-shells/blob/master/README.zh-CN.md)替它打开这个开关，在 Via GP 7.3.3 上跑通了创建和验证。

**我给 [dsh-mobile-apk](https://github.com/kelai141/dsh-mobile-apk) 提过的两个 PR**<br>同一个应用，主空间能跑，到了手机分身里就找不到文件。查下来才发现，有三处路径写死了。我把它们[改成跟着当前用户走](https://github.com/kelai141/dsh-mobile-apk/pull/1903)。另一个 PR [改了 Root 权限页和确认弹窗](https://github.com/kelai141/dsh-mobile-apk/pull/1902)，两个都合并了。

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cmyfqwq/cmyfqwq/output/github-contribution-grid-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/cmyfqwq/cmyfqwq/output/github-contribution-grid-snake.svg" width="100%" alt="小蛇沿着我的 GitHub 贡献记录游过">
</picture>

<p align="center"><sub>慢慢折腾，慢慢变成自己喜欢的样子。</sub></p>
