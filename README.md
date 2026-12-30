<div align="center">

<img src="assets/logo.jpg" alt="Gemini Neko Logo" width="110" style="border-radius: 22px;" />

# Gemini Neko Theme for Antigravity

**《被拎起的 Gemini 娘猫条》双模式动态 UI 主题插件**

[![Version](https://img.shields.io/badge/version-5.12.0-a79bff?style=flat-square)](#)
[![Modes](https://img.shields.io/badge/modes-Dark%20%26%20Light-7ee3f2?style=flat-square)](#preview--效果预览)
[![Pure SVG](https://img.shields.io/badge/engine-Pure%20SVG%20%2B%20CSS-f878b5?style=flat-square)](#how-it-works--实现原理)
[![WCAG AA](https://img.shields.io/badge/contrast-WCAG%20AA%20Passed-73e8b9?style=flat-square)](#)

把被拎起的 **Gemini 娘猫条** 挂在你的 Antigravity 对话界面右侧！<br/>
**上下拖动窗口高度时，手部固定不动，猫条肚子会实时平滑拉长与缩短**，并带有眨眼、抖耳、甩尾与动态星芒点缀。

[效果预览](#preview--效果预览) · [快速安装](#installation--安装方法) · [特性亮点](#features--特性亮点) · [实现原理](#how-it-works--实现原理) · [版权说明](#credits--disclaimer--版权与署名说明)

</div>

---

## Preview / 效果预览

### 随窗口高度实时拉伸演示（Live Window-Height Stretch）

<div align="center">
  <img src="docs/preview-stretch.gif" alt="Gemini Neko Live Stretch Demo" width="760" />
</div>

### 深色 & 浅色双模式（Dark & Light Modes）

| Dark Mode（深空星夜） | Light Mode（浅紫星云） |
| :---: | :---: |
| <img src="docs/preview-dark.png" alt="Dark Mode Preview" width="440" /> | <img src="docs/preview-light.png" alt="Light Mode Preview" width="440" /> |

---

## Features / 特性亮点

- **100% 忠实原画风**：基于无损原图逐像素去白边精修，深浅双模式下边缘均干净顺滑零白边，完整保留异色瞳、四角星发饰、渐变长发、荷叶边袖口、飘带与蓬松卷曲尾尖。
- **自然「桶形」实时拉伸**：
  - 手部与上半身稳固锚定在对话区最右侧边缘，**不遮挡正文阅读区**。
  - 随窗口高度拉高/拉矮，中段躯干实时保持**中间圆润、上下收窄的桶形曲线**，紫白交界亚像素对齐，零接缝、零黑线发虚。
  - **极限矮窗自适应**：即使把窗口压到极矮高度，也能自动等比缩肚露脚，两只小爪与蓬松尾巴始终完整可见。
- **灵动待机微动态**（采用互质周期组合，观感自然不机械）：
  - 自然眨眼（单眨 + 偶发连眨）
  - 左右猫耳独立抽动 + 头顶呆毛轻晃
  - 尾巴干脆连甩
  - **物理随动动感线**：耳朵旁的 `((` / `))` 与尾巴旁的 `))` 仅在对应部位动作瞬间同步随动浮现，静止时干净隐身
  - **9 颗原画虹彩四角星**：在猫猫周身错落轮流从小放大、亮闪一下后消失
- **双模式高对比配色**：Dark / Light 双套主题配色与代码高亮均通过 **WCAG AA** 对比度校验，兼顾美观与长时间阅读舒适度，并遵循系统 `prefers-reduced-motion` 减弱动态偏好。
- **纯 SVG 零依赖**：无任何外部脚本、无联网请求、不占用额外后台进程，即装即用。

---

## Installation / 安装方法

将本仓库放到 Antigravity 的全局插件目录 `~/.gemini/config/plugins/gemini-neko-theme` 即可。

### 方式一：命令行一键克隆（推荐）

**Windows (PowerShell):**
```powershell
git clone https://github.com/dooooobe/gemini-neko-theme.git "$env:USERPROFILE\.gemini\config\plugins\gemini-neko-theme"
```

**macOS / Linux:**
```bash
git clone https://github.com/dooooobe/gemini-neko-theme.git ~/.gemini/config/plugins/gemini-neko-theme
```

### 方式二：下载压缩包手动安装

1. 前往本仓库右侧的 **[Releases](../../releases)** 下载最新的 `gemini-neko-theme-*.zip`（或点击页面右上角 `Code` → `Download ZIP`）。
2. 解压并将文件夹重命名为 `gemini-neko-theme`，放入对应目录：
   - **Windows**：`%USERPROFILE%\.gemini\config\plugins\gemini-neko-theme`
   - **macOS / Linux**：`~/.gemini/config/plugins/gemini-neko-theme`
   - 确认目录结构包含 `plugin.json`、`themes/` 与 `assets/`。

### 启用主题（Apply Theme）

1. 打开 Antigravity（若插件列表未立即刷新，可重启一次客户端）。
2. 进入 **Settings > Appearance > Preset**（或在 **Plugins / Customizations** 中打开 **Gemini Neko** 点击 **Apply**）。
3. 随时可在 **Settings > Appearance > Preset** 切换深色/浅色或恢复 `Default` 默认主题。

> **小贴士**：建议在宽屏日常对话时收起右侧「概览」浮窗，猫条会自然地从对话区最右侧边缘伸手拎出，视野最清爽。

---

## How It Works / 实现原理

Antigravity 主题壁纸以浏览器安全图片模式（`<img src="data:image/svg+xml,...">`）渲染，不支持 JS 且受限 `calc()` 布局。本主题通过纯 SVG + CSS 实现了完整响应式骨骼分层：

1. **五层独立拆分**：静态上身（头/发/饰品/手）、静态下身（臀部/后爪）、可拉伸矢量桶形中段、独立动效部位（双耳/呆毛/尾巴/眨眼）、以及独立点缀层（随动双弧线 + 虹彩星芒）。
2. **无 `viewBox` 真实像素坐标 + 阶梯媒体查询**：结合 `10px` 步进 `@media (min-height)` 同步驱动 `scaleY` 与底部小爪位移，并使用 `vector-effect="non-scaling-stroke"` 保证漫画黑线在任意拉伸倍率下粗细恒定。
3. **骨骼嵌套绑定**：将尾巴动感线直接嵌套在尾巴旋转分组内共享轴心，保证每一帧都严丝合缝贴合摆动弧线。

---

## Project Structure / 目录结构

```text
gemini-neko-theme/
├── plugin.json                  # Antigravity 插件清单
├── themes/
│   ├── gemini-neko-dark.json    # 深色模式配色、语法高亮与壁纸配置
│   └── gemini-neko-light.json   # 浅色模式配色、语法高亮与壁纸配置
├── assets/
│   ├── chat-bg-dark.svg         # 深色模式纯 SVG 动态猫条壁纸 (~269 KiB)
│   ├── chat-bg-light.svg        # 浅色模式纯 SVG 动态猫条壁纸 (~269 KiB)
│   └── logo.jpg                 # 插件图标
├── docs/                        # README 预览图与动图
├── README.md
└── LICENSE
```

---

## Credits & Disclaimer / 版权与署名说明

- **原画素材来源**：《被拎起的 Gemini 娘猫条》
  - 原图详情页：[蓝色大肥鱼 · Gemini 娘图库](https://xn--pssy23gqgbz2d718b.com/works/gemini-1c995eaa472a.html)（[OpenAPI 元数据](https://xn--pssy23gqgbz2d718b.com/open-api/v1/works/sticker_fb40fe0cf0b41c995eaa472a.json)）
  - 图库项目仓库：[lmy414/bluedafeiyu](https://github.com/lmy414/bluedafeiyu)（站点源码） / [lmy414/ai-girl-stickers](https://github.com/lmy414/ai-girl-stickers)（图库投稿、归档与下架处理）
  - **署名与授权状态**：
    - 原作者：**未标注**（图库元数据 `author.name` 为空）
    - 站内收录署名：`ikea鯊鯊最可愛`（图库页面明确说明「收录署名不等于作者身份」，非确认原作者）
    - 授权状态：**暂未标注**（`license: unknown`；图库声明图片版权归原作者所有，收录和提供下载不代表授予转载、改编或商业使用权）
- **使用与下架声明**：
  - 本仓库中的主题配置 JSON、SVG 分层布局、CSS 动效与文档代码采用 [MIT License](LICENSE) 开源；**MIT 协议不包含内嵌原画插画素材的版权授权**。
  - 主题内嵌的《被拎起的 Gemini 娘猫条》角色插画素材版权归**原作者所有**，本项目**严格仅用于非商用个人桌面主题美化与技术交流**，严禁用于任何商业用途。
  - 如原作者或版权方对本二创主题有任何署名补充或下架要求，请直接在本仓库提交 GitHub Issue，我们将第一时间配合补充署名或下架移除素材（原图图库侧的版权与署名反馈也可前往 [ai-girl-stickers 下架/署名申请表](https://github.com/lmy414/ai-girl-stickers/issues/new?template=takedown-request.yml)）。
