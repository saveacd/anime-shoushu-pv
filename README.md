# anime-shoushu-pv

Director-level 2D anime hand-drawn PV (**二次元手书 / 手描きMAD / 有限动画 MV / 歌词PV**) Agent Skill.

Designed as an **anti-assembly-line creative routing architecture**, not a fixed cookie-cutter template. Every project starts from the song's emotion and the user's exact brief, dynamically combining Japanese anime compositing (**Satsuei / 撮影処理**), onomatopoeia-driven easing, adaptive rendering engines (Python OpenCV/SciPy, Canvas2D/WebGL2, or Blender/I2V hybrid), pixel-locked multi-frame character acting, and strict Anti-PPT verification.

## Installation / 安装方式

Compatible with the Agent Skills standard (Gemini, Claude Code, Codex, Cursor, etc.):

```bash
npx skills add saveacd/anime-shoushu-pv
```

Or download `skills/anime-shoushu-pv/SKILL.md` directly and place it into your agent's skills directory.

## Why Not a Cookie-Cutter Pipeline? / 反流水线核心设计

1. **Adaptive Archetype & Engine Routing（需求诊断与多引擎路由）**：
   - 不固定默认画风、字幕条或转场模板，按 **叙事催泪 / 高燃作画 / V家文字PV / 黑深残轮回 / 极简黑白点彩 / 全彩剧场版 / 快速 Animatic** 七类形态动态组合最适用的渲染引擎与技法。
   - 明确**作画与摄影的分工**：有机表演（眨眼、微表情、牵手、转头、披风/水流）走多帧差分原画；刚体运动、2.5D 视差、打光与缓动曲线交给确定性代码合成。
2. **Authentic Japanese Anime Satsuei（日系商业动画“撮影処理”技法库）**：
   - **透过光（T-Light）**：背景高光向人物轮廓柔和溢色，把角色和场景融进同一片光影与空气。
   - **色トレス（彩色线稿处理）**：逆光/魔法/黄昏边缘线稿柔和着色，彻底摆脱廉价纯黑贴纸感。
   - **空气远近与 Para 渐变（グラデ掛け）**：前/中/背景分层次叠加环境光渐变与对比度衰减。
   - **高光柔焦（Diffusion）、径向模糊（Radial Blur）与线画/涂色分离**：支持非破坏性全局情绪调色与自然电影质感。
3. **Onomatopoeia Easing & Cut Grammar（拟声词缓急与专业剪辑文法）**：
   - 用物理听感定义速度曲线：`Snap（シュッ）`、`Float（ふわっ）`、`Impact + Overshoot（ドンッ）`、`Dead-Stop（ピタッ，静与动骤停反差）`。
   - 组合匹配剪辑（Match Cut）、甩镜（Whip Pan）、对角线墨斩、快门条转场、景别节奏与 JIZURA 动能文字。
4. **Zero-Ghosting Motion & Anti-PPT QC（零重影运动路由与强制质检）**：
   - 小位移微表情用双向 Farneback 光流；大跨度披风/奔跑用 `cv2.matchTemplate` 头部对齐 + 1 帧硬切赛璐珞帧 + 动作残影。
   - 强制输出关运镜/去粒子的人物表演核查图、4 联真分层证明图，并用 `ffmpeg -v error -i output.mp4 -f null -` 做零报错全码流核验。

## License

MIT
