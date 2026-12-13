# 深板岩之夜 · Deepslate

A free, open-source dark pixel-art theme for PI-Desktop.

![Deepslate theme preview](assets/preview.png)

A quiet underground workspace inspired by block-building games, with a deep slate palette, turquoise mineral accents and restrained experience-green highlights. This independent theme uses original procedurally drawn artwork; it contains no game textures, logos, or custom mouse pointers.

## Features

- **Meaningful session indicators:** distinct pixel icons for running, permission required, completed, and failed sessions.
- **Live context XP bar:** always measures used context, even when PI-Desktop is set to display remaining capacity; it grows as context fills and hides when usage is unavailable.
- **Cohesive pixel windows:** square-edged frames, slate headers, bevelled menus, settings cards and selectors carry the block-world style across dialogs.
- **Readable by design:** a licensed Unicode bitmap font is limited to navigation and selected controls; body copy and code retain their regular fonts.
- **Respects your setup:** never overrides the system mouse cursor.
- **Minimal access:** styling only, with `ui.theme` permission; no network access.

## 安装

下载 [最新 `.piplug` 安装包](https://github.com/AYANE225/pi-theme-deepslate/releases/latest)，在 PI-Desktop 的插件页面选择从本地文件安装，然后到**设置 → 外观 → 主题**选择「深板岩之夜 Deepslate」。浏览源码也可直接从仓库克隆。

## 构建

本项目使用 PI-Desktop 原生主题插件格式。用官方 `pi-plugin pack` 工具校验并打包插件目录；生成的安装包位于 `dist/`。主题 CSS 包含内嵌字体与原创像素纹理，请保持小于 PI-Desktop 当前 256 KiB CSS 限制。

## 兼容性

为 PI-Desktop `>=0.15.6` 制作。会话状态标记、上下文显示和控件样式依赖客户端 UI；未来版本可能调整相关界面。未读到上下文百分比时，XP 条会自动隐藏。高对比度模式下会保留客户端默认状态指示。

## 许可与鸣谢

原创 CSS 和像素美术以 MIT License 发布，见 [LICENSE](LICENSE)。内嵌的 **Deepslate Grid** 字体是 GNU Unifont 15.1.05 的常用字符子集，由 Roman Czyborra、Paul Hardy 与 GNU Unifont 贡献者创作；字体以 SIL Open Font License 1.1 发布。上游许可全文见 [Unifont-LICENSE.txt](Unifont-LICENSE.txt)。

所有图块和徽标均为独立绘制的原创作品，不包含 Minecraft 客户端贴图、游戏截图或商标。本项目免费开放，不对插件、素材或安装包收费。

## English

Deepslate is an independent, free and open-source theme. Its generated pixel art is original and does not redistribute game assets. The XP bar mirrors the context percentage displayed by the host app. Session state icons correspond to their actual function. It preserves system cursors, readable body typography and code fonts. See the license notices above for font attribution and licensing.
