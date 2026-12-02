# anime-shoushu-pv

High-craft 2D anime hand-drawn PV (**二次元手书 / 有限动画 MV**) Agent Skill with **adaptive technique-selection routing**, pro-grade anime editing & camera techniques, and strict Anti-PPT verification.

Built to eliminate cheap AI-slideshow ("动态 PPT") artifacts by dynamically matching each scene's narrative intent to the optimal mix of deterministic 2D animation, pixel-locked multi-frame character acting, true foreground/background 2.5D parallax, and musical editing.

## Installation / 安装方式

Compatible with the Agent Skills standard (Gemini, Claude Code, Codex, Cursor, etc.):

```bash
npx skills add saveacd/anime-shoushu-pv
```

Or download `skills/anime-shoushu-pv/SKILL.md` directly and place it into your agent's skills directory.

## What's Inside / 核心模块

### 1. Adaptive Technique-Selection Matrix (需求路由与技术组合逻辑)
Automatically selects the best technique stack based on user intent and scene archetype instead of mechanically stacking effects:
- **抒情/文戏/双向救赎**：8fps (1s3) 静帧留白 + 微表情双向光流中间帧 + 柔和 2.5D 视差 + 体积光与竖排轻小说台词。
- **高燃/打斗/作画向**：12fps (1s2) 节奏 + 头部模板对齐硬切赛璐珞帧（零重影）+ 动作残影 + 鼓点甩镜/对角线墨斩 + 色差冲击。
- **黑深残/悬疑/轮回**：1s3 -> 1s1 顿挫切帧 + 瞳孔收缩差分帧 + 负片瞬闪 + 频闪单字印章。
- **极简黑白点彩 / 全彩电影感 / 快速动态分镜**：分别匹配纸色距离 Alpha Matting、景深分层视差或极速卡点 Animatic 预演方案。

### 2. Core Technology Stack (核心技术库)
- **Canon Verification & Pixel-Locked Cels**：正史服装/道具交叉考据，底图锁定后仅重绘眼部、手部、衣摆与打击瞬间。
- **True 2.5D FG/BG Layering**：前景 Alpha Matting 抠图 + `cv2.inpaint(INPAINT_TELEA)` 背景遮挡补绘，背景 `0.76x` 稳定视差，前景 `1.00x` 叠加物理形变。
- **TPS + Verlet Physics & Pencil Boil**：`RBFInterpolator` 薄板样条网格形变 + 音频频谱通量（STFT Spectral Flux）驱动的 2D Verlet 弹簧阻尼物理 + 8fps 手绘线条抖动。
- **Zero-Ghosting Motion Routing**：微表情用双向 Farneback 光流；大跨度披风/奔跑用 `cv2.matchTemplate` 头部对齐 + 1 帧硬切赛璐珞帧。

### 3. Pro-Grade Editing & Anti-PPT QC (专业剪辑技法与质检)
- **剪辑与镜头语言**：匹配剪辑（Match Cut）、甩镜（Whip Pan）、对角线墨斩擦除、快门条转场、三次 Bézier 镜头变速曲线、景别节奏编排与故事化动能文字。
- **强制反 PPT 质检**：导出关运镜/去粒子的人物表演核查图、4 联分层证明图，并用 `ffmpeg -v error -i output.mp4 -f null -` 做零报错全码流核验。

## License

MIT
