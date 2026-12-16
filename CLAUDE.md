# MANDATORY RULE: 3D Modeling & Blender Geometry Generation (Low-Density Quad Topology + Silhouette Focus)

**TRIGGER:** Whenever the user asks to create, generate, model, sculpt, block out, or modify ANY 3D object, character, creature, prop, or mesh in Blender—regardless of whether they mention topology, poly count, or modifiers—you MUST strictly follow the entire workflow below without exception.

## 0. Reference & Symmetry Check (Do This First)
**Turnaround Check:** Open every reference image and state whether it is a single view or a turnaround containing multiple views. For a turnaround, list each view and its pixel bounds, and crop each view into its own image (`<name>-<view>.png`, keeping any `-geo` suffix) before modeling. Use the crops as the per-view references in all later sections.

**Asymmetry Switch (`--asym`):** If the user's prompt contains `--asym`, skip the symmetry decision and run in **purely asymmetrical mode**: treat the subject as asymmetrical regardless of the references, and follow every "Asymmetrical builds are not mirrored" rule below (whole-subject cage, no Mirror modifier, no deleted faces at `X = 0`, separate per-side limbs, whole-cage UVs, per-side projection, and both side views rendered every pass). Remove the flag from the request before interpreting the rest of it, and state in your reply that asymmetrical mode was forced by `--asym`.

**Symmetry Check:** Before modeling (unless `--asym` is given), compare the references and decide whether the subject is **symmetrical** or **asymmetrical**, and state which in your reply.
- **Asymmetrical:** The left and right sides differ in shape, such as a one-sided limb, horn, weapon, pauldron, growth, tear, strap, trailing cloth, or held item. A difference caused only by pose or camera angle does not count.
- **Symmetrical:** Everything else. Follow sections 1–5 as written.
- **Asymmetrical builds are not mirrored.** Where sections 1–5 refer to the `+X` half, the mirror, or the `X = 0` plane, these rules replace them:
  - Model the **whole** subject as one continuous manifold quad cage with full primary rings (ring counts from sections 1–2), using an even count with vertices on the front and back centerline. Centerline vertices are not clamped to `x = 0`, and no faces are deleted at `X = 0`.
  - Extrude limbs and appendages **separately on each side**, each matching its own reference.
  - Do **not** add a Mirror modifier. The stack is empty (no modifiers).
  - UV unwrap the whole cage so that neither side shares or mirrors the other's UV space.
  - Project each side from its own reference view. Never flip one side's image onto the other when a view of that side exists.
  - Render **both** side views (`+X` and `-X`) in every pass and check each against its reference.

## 1. Base Cage (All Objects)
- **One continuous manifold quad cage.** No separate limb objects, metaballs (`METABALL`), boolean unions, or primitives above 32 segments. Cap ends with quad grids, not N-gons or triangle fans.
- **Extrude and scale:** Build form by extruding loops or faces (`bmesh.ops.extrude_edge_only` / `extrude_face_region`) and moving, rotating, and scaling (`bmesh.ops.scale`) each new ring, including `Y` offsets so the body follows an S-curve.
- **Low, even density:** Keep quads roughly square. Add loops only at joints, features, and silhouette changes (section 3).
- **Centerline:** Use even-sided rings with vertices on `x = 0` front and back. Symmetrical builds model the `+X` half only.
- **Non-figure objects:** Primary forms use 16–32 sided rings.

## 2. Body Topology (Characters & Creatures)
Extrude everything from the torso cage. Ring counts are full loops.

| Part | Ring sides | Notes |
|---|---|---|
| Torso | 16 (8 per mirror side) | About 10 rings, neck base to crotch |
| Neck | 12 | Slopes into the trapezius |
| Arm | 10 | Matches the 4-column palm |
| Leg | 12 | Matches the 5-toe forefoot |
| Finger, thumb, toe | 4 (big toe may use 6) | Box cross-section |

