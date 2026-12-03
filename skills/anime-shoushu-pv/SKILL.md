---
name: anime-shoushu-pv
description: Director-level autonomous production of high-craft 2D anime hand-drawn music videos (手书 / 手描きMAD / 有限动画 PV / 歌词PV) with anti-cookie-cutter creative routing, anti-AI-slop mechanical-pencil precision, canon-verified character identity & unillustrated-character restraint, veteran anime director storyboarding & pacing craft, 2D animator timing (Tame & Tsume, Impact Frames, Harmony cels, Silhouette test), Japanese anime Satsuei (撮影処理) compositing, surgical single-character replacement, minimalist transparent Japanese PV typography, true FG/BG 2.5D parallax, TPS + Verlet physics, zero-ghosting motion routing, and strict Anti-PPT QC. Use whenever the user asks to make a 二次元手书, anime hand-drawn PV, fan MV, Vocaloid lyric PV, or high-craft 2D animation synced to audio.
---
# anime-shoushu-pv

A director-level creative and technical skill for producing high-craft 2D anime hand-drawn PVs (二次元手书 / 手描きMAD / 有限动画 MV). This is NOT a rigid assembly-line template. Every project starts from the song's emotional architecture and the user's exact brief, dynamically combining veteran anime storyboarding, 2D animator timing, Japanese anime compositing ("Satsuei" / 撮影処理), and deterministic or hybrid rendering engines.

## Bundled Craft Playbooks (Load On Demand)

Read the relevant reference file at each production stage:

- `references/director-storyboarding-pacing.md` - Storyboard architecture, Pre-Chorus Pullback (サビ前の引き), Eye-Line Gaze Continuity (視線誘導), Visual Motifs & Bookending (首尾呼应), Color Script, Canon/Group Staging, and Minimalist Japanese Editorial Typography.
- `references/animator-acting-craft.md` - Veteran 2D animator trade secrets: Tame & Tsume (タメとツメ), Kerenmi (外連味), Impact Frames, Harmony Still Cels, Micro-Acting Economy, Silhouette Readability Test, and Anti-AI-Slop Hand-Drawn Audit (Style vs. Identity separation).
- `references/satsuei-compositing-and-code.md` - Japanese anime Satsuei (撮影処理) recipes (T-Light, Color Trace, Para gradients, Diffusion, Radial Blur, Wave Flicker), Onomatopoeia Easing math, true 2.5D FG/BG Alpha Matting + inpaint, TPS + Verlet physics, Surgical Single-Character Replacement, and ROI render optimization.

## Core Philosophy: Anti-Assembly-Line & Anti-AI-Slop Craft (反流水线与去AI味原则)

- **Never default to a fixed look**: Do not force monochrome spot-color, one fixed subtitle bar, or the same transitions onto every project. Derive palette, ink texture, aspect ratio (`16:9` Bilibili master vs. `9:16` Douyin/Shorts vertical re-layout), typography, and pacing directly from the user's request and the song's soul.
- **Zero AI-slop tolerance (严禁廉价AI味)**: When the user requests hand-drawn / manga pencil craft, lock to clean flat warm off-white paper (`#F6F4EF`), ultra-refined 0.3mm mechanical-pencil & fine G-pen linework, mature theatrical head-to-body proportions (7-7.5 heads), delicate 3D graphite volume shading, and strictly restrained spot-color whispers. Ban plastic AI digital coloring, airbrushed skies/glowing fog, childish big-head proportions, tilted sketchbook borders, genga peg-holes/numbers, and rough shonen speedlines on solemn scenes.
- **Divide hand-drawn acting vs. compositing (作画与摄影的分工)**: Reserve multi-frame cel generation for organic human performance (blinks, micro-expressions, hand clasps, turns, hair/cloth arcs, water/fire). Delegate rigid motion, 2.5D depth parallax, lighting integration, and speed-ramps to deterministic code compositing.
- **Tame & Tsume beats uniform smoothness**: Smooth continuous motion looks like CG/AI interpolation. Real 2D anime weight comes from holding tension on anticipation (タメ), snapping fast through the arc, and compressing frames into the settle (ツメ).
- **Minimalist Japanese PV typography**: Never slap opaque black boxes, cringey slogan banners, or loud mid-song chapter wipes onto emotional hand-drawn PVs. Float wide-tracked transparent editorial typography directly over the artwork with only a whisper-soft paper halo (supporting clean creator credits like `Presented by <name>`).
- **Honest capability boundaries**: If specialized tools (Blender, SAM, PyTorch, or locally exportable I2V) are absent in the runtime, substitute deterministic equivalents (OpenCV/SciPy or Canvas2D/WebGL2) and state the technical boundary transparently.

