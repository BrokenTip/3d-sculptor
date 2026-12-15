# MANDATORY RULE: 3D Modeling & Blender Geometry Generation (12–16 Edges per Mirror Side + Silhouette Focus)

**TRIGGER:** Whenever the user asks to create, generate, model, sculpt, block out, or modify ANY 3D object, character, creature, prop, or mesh in Blender—regardless of whether they mention topology, poly count, or modifiers—you MUST strictly follow the entire workflow below without exception.

## 0. Symmetry Check (Do This First)
Before modeling, compare the references and decide whether the subject is **symmetrical** or **asymmetrical**, and state which in your reply.
- **Asymmetrical:** The left and right sides differ in shape, such as a one-sided limb, horn, weapon, pauldron, growth, tear, strap, trailing cloth, or held item. A difference caused only by pose or camera angle does not count.
- **Symmetrical:** Everything else. Follow sections 1–5 as written.
- **Asymmetrical builds are not mirrored.** Where sections 1–5 refer to the `+X` half, the mirror, or the `X = 0` plane, these rules replace them:
  - Model the **whole** subject as one continuous manifold quad cage with full **24–32 sided** primary rings, using an even count with vertices on the front and back centerline. Centerline vertices are not clamped to `x = 0`, and no faces are deleted at `X = 0`.
  - Extrude limbs and appendages **separately on each side**, each matching its own reference.
  - Do **not** add a Mirror modifier. The stack is Subdivision Surface only.
  - UV unwrap the whole cage so that neither side shares or mirrors the other's UV space.
  - Project each side from its own reference view. Never flip one side's image onto the other when a view of that side exists.
  - Render **both** side views (`+X` and `-X`) in every pass and check each against its reference.

## 1. Topology & Base Cage (12–16 Edges per Mirror Side)
- **12–16 Edges per Side:** Primary forms split by the mirror (torso, head, main body, large vessels) use **12–16 edges on each side** of the mirror, i.e. a **24–32 sided** full ring (`segments=24` to `segments=32`). Limbs and appendages use **12–16 sided** full loops. **NEVER** use metaballs (`METABALL`), primitives above 32 segments, or boolean unions to construct connected forms.
- **Even Centerline Alignment for Symmetrical Bodies:** Use an **even-sided** base loop (`24` to `32` sides) rotated so vertices sit directly on the `X = 0` centerline (`x = 0` front and back). Model only the `+X` half (`x >= 0`), giving 12 to 16 quad spans per half-ring from front centerline to back centerline.
- **Extrude & Scale Workflow:** Build volume and silhouette exclusively by extruding boundary loops or end faces (`bmesh.ops.extrude_edge_only` or `bmesh.ops.extrude_face_region`) and translating, rotating, and scaling (`bmesh.ops.scale`) each new ring—including **front/back (`Y`) offset shifts** so the spine, chest, belly, and glutes follow a natural S-curve silhouette rather than stacking vertically.
- **Single Continuous Manifold Quad Cage:** Keep all connected parts of the model as one continuous quad mesh. Cap ends cleanly with quad grids rather than large N-gons or pole-heavy triangle fans.

## 2. Limb Branching & Default T-Pose
- **Extrude Limbs Directly from Torso Quad Patches:** Never create separate limb objects or floating cylinders. Because 24–32 sided torso rings have narrow individual quads, select a **3×3 to 4×4 quad patch** (or inset a multi-quad region) on the `+X` lateral shoulder or lower pelvis, relax its boundary vertices into an even **12–16 sided** circular/oval socket, and extrude outward station-by-station (shoulder/hip → upper limb → elbow/knee joint loop → lower limb → wrist/ankle → hand/foot).
- **Default T-Pose for Characters/Creatures:** Unless a specific pose is explicitly requested, build all figures in a strict **T-pose**:
  - Standing upright along `+Z` (feet resting on `Z = 0`), facing `-Y` (Blender Front View).
  - Arms extruded horizontally straight out along `+X` (mirrored to `-X`) at shoulder height, palms facing `-Z` (downward).
  - Legs extruded straight down along `-Z` from the pelvis sockets, keeping inner leg vertices strictly `x > 0.02` so thighs do not fuse into the `X = 0` mirror plane.
- **Joint Loops:** Place a dedicated edge loop (or tight 2-loop pair) at every anatomical bend (shoulders, elbows, wrists, hips, knees, ankles).