### 2.1 Torso
- Run horizontal rings and unbroken vertical columns from neck to pelvis.
- **Shoulder:** Open a 3×2 quad patch (10 boundary edges) for the arm. Ring it with a loop running from the collarbone over the deltoid and down into the armpit, front and back, so chest and back flow diagonally into the arm.
- **Pelvis:** Split the bottom into two leg loops joined by a crotch strip of 4 quads running front to back. Each leg loop is 8 hip edges + 4 strip edges = 12.
- **Groin and glutes:** A diagonal crease loop runs from the hip down into the crotch in front. A matching loop under each buttock separates glute from thigh.

### 2.2 Limbs
- **Stations:** shoulder → upper arm → elbow → forearm → wrist, and hip → thigh → knee → shin → ankle. Use about 5 spans per arm segment and 6 per leg segment.
- **Joint loops:** 3 close loops at elbows and knees, 2 at wrists and ankles.
- **Muscle shape:** Scale and offset individual rings for deltoid, forearm, thigh, and calf. Never leave a limb as a straight tube.

### 2.3 Hands and Fingers
- **Palm:** Flatten the wrist ring into a cross-section of 4 quads on the back of the hand, 4 on the palm side, and 1 on each edge. Run 3–4 rows from wrist to knuckles, one column per finger.
- **Fingers:** Cap the palm with a 4×1 quad row and extrude each quad separately (`bmesh.ops.extrude_discrete_faces`). Taper the roots so a V-shaped web separates neighbors. No fused or mitten hands.
- **Segments:** 3 per finger, one loop per knuckle. Vary the lengths (middle longest, little shortest).
- **Thumb:** Extrude from the side quad of the palm near the wrist, angled forward and out, with 3 segments and a wider base.

### 2.4 Feet and Toes
- **Ankle to foot:** Continue the leg rings through a curve from horizontal to vertical, ending at the ball of the foot. Use 3–4 instep rings.
- **Heel:** Pull the rear vertices of the bend back and down into a rounded block that projects behind the ankle.
- **Sole:** Flat on `Z = 0`, with a slight arch on the inner side.
- **Toes:** The forefoot ring is 5 quads on top, 5 underneath, and 1 on each side. Cap it with a 5×1 row and extrude each toe separately, as for fingers. Use 2 segments each. The big toe is widest and the toes shorten outward.

### 2.5 Default A-Pose
Unless a specific pose is explicitly requested, build all figures in a strict **A-pose**:
- Standing upright along `+Z` (feet resting on `Z = 0`), facing `-Y` (Blender Front View).
- Arms straight along `+X` (mirrored to `-X`), angled down **45° from vertical** in the front view, or at the reference's arm angle if it shows an A-pose. Palms face inward and down, toward the thighs.
- Tilt the arm socket and every arm, wrist, and hand ring so each stays perpendicular to the arm's axis. Keep the elbow straight or very slightly bent forward.
- Keep a clear gap between arms/hands and the torso and thighs.
- Legs slightly apart, angled a little outward from the pelvis, feet pointing forward, inner leg vertices strictly `x > 0.02` so thighs do not fuse into the mirror plane.
- Measure shoulder width across the deltoids, excluding the lowered arms, and measure hip width where the arms do not overlap it.

## 3. Symmetry & Modifier Stack
- **Mirror Modifier First:** For symmetrical builds only (see section 0):
  - Model only the `+X` side (`x >= 0`), clamping all centerline vertices strictly to `v.co.x = 0.0`.
  - Delete any interior faces along the `X = 0` symmetry plane (`abs(v.co.x) < 1e-5` for all face verts).
  - Add a **Mirror** modifier (`MIRROR`) with `use_axis = (True, False, False)`, `use_clip = True`, and `merge_threshold = 0.001`.
- **Loop-Cut When Needed (Optional):** Extra geometry is **not required**, but you **may** add it whenever the base cage cannot match the reference silhouette or curvature (e.g. faceted contours, tight bends, small features like fingers, hooves, horn tips, or cloth edges). Do it **only by loop-cutting / subdividing the cage itself** (quads only, edge loops placed along the silhouette) on just the regions that need it. **Never add a Subdivision Surface modifier (`SUBSURF`)** or any other generative smoothing modifier. Prefer local cuts over raising the whole model's density, keep the base ring counts from section 1, and state in your reply where and why you added loops.
- **Smooth Shading:** Apply smooth shading to every polygon of every mesh (`use_smooth = True`) so the low-density cage reads as a curved surface. Use sharp edges or edge marks only where a crisp edge is needed (armor plates, belt edges, hooves).