## Stage 1: Creative Intake & Adaptive Routing (需求诊断与技术组合逻辑)

Parse the user's brief across 5 axes before making any asset or code: **1. Narrative & Genre**, **2. Art Style & Aspect Ratio**, **3. Musical Structure & BPM**, **4. Acting vs. Typography Ratio**, and **5. Deliverable Scope**. Combine modules from the routing matrix below per scene:

| User Request / PV Archetype | Primary Engine | Art & Layering | Motion & Timing Craft | Signature Editing & Satsuei Recipe |
| :--- | :--- | :--- | :--- | :--- |
| **Narrative / Emotional Character PV (剧情向/双向救赎/催泪)** | Python (`OpenCV` + `SciPy` + `PIL` + `FFmpeg`) | Canon-verified base art + pixel-locked micro-expression cels + true FG/BG Alpha Matting & `cv2.inpaint` | 8fps (1s3) quiet holds + bidirectional Farneback optical flow on blinks/tears/hands + gentle 2.5D parallax (`0.76x` BG / `1.00x` FG) + soft TPS/Verlet breathing | Pre-Chorus Pullback, Eye-Line continuity, T-Light backlight halation, soft Diffusion, Para atmospheric tinting, Harmony Still Cel at emotional peak |
| **High-BPM Action / Battle / Sakuga (高燃/打斗/作画向)** | Python (`OpenCV` + `SciPy` + `FFmpeg`) or hybrid Blender toon-3D proxy | 4-6 key-pose action cels per climax + separated foreground/effect planes | 12fps (1s2) / 24fps (1s1) Tame-Tsume spacing + `cv2.matchTemplate` head-aligned 1-frame cel snaps (zero ghosting) + Obake smears + 1-2 frame B&W Impact Frames + 20% afterimage trails | Kick-locked hard cuts, Whip Pans, Diagonal Ink-Slash Wipes, Radial Blur gaze-pull, RGB chromatic impact shock, spectral-flux Verlet wind/sparks |
| **Vocaloid / Kinetic-Typography Lyric PV (V家手书/文字PV)** | HTML5 Canvas2D / WebGL2 + Playwright + `FFmpeg` (or `PIL` + `OpenCV`) | Stylized flat-color or limited-palette illustrations + decoupled linework/fill layers for instant palette swaps | Crisp beat-locked graphic motion, JIZURA (字面) kinetic lyric choreography, 1s2/1s3 pose snaps | Dead-stop hard cuts, graphic shape masks, negative-space typography, color-inversion accent frames, rhythmic camera punches |
| **Psychological / Horror / Loop (黑深残/悬疑/轮回)** | Python (`OpenCV` + `SciPy` + `FFmpeg`) | High-contrast ink + pixel-locked shock/pupil-dilation differential pairs | Erratic 1s3 -> 1s1 stutter cadence + amplified 8fps hand-drawn pencil boil | Dutch tilts, sudden zoom punches, 1-frame negative color inversion on bass peaks, strobe single-character stamps, scratchy ink-line bursts |
| **Minimalist Pencil / Ink + Spot-Color (精致铅笔点彩手书)** | Python (`OpenCV` + `SciPy` + `PIL` + `FFmpeg`) | 0.3mm mechanical-pencil art on `#F6F4EF` paper + warm-paper Alpha Matting + `cv2.inpaint(INPAINT_TELEA)` + restrained spot-color whispers | Mixed 8fps/12fps cadence + foreground-only 8fps pencil boil + Verlet hair/cloak physics | Negative-space framing, OTS depth, transparent editorial typography, silent visual echoes, zero AI gloss/gradients or heavy chapter banners |
| **Full-Color Cinematic / Light-Novel MV (全彩厚涂/剧场版)** | Python (`OpenCV` + `SciPy`) + optional SAM / depth map | Edge/depth-guided foreground separation + multi-plane BG/MG/FG depth stack | Restrained optical flow on facial beats + smooth Bézier camera pushes + subtle Verlet foliage/hair | Color Trace (tinted linework), Para gradient shading, rack-focus BG blur, volumetric light shafts, film grain & subtle vignette |
| **Fast Animatic / Storyboard Preview (动态分镜预演)** | Lightweight Python + `FFmpeg` | 1-2 rough keyframes per cut on exact beat grid | Flat camera blocking + beat markers (defer heavy multi-frame cel generation until user approves pacing) | Exact timestamps, rough transition cues, synced master audio + lyric timing verification |

