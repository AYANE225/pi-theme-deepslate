<div align="center">

<img src="assets/icon.png" alt="深板岩之夜 Deepslate 图标" width="56" height="56">

# 深板岩之夜 · Deepslate

**为 PI-Desktop 打造的 100% 纯 CSS 深色像素主题**
深板岩的沉静底色、矿物般的青色微光，以及一条随上下文增长的零 JS 像素经验槽。

<p>
  <a href="https://ayane225.github.io/pi-theme-deepslate/"><strong>✨ 在线互动展示页</strong></a>
  ·
  <a href="https://plugins.aiuo.net/plugins/community.deepslate.pixel-theme">插件市场</a>
  ·
  <a href="https://github.com/AYANE225/pi-theme-deepslate/releases/latest">下载 v1.0.4 (.piplug)</a>
  ·
  <a href="#版本更新">更新日志</a>
</p>

<p>
  <img src="https://img.shields.io/badge/PI--Desktop-%E2%89%A50.15.6-25363a?style=flat-square" alt="PI-Desktop 0.15.6 或更新版本">
  <img src="https://img.shields.io/badge/version-1.0.4-80c965?style=flat-square" alt="版本 1.0.4">
  <img src="https://img.shields.io/badge/engine-100%25%20Pure%20CSS-3a6b5c?style=flat-square" alt="100% 纯 CSS 零运行期 JS">
  <img src="https://img.shields.io/badge/permission-ui.theme-4b8d83?style=flat-square" alt="仅需 ui.theme 权限">
  <img src="https://img.shields.io/badge/network-none-52616b?style=flat-square" alt="不需要网络权限">
  <img src="https://img.shields.io/badge/license-MIT-c99b4a?style=flat-square" alt="MIT 开源免费">
</p>

</div>

<p align="center">
  <a href="https://ayane225.github.io/pi-theme-deepslate/">
    <img src="docs/assets/preview-rich.png" alt="深板岩之夜像素矿洞封面，展示 PI-Desktop 侧栏、上下文经验条和四种会话状态" width="100%">
  </a>
</p>

<details>
<summary><strong>📸 展开查看 PI-Desktop 完整工作区实机截图（2560×1392 · 零裁切）</strong></summary>
<br>
<p align="center">
  <a href="assets/preview.png">
    <img src="assets/preview.png" alt="深板岩之夜 Deepslate 在 PI-Desktop 中的完整工作区实机截图" width="100%">
  </a>
</p>
</details>

---

## 一座安静的数字矿洞

**深板岩之夜（Deepslate）** 是一款为 PI-Desktop 设计的免费开源暗色像素主题。它以深石板灰和煤黑色构筑低干扰的工作背景，用矿物青勾勒侧栏与界面边缘，再以经验绿点亮当前操作与上下文进度。像素质感来自原创图块、方正轮廓和克制的明暗倒角，而不是把长文阅读区变成难以辨认的复古字体。

> **主题只改变外观，不改变 PI-Desktop 的工作方式。** 按钮、输入、滑块、键盘焦点和系统鼠标光标均完整遵循原生交互习惯。

---

## 核心亮点

| 维度 | 说明 |
|---|---|
| **实时上下文经验槽** | 输入区上沿以纯 CSS（`:has()` + `clip-path`）实时呈现已用上下文比例，兼容宿主「已用 / 剩余」两种显示语义；缺少百分比数据时优雅自动隐藏，绝不渲染假数据。 |
| **语义化像素状态与导航** | 原创内联像素图块区分 **运行中**、**需要许可**、**已完成**、**遇到错误** 四种会话状态与侧栏主导航，多任务并行时扫一眼即知进度。 |
| **把字留给内容本身** | 内嵌点阵字形仅落在导航与少量控件；对话正文、Markdown 与代码块完整保留常规易读字体，纹理绝不覆盖阅读区。 |
| **原生手感与无障碍支持** | 保留系统鼠标光标、原生控件尺寸与键盘焦点环，提供 `forced-colors` 高对比度与 `prefers-reduced-motion` 减少动态效果适配。 |

---

## 为什么基于 PI-Desktop `ui.theme`？

| 能力对比 | 常见封闭客户端配色表 | PI-Desktop 原生 `ui.theme` 插件（本主题） |
|---|---|---|
| **材质与边框** | 仅限少量纯色 Token 字段 | 自由定义原创像素纹理、凿刻石质明暗倒角与渐变层次 |
| **字体与图标** | 无法内嵌局部点阵字或语义图块 | 支持纯离线 Data URI 内嵌字体子集与原创像素图标 |
| **动态状态 HUD** | 无法感知会话进度或上下文占比 | 依托宿主无障碍属性与 `:has()`，零 JS 驱动实时经验槽 |
| **安全与升级** | 魔改易破坏签名且升级即失效 | 仅申请 `ui.theme` 最小权限，`.piplug` 标准分发，升级不丢 |

---

## 矿脉配色体系

