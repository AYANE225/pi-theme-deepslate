# 深板岩之夜 · Deepslate

适用于 PI-Desktop 的暗色像素主题。侧栏上的沙漏、锁、勾和叉分别表示运行、等待授权、完成和失败。输入框下方的经验条跟随客户端显示的已用或剩余上下文百分比。支持中英文界面中的整数百分比，读不到时自动隐藏。

点阵字体仅用于导航和部分控件。保留系统指针、正文和代码字体。插件只申请 `ui.theme` 权限，不需要网络。

## 安装与开发

在仓库根目录使用 PI-Desktop 的 `pi-plugin pack` 打包，在插件页导入生成的 `.piplug`，再到外观设置选择「深板岩之夜」。样式和资源内嵌在 `deepslate.css` 中，修改后请确保文件不超过 262144 字节。界面选择器可能随客户端版本变化。

## English

A dark pixel theme for PI-Desktop. The XP bar mirrors the displayed context percentage. Sidebar icons distinguish running, permission requests, completion and failure. The theme leaves system cursors and body text alone. Run `pi-plugin pack` from the repository root, install the resulting package in PI-Desktop and select Deepslate in Appearance.

## License

Original styles and artwork are MIT licensed. No game textures or custom cursors are included. The embedded Deepslate Grid font is a renamed WOFF2 subset derived from [GNU Unifont 15.1.05](https://unifoundry.com/unifont/) by Roman Czyborra, Paul Hardy and contributors. The font is distributed under SIL OFL 1.1. See [Unifont-LICENSE.txt](Unifont-LICENSE.txt) for the upstream license text.
