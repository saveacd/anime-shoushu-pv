---
name: anime-shoushu-pv
description: End-to-end autonomous production of high-craft 2D anime hand-drawn music videos (手书 / PV / 有限动画 MV) with adaptive technique-selection logic, canon verification, pro-grade anime editing & camera techniques, pixel-locked multi-frame character acting, true foreground/background Alpha Matting + inpainting 2.5D parallax, TPS + Verlet secondary physics, optical-flow in-betweens, and strict Anti-PPT quality control. Use whenever the user asks to make a 二次元手书, anime hand-drawn PV, fan MV, limited-animation music video, or requests anti-slideshow 2D animation synced to audio.
---
# anime-shoushu-pv

Autonomously direct, illustrate, animate, edit, verify, and master high-craft 2D anime hand-drawn PVs (二次元手书) synced to music. Rather than blindly applying every effect to every shot, this skill parses the user's exact creative requirements and routes each scene to the optimal combination of deterministic 2D animation, generative cel keyframes, and cinematic editing techniques.

## When to Use

- The user asks to create a Bilibili/Douyin-style 二次元手书, anime fan PV, or limited-animation MV synced to a song or audio track.
- The user wants genuine 2D character acting (blinks, micro-expressions, hand clasps, combat impacts, cloak/hair physics) rather than static pan/zoom slideshows.
- The user needs strict canon accuracy for character outfits, props, and story beats, plus frame-by-frame visual and bitstream QC.

## Adaptive Technique-Selection Logic (需求路由与技术组合逻辑)

Before generating assets or writing render code, analyze the user's request across four axes: **Genre/Emotion**, **Visual Style**, **Audio BPM/Structure**, and **Deliverable Scope**. Use the decision matrix below to select the right combination of techniques per scene (never stack all effects mechanically):

| User Requirement / Scene Type | Cadence & Frame Motion | Layering & Physics | Editing & Camera Language | Typography & FX |
| :--- | :--- | :--- | :--- | :--- |
| **Emotional / Dialogue / Tear-Jerker (抒情/文戏/双向救赎)** | 8fps (1s3) quiet holds + pixel-locked micro-expression pairs (blink, tear, smile, hand clasp) + bidirectional Farneback optical flow | True FG/BG Alpha Matting + `cv2.inpaint` 2.5D parallax (`0.76x` BG / `1.00x` FG) + gentle low-amp TPS breathing & Verlet hair drift | Slow Bézier push-in/pull-out, OTS -> ECU shot progression, smooth dissolve or soft flash on chorus entry | Subtle volumetric light shafts, slow petals/snow, vertical novel quotes, synced bilingual bottom lyrics |
| **High-BPM Action / Battle / Sakuga (高燃/打斗/作画向)** | 12fps (1s2) or 24fps (1s1) impact beats + 4-6 key pose cels + crisp 1-frame cel snaps (avoid optical flow on wide limb/cloak sweeps) + smear/afterimage trails | Strong foreground-only TPS + high-amplitude Verlet wind/cloak physics driven by audio spectral flux + pinned ground anchors | Kick-locked hard cuts, Whip Pan (horizontal motion blur), Diagonal Ink-Slash Wipe, slight camera roll + beat-synced shake | Chromatic aberration (RGB split) on heavy snare/kick hits, fast embers/sparks, kinetic impact stamps |
| **Psychological / Horror / Suspense (黑深残/悬疑/轮回)** | Erratic 1s3 -> 1s1 stutter snaps + pixel-locked pupil-dilation / shock pairs | High-contrast ink matte + jittering 8fps pencil boil + tight claustrophobic framing | Sudden Dutch tilt, rapid zoom-in punch on bass drop, 1-frame negative color inversion on peak transients | Strobe single-character stamps, scratchy red/black ink-line bursts, zero glossy particles |
| **Minimalist Monochrome + Spot Color (极简黑白点彩手书)** | 8fps/12fps mixed cadence + subtle 8fps hand-drawn pencil boil on foreground ink | Warm-paper distance Alpha Matting (`#F6F4EF`) + `cv2.inpaint(INPAINT_TELEA)` clean paper BG | Clean negative-space composition, Bird's-Eye isolation shots, Horizontal Shutter Wipes for chapter shifts | Strictly 2-3 flat spot colors, negative-space English watermarks, zero AI gradients or borders |
| **Full-Color Light-Novel / Cinematic MV (全彩厚涂/电影感)** | Smooth 12fps acting loops + restrained optical flow on facial transitions | Edge/depth-guided foreground separation (or SAM if available) + pronounced 2.5D depth parallax | Rack focus (subtle BG Gaussian blur), slow crane/orbit perspective yaw, match-cut transitions | Color-graded volumetric shafts, subtle film vignette & grain, clean cinema letterbox bars |
| **Fast Animatic / Draft Review (动态分镜预演)** | 1-2 keyframes per cut on exact beat grid (skip multi-frame cel generation first) | Flat 2D camera blocking only (skip heavy TPS/optical flow until pacing is approved) | Exact cut timestamps, rough transition markers, synced audio + lyrics | Draft chapter labels & beat markers for user sign-off |