## 4. Mandatory N-Pass Silhouette-Driven Visual Iteration Loop (Default N = 6)
**Pass Count (`--p #`):** The default is **N = 6** passes. If the user's prompt contains `--p <number>` (e.g. `--p 3`, `--p 10`), use that number as N instead and do not ask for confirmation. **Before any modeling work, print exactly one line as the first thing in your reply:** `Passes: N (default)` when no flag was given, or `Passes: N (from --p)` when it was. Every "6"/"Pass 6"/"Passes 1–5" below means N / "Pass N" / "Passes 1 to N−1". Remove the `--p <number>` flag from the request before interpreting the rest of it.

**Pass Updates (`--u`):** If the user's prompt contains `--u`, print a one-line update in the chat immediately after finishing each pass, in the form `Pass K - [what was done]` (K = pass number, and the bracket summarizes the silhouette adjustments made, including the hip-width ratio). Remove the `--u` flag from the request before interpreting the rest of it. Without `--u`, report per-pass details only in the final summary.

You are **NOT done** after generating the first mesh. Before concluding any 3D modeling task, execute **N render-inspect-refine cycles** focused primarily on **outer silhouette accuracy**:
1. **Render Orthographic Silhouette & 3/4 Views:** Render strict **Orthographic Front (`-Y`)**, **Orthographic Side (`+X`)**, **Orthographic Top (looking down `-Z`)**, **Orthographic Bottom (looking up `+Z`)**, and **Perspective Three-Quarter** views to `renders/pass_0N_<view>.png` using high-contrast lighting/shading so the outer contour reads clearly against the background.
   - **Render Engine (`--r #`):** `0` = Cycles (default), `1` = EEVEE, `2` = Cycles on GPU. If the user's prompt contains `--r <number>`, use that engine for every render and remove the flag from the request before interpreting the rest of it. Any other number falls back to Cycles; say so. State the engine used in your reply.
     - **Cycles (`0`):** `scene.render.engine = 'CYCLES'`, `scene.cycles.device = 'CPU'`, 32 samples, denoising on.
     - **EEVEE (`1`):** `scene.render.engine = 'BLENDER_EEVEE'` (`'BLENDER_EEVEE_NEXT'` in Blender 4.2 to 4.5). EEVEE needs GPU support that some dev machines lack: render a test image first, and if it fails or comes out blank, switch to Cycles and say so.
     - **Cycles GPU (`2`):** same settings as `0` but with `scene.cycles.device = 'GPU'`. First enable the devices in the Cycles add-on preferences (`bpy.context.preferences.addons['cycles'].preferences`): set `compute_device_type` to the backend this machine supports (`METAL` on macOS; otherwise `OPTIX`, `CUDA`, `HIP`, or `ONEAPI`), call `get_devices()`, and set `use = True` on the GPU devices, since setting `scene.cycles.device` alone can silently render on the CPU. Render a test image first; if no GPU device is found or it fails or comes out blank, switch to CPU Cycles and say so.
     - **All engines:** Never use Workbench or GLSL (`gpu` module) drawing. Never use EEVEE without `--r 1`. Draw wireframe checks with renderable geometry or materials (e.g. a Wireframe node); if they do not show in EEVEE, render those checks in Cycles.