| 色彩 | 色值 | 语义角色 |
|---|---|---|
| 深板岩底 | `#18181b` | 主阅读画布与低干扰背景 |
| 石块表面 | `#29292d` | 卡片、侧栏面板与石质按钮基底 |
| 经验绿 | `#a4e777` | 上下文经验槽、主操作与完成态 |
| 矿物青 | `#76e6e0` | 矿脉高光、链接、焦点与等待授权态 |
| 矿灯金 | `#ffca77` | 运行中提示、高负载提醒与重点标记 |
| 紫晶微光 | `#c9a5ff` | 辅助标签与细节强调 |

---

## 安装与启用

### 方式一：通过 PI-Desktop 插件市场（推荐）

前往 [PI-Desktop 插件市场条目](https://plugins.aiuo.net/plugins/community.deepslate.pixel-theme) 查看权限与版本，或在客户端插件市场中搜索 **「深板岩之夜」** 直接安装。

### 方式二：通过 GitHub Release 本地导入

1. 从 [最新 GitHub Release](https://github.com/AYANE225/pi-theme-deepslate/releases/latest) 下载最新 `.piplug` 安装包。
2. 在 PI-Desktop 的 **插件管理** 中选择 **「从本地文件安装」**，核对仅需 `ui.theme` 权限后确认导入。
3. 打开 **设置 → 外观 → 主题**，选择 **「深板岩之夜 · Deepslate」**，无需重启即刻生效。

---

## 版本更新

### `v1.0.4` · 操作清晰可辨

- **消息操作按钮**：保留 PI-Desktop 原生 SVG 图标，并为助手消息显示 **「复制 / 创建分支 / 重新生成」**、为用户消息显示 **「复制 / 编辑重发 / 删除」**；仅匹配客户端原生无障碍标签（支持中英文），绝不按按钮位置猜功能。
- **队列操作按钮**：保留原生上移、下移、编辑、移除图标，「立即发送」继续使用客户端提供的状态文字；窄队列自动换行并保持按钮尺寸，等待发送和保存期间尊重客户端禁用状态。
- **无障碍与边界不变**：保留石质边框与矿物色状态，危险操作、键盘焦点、高对比度与减少动态效果均继续可辨；未更改权限、网络行为、主题素材与上下文计算逻辑。

<details>
<summary>查看历史版本（v1.0.3 及更早）</summary>

- **`v1.0.3` · 上下文提示校准**：双向校准上下文经验条「已用 / 剩余」语义方向，并在客户端未提供上下文百分比时自动隐藏经验条。
- **`v1.0.2` · 像素窗口与体验打磨**：完善工作区像素边框、上下文 XP 表现与插件市场图标和预览资产。
- **`v1.0.0` – `v1.0.1` · 初始发布**：建立深板岩暗色像素视觉体系、内嵌 Unifont 子集点阵字、原创状态/导航像素图块与自动化 Release 打包流程。

</details>

---

## 权限与隐私边界

| 检查项 | 状态 | 说明 |
|---|---|---|
| **申请权限** | `仅 ui.theme` | 仅向 PI-Desktop 注册本地 CSS 主题样式 |
| **运行期 JS** | `0 行逻辑` | `main.js` 仅为空生命周期函数，所有效果纯 CSS 实现 |
| **网络访问** | `无权限 / 零请求` | 纯本地离线运行，无外部字体、无统计、无遥测 |
| **数据读取** | `不读取` | 不访问任何对话记录、提示词、项目代码或剪贴板 |
| **系统光标** | `不覆盖` | 完整沿用操作系统与客户端原生指针设置 |

---

## 兼容性与本地构建

- **宿主版本**：适用于 **PI-Desktop `0.15.6` 及以上版本**。部分装饰依赖客户端当前 DOM/无障碍结构；未来客户端调整界面时将持续跟进适配。上下文百分比不可用时经验槽自动隐藏，系统高对比度模式会保留原生状态标识。
- **打包构建**：遵循 PI-Desktop 原生主题插件格式，使用官方 `pi-plugin pack`（或仓库 `PluginPack`）校验并打包目录，产物输出至 `dist/`。主题 CSS 内嵌字体子集与原创像素纹理，修改时请保持在宿主支持的 CSS 体积限制内。

---

## 许可与原创素材声明

- 原创 CSS、界面设计及像素美术以 **MIT License** 开源发布，详见 [LICENSE](LICENSE)。
- 内嵌的 **Deepslate Grid** 字体来自 **GNU Unifont 15.1.05** 的常用字符子集，遵循 **SIL Open Font License 1.1**，许可全文见 [Unifont-LICENSE.txt](Unifont-LICENSE.txt)。
- 本主题所用全部像素图块、纹理和徽标均为独立绘制的原创作品，**不包含**任何 Minecraft 客户端贴图、游戏截图或官方商标。本项目及其安装包永久免费开放。

---

<div align="center">

**挖开岩层，开始专注。**

<a href="https://ayane225.github.io/pi-theme-deepslate/">打开在线互动展示页</a> · <a href="https://plugins.aiuo.net/plugins/community.deepslate.pixel-theme">前往 PI-Desktop 插件市场</a>

</div>
