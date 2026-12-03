# Veteran 2D Animator Acting & Timing Playbook

What separates authentic Japanese 2D limited animation from stiff AI slideshows is NOT high frame rate (24fps smooth motion often looks like soulless CG). It is **timing, spacing, silhouette clarity, and offset micro-acting**.

## 1. Tame & Tsume (タメとツメ - 蓄力与挤压节奏)

- **Tame (タメ / Anticipation Hold)**: Hold extra frames on the wind-up or emotional hesitation BEFORE an action fires (e.g., drawing back a sword, inhaling before speaking, fingers hovering millimeters apart before clasping). Holding builds perceived weight and anticipation.
- **Fast Arc (Middle Gap)**: Spend the fewest frames (often just 1-2 frames, or a single smear frame) crossing the middle of the motion arc so the eye feels snap and velocity.
- **Tsume (ツメ / Settling Compression)**: Cluster 2-3 tight, subtle frames as the pose lands and settles (hair/cloak still drifting 2-3 frames after the torso stops).
- **Kerenmi (外連味 / Stylized Exaggeration)**: On heroic or dramatic peaks, slightly push perspective foreshortening, cape sweep, or eye highlight scale beyond strict photorealism so the frame reads as unmistakably anime.

## 2. Impact Frames & Light Effects (インパクトフレーム与光效作画)

- **1-2 Frame Impact Flash**: At the exact frame of weapon contact, explosion, or emotional revelation, insert 1-2 frames of ultra-high-contrast black-and-white ink silhouette (or brief negative inversion) with radial impact streaks. The human eye perceives immense force from a 40-80ms contrast spike.
- **Layered Light Animation**: Combine a rotating 4-point star glint (rotating ~45 degrees across expansion/contraction), an expanding ring burst, and sharp radial light lines, holding 3-4 frames near peak brightness for crisp readability.
- **Obake / Smear Frames (オバケ / 残像帧)**: During rapid swings or turns, draw elongated multi-edge ink streaks or blend a 15%-20% trailing afterimage buffer instead of blurry crossfades.

## 3. Harmony Still Cels (ハーモニー処理 / 止め絵演出)

- Pioneered in classic anime directing (e.g., Osamu Dezaki): Right at the peak of an emotional or dramatic sequence, snap from moving limited animation into a **single ultra-detailed, painterly textured still frame** (heavier crosshatching, paper/canvas grain, dramatic rim light) held for 1.5-3.0 seconds with zero or near-zero camera motion. Contrast makes a single masterpiece drawing hit harder than 60 mediocre frames.

## 4. Micro-Acting Economy (用极少帧数演出“活人感”)

Solo hand-drawn PV creators achieve rich acting with 3-5 pixel-locked differential frames by **offsetting body parts in time**:

- **Natural Blink Timing**: Close fast (1-2 frames, ~60-80ms), hold closed briefly (1-2 frames), open slightly slower (2-3 frames). Never blink symmetrically like a robot.
- **Gaze Leads Head (视线先行)**: Eyes dart toward the target 2-4 frames BEFORE the head or shoulders begin turning.
- **Secondary Follow-Through (追従 / 延迟跟随)**: Hair strands, ribbons, sleeves, and cloaks start moving 2 frames AFTER the torso moves and settle 3-4 frames AFTER the torso stops (modeled deterministically via damped Verlet lag).
- **Breath & Emotion**: A subtle 2-3px chest/shoulder rise followed by a slow exhale communicates sadness, relief, or resolve far more believably than exaggerated mouth flaps.

## 5. Silhouette Readability Test (剪影可读性检验)

- Before finalizing any keyframe composition, mentally (or programmatically via Alpha Matte) view the character as a solid black silhouette.
- Can you immediately tell what the character is doing, where they are facing, and what they feel from the silhouette alone? If limbs merge into the torso or two characters blur into one unreadable blob, re-stage the pose with clearer negative space between arms, head, and props.

## 6. Mixed Limited-Animation Cadence (一拍一 / 一拍二 / 一拍三)

- **1s3 (8fps / 3コマ打ち)**: Default for quiet dialogue, breathing holds, atmospheric drifts, and pencil boil. Gives unmistakable hand-drawn anime texture.
- **1s2 (12fps / 2コマ打ち)**: Standard for running, cape billows, blizzard/sakuga bursts, and rhythmic musical acting.
- **1s1 (24fps / 1コマ打ち)**: Reserved strictly for explosive impacts, whip pans, strobe horror shocks, and rapid camera speed-ramps.

## 7. Anti-AI-Slop Hand-Drawn Audit & Style-vs-Identity Separation (去AI味质检与风格/角色隔离)

- **0.3mm Mechanical-Pencil Craft Standard**: When targeting pure hand-drawn manga/pencil style, enforce clean flat warm off-white paper (`#F6F4EF`), delicate 0.3mm graphite linework with subtle 3D volume crosshatching, crisp individual hair strands, mature theatrical head-to-body proportions (7-7.5 heads), and strictly restrained spot-color whispers (e.g., faint emerald iris or pale gold blade). Reject plastic AI digital coloring, glowing fog, tilted sketchbook borders, or genga peg-holes.
- **Tone-Matched Acting (禁止违和热血脸)**: Match facial acting and line style to the scene's emotional register. Reverent or solemn milestones (e.g., drawing a destined sword in silence) demand calm, resolute eyes and drifting wind—never screaming shonen grimaces or thick black comic speedlines.
- **Style Reference vs. Character Identity Guardrail**: When passing a user-uploaded drawing in `image_references` to match its pencil precision, explicitly separate **style** from **character identity** in the prompt (state *"matching line weight and shading precision ONLY; NOT the reference character's face/crown/hair/costume"*). Otherwise the generator will bleed the reference character's eyes, bangs, or costume onto a different character or younger era.
- **Mandatory Pre-Render Frame Audit**: Visually inspect every newly generated image via `view_file` BEFORE wiring it into the render pipeline. Reject and redraw immediately if anatomy, facial likeness, hair silhouette, or line precision drops below the project's benchmark.
