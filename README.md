<div align="center">

# 深板岩之夜 · Deepslate

**为 PI-Desktop 打造的深色像素主题**
深板岩的沉静底色、矿物般的青色微光，以及一条随上下文增长的经验槽。

<p>
  <a href="https://ayane225.github.io/pi-theme-deepslate/"><strong>主题展示页</strong></a>
  ·
  <a href="https://plugins.aiuo.net/plugins/community.deepslate.pixel-theme">插件市场</a>
  ·
  <a href="https://github.com/AYANE225/pi-theme-deepslate/releases/latest">下载最新版</a>
</p>

<p>
  <img src="https://img.shields.io/badge/PI--Desktop-%E2%89%A50.15.6-25363a?style=flat-square" alt="PI-Desktop 0.15.6 或更新版本">
  <img src="https://img.shields.io/badge/version-1.0.3-80c965?style=flat-square" alt="版本 1.0.3">
  <img src="https://img.shields.io/badge/permission-ui.theme-4b8d83?style=flat-square" alt="仅需 ui.theme 权限">
  <img src="https://img.shields.io/badge/network-none-52616b?style=flat-square" alt="不需要网络权限">
</p>

</div>

<p align="center">
  <a href="docs/assets/preview-rich.png"><img src="docs/assets/preview-rich.png" alt="深板岩之夜像素矿洞封面，展示 PI-Desktop 侧栏、上下文经验条和四种会话状态" width="100%"></a>
</p>

<p align="center">
  <a href="assets/preview.png">查看完整界面截图</a>
</p>

## 一座安静的数字矿洞

深板岩之夜（Deepslate）是一款为 PI-Desktop 设计的免费暗色主题。它以深石板灰和煤黑色构筑低干扰的工作背景，用青色矿脉勾勒侧栏与界面边缘，再以经验绿点亮当前操作和上下文进度。像素感来自原创纹理、方形轮廓和细致的凹凸层次，而不是把每个界面都变成难以阅读的复古字体。

**主题只改变外观，不改变 PI-Desktop 的工作方式。** 按钮、输入、滑块、键盘焦点和系统光标仍然遵循原本的交互习惯。

## 设计亮点

### 实时上下文经验槽

输入区上沿会显示已使用的上下文容量，并随着用量从左向右增长。无论客户端显示的是已用容量还是剩余容量，主题都会尽可能让经验槽表达“已用”比例；当客户端没有提供可识别的百分比时，经验槽会自动隐藏。

### 像素细节，服务于识别

导航、按钮、设置项、弹窗、选项卡、通知、计划任务、插件卡片和工作面板共享统一的方块边框与矿物色高光。运行中、等待授权、完成和失败等状态使用不同的像素图标与颜色，便于快速扫视。

### 长时间阅读也舒适

像素字体仅用于导航和少量标题或控件。对话正文、Markdown、代码和长文本保留更适合阅读的常规字体；纹理也集中在背景和框架，不会覆盖内容本身。

### 保留熟悉的操作手感

主题保留系统鼠标光标以及原生控件的尺寸和操作方式。滑块仍可拖动、通过键盘调整；按钮的悬停、聚焦、选中、禁用和按下状态均有清楚的视觉反馈。系统高对比度和减少动态效果设置也有对应处理。

## 安装与启用

1. 从[最新 GitHub Release](https://github.com/AYANE225/pi-theme-deepslate/releases/latest)下载 `.piplug` 安装包。
2. 在 PI-Desktop 的**插件市场/插件管理**中选择从本地文件安装，并选中下载的安装包。
3. 打开**设置 → 外观 → 主题**，选择「深板岩之夜 · Deepslate」。

也可以在[插件市场条目](https://plugins.aiuo.net/plugins/community.deepslate.pixel-theme)查看权限、版本和安装包。

## 权限与隐私

- **仅申请 `ui.theme`**：用于提供主题样式。
- **不申请网络权限**：插件不需要连接互联网。
- **不读取项目或对话内容**：主题不收集会话、提示词或文件数据。
- **不改变鼠标光标**：沿用操作系统与客户端的光标设置。

## 兼容性

适用于 PI-Desktop **0.15.6 及以上版本**。部分装饰取决于客户端界面结构；未来版本调整界面时，相关样式可能需要适配。上下文百分比不可用时，经验槽会隐藏；高对比度模式会保留客户端原生状态标识。

## 构建

本项目使用 PI-Desktop 原生主题插件格式。使用官方 `pi-plugin pack` 工具校验并打包插件目录，生成的 `.piplug` 文件位于 `dist/`。主题 CSS 含有内嵌字体与原创像素纹理，请保持在 PI-Desktop 当前支持的 CSS 大小限制内。

## 许可与素材

原创 CSS、界面设计及像素美术以 MIT License 发布，详见 [LICENSE](LICENSE)。内嵌的 **Deepslate Grid** 字体来自 GNU Unifont 15.1.05 的常用字符子集，并以 SIL Open Font License 1.1 发布；许可全文见 [Unifont-LICENSE.txt](Unifont-LICENSE.txt)。

主题所用图块和徽标均为独立绘制的原创作品，不包含 Minecraft 客户端贴图、游戏截图或官方商标。本项目及其安装包免费开放，不收费。

---

<div align="center">

**挖开岩层，开始专注。**

<a href="https://ayane225.github.io/pi-theme-deepslate/">打开主题展示页</a>

</div>
