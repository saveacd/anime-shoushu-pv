# anime-shoushu-pv｜二次元手书 / 有限动画 PV 全自主 AI 导演 Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Compatible-purple.svg)](#快速安装--installation)
[![Supports](https://img.shields.io/badge/Supports-Gemini%20%7C%20Claude%20Code%20%7C%20Cursor%20%7C%20Codex-brightgreen.svg)](#快速安装--installation)

> 专为 **B站手书、抖音二创、手描きMAD、V家文字PV、动漫有限动画 MV** 打造的 AI 全自主导演技能包。
>
> **Anti-Assembly-Line 2D Anime Hand-Drawn PV (`二次元手书 / 有限动画`) Agent Skill** — combining veteran Japanese anime storyboarding, 2D animator timing (`タメとツメ`, Impact Frames, Harmony cels), Japanese **Satsuei (撮影処理)** compositing, true FG/BG 2.5D parallax, and strict Anti-PPT verification.

---

## 普通 AI 做手书 vs. `anime-shoushu-pv`

| 维度 | 普通 AI / 模板流水线 | `anime-shoushu-pv` 导演技能 |
| :--- | :--- | :--- |
| **画面与表演** | 静态图机械缩放平移（廉价动态 PPT 感） | 像素锁定多帧差分表演（眨眼、微表情、牵手、挥砍）+ 1s2/1s3 混合帧率 |
| **角色考据** | 凭记忆瞎画服装、道具与名场面 | 强制先查正史设定与动画截图交叉核对，验收锁定底图再做差分 |
| **空间与物理** | 整图平面扭曲，背景跟着一起变形 | 前景 Alpha Matting + `cv2.inpaint` 背景补绘真分层，背景 `0.76x` 稳移、前景独立 TPS + Verlet 物理 |
| **大跨度动作** | 光流硬插值产生严重双影鬼影 | 微表情用双向 Farneback 光流；大跨度披风/奔跑用头部模板对齐 + 1 帧硬切赛璐珞帧，零重影 |
| **后期质感** | 贴纸感强、滥用廉价泛光和闪白 | 融入日系动画**摄影处理（撮影処理）**：透过光(T-Light)、色トレス、Para 空气渐变、柔焦与拟声词缓动 |
| **审美路由** | 所有歌曲套用同一套画风和字幕条 | **反流水线路由**：按 7 类题材情绪动态匹配画幅、引擎、转场与排版 |
| **成品验收** | 渲染完直接交付，常有坏帧或码流报错 | 强制导出**关运镜/去粒子反 PPT 质检图**、4 联分层证明图 + `ffmpeg` 零报错全码流核验 |

---

## 快速安装 / Installation

支持所有兼容 Agent Skills 标准的工具（**Gemini、Claude Code、Cursor、Codex、OpenClaw** 等）：

```bash
npx skills add saveacd/anime-shoushu-pv
```

或直接克隆 / 下载仓库中的 `skills/anime-shoushu-pv/` 目录，放到你的 Agent 本地 `skills/` 目录下即可自动识别。

---

## 仓库结构 / Skill Architecture

主文件 `SKILL.md` 保持精简高频决策逻辑，三大深度实战参考手册按制作阶段自动按需加载：

```text
skills/anime-shoushu-pv/
├── SKILL.md                                     # 导演总控：反流水线 7 类需求路由矩阵、执行流程与质检门禁
└── references/
    ├── director-storyboarding-pacing.md         # 导演分镜心法：副歌前蓄力(サビ前の引き)、视线引导、180°轴线、首尾呼应、色彩脚本与静动对比
    ├── animator-acting-craft.md                 # 资深动画人心法：タメとツメ(蓄力挤压)、外连味、1-2帧黑白冲击帧、Harmony 止帧、微表演时间差与剪影检验
    └── satsuei-compositing-and-code.md          # 日系摄影处理与渲染工程：透过光(T-Light)、色トレス、Para 渐变、柔焦、波チラ、拟声词缓动与真2.5D工程
examples/
└── README.md                                    # 4 类热门题材（催泪手书 / 高燃打斗 / V家文字PV / 全彩剧场版）可直接套用的提示词范例
```

---

## 常见问题 / FAQ

- **需要安装 After Effects 或 Blender 吗？**
  不需要。默认采用纯确定性 Python（`OpenCV` + `SciPy` + `PIL` + `FFmpeg`）或 HTML5 Canvas2D/WebGL2 路线，在普通沙盒或本地电脑即可完整跑通；如果你的环境装有 Blender 或 SAM，技能会自动按需启用增强管线。
- **支持横屏 B 站（16:9）和竖屏抖音/快手/Shorts（9:16）吗？**
  支持。第一阶段需求路由会根据你的发布平台自动决定画幅、字幕安全区和排版方式。
- **可以直接拿来做什么题材？**
  二次元番剧二创（如《Re:0》《咒术回战》《电锯人》《芙莉莲》）、二游同人（如《原神》《崩坏：星穹铁道》《鸣潮》《明日方舟》）、Vocaloid / 术力口歌词 PV、OC 原创角色手书均适用。更多可直接复制的提示词见 [examples/README.md](examples/README.md)。

## License

MIT
