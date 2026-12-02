# anime-shoushu-pv｜二次元手书 / 有限动画 PV 全自主 AI 导演 Skill

> 面向 **B站手书 / 抖音二创 / 手描きMAD / V家文字PV** 的高质量 AI 全自主导演技能（支持 **Gemini、Claude Code、Codex、Cursor** 等所有兼容 Agent Skills 标准的环境）。
>
> **Director-level 2D Anime Hand-Drawn PV (`二次元手书 / 有限动画 MV`) Agent Skill** — built as an anti-assembly-line creative routing architecture to eliminate cheap AI-slideshow ("动态 PPT") artifacts.

---

## 为什么做这个 Skill？

市面上大多数 AI 做手书/MV 的痛点非常集中：**只会拿静态图机械推拉放缩（动态 PPT 感）**、角色服装道具违背原作正史、大跨度动作光流重影、或者套用一个死板模板把所有曲风都做成同一个样子。

`anime-shoushu-pv` 不是固定流水线模板，而是一套**反流水线的导演级决策与技法库**：每个项目都从歌曲情绪和你的具体需求出发，动态组合最适用的分镜节奏、二维动画表演心法、日系商业动画“摄影处理（撮影処理）”与确定性/混合渲染管线。

## 快速安装 / Installation

使用 Agent Skills 标准一键安装：

```bash
npx skills add saveacd/anime-shoushu-pv
```

或者直接下载 `skills/anime-shoushu-pv/` 整个目录，放入你所用 Agent（Gemini / Claude Code / Cursor / Codex）的 `skills/` 目录中即可生效。

## 使用示例 / Usage

安装后，直接用自然语言触发即可：

- 「用 `anime-shoushu-pv` 技能，配这首歌帮我做一个《Re:0》1-4 章黑白点彩双人手书，要求正史服装考据、反 PPT 有限动画和逐帧质检。」
- 「用 `anime-shoushu-pv` 技能，帮我把这首高燃燃曲做成 12fps 打斗作画向手书，带鼓点甩镜、冲击帧和 2.5D 视差。」
- 「用 `anime-shoushu-pv` 技能，先按这首歌的节拍帮我出 9:16 竖屏抖音版的动态分镜（Animatic）预演。」

## 模块化技能架构 / Skill Architecture

主文件 `SKILL.md` 保持精简高频决策逻辑，三大深度实战参考手册按阶段自动加载：

```text
skills/anime-shoushu-pv/
├── SKILL.md                                     # 核心：反流水线需求路由矩阵、执行流程与强制质检门禁
└── references/
    ├── director-storyboarding-pacing.md         # 导演分镜心法：副歌前蓄力(サビ前の引き)、视线引导、180°轴线、首尾呼应、色彩脚本与静动对比
    ├── animator-acting-craft.md                 # 资深动画人心法：タメとツメ(蓄力与挤压)、外连味、1-2帧黑白冲击帧、Harmony 止帧、微表演时间差与剪影检验
    └── satsuei-compositing-and-code.md          # 日系摄影处理与渲染工程：透过光(T-Light)、色トレス、Para 渐变、柔焦、波チラ、拟声词缓动与真2.5D代码架构
```

## 核心技术与技法亮点 / Key Capabilities

- **反流水线七类需求路由**：不绑定固定画风、固定字幕条或固定转场，按**剧情催泪 / 高燃作画 / V家文字PV / 黑深残轮回 / 极简黑白点彩 / 全彩剧场版 / 快速 Animatic** 动态匹配 Python（`OpenCV` + `SciPy` + `FFmpeg`）、HTML5 Canvas2D/WebGL2 或 Blender/I2V 混合路线。
- **日系商业动画“摄影处理（撮影処理 / Satsuei）”**：融合透过光（T-Light）轮廓溢色、色トレス（彩色线稿消除贴纸感）、空气远近与 Para 渐变、高光柔焦（Diffusion）、径向模糊与线画/涂色分离。
- **资深二维动画定时与表演**：采用 **タメとツメ（蓄力停顿与落点挤压）**、**拟声词缓急曲线**（`Snap / Float / Impact-Overshoot / Dead-Stop`）、微表演时间差（快闭慢开眨眼、视线先行、发丝延迟跟随）与剪影可读性检验。
- **真 2.5D 分层 + 零重影运动路由**：前景 Alpha Matting 抠图 + `cv2.inpaint(INPAINT_TELEA)` 背景遮挡补绘分离，TPS 网格形变与音频频谱通量（STFT Spectral Flux）驱动的 2D Verlet 物理仅作用于前景层；微表情用双向 Farneback 光流，大跨度披风/挥砍改用头部局部模板对齐（`cv2.matchTemplate`）+ 1 帧硬切赛璐珞帧，彻底杜绝重影。
- **强制反 PPT 与零报错码流质检**：交付前强制导出并目检「关运镜/去粒子」的原始人物表演质检图、4 联真分层证明图，以及 `ffmpeg -v error -i output.mp4 -f null -` 零报错全码流核验。

## License

MIT
