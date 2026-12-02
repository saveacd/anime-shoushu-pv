# anime-shoushu-pv

Director-level 2D anime hand-drawn PV (**二次元手书 / 手描きMAD / 有限动画 MV / 歌词PV**) Agent Skill.

Built as a **modular, anti-assembly-line creative skill** combining veteran Japanese anime storyboarding, 2D animator timing & acting craft, authentic Japanese anime compositing (**Satsuei / 撮影処理**), adaptive engine routing, and strict Anti-PPT verification.

## Installation / 安装方式

Compatible with the Agent Skills standard (Gemini, Claude Code, Codex, Cursor, etc.):

```bash
npx skills add saveacd/anime-shoushu-pv
```

## Skill Architecture / 模块化技能结构

```text
skills/anime-shoushu-pv/
├── SKILL.md                                     # Core Director Routing Matrix, Workflow & QC Gates
└── references/
    ├── director-storyboarding-pacing.md         # 副歌前蓄力(サビ前の引き)、视线引导、首尾呼应、色彩脚本与静动对比
    ├── animator-acting-craft.md                 # タメとツメ蓄力挤压、外连味、黑白冲击帧、Harmony 止帧、微表演时间差与剪影检验
    └── satsuei-compositing-and-code.md          # 日系动画摄影处理(透过光/色トレス/Para渐变/柔焦/波チラ)、拟声词缓动公式与真2.5D渲染工程
```

## Core Highlights / 核心设计亮点

- **反流水线路由**：不绑定固定画风、固定字幕条或固定转场，按题材情绪（剧情催泪 / 高燃作画 / V家文字PV / 黑深残 / 黑白点彩 / 全彩剧场版 / 快速 Animatic）动态选择最合适的引擎（Python OpenCV/SciPy、Canvas2D/WebGL2 或 Blender/I2V 混合）与技法组合。
- **资深动画人与手书导演心法**：把日本商业动画与一线手书作者真正高频使用的经验——**タメとツメ（蓄力与挤压）**、**副歌前蓄力（サビ前の引き）**、**跨镜头视线引导（視線誘導）**、**1-2 帧黑白冲击帧（Impact Frames）**、**Harmony 静止高精画格**、**视线先行与头发延迟跟随**、**剪影可读性检验**——拆分为按需加载的实战参考手册。
- **零重影与强制反 PPT 质检**：微表情用双向 Farneback 光流，大跨度披风/挥砍用头部局部模板对齐 + 1 帧硬切赛璐珞帧；交付前强制核验关运镜/去粒子的原始人物表演图、4 联真分层证明图与零报错全码流解码。

## License

MIT
