---
name: anime-shoushu-pv
description: Director-level autonomous production of high-craft 2D anime hand-drawn music videos (手书 / 手描きMAD / 有限动画 PV / 歌词PV) with anti-cookie-cutter creative routing, real Japanese anime Satsuei (撮影処理) compositing techniques (T-Light, Color Trace, Para atmospheric gradients, Diffusion), pro-grade editing & onomatopoeia easing, adaptive engine selection (Python OpenCV/SciPy or WebGL2/Canvas2D or Blender/I2V hybrid), pixel-locked multi-frame character acting, true FG/BG 2.5D parallax, TPS + Verlet physics, optical-flow in-betweens, and strict Anti-PPT QC. Use whenever the user asks to make a 二次元手书, anime hand-drawn PV, fan MV, Vocaloid lyric PV, or high-craft 2D animation synced to audio.
---
# anime-shoushu-pv

A director-level creative and technical skill for producing high-craft 2D anime hand-drawn PVs (二次元手书 / 手描きMAD / 有限动画 MV). This is NOT a rigid assembly-line template. Every project starts from the song's emotional architecture and the user's exact brief, dynamically selecting the visual language, rendering engine, animation craft, Japanese anime compositing ("Satsuei" / 撮影処理) recipe, and editing rhythm that serve the story best.

## Core Philosophy: Anti-Assembly-Line Craft (反流水线原则)

- **Never default to a fixed look**: Do not force monochrome spot-color, one fixed subtitle bar, or the same 3 transitions onto every project. Derive palette, ink texture, aspect ratio (`16:9` Bilibili master vs. `9:16` Douyin/Shorts vertical re-layout), typography, and pacing directly from the user's request and the song's mood.
- **Divide hand-drawn acting vs. compositing intelligently (作画与摄影的分工)**: Reserve multi-frame cel generation for organic human performance (blinks, micro-expressions, hand clasps, turns, hair/cloth arcs, water/fire). Delegate rigid motion, 2.5D depth parallax, lighting integration, and speed-ramps to deterministic code compositing.
- **Contrast of Stillness and Motion (静与动的对比)**: Constant non-stop camera drift feels like a cheap slideshow. A deliberate held stillness or musical dead-stop hard cut followed by an explosive 12fps action beat carries far more emotional weight than nonstop pan/zoom.
- **Honest capability boundaries**: If specialized tools (Blender, SAM, PyTorch, or locally exportable I2V) are absent in the runtime, substitute deterministic equivalents (OpenCV/SciPy or Canvas2D/WebGL2) and state the exact technical boundary transparently.

## Stage 1: Creative Intake & Adaptive Tech-Stack Routing (需求诊断与技术组合逻辑)

Parse the user's brief across 5 axes before making any asset or code: **1. Narrative & Genre**, **2. Art Style & Aspect Ratio**, **3. Musical Structure & BPM**, **4. Acting vs. Typography Ratio**, and **5. Deliverable Scope**. Then combine modules from the routing matrix below per scene:

### A. Project Archetype Routing

| User Request / PV Archetype | Primary Rendering Engine | Art & Layering Strategy | Core Motion & Cadence | Signature Editing & Satsuei Recipe |
| :--- | :--- | :--- | :--- | :--- |
| **Narrative / Emotional Character PV (剧情向/双向救赎/催泪手书)** | Python (`OpenCV` + `SciPy` + `PIL` + `FFmpeg`) | Canon-verified base art + pixel-locked micro-expression cels + true FG/BG Alpha Matting & `cv2.inpaint` | 8fps (1s3) quiet holds + bidirectional Farneback optical flow on blinks/tears/hands + gentle 2.5D parallax (`0.76x` BG / `1.00x` FG) + soft TPS/Verlet breathing | T-Light backlight halation, soft Diffusion bloom, Para atmospheric color tinting, OTS -> ECU shot progression, smooth dissolves on vocal swells |
| **High-BPM Action / Battle / Sakuga PV (高燃/打斗/作画向)** | Python (`OpenCV` + `SciPy` + `FFmpeg`) or hybrid Blender toon-3D proxy | 4-6 key-pose action cels per climax + separated foreground/effect planes | 12fps (1s2) / 24fps (1s1) impact beats + `cv2.matchTemplate` head-aligned 1-frame cel snaps (zero ghosting) + smear frames + 20% action afterimage trails | Kick-locked hard cuts, Whip Pans, Diagonal Ink-Slash Wipes, Radial Blur gaze-pull, RGB chromatic impact shock, spectral-flux Verlet wind/sparks |
| **Vocaloid / Kinetic-Typography Lyric PV (V家手书/文字PV/氛围向)** | HTML5 Canvas2D / WebGL2 + Playwright + `FFmpeg` (or `PIL` + `OpenCV`) | Stylized flat-color or limited-palette illustrations + decoupled linework/fill layers for instant palette swaps | Crisp beat-locked graphic motion, JIZURA (字面) kinetic lyric choreography, 1s2/1s3 character pose snaps | Dead-stop hard cuts, graphic shape masks, negative-space typography, color-inversion accent frames, rhythmic camera punches |
| **Psychological / Horror / Loop PV (黑深残/悬疑/轮回)** | Python (`OpenCV` + `SciPy` + `FFmpeg`) | High-contrast ink + pixel-locked shock/pupil-dilation differential pairs | Erratic 1s3 -> 1s1 stutter cadence + amplified 8fps hand-drawn pencil boil | Dutch tilts, sudden zoom punches, 1-frame negative color inversion on bass peaks, strobe single-character stamps, scratchy ink-line bursts |
| **Minimalist Ink + Spot-Color PV (极简黑白点彩手书)** | Python (`OpenCV` + `SciPy` + `PIL` + `FFmpeg`) | Warm-paper distance Alpha Matting (`#F6F4EF`) + `cv2.inpaint(INPAINT_TELEA)` + strictly 2-3 flat spot colors | Mixed 8fps/12fps cadence + foreground-only 8fps pencil boil + Verlet hair/cloak physics | Negative-space framing, Bird's-Eye isolation shots, Horizontal Shutter Wipes, vertical light-novel quotes, zero AI gloss/gradients |
| **Full-Color Cinematic / Light-Novel MV (全彩厚涂/剧场版质感)** | Python (`OpenCV` + `SciPy`) + optional SAM / depth map | Edge/depth-guided foreground separation + multi-plane BG/MG/FG depth stack | Restrained optical flow on facial beats + smooth Bézier camera pushes + subtle Verlet foliage/hair | Color Trace (tinted linework), Para gradient shading, rack-focus BG blur, volumetric light shafts, film grain & subtle vignette |
| **Fast Animatic / Storyboard Preview (动态分镜预演)** | Lightweight Python + `FFmpeg` | 1-2 rough keyframes per cut on exact beat grid | Flat camera blocking + beat markers (defer heavy multi-frame cel generation until user approves pacing) | Exact timestamps, rough transition cues, synced master audio + lyric timing verification |