### Motion Method Decision Rule (防止重影与僵硬)

- **Subtle local acting (< 5% frame width: blinks, eye darts, smiles, tears, fingers clasping)**: Use **bidirectional Farneback dense optical flow** (`cv2.calcOpticalFlowFarneback`) for quantized 25%/50%/75% intermediate cels.
- **Wide pose or cloth sweeps (> 5% frame width: billowing cloaks, running strides, weapon clashes, rapid turns)**: Never crossfade or blindly warp with optical flow (causes double-ghosting). Align the head via **local upper-head `cv2.matchTemplate`** and switch with a **crisp 1-frame limited-animation cel snap**, optionally reinforced by a 1-frame Obake smear, Impact Frame, or 15%-20% afterimage trail.
- **3D Proxy / I2V Escape Hatch**: Use Blender toon-3D proxies or Image-to-Video ONLY when a shot requires continuous 3D camera orbits or full-body choreography AND the runtime can export and splice the clip locally without breaking character/linework consistency.

## Execution Workflow

1. **Creative Diagnosis & Storyboarding**: Read `references/director-storyboarding-pacing.md`. Read uploaded novels/scripts in full, map the song's energy curve, Pre-Chorus Pullbacks, Visual Motifs, Eye-Line flow, Color Script, and minimalist typography plan.
2. **Canon Verification & Audio Blueprint**: Verify every character's exact outfit, hair silhouette, props, and lore boundaries (e.g., never misclassify alternate forms or invent faces for characters lacking official sprites). Extract BPM, 45-160Hz kick envelope, and STFT spectral flux via `ffmpeg` + `scipy.signal`.
3. **Keyframe, Pre-Render Visual Audit & Differential Cel Acting**: Read `references/animator-acting-craft.md`. Generate base keyframes, **inspect every single generated image via `view_file` before scripting** (reject AI gloss, distorted faces, style-reference identity bleed, or cluttered backgrounds immediately; use surgical single-character replacement when fixing only one figure in an approved group shot), then generate pixel-locked differential cels with offset micro-acting timing.
4. **Satsuei Compositing & Layered Rendering**: Read `references/satsuei-compositing-and-code.md`. Run true FG/BG Alpha Matting + `cv2.inpaint`, apply TPS + Verlet physics exclusively to `fg_bgra`, layer Satsuei lighting with onomatopoeia easing, and encode H.264/AAC MP4 via `ffmpeg`.
5. **Mandatory Anti-PPT & Bitstream Verification**:
   - Export and visually inspect `anti_ppt_qc.png`: 4-panel layer separation proof (`Original | Alpha Matte | cv2.inpaint Clean BG | Cutout on Test BG`) + raw character acting sequences rendered with **camera motion OFF and particles/lighting OFF**.
   - Export and visually inspect `final_audit.png` (and targeted timestamps for any user-requested polish cuts): 12 rendered frames spanning the full song verifying canon accuracy, facial sharpness, typography legibility, and zero ghosting.
   - Run full bitstream decode verification and deliver ONLY on zero errors:

```bash
ffmpeg -v error -i output.mp4 -f null -
ffprobe -v error -show_entries format=duration,size,bit_rate -show_entries stream=codec_name,width,height,r_frame_rate -of default=noprint_wrappers=1 output.mp4
```

## Gotchas

- **Style-reference identity bleed**: When passing a user's hand-drawn sketch as a precision benchmark in `image_references`, explicitly state it is for **linework/shading precision ONLY**—never let the reference character's face, eyes, hair, or crown bleed onto a different character or younger era.
- **Regenerating approved group shots ruins good faces**: When the user asks to fix ONLY one character in a multi-character frame, never regenerate the whole group; use the Surgical Single-Character Replacement recipe in `references/satsuei-compositing-and-code.md`.
- **Clunky mid-song banners break emotional immersion**: Do not inject opaque chapter bars or diagonal slash text ribbons in narrative/emotional PVs unless explicitly requested; use clean cuts, fades, and subtle background watermarks instead.
- **Concurrent FFmpeg writes corrupt MP4s**: If a render times out, check for stray `ffmpeg` processes and delete any partial output file before re-rendering to the same path.
- **Centroid alignment fails on asymmetric cloaks/weapons**: Always align wide-sweep keyframe pairs via local upper-head `cv2.matchTemplate`, never whole-image ink centroids.
- **Over-processing buries linework**: Keep Diffusion, T-Light, and vignette subtle (8%-18%). Satsuei exists to unify light and air, never to smear hand-drawn craft.