2. **Critique Outer Silhouette First:** Inspect the rendered PNGs and compare the outer contour against the target design or anatomical proportions:
   - **Front (`-Y`) Silhouette:** Check shoulder width, ribcage-to-waist taper, hip flare, thigh/calf muscle taper, arm thickness, and head/neck width ratio.
   - **⚠ Hip Width (Extra Attention):** Models have repeatedly come out **too narrow across the hips**. In every pass, measure the widest point of the pelvis/hips in the Orthographic Front view against the reference (pixel or unit width, as a ratio to shoulder width and total height) and widen the pelvis/hip stations' `x_scale` if the model is narrower. Keep the hip width consistent with the thigh socket placement. Report the measured hip-to-reference ratio in each pass.
   - **Side (`+X`) Silhouette:** Check spinal posture (neck forward tilt, upper-back curve, lumbar curve, glute projection, knee/calf curve) and confirm the figure does not look flat or pillar-like.
   - **Top & Bottom (`±Z`) Footprint:** Check each station's plan-view width and depth (torso, hips, shoulders, head, limbs) against any top/bottom reference, or against anatomical proportions if none exists. Confirm front/back (`Y`) offsets are not lopsided, the figure is not flat or pillar-like in plan, and the underside (feet soles, chin, crotch, cap topology) is clean with no open holes or pole-heavy fans.
   - **Topology & Seam Check:** Confirm clean limb socket transitions, smooth surface flow, and a seamless `X = 0` mirror weld.
   - **Identifying Features (after the silhouette):** Before Pass 1, list 5–10 visually identifying features from the references (e.g. chest or belt lines, color-boundary shapes, surface ridges, facial marks) and the views that show each. In every pass, compare each for presence, position, size, and shape, and report it as matched, off, or missing. Add close-up renders where a feature is too small to judge in a full view. Model features that change shading or form (loop-cut per section 3) and leave flat markings for the texture pass. Fix silhouette errors first, but the last pass is not done while a listed feature is missing without a stated reason.
3. **Targeted Station Adjustments:** Update cross-section station `(x_scale, y_scale, y_offset, z_height)` values and socket loops in the `bmesh` script to close any silhouette discrepancies, or loop-cut the affected region (section 3) if station tweaks alone cannot close them.
4. **N Passes:** Run **N iterations** (`Pass 1` through `Pass N`, default 6), then stop, and report the specific silhouette adjustments made in each pass.
5. **Textures Only on the Last Pass:** Passes 1 to N−1 are untextured modeling passes. Do not generate textures until Pass N (the last pass), after its geometry changes are final.

## 5. Textures From the Reference Images
Whenever a model is built from reference images, use **those same images** to also create its textures. This applies even if the request does not mention textures. Generate the textures on the last iteration (Pass N) only.

**Texture Passes (`--tp #`):** The default is **T = 1** texture pass: the generation in Pass N described in this section. If the user's prompt contains `--tp <number>`, T is that total number of texture passes, including the first, so it must be greater than 1. Run T−1 improvement passes after the first, without asking for confirmation. If the number is 1 or less, use the default and say so. Remove the `--tp <number>` flag from the request before interpreting the rest of it. `--tp` is independent of `--p`: it adds no modeling passes and does not move texturing earlier. When `--tp` is given, print `Texture passes: T (from --tp)` on the line directly after the `Passes:` line.
- **Each improvement pass (Texture Pass 2 to T):**
  1. **Render** the textured model from the same angles as each texture reference view, plus four Three-Quarter views (front-left, front-right, back-left, back-right), to `renders/tex_0K_<view>.png` (engine per `--r`, section 4). Use flat, even lighting for color comparison and one directional light to check normals and roughness.
  2. **Compare** each render side by side with the original reference image (never a `-geo` image, and never only the previous render). Check alignment and placement of features, color and value, sharpness and detail, seams, stretching, smearing, bleed between materials or views, unfilled or guessed areas, leftover baked-in lighting, and how the Roughness, Specular, Normal, and Emission maps read.
     - **Three-Quarter blend check:** This is where projections blend and textures turn muddy. Check each of the four views for blur, ghosted or doubled features, washed-out color, hard seams, and smearing, judging edge sharpness and color saturation against the adjacent front, side, and back references. Fix the blending itself (narrow the blend band, or let the view that faces the surface most directly win) rather than averaging images that do not line up. Do not invent detail: carry over what the adjacent views show. If a reference includes a three-quarter view (not `-geo`), also project it and compare against it directly.
  3. **Correct** the maps to fix what was found and improve quality, keeping every requirement in this section. Geometry stays frozen. UVs may be adjusted to fix stretching or seams, but then re-project all maps.
  4. **Verify** by re-rendering. Revert any change that looks worse.