### Motion Method Selection Rule (防止重影与僵硬的核心判断)

- **Subtle displacement (< 5% frame width: blinks, eye shifts, mouth smiles, fingers closing)**: Use **bidirectional Farneback dense optical flow** (`cv2.calcOpticalFlowFarneback`) to synthesize smooth 25%/50%/75% intermediate cels.
- **Large displacement (> 5% frame width: wide cloak billows, running strides, weapon swings, rapid turnarounds)**: Never crossfade or blindly warp with optical flow (causes double-ghosting). Instead, align the character's head/face via **local upper-head template matching** (`cv2.matchTemplate`) and switch with a **crisp 1-frame traditional limited-animation cel snap** (optionally paired with a 1-frame motion smear or 20% action afterimage trail).
- **Deterministic vs. Generative Video (I2V / 3D Proxy)**: Prefer deterministic code animation + pixel-locked generated keyframes whenever strict linework stability and local programmatic splicing are required. Use 3D proxy rigs (Blender) or Image-to-Video models only when a shot requires complex 3D camera orbits or continuous full-body choreography AND the environment supports exporting/splicing the generated clip locally.

## Core Technology Catalog (核心技术库)

### 1. Art Direction & Layer Separation

- **Canon Cross-Verification**: Always verify character outfits, hairstyles, props, and episode-specific framing via search and reference screenshots before generating base art.
- **Pixel-Locked Differential Keyframes**: Lock approved base art as the visual reference and edit ONLY the targeted acting region (eyes, hands, cloak, impact sparks) so line weight, proportions, and background never drift.
- **True FG/BG Alpha Matting + Occlusion Inpainting**: Extract a 4-channel `fg_bgra` foreground cutout (ink + spot colors) and reconstruct a clean `bg_clean` layer via `cv2.inpaint(..., INPAINT_TELEA)` (or SAM when installed). Apply camera motion at `0.76x` parallax to `bg_clean` and `1.00x` parallax to `fg_bgra`.

### 2. Deterministic 2D Animation & Secondary Physics

- **Thin-Plate Spline (TPS) Non-Rigid Mesh Deformation**: Pre-solve exact `scipy.interpolate.RBFInterpolator(..., kernel='thin_plate_spline')` basis weights on a control grid (ground anchors pinned at zero displacement; torso/head breathing; outer hair/cloak/sleeve nodes flexible). Cache fixed-point `cv2.convertMaps(..., cv2.CV_16SC2)` maps for fast rendering.
- **2D Verlet Spring-Damper Physics**: Drive outer hair, cloak, and sleeve control nodes with a damped harmonic Verlet integrator forced by the audio's real-time STFT spectral flux and low-band kick envelope, quantized to 12fps (1s2) for authentic 2D anime cadence.
- **8fps Hand-Drawn Pencil Boil**: Cycle 4 subtle low-amplitude displacement noise fields at 8fps (1s3) exclusively on `fg_bgra` so ink lines feel genuinely hand-drawn without warping the paper background.
- **Action Afterimage Trails (动作残影)**: On high-speed combat or gallop cuts, blend 15%-20% of the previous frame buffer to convey velocity without muddying linework.

### 3. Audio Analysis & Beat Synchronization

- **Multi-Band Kick & Spectral Flux Extraction**: Decode master audio via `ffmpeg` to 16kHz mono float32; apply a 45-160Hz Butterworth bandpass filter (`scipy.signal.sosfiltfilt`) for kick-drum impact envelopes, and compute positive half-wave STFT spectral flux for vocal/snare/wind energy.

## Pro-Grade Editing & Directing Techniques (剪辑与演出技法)