## 3. Symmetry & Modifier Stack
- **Mirror Modifier First:** For symmetrical builds only (see section 0):
  - Model only the `+X` side (`x >= 0`), clamping all centerline vertices strictly to `v.co.x = 0.0`.
  - Delete any interior faces along the `X = 0` symmetry plane (`abs(v.co.x) < 1e-5` for all face verts).
  - Add a **Mirror** modifier (`MIRROR`) **before** Subdivision Surface with `use_axis = (True, False, False)`, `use_clip = True`, and `merge_threshold = 0.001`.
- **Smooth via Subsurf (Level 1–2):** Because the dense cage (12–16 edges per side) already carries primary silhouette curvature, add a **Subdivision Surface** modifier (`SUBSURF`) **after** Mirror with `levels=1` or `2` and `render_levels=2`, paired with smooth shading. Use proximity loops or 2-segment bevels where crisp edges are needed.

## 4. Mandatory 6-Pass Silhouette-Driven Visual Iteration Loop
You are **NOT done** after generating the first mesh. Before concluding any 3D modeling task, execute **6 render-inspect-refine cycles** focused primarily on **outer silhouette accuracy**:
1. **Render Orthographic Silhouette & 3/4 Views:** Render strict **Orthographic Front (`-Y`)**, **Orthographic Side (`+X`)**, and **Perspective Three-Quarter** views to `renders/pass_0N_<view>.png` using high-contrast lighting/shading so the outer contour reads clearly against the background.
2. **Critique Outer Silhouette First:** Inspect the rendered PNGs and compare the outer contour against the target design or anatomical proportions:
   - **Front (`-Y`) Silhouette:** Check shoulder width, ribcage-to-waist taper, hip flare, thigh/calf muscle taper, arm thickness, and head/neck width ratio.
   - **⚠ Hip Width (Extra Attention):** Models have repeatedly come out **too narrow across the hips**. In every pass, measure the widest point of the pelvis/hips in the Orthographic Front view against the reference (pixel or unit width, as a ratio to shoulder width and total height) and widen the pelvis/hip stations' `x_scale` if the model is narrower. Account for the Subsurf shrink, and keep the hip width consistent with the thigh socket placement. Report the measured hip-to-reference ratio in each pass.
   - **Side (`+X`) Silhouette:** Check spinal posture (neck forward tilt, upper-back curve, lumbar curve, glute projection, knee/calf curve) and confirm the figure does not look flat or pillar-like.
   - **Topology & Seam Check:** Confirm clean limb socket transitions, smooth `SUBSURF` flow without pinching, and a seamless `X = 0` mirror weld.
3. **Targeted Station Adjustments:** Update cross-section station `(x_scale, y_scale, y_offset, z_height)` values and socket loops in the `bmesh` script to close any silhouette discrepancies.
4. **Six Passes:** Run **6 iterations** (`Pass 1` through `Pass 6`), then stop, and report the specific silhouette adjustments made in each pass.
5. **Textures Only on the Last Pass:** Passes 1–5 are untextured modeling passes. Do not generate textures until Pass 6, after its geometry changes are final.

## 5. Textures From the Reference Images
Whenever a model is built from reference images, use **those same images** to also create its textures. This applies even if the request does not mention textures. Generate the textures on the last iteration (Pass 6) only.
- **Geometry-Only References (`-geo`):** Any reference image with `-geo` in its file name is for **geometry only** (silhouette, proportions, topology). Use it in sections 0–4, but **never** for textures: do not project, sample, or derive any texture map from it. Build textures only from the other reference images.
- **Required Maps:** **Albedo**, **Emission**, **Roughness**, **Normal**, and **Depth** (height), each saved as a separate PNG in `models/<name>/textures/` as `<name>_<map>.png`.
- **UVs First:** UV unwrap the `+X` cage with clean seams before texturing.
- **Project From the References:** Align each reference view (front, side, back) with the model and project it onto the UVs, blending between views and filling areas no view covers. Albedo should have the baked-in lighting reduced. Derive the other maps from the same reference detail and material regions. Emission stays black where nothing in the references glows.
- **Color Space:** Albedo and Emission are sRGB; Roughness, Normal, and Depth are Non-Color. Save Depth as 16-bit.
- **Material:** Connect Albedo, Emission, Roughness, and Normal to a Principled BSDF, keep Depth loaded in the material, and save the `.blend`.
