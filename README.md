# anime-shoushu-pv

High-craft 2D anime hand-drawn PV (**二次元手书 / 有限动画 MV**) Agent Skill.

Built to eliminate cheap AI-slideshow ("动态 PPT") artifacts by combining strict anime canon verification, pixel-locked multi-frame character acting, true foreground/background Alpha Matting + `cv2.inpaint` 2.5D parallax, Thin-Plate Spline (TPS) + 2D Verlet spring-damper physics, bidirectional optical-flow in-betweens, and mandatory Anti-PPT visual & bitstream QC.

## Installation / 安装方式

Compatible with the Agent Skills standard (Gemini, Claude Code, Codex, Cursor, etc.):

```bash
npx skills add saveacd/anime-shoushu-pv
```

Or download `skills/anime-shoushu-pv/SKILL.md` directly and place it into your agent's skills directory.

## Core Pipeline / 核心技术路线

1. **Canon Research & Audio Blueprint**：正史服装/道具/名场面交叉考据 + `ffmpeg` / `scipy.signal` 节拍与频谱通量（Spectral Flux）分析。
2. **Pixel-Locked Multi-Frame Acting**：锁定已验收底图，仅针对眼部、手部、衣摆与打击瞬间生成像素锁定差分关键帧。
3. **True 2.5D FG/BG Parallax + Physics**：前景 Alpha Matting 抠图与 `cv2.inpaint(INPAINT_TELEA)` 背景遮挡补绘分离，背景 `0.76x` 视差稳定移动，前景 `1.00x` 叠加 TPS 网格形变 + Verlet 柔性物理 + 8fps 手绘抖动。
4. **Zero-Ghosting Motion**：微表情使用双向 Farneback 光流中间帧；大跨度披风/肢体动作采用头部局部模板对齐（`cv2.matchTemplate`）+ 1 帧硬切赛璐珞帧，彻底消除重影。
5. **Anti-PPT & Bitstream QC**：强制导出关运镜/去粒子的原始人物表演质检图、4 联分层证明图，并用 `ffmpeg -v error -i output.mp4 -f null -` 做零报错全码流核验。

## License

MIT