- **Transitions**:
  - **Match Cut (匹配剪辑)**: Align silhouette, gaze direction, or hand position across consecutive cuts so emotional transitions feel seamless.
  - **Whip Pan (甩镜转场)**: Slide outgoing/incoming frames across 0.18-0.22s with directional horizontal blur `(35, 1)` on upbeat drum fills.
  - **Diagonal Ink-Slash Wipe (对角线墨斩)**: Sweep an angled ink-and-paper dividing edge across 0.24-0.28s to punctuate chapter shifts or action clashes.
  - **Horizontal Shutter Wipe (快门条转场)**: Brief 0.6s translucent dark shutter ribbon carrying chapter title and subtitle over live motion (never halt the video with static black pause cards).
  - **Impact Flash & Chromatic Shock**: Exponentially decaying white flash (`(1-u)^2`) on chorus drops; 2-6px red/blue horizontal channel shift on heavy impacts.
- **Camera Language**:
  - **Cubic Bézier Speed-Ramp**: Use ease-out/ease-in curves (e.g., `0.56*(1-(1-u)^4) + 0.44*u`) instead of linear pan/zoom so every shot has natural camera inertia and settling weight.
  - **Shot-Scale Rhythm**: Alternate Wide Establishing -> Medium Two-Shot -> Over-the-Shoulder (OTS) -> Extreme Close-Up (ECU) -> Bird's-Eye Isolation to prevent visual fatigue.
  - **12 Principles of Animation**: Apply anticipation before impacts/hand-clasps, follow-through on cloaks/hair via Verlet lag, and held stillness on emotional peaks.
- **Story-Integrated Typography**:
  - **Bottom Synced Bilingual Lyrics**: Semi-transparent cinema bar with subtle fade-in/out (0.16s) rendered via ROI-only compositing.
  - **Left Vertical Light-Novel Quotes**: Traditional vertical Japanese/Chinese typography sliding in gently during narrative beats.
  - **Negative-Space Watermarks**: Low-opacity drifting English thematic titles anchored in empty canvas space.

## Execution Workflow

1. **Requirement Intake & Tech Routing**: Map the user's prompt, song, and style preferences through the Adaptive Technique-Selection Matrix above and lock the storyboard + tech stack.
2. **Canon Verification & Audio Analysis**: Verify all character outfits/props via search and reference images; extract BPM, kick envelope, spectral flux, and synced lyrics.
3. **Keyframe & Differential Cel Production**: Generate base keyframes, inspect every single image visually (fix any canon/anatomy/border issues immediately; apply 6% margin crop on edge hairlines), then generate pixel-locked differential acting frames for all core beats.
4. **Layered Rendering & Mastering**: Run true FG/BG Alpha Matting + `cv2.inpaint`, build optical-flow caches (and head-aligned cel snaps for wide sweeps), render all frames with ROI-only overlay compositing into H.264/AAC MP4 via `ffmpeg`.
5. **Mandatory Anti-PPT & Bitstream Verification**:
   - Export and visually inspect `anti_ppt_qc.png`: 4-panel layer separation proof (`Original | Alpha Matte | cv2.inpaint Clean BG | Cutout on Test BG`) + raw character acting sequences with **camera motion OFF and particles/lighting OFF**.
   - Export and visually inspect `final_audit.png`: 12 keyframes across the full timeline verifying framing, subtitles, and zero ghosting.
   - Run full bitstream decode verification and deliver ONLY on zero errors:

```bash
ffmpeg -v error -i output.mp4 -f null -
ffprobe -v error -show_entries format=duration,size,bit_rate -show_entries stream=codec_name,width,height,r_frame_rate -of default=noprint_wrappers=1 output.mp4
```

## Gotchas

- **Concurrent FFmpeg writes corrupt MP4s**: If a render times out, check for stray `ffmpeg` processes and delete the partial MP4 before re-rendering to the same path.
- **Centroid alignment fails on asymmetric cloaks/weapons**: Always align large-sweep keyframe pairs via local upper-head `cv2.matchTemplate`, never whole-image ink centroids.
- **Full-frame float32 overlay blending is slow**: Restrict lyric, watermark, and side-quote alpha compositing strictly to their active pixel ROIs and use `CV_16SC2` fixed-point TPS remapping to cut render time by 3x-4x.
- **Honest capability reporting**: When tools like Blender, SAM, or PyTorch are absent in the environment, substitute deterministic OpenCV/SciPy equivalents and state the boundary transparently.