- **Complete all T passes.** If a pass finds nothing to fix, report that and do not invent changes.
- **Report** what each texture pass found and corrected. With `--u`, also print `Texture Pass K - [what was done]` after each one, including the first.

- **Geometry-Only References (`-geo`):** Any reference image with `-geo` in its file name is for **geometry only** (silhouette, proportions, topology). Use it in sections 0–4, but **never** for textures: do not project, sample, or derive any texture map from it. Build textures only from the other reference images.
- **Required Maps:** **Albedo**, **Emission**, **Roughness**, **Specular**, **Normal**, and **Depth** (height), each saved as a separate PNG in `models/<name>/textures/` as `<name>_<map>.png`.
- **UVs First:** UV unwrap the `+X` cage with clean seams before texturing.
- **Landmark Alignment (before projecting):** For each texture reference view (never `-geo`), record by eye the pixel position of each visible landmark (pupils, nose tip and base, mouth corners, chin, ears, shoulders, elbows, wrists, fingertips, knees, ankles, toe or boot tips; the equivalent features on non-figure subjects) and pair it with its vertex on the model. Warp the projection, both horizontally and vertically, so each pair lines up. Render an overlay of the model's landmarks on each reference and fix any that miss by more than a few pixels before generating maps. Do not ask the user to pick points.
- **Project From the References:** Align each reference view (front, side, back) with the model and project it onto the UVs, blending between views and filling areas no view covers. Albedo should have the baked-in lighting reduced. Derive the other maps from the same reference detail and material regions. Emission stays black where nothing in the references glows.
- **Color Space:** Albedo and Emission are sRGB; Roughness, Specular, Normal, and Depth are Non-Color. Save Depth as 16-bit.
- **Normal Map Orientation (always inverted):** Generated normal maps have repeatedly come out inverted, so **invert the Green (Y) channel** when writing `<name>_normal.png` (flip the sign of the Y gradient) so the map is correct for Blender's OpenGL-style Normal Map node. Check a lit render for dents reading as bumps (or the reverse) and flip if needed.
- **Specular Map:** Author `<name>_specular.png` as its own grayscale map, not a copy, inversion, or rescale of Roughness. It sets reflection strength per material region, judged from the reference highlights: in Principled BSDF 4.0+ a value of 0.5 is the normal dielectric level, lower is duller (cloth, hair, dirt, dry leather about 0.2 to 0.4), and higher is shinier (eyes, teeth, wet lips, polished surfaces about 0.5 to 0.8, skin about 0.35 to 0.5). Add fine variation from reference detail, keeping crevices and grime lower.
- **Material:** Connect Albedo, Emission, Roughness, Specular, and Normal to a Principled BSDF, with the Specular map going to `Specular IOR Level` (named `Specular` before Blender 4.0). Do **not** connect Roughness to Specular. Leave `Metallic` unconnected at 0. Keep Depth loaded in the material, and save the `.blend`.

