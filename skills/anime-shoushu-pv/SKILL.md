---
name: anime-shoushu-pv
description: End-to-end autonomous production of high-craft 2D anime hand-drawn music videos (手书 / PV / 有限动画 MV) with canon verification, pixel-locked multi-frame character acting, true foreground/background Alpha Matting + inpainting 2.5D parallax, TPS + Verlet secondary physics, optical-flow in-betweens, and strict Anti-PPT quality control. Use whenever the user asks to make a 二次元手书, anime hand-drawn PV, fan MV, limited-animation music video, or requests anti-slideshow 2D animation synced to audio.
---
# anime-shoushu-pv

Autonomously direct, illustrate, animate, edit, verify, and master high-craft 2D anime hand-drawn PVs (二次元手书) synced to music, using a deterministic hybrid pipeline that eliminates cheap AI-slideshow artifacts.

## When to Use

- The user asks to create a Bilibili/Douyin-style 二次元手书, anime fan PV, or limited-animation MV synced to a song or audio track.
- The user wants real 2D character acting (blinks, smiles, hand clasps, combat impacts, cloak/hair physics) rather than static image pan/zoom slideshows.
- The user emphasizes strict canon accuracy for character outfits, props, and story beats, plus frame-by-frame visual QC.

## Steps

### 1. Canon Research & Director Blueprint

1. Verify every character's exact outfit, hair silhouette, signature props, and key story moments via web search and official reference screenshots before generating any artwork. Never rely on memory for ceremonial uniforms, specific episode scenes, or non-standard outfits.
2. Analyze the master audio track (duration, BPM, kick/snare onsets, spectral flux energy curve, and full synced lyrics) using `ffmpeg` + `scipy.signal` (bandpass kick envelope + STFT spectral flux).
3. Design a complete beat-synced storyboard and color script:
   - Lock one cohesive 2D hand-drawn visual style (for example, minimalist monochrome black-ink linework on warm off-white paper `#F6F4EF` with 2-3 flat spot colors).
   - Assign every cut a clear narrative purpose, shot scale, camera curve, and acting cadence (12fps 1s2 for action, 8fps 1s3 for quiet emotional beats).
   - Avoid mid-song static black-screen title cards that break momentum; use story-integrated kinetic text overlays (diagonal ink-slash ribbons, horizontal shutters, negative-space watermarks, vertical novel quotes, and synced bottom lyrics).

### 2. Pixel-Locked Keyframe & Differential Cel Generation

1. Generate base keyframes first with strict style constraints: no AI glossy gradients, no borders, no embedded text, consistent character proportions and ink weight.
2. Visually inspect every generated image before proceeding. Immediately regenerate or edit any frame with wrong outfits, stiff AI expressions, anatomy errors, or border hairlines (apply a 6% margin crop if an edge registration line appears).
3. For every core emotional or action shot, generate pixel-locked differential keyframes conditioned on the approved base image, instructing ONLY the targeted acting change (e.g., open eyes -> half-closed -> mid-blink, hand reaching -> hand clasping, calm stance -> impact recoil sparks, cloak sweeping left/right). Lock approved keyframes and never regenerate whole shots unnecessarily.

### 3. True Foreground/Background Layering & Zero-Ghosting Motion

1. Separate every artwork into a 4-channel foreground cutout (`fg_bgra`: ink strokes + spot colors via smooth distance-from-paper Alpha Matting) and a clean reconstructed background (`bg_clean` via `cv2.inpaint(..., INPAINT_TELEA)` occlusion fill).
2. Synthesize in-between cels intelligently based on motion magnitude:
   - Use bidirectional Farneback dense optical flow (`cv2.calcOpticalFlowFarneback`) for subtle micro-expressions, blinks, hand clasps, and small limb shifts.
   - For large pose/cloak sweeps where optical flow would ghost, align faces/heads using local upper-head template matching (`cv2.matchTemplate`) and switch with a crisp 1-frame traditional limited-animation cel snap instead of crossfading or warping.
3. Render true 2.5D multi-plane parallax on every frame:
   - Move `bg_clean` at `0.76x` camera parallax (rock-solid, no mesh warp).
   - Move `fg_bgra` at `1.00x` camera parallax and apply Thin-Plate Spline (`scipy.interpolate.RBFInterpolator(..., kernel='thin_plate_spline')`) + 2D Verlet spring-damper physics (driven by audio spectral flux, with ground anchors pinned) + 8fps pencil boil exclusively to `fg_bgra`.
   - Composite `fg_bgra` over `bg_clean` using fast integer alpha blending, and apply ROI-only overlay compositing for lyrics/quotes to keep full-song rendering fast.

### 4. Mandatory Anti-PPT & Bitstream Verification

1. Export and visually inspect an Anti-PPT QC sheet (`anti_ppt_qc.png`) showing:
   - A 4-panel layer separation proof (`Original | Alpha Matte | cv2.inpaint Clean BG | Cutout on Test BG`).
   - Raw character acting mid-frames and differential pairs with camera motion OFF and particles/lighting OFF.
2. Export and visually inspect a 12-frame final render audit sheet (`final_audit.png`) across all story arcs to verify subtitle legibility, framing, and zero ghosting.
3. Run a full bitstream decode verification before delivery:

```bash
ffmpeg -v error -i output.mp4 -f null -
ffprobe -v error -show_entries format=duration,size,bit_rate -show_entries stream=codec_name,width,height,r_frame_rate -of default=noprint_wrappers=1 output.mp4
```

Only deliver the MP4 when `ffmpeg -v error -i output.mp4 -f null -` produces zero errors. If any visual defect, ghosting, or bitstream error is found, fix the root cause and re-render.

## Gotchas

- **Concurrent FFmpeg writes corrupt MP4s**: If a previous render timed out, always check for stray processes and delete the old MP4 before re-rendering to the same path.
- **Centroid alignment fails on asymmetric cloaks/weapons**: Never align character pairs by whole-image ink centroid when a cloak or cape sweeps to one side; always align via local upper-head `cv2.matchTemplate`.
- **Full-frame float32 overlay blending is slow**: Compositing 1280x720 float32 arrays for lyrics and side quotes on every frame triples render time. Restrict overlay blending to their active pixel ROIs (bottom lyric bar, left quote strip) and use `cv2.convertMaps(..., cv2.CV_16SC2)` for fixed-point TPS remapping.
- **Honest capability reporting**: If specialized tools like Blender, SAM, or PyTorch are unavailable in the sandbox, use OpenCV/SciPy deterministic equivalents and state the exact technical boundary honestly.