### B. Motion Method Decision Rule (防止重影与僵硬的核心判断)

- **Subtle local acting (< 5% frame width: blinks, eye darts, smiles, tears, fingers clasping)**: Use **bidirectional Farneback dense optical flow** (`cv2.calcOpticalFlowFarneback`) to generate quantized 25%/50%/75% intermediate cels.
- **Wide pose or cloth sweeps (> 5% frame width: billowing cloaks, running strides, weapon clashes, rapid turns)**: Never crossfade or blindly warp with optical flow (causes double-ghosting). Align the face/head via **local upper-head template matching** (`cv2.matchTemplate`) and switch with a **crisp 1-frame limited-animation cel snap**, optionally reinforced by a 1-frame motion smear or 15%-20% afterimage trail.
- **3D Proxy / Generative Video (I2V) Escape Hatch**: Use Blender toon-3D proxies or I2V models ONLY when a shot demands continuous 3D camera orbits or complex full-body choreography AND the runtime can export and splice the clip locally without breaking character/linework consistency.

## Stage 2: Pro-Grade Anime Compositing ("Satsuei" / 撮影処理) Arsenal

High-craft hand-drawn PVs separate themselves from amateur edits through authentic Japanese anime compositing ("putting character and background into the same light and air"):

- **T-Light / Backlight Halation (透過光 / T光)**: Extract bright background/sky/magic zones, blur heavily, and blend additively (`Screen` / `Add` at 8%-22%) across foreground character silhouettes so light wraps naturally around hair and shoulders.
- **Color Trace / Tinted Linework (色トレス)**: Instead of harsh pure-black ink everywhere, subtly tint foreground linework near light sources toward warm amber, violet, or sky-blue so characters blend into sunset, snow, or magic scenes.
- **Para Atmospheric Gradients (グラデ掛け / 空気遠近法)**: Apply subtle directional color-gradient washes across FG/MG/BG planes (warmer highlights above, cooler ambient shadows below; lower contrast on distant layers) to create immediate theatrical depth.
- **Highlight Diffusion & Film Grain (ディフュージョン)**: Blend a soft-blurred bright-pass copy (`Screen` / `Soft Light` at 8%-15%) plus fine organic paper/film grain to lift harsh digital shadows and unify mixed assets.
- **Decoupled Line-Art & Fill Palette Control (線画・塗り分離)**: When style permits, separate linework and flat color fills so flashbacks, emotional shifts, or crimson danger states can re-grade the entire scene non-destructively without redrawing cels.
- **Radial Blur & Slatted Light Flicker (ラジアルブラー / 波チラ)**: Use subtle center-masked radial blur to lock viewer gaze during impact/revelation shots, and gentle oscillating light-band shimmer for sunlit water or foliage.

## Stage 3: Editing, Camera & Typography Playbook (剪辑、运镜与字效技法)

### Onomatopoeia-Driven Easing Curves (用拟声词控制缓急曲线)

Avoid robotic linear motion. Assign every camera move and graphic element a physical speed curve:

- **Snap ("シュッ" / 利落切入)**: Cubic ease-out (`1 - (1-u)^4`) - rapid entry that settles smoothly into emotional stillness.
- **Float ("ふわっ" / 轻盈漂浮)**: Sine ease-in-out (`0.5 - 0.5*cos(pi*u)`) - weightless drift for memories, petals, snow, and slow gazes.
- **Impact + Overshoot ("ドンッ" / 重击回弹)**: Fast impulse with 2%-4% scale overshoot decaying exponentially (`(1-u)^3`) locked to kick/snare transients.
- **Dead-Stop ("ピタッ" / 骤停留白)**: Instant velocity freeze when vocals or drums drop out, holding a razor-sharp keyframe for maximum dramatic tension.

### Transitions & Cut Grammar

- **Match Cut (匹配剪辑)**: Align silhouette, gaze line, or hand position across consecutive cuts so narrative leaps feel inevitable.
- **Whip Pan (甩镜转场)**: 0.18-0.22s directional slide with horizontal motion blur `(35, 1)` on upbeat fills.
- **Diagonal Ink-Slash Wipe (对角线墨斩)**: 0.24-0.28s angled ink-and-paper dividing edge for chapter shifts or combat clashes.
- **Horizontal Shutter Wipe (快门条转场)**: 0.6s translucent kinetic band carrying chapter titles over live motion (never break pacing with static mid-song black title cards).
- **Shot-Scale Rhythm**: Alternate Wide Establishing -> Medium Two-Shot -> OTS -> ECU -> Bird's-Eye Isolation while respecting 180-degree axis consistency.
- **Story-Integrated Typography**: Choose layout per PV style (bottom synced bilingual cinema lyrics, left vertical light-novel quotes, negative-space drifting watermarks, or full-canvas JIZURA kinetic lyrics).

## Stage 4: Deterministic Physics, Audio Sync & Rendering Engineering

1. **Canon & Reference Verification**: Always verify character outfits, hairstyles, props, and episode-specific framing via web search and official reference screenshots before generating base art. Never guess ceremonial or arc-specific outfits.
2. **Audio Blueprint (`ffmpeg` + `scipy.signal`)**: Decode audio to 16kHz mono float32; extract a 45-160Hz Butterworth bandpass kick envelope (`sosfiltfilt`) for impact cuts/shakes, plus positive half-wave STFT spectral flux to drive wind, hair, and cloak energy.
3. **True 2.5D Layering & TPS + Verlet Rig**:
   - Separate `fg_bgra` (Alpha Matting) and `bg_clean` (`cv2.inpaint(INPAINT_TELEA)`).
   - Pre-solve exact Thin-Plate Spline (`RBFInterpolator(..., kernel='thin_plate_spline')`) basis weights with pinned ground anchors; drive outer hair/cloak/sleeve nodes via a 2D Verlet spring-damper integrator quantized to 12fps (1s2).
   - Apply TPS + Verlet + 8fps pencil boil exclusively to `fg_bgra` (`1.00x` parallax) while `bg_clean` stays rock-solid at `0.76x` parallax.
4. **Performance Optimization**: Cache fixed-point `cv2.convertMaps(..., cv2.CV_16SC2)` remap tables and restrict lyric, watermark, and side-quote alpha compositing strictly to their active pixel ROIs (3x-4x faster rendering).

## Stage 5: Mandatory Anti-PPT & Bitstream Verification

Before delivering any final video, execute all three verification gates:

1. **Anti-PPT Proof Sheet (`anti_ppt_qc.png`)**: Visually inspect a composite contact sheet containing:
   - A 4-panel layer separation proof (`Original | Alpha Matte | cv2.inpaint Clean BG | Cutout on Test BG`).
   - Raw character acting sequences and optical-flow mid-frames rendered with **camera motion OFF and particles/lighting OFF** to prove character performance stands on its own.
2. **Timeline Audit Sheet (`final_audit.png`)**: Visually inspect 12 rendered frames spanning the entire song to confirm canon accuracy, Satsuei lighting cohesion, subtitle legibility, and zero ghosting or border hairlines (apply a 6% margin crop if any frame shows edge registration lines).
3. **Zero-Error Bitstream Check**:

```bash
ffmpeg -v error -i output.mp4 -f null -
ffprobe -v error -show_entries format=duration,size,bit_rate -show_entries stream=codec_name,width,height,r_frame_rate -of default=noprint_wrappers=1 output.mp4
```

Deliver ONLY when `ffmpeg -v error -i output.mp4 -f null -` produces zero errors. If any defect or ghosting appears, fix the root cause and re-render.

## Gotchas

- **Concurrent FFmpeg writes corrupt MP4s**: If a render times out, check for stray `ffmpeg` processes and delete any partial output file before re-rendering to the same path.
- **Centroid alignment fails on asymmetric cloaks/weapons**: Never align wide-sweep keyframe pairs by whole-image ink centroid; always align via local upper-head `cv2.matchTemplate`.
- **Over-processing ruins hand-drawn charm**: Keep Diffusion, T-Light, and vignette subtle (8%-18%). Effects exist to unify light and emotion, never to bury linework.
- **No cookie-cutter defaults**: Re-run the Stage 1 Routing Matrix fresh for every new song and user request so each PV has its own artistic identity.
