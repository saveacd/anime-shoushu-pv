# Japanese Anime Satsuei (撮影処理) & Deterministic Rendering Reference

In Japanese commercial anime, **Satsuei (撮影処理)** is not about piling on flashy VFX. Its purpose is *"putting characters and backgrounds created separately into the same light and air."*

## 1. Core Japanese Anime Satsuei Recipes (日系动画摄影处理技法)

### T-Light / Backlight Halation (透過光 / T光)
- Extract bright background/sky/magic zones (`lum > threshold`), apply a wide Gaussian blur, and blend additively (`Screen` or weighted `Add` at 8%-22%) **over** the foreground character's edge matte so bright light softly bleeds across hair tips and shoulders.

### Color Trace / Tinted Linework (色トレス)
- Pure black `#000000` lines everywhere make characters look pasted onto bright or colored scenes. Near warm sunsets, magic glows, or snowfields, subtly shift foreground dark-line pixels toward deep sepia, violet, or slate-blue (10%-25% tint) so the character breathes inside the environment's color temperature.

### Para Atmospheric Gradients & Aerial Perspective (グラデ掛け / 空気遠近法)
- Apply soft directional gradient washes across layers: slightly cooler/lower-contrast haze on distant background planes, subtle warm highlight wash on upper foregrounds, and grounded ambient shadow at the bottom edge.

### Highlight Diffusion & Organic Grain (ディフュージョン)
- Create a bright-pass blurred copy of the composited frame and blend via `Screen` / `Soft Light` at 8%-15%, then add subtle fine paper or film grain (`sigma ~ 1.8-2.4`). This lifts harsh digital blacks and unifies hand-drawn ink with composited lighting.

### Decoupled Linework & Fill Layers (線画・塗り分離)
- When authoring flat-cel or graphic Vocaloid styles, separating crisp un-antialiased linework from flat color fills (followed by a post-composite edge smoother) allows instant global palette shifts (flashbacks, crimson tension, monochrome accents) without redrawing frames.

### Radial Blur & Slatted Wave Flicker (ラジアルブラー / すだれ引き透過光・波チラ)
- **Radial Blur**: Mask the character's face/focal center and apply subtle outward radial blur on impact or realization beats to lock viewer attention.
- **Wave Flicker (波チラ)**: Modulate gentle diagonal light bands with a low-frequency sine wave to evoke sunlit water reflections or light filtering through leaves.

## 2. Onomatopoeia-Driven Easing Curves (拟声词缓急数学公式)

Replace robotic linear interpolation with physical sound-feel curves (`u` in `[0, 1]`):

- **Snap ("シュッ" / 利落切入)**: `u_e = 0.56 * (1.0 - (1.0 - u) ** 4.0) + 0.44 * u` (fast entry, smooth settle).
- **Float ("ふわっ" / 轻盈漂浮)**: `u_e = 0.5 - 0.5 * np.cos(np.pi * u)` (weightless memory/snow drift).
- **Impact + Overshoot ("ドンッ" / 重击回弹)**: Add `0.028 * ((1.0 - dt / 0.22) ** 3)` scale punch on cut entry + `0.024 * (kick_env ** 1.4)` on heavy beats.
- **Dead-Stop ("ピタッ" / 骤停留白)**: Freeze velocity to `0` on musical drop-outs for maximum contrast.

## 3. True 2.5D Layering, TPS + Verlet & Zero-Ghosting Engineering

1. **Foreground/Background Separation**:
   - Compute per-image smooth foreground alpha matte `alpha_f` (for monochrome/paper styles: Euclidean color distance from median paper border; for full-color styles: edge/saliency/SAM mask).
   - Reconstruct occlusion-filled `bg_clean` via `cv2.inpaint(im_half, mask_dilated, 5, cv2.INPAINT_TELEA)` upscaled cleanly.
   - Render `bg_clean` at `0.76x` camera parallax (rock-solid, NO mesh warp) and `fg_bgra` at `1.00x` camera parallax with TPS + Verlet + 8fps pencil boil applied **exclusively to `fg_bgra`**.
2. **TPS + Verlet Secondary Physics**:
   - Pre-solve `scipy.interpolate.RBFInterpolator(CTRL_PTS, unit, kernel='thin_plate_spline', smoothing=0.002)` once at startup (ground anchors pinned at `0`; torso/head breathing; outer hair/cloak/sleeve tips driven by damped 2D Verlet integration forced by STFT spectral flux + bandpass kick envelope).
   - Quantize Verlet updates to 12fps (1s2) and cycle 4 subtle pencil-boil maps at 8fps (1s3).
3. **Zero-Ghosting Motion Routing**:
   - For subtle micro-expressions (`< 5%` frame width): synthesize quantized 25%/50%/75% intermediate cels via bidirectional `cv2.calcOpticalFlowFarneback` on `fg_bgra`.
   - For wide cloth/pose sweeps (`> 5%` frame width): align head regions via local upper-head `cv2.matchTemplate(gm, tpl, cv2.TM_CCOEFF_NORMED)` and switch with a crisp 1-frame cel snap.
4. **High-Speed Rendering Optimization**:
   - Cache fixed-point remap tables with `cv2.convertMaps(grid_x + dx, grid_y + dy, cv2.CV_16SC2)` keyed by `(f_q, step8 % 4, tps_amp)`.
   - Use fast `uint16` alpha compositing `((bg * (255 - a) + fg * a + 127) >> 8)` instead of full-frame `float32` allocations.
   - Restrict lyric bar, vertical quote, and watermark alpha compositing strictly to their active pixel ROIs (3x-4x faster full-song renders).

## 4. Surgical Single-Character Replacement & Transparent Paper-Halo Titles

### Surgical Single-Character Replacement (局部高精度无痕换人法)
When the user approves most characters in a multi-character frame and requests redrawing **only one character** (or when prior references are on disk rather than attached):
1. Generate ONLY the target character in the matching screen region on completely blank warm paper (`#F6F4EF`), matching the base image's exact pencil weight and scale.
2. **Paper White-Point Normalization**: Sample median clean paper BGR from both base (`p_base`) and new character (`p_new`), and scale `new_f = clip(new * (p_base / p_new), 0, 255)`.
3. **Solid Interior + Crisp Outer-Stroke Matte**:
   - Compute Euclidean distance `dist` from `p_base` strictly inside the target half (zero out unused half/corners so paper grain never bleeds).
   - Close outer ink contours (`cv2.morphologyEx(..., cv2.MORPH_CLOSE)` + seal bottom edge) and run `cv2.floodFill` from outer corners to build a solid opaque `interior` body mask (prevents background characters from showing through hair/armor).
   - Combine `alpha = np.maximum(blur(interior), clip((dist - 22.0) / 22.0, 0, 1))` so fine outer strokes (ahoge, wispy hair) survive with zero paper-patch noise.
4. **Tight Contour Erasure & Composite**: Erase ONLY the old character on the base image using a tight polygon following adjacent characters' exact collar/shoulder boundaries (soft feathered with subtle paper grain), warp the replacement into position, blend, and **always inspect via `view_file`** before rendering.

### Minimalist Transparent Paper-Halo Title Overlay
- Instead of opaque title rectangles, draw a soft vertical paper-tone alpha gradient (`a = int(145 * max(0, 1 - (|dy|/68)^1.6))` in `#F6F4EF`) behind wide-tracked editorial typography (`GARDEN OF AVALON` / main title / 1px accent hairline / `Song  /  Presented by <creator>`), returning only the tight active ROI for zero-edge floating legibility.