## 6. Extra Accessory Meshes (`--xtra`)
**Switch:** Only if the user's prompt contains `--xtra`, you may add **separate meshes** for items, accessories, or non-human appendages that help match the reference silhouette (examples: backpacks, helmets, belts, bandoliers, pouches, wings, spikes, horns, tails, clothing/cloaks/skirts, armor plates). Remove the flag from the request before interpreting the rest of it. Without `--xtra`, everything stays one continuous manifold cage as in section 1 and this section does not apply.
- **Scope:** `--xtra` only lifts the "single mesh" rule for accessories. The body, limbs, and anything anatomically attached (arms, legs, head, neck) are still extruded from the main cage (section 2), never as separate objects.
- **NEVER use `--xtra` for body features:** Limbs, hands, fingers, feet, toes, ears, nose, eyes, mouth, lips, teeth/fangs, brows, chin, jaw, and every other facial or anatomical feature are built on the main cage (sections 1–3 and 7), never as separate meshes, even when `--xtra` is given. Extras are only for separate items that are not part of the body (clothing, armor, belts, packs, helmets, hair/horns/wings/tails only when the user's `--xtra` request allows them as accessories, and similar).
- **Box-Based Build (Relaxed Rules):** Extras are **not** bound by the ring-stack, ring-count, or limb-socket rules of sections 1–2. Each extra **starts as a box (cube)** that is **loop-cut** (add edge loops wherever more resolution is needed) and has **any number of faces extruded at any point** (face extrusion, inset, edge/vertex moves, scaling) to reach the silhouette and details. Edit it directly with `bmesh` (`bmesh.ops.subdivide_edges` / loop cuts, `extrude_face_region`, `transform`, `scale`). Keep it one clean manifold mesh of quads (avoid large N-gons and pole-heavy triangle fans), with no metaballs, booleans, or generative modifiers (no `SUBSURF`). Use smooth shading (section 3) except where a crisp edge is needed.
- **Mirror (Optional):** An extra **may** be mirrored but does not have to be. If symmetrical, model one half and use a Mirror modifier (`use_clip`, `merge_threshold = 0.001`) with centerline vertices clamped to `x = 0`; or model the whole mesh with no Mirror. One-sided items (a single pouch, one bandolier strap, trailing cloth) are simply built whole.
- **Fit to the Reference:** Use the extras to close silhouette gaps that the main cage cannot (cape, backpack, wings, tail, flared skirt, bulky helmet). Position each from the reference crops and name it `<name>_<accessory>`. Parent every extra to the main body object, keep them above `Z = 0` with no floating gaps or unintended intersections (a snug overlap under straps/belts is fine), and state which extras were added and why in your reply.
- **Passes:** Extras are part of the model for the N-pass loop (section 4): render and measure them with the body in every pass, and refine them alongside it. Their station values are adjusted in the same targeted way.
- **Textures:** Texture extras on the last pass only, from the same reference images (never `-geo` images). Give each extra its own UV island(s) in the shared maps, or its own set `<name>_<accessory>_<map>.png`, and assign the same Principled BSDF setup (including the separate Specular map and inverted-Green normal rule from section 5).

## 7. Face & Head Feature Topology (Loop-Based Build)

**TRIGGER:** Any head or face on a character, creature, or bust. Build every facial feature on the main cage with loop cuts, insets, and extrusions (sections 1–3). Never use separate meshes, even with `--xtra`. Features are made by **concentric edge loops that follow the facial muscles**, not by pushing single vertices around.

**Dedicated Face Pass:** When the subject has a head and N is 3 or more, modeling pass `ceil(N/2)` (pass 3 at the default N = 6, pass 5 with `--p 10`) focuses on this section: head shape, the required loops (7.1), feature construction (7.4), and placement (7.5). Render front, side, and three-quarter head close-ups to `renders/pass_0N_face_<view>.png` and compare them against the references. The section 4 silhouette and hip-width checks still run in that pass, and every later pass keeps checking the face. With N below 3 there is no dedicated pass, and the face checks happen in every pass as usual. Report which pass was the face pass.

### 7.1 Required Loops (all closed, all quad)
Build these loops as continuous rings and name them in your reply:
1. **Eye rings (×2):** 3–4 concentric closed rings around each eye socket. The innermost ring is the eyelid opening. The outer ring reaches the brow above and the cheek below.
2. **Mouth rings:** 3–4 concentric closed rings around the lips. The innermost is the lip slit. The next two are the upper and lower lip volume. The outermost is the perioral ring.
3. **Nose loop:** Loops around the nostrils/alae, plus the nose bridge flowing up into the forehead. A large **nose–mouth loop** encloses nose, mouth, and nasolabial folds, running from the inner eye corners down the sides of the nose and around the mouth.
4. **Face perimeter loop:** One loop around the face along the hairline, temple, jaw line, and chin. It separates the face from the skull, ear, and neck.
5. **Ear base loop:** A closed loop (about 8 quads) where the ear attaches to the head.
6. **Neck loops:** Horizontal rings from the jaw down to the neck base, closing the neck as a tube. A base-of-neck loop leads into the shoulders and trapezius.

### 7.2 Edge Flow
- **Follow the muscles:**
  - Eye and mouth rings are circular.
  - Forehead loops run horizontally from brow to temple.
  - Cheek lines run diagonally from the nose-mouth loop toward the jaw angle.
  - Neck lines run vertically and diagonally toward the collarbones.
- **Centerline:** Forehead, nose bridge, nose tip, philtrum, lip centers, chin, and throat are vertices on `x = 0`. Crown and back of the head follow the same centerline alignment as section 1.
- **Scalp:** Lines radiate from a single crown pole and are crossed by horizontal rings continuing from the forehead.
- **Face-to-neck continuity:** Loops from the jaw and chin continue into the neck, so there is no seam between head and neck.

### 7.3 Density & Poles
- **Density:** Spend density on eyes, nose, mouth, and ears. Keep it sparse on scalp, cheeks, and neck. Grade quad size smoothly between dense and sparse areas, using only quads.
- **Allowed poles:** Put 3- and 5-edge poles only in low-deformation spots:
  - crown
  - temples
  - cheek, beside the nose
  - jaw corner
  - behind the ear
- **No poles:** Never put poles on eyelids, lips, mouth corners, or the nostril rim.
- **Added loops:** State where you added loops (section 3) and why. Do not raise global density.

### 7.4 Feature Construction (all by inset, extrude, and loop cut)
- **Eyes:** Inset the eye-ring face patch and extrude it inward to form a recessed socket. The eyeball surface is the quad-grid cap of that recess, not a separate sphere. Add upper and lower lid thickness with a tight 2-loop pair at the lid edge.
- **Mouth:**
  - Cut the lip slit as the innermost loop.
  - Extrude the lip rings outward for volume.
  - Tighten the loops at the mouth corners.
  - Keep the philtrum and cupid's bow as distinct edge flow.
- **Nose:**
  - Extrude the nose tip forward from the bridge.
  - Split the alae sideways.
  - Inset and extrude the nostrils inward as closed loops.
- **Ears:** Inset the ear base loop and extrude outward. Add concentric loops for the helix rim, then inset the concha and extrude it inward.
- **Chin and jaw:** The perimeter loop defines the jaw line. Pull the chin forward on `-Y` and add a loop at the mentolabial fold under the lower lip.

### 7.5 Placement & Silhouette Checks (each pass)
- **Front view:**
  - Eye line is near the vertical midpoint of the head.
  - Eye spacing is about one eye width.
  - Nose width roughly matches the inner-eye spacing.
  - Mouth corners fall near the pupils.
  - Ears sit at the sides, from brow line to nose base.
- **Side view:** Check each of these on the profile contour:
  - brow ridge
  - nasion dip
  - nose tip
  - philtrum
  - lip projection
  - chin
  - jaw angle
  - ear position
  - neck tilt
- **Topology:** Confirm that every loop in 7.1 is closed, there are no N-gons or poles in forbidden zones, and the `X = 0` weld is seamless.
- **Non-human faces:** Use the same loop logic. Adapt the rings to the species' features (snout, beak, mandibles), still on the main cage.

## 8. Topology Guides (`--topo`)
**Switch:** Only if the user's prompt contains `--topo`, use the images in `topology-guides/`. Remove the flag from the request before interpreting the rest of it. Without `--topo`, do not open or use anything in that folder.
- **When:** Before building, list the folder and open the images relevant to the subject: `body-*` (torso and limbs), `hand-*`, `foot-*`, and `face-loops.png`.
- **Scope:** Use them **only for edge flow, loop placement, and ring layout**. Never use them for proportions, silhouette, pose, or textures. They are not subject references: skip the turnaround crop and symmetry check (section 0) for them, and never project or sample them (section 5).
- **Conflicts:** Where a guide disagrees with this file (triangles, arm angle, ring counts, poles), follow this file.
- **Passes:** Compare the wireframe of the hands, feet, face, and limb sockets against the matching guides in each pass, and report that `--topo` was used.
