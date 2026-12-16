# MANDATORY RULE: 3D Modeling & Blender Geometry Generation (12–16 Edges per Mirror Side + Silhouette Focus)

**TRIGGER:** Whenever the user asks to create, generate, model, sculpt, block out, or modify ANY 3D object, character, creature, prop, or mesh in Blender—regardless of whether they mention topology, poly count, or modifiers—you MUST strictly follow the entire workflow below without exception.

## 0. Reference & Symmetry Check (Do This First)
**Turnaround Check:** Open every reference image and state whether it is a single view or a turnaround containing multiple views. For a turnaround, list each view and its pixel bounds, and crop each view into its own image (`<name>-<view>.png`, keeping any `-geo` suffix) before modeling. Use the crops as the per-view references in all later sections.

**Asymmetry Switch (`--asym`):** If the user's prompt contains `--asym`, skip the symmetry decision and run in **purely asymmetrical mode**: treat the subject as asymmetrical regardless of the references, and follow every "Asymmetrical builds are not mirrored" rule below (whole-subject 24–32 sided cage, no Mirror modifier, no deleted faces at `X = 0`, separate per-side limbs, whole-cage UVs, per-side projection, and both side views rendered every pass). Remove the flag from the request before interpreting the rest of it, and state in your reply that asymmetrical mode was forced by `--asym`.

**Symmetry Check:** Before modeling (unless `--asym` is given), compare the references and decide whether the subject is **symmetrical** or **asymmetrical**, and state which in your reply.
- **Asymmetrical:** The left and right sides differ in shape, such as a one-sided limb, horn, weapon, pauldron, growth, tear, strap, trailing cloth, or held item. A difference caused only by pose or camera angle does not count.
- **Symmetrical:** Everything else. Follow sections 1–5 as written.
- **Asymmetrical builds are not mirrored.** Where sections 1–5 refer to the `+X` half, the mirror, or the `X = 0` plane, these rules replace them:
  - Model the **whole** subject as one continuous manifold quad cage with full **24–32 sided** primary rings, using an even count with vertices on the front and back centerline. Centerline vertices are not clamped to `x = 0`, and no faces are deleted at `X = 0`.
  - Extrude limbs and appendages **separately on each side**, each matching its own reference.
  - Do **not** add a Mirror modifier. The stack is empty (no modifiers).
  - UV unwrap the whole cage so that neither side shares or mirrors the other's UV space.
  - Project each side from its own reference view. Never flip one side's image onto the other when a view of that side exists.
  - Render **both** side views (`+X` and `-X`) in every pass and check each against its reference.

## 1. Topology & Base Cage (12–16 Edges per Mirror Side)
- **12–16 Edges per Side:** Primary forms split by the mirror (torso, head, main body, large vessels) use **12–16 edges on each side** of the mirror, i.e. a **24–32 sided** full ring (`segments=24` to `segments=32`). Limbs and appendages use **12–16 sided** full loops. **NEVER** use metaballs (`METABALL`), primitives above 32 segments, or boolean unions to construct connected forms.
- **Even Centerline Alignment for Symmetrical Bodies:** Use an **even-sided** base loop (`24` to `32` sides) rotated so vertices sit directly on the `X = 0` centerline (`x = 0` front and back). Model only the `+X` half (`x >= 0`), giving 12 to 16 quad spans per half-ring from front centerline to back centerline.
- **Extrude & Scale Workflow:** Build volume and silhouette exclusively by extruding boundary loops or end faces (`bmesh.ops.extrude_edge_only` or `bmesh.ops.extrude_face_region`) and translating, rotating, and scaling (`bmesh.ops.scale`) each new ring—including **front/back (`Y`) offset shifts** so the spine, chest, belly, and glutes follow a natural S-curve silhouette rather than stacking vertically.
- **Single Continuous Manifold Quad Cage:** Keep all connected parts of the model as one continuous quad mesh. Cap ends cleanly with quad grids rather than large N-gons or pole-heavy triangle fans.
- **Faces (Recommended):** Use insets (`bmesh.ops.inset_region` or `inset_individual`) for the **nose, eyes, mouth, and ears**. Inset a quad patch for each feature, then extrude, move, and scale the inner loops, so that each has its own concentric edge loops instead of relying on moving the head ring vertices. Keep the result all quads.

## 2. Limb Branching & Default T-Pose
- **Extrude Limbs Directly from Torso Quad Patches:** Never create separate limb objects or floating cylinders. Because 24–32 sided torso rings have narrow individual quads, select a **3×3 to 4×4 quad patch** (or inset a multi-quad region) on the `+X` lateral shoulder or lower pelvis, relax its boundary vertices into an even **12–16 sided** circular/oval socket, and extrude outward station-by-station (shoulder/hip → upper limb → elbow/knee joint loop → lower limb → wrist/ankle → hand/foot).
- **Full-Width Leg Sockets (No Pinched Hips):** The leg socket must be as large as the top of the thigh, never a small hole in the underside of the pelvis.
  - Build the socket from the whole half of the pelvis: from the crotch strip out to the hip's outer edge, and from front to back. Include faces from the lower side wall of the torso so the opening tilts up toward the hip bone, along the groin line in front and under the glute behind.
  - Reshape the socket's boundary vertices into an oval before extruding, and make the first thigh ring at least as wide and deep as that oval, with its outer side flush with the hip.
  - In the front and back views, the outline must run from waist over hip into outer thigh with no notch or narrowing. Check this in every pass.
- **Default T-Pose for Characters/Creatures:** Unless a specific pose is explicitly requested, build all figures in a strict **T-pose**:
  - Standing upright along `+Z` (feet resting on `Z = 0`), facing `-Y` (Blender Front View).
  - Arms extruded horizontally straight out along `+X` (mirrored to `-X`) at shoulder height, palms facing `-Z` (downward).
  - Legs extruded straight down along `-Z` from the pelvis sockets, keeping inner leg vertices strictly `x > 0.02` so thighs do not fuse into the `X = 0` mirror plane.
- **Joint Loops:** Place a dedicated edge loop (or tight 2-loop pair) at every anatomical bend (shoulders, elbows, wrists, hips, knees, ankles).

## 3. Symmetry & Modifier Stack
- **Mirror Modifier First:** For symmetrical builds only (see section 0):
  - Model only the `+X` side (`x >= 0`), clamping all centerline vertices strictly to `v.co.x = 0.0`.
  - Delete any interior faces along the `X = 0` symmetry plane (`abs(v.co.x) < 1e-5` for all face verts).
  - Add a **Mirror** modifier (`MIRROR`) with `use_axis = (True, False, False)`, `use_clip = True`, and `merge_threshold = 0.001`.
- **Loop-Cut When Needed (Optional):** Extra geometry is **not required**, but you **may** add it whenever the base cage cannot match the reference silhouette or curvature (e.g. faceted contours, tight bends, small features like fingers, hooves, horn tips, or cloth edges). Do it **only by loop-cutting / subdividing the cage itself** (quads only, edge loops placed along the silhouette) on just the regions that need it. **Never add a Subdivision Surface modifier (`SUBSURF`)** or any other generative smoothing modifier. Prefer local cuts over raising the whole model's density, keep the base ring counts from section 1, and state in your reply where and why you added loops.
- **Smooth Shading:** Apply smooth shading to every polygon of every mesh (`use_smooth = True`) so the 12–16 edge cage reads as a curved surface. Use sharp edges or edge marks only where a crisp edge is needed (armor plates, belt edges, hooves).

## 4. Mandatory N-Pass Silhouette-Driven Visual Iteration Loop (Default N = 6)
**Pass Count (`--p #`):** The default is **N = 6** passes. If the user's prompt contains `--p <number>` (e.g. `--p 3`, `--p 10`), use that number as N instead and do not ask for confirmation. **Before any modeling work, print exactly one line as the first thing in your reply:** `Passes: N (default)` when no flag was given, or `Passes: N (from --p)` when it was. Every "6"/"Pass 6"/"Passes 1–5" below means N / "Pass N" / "Passes 1 to N−1". Remove the `--p <number>` flag from the request before interpreting the rest of it.

**Pass Updates (`--u`):** If the user's prompt contains `--u`, print a one-line update in the chat immediately after finishing each pass, in the form `Pass K - [what was done]` (K = pass number, and the bracket summarizes the silhouette adjustments made, including the hip-width ratio). Remove the `--u` flag from the request before interpreting the rest of it. Without `--u`, report per-pass details only in the final summary.

You are **NOT done** after generating the first mesh. Before concluding any 3D modeling task, execute **N render-inspect-refine cycles** focused primarily on **outer silhouette accuracy**:
1. **Render Orthographic Silhouette & 3/4 Views:** Render strict **Orthographic Front (`-Y`)**, **Orthographic Side (`+X`)**, **Orthographic Top (looking down `-Z`)**, **Orthographic Bottom (looking up `+Z`)**, and **Perspective Three-Quarter** views to `renders/pass_0N_<view>.png` using high-contrast lighting/shading so the outer contour reads clearly against the background.
2. **Critique Outer Silhouette First:** Inspect the rendered PNGs and compare the outer contour against the target design or anatomical proportions:
   - **Front (`-Y`) Silhouette:** Check shoulder width, ribcage-to-waist taper, hip flare, thigh/calf muscle taper, arm thickness, and head/neck width ratio.
   - **⚠ Hip Width (Extra Attention):** Models have repeatedly come out **too narrow across the hips**. In every pass, measure the widest point of the pelvis/hips in the Orthographic Front view against the reference (pixel or unit width, as a ratio to shoulder width and total height) and widen the pelvis/hip stations' `x_scale` if the model is narrower. Keep the hip width consistent with the thigh socket placement. Report the measured hip-to-reference ratio in each pass.
   - **Side (`+X`) Silhouette:** Check spinal posture (neck forward tilt, upper-back curve, lumbar curve, glute projection, knee/calf curve) and confirm the figure does not look flat or pillar-like.
   - **Top & Bottom (`±Z`) Footprint:** Check each station's plan-view width and depth (torso, hips, shoulders, head, limbs) against any top/bottom reference, or against anatomical proportions if none exists. Confirm front/back (`Y`) offsets are not lopsided, the figure is not flat or pillar-like in plan, and the underside (feet soles, chin, crotch, cap topology) is clean with no open holes or pole-heavy fans.
   - **Topology & Seam Check:** Confirm clean limb socket transitions, smooth surface flow, and a seamless `X = 0` mirror weld.
3. **Targeted Station Adjustments:** Update cross-section station `(x_scale, y_scale, y_offset, z_height)` values and socket loops in the `bmesh` script to close any silhouette discrepancies, or loop-cut the affected region (section 3) if station tweaks alone cannot close them.
4. **N Passes:** Run **N iterations** (`Pass 1` through `Pass N`, default 6), then stop, and report the specific silhouette adjustments made in each pass.
5. **Textures Only on the Last Pass:** Passes 1 to N−1 are untextured modeling passes. Do not generate textures until Pass N (the last pass), after its geometry changes are final.

## 5. Textures From the Reference Images
Whenever a model is built from reference images, use **those same images** to also create its textures. This applies even if the request does not mention textures. Generate the textures on the last iteration (Pass N) only.
- **Geometry-Only References (`-geo`):** Any reference image with `-geo` in its file name is for **geometry only** (silhouette, proportions, topology). Use it in sections 0–4, but **never** for textures: do not project, sample, or derive any texture map from it. Build textures only from the other reference images.
- **Required Maps:** **Albedo**, **Emission**, **Roughness**, **Normal**, and **Depth** (height), each saved as a separate PNG in `models/<name>/textures/` as `<name>_<map>.png`.
- **UVs First:** UV unwrap the `+X` cage with clean seams before texturing.
- **Project From the References:** Align each reference view (front, side, back) with the model and project it onto the UVs, blending between views and filling areas no view covers. Albedo should have the baked-in lighting reduced. Derive the other maps from the same reference detail and material regions. Emission stays black where nothing in the references glows.
- **Color Space:** Albedo and Emission are sRGB; Roughness, Normal, and Depth are Non-Color. Save Depth as 16-bit.
- **Normal Map Orientation (always inverted):** Generated normal maps have repeatedly come out inverted, so **invert the Green (Y) channel** when writing `<name>_normal.png` (flip the sign of the Y gradient) so the map is correct for Blender's OpenGL-style Normal Map node. Check a lit render for dents reading as bumps (or the reverse) and flip if needed.
- **Material:** Connect Albedo, Emission, Roughness, and Normal to a Principled BSDF, and **also connect the Roughness texture to Metallic** (same image node output to both `Roughness` and `Metallic`). Keep Depth loaded in the material, and save the `.blend`.

## 6. Extra Accessory Meshes (`--xtra`)
**Switch:** Only if the user's prompt contains `--xtra`, you may add **separate meshes** for items, accessories, or non-human appendages that help match the reference silhouette (examples: backpacks, helmets, belts, bandoliers, pouches, wings, spikes, horns, tails, clothing/cloaks/skirts, armor plates). Remove the flag from the request before interpreting the rest of it. Without `--xtra`, everything stays one continuous manifold cage as in section 1 and this section does not apply.
- **Scope:** `--xtra` only lifts the "single mesh" rule for accessories. The body, limbs, and anything anatomically attached (arms, legs, head, neck) are still extruded from the main cage (section 2), never as separate objects.
- **NEVER use `--xtra` for body features:** Limbs, hands, fingers, feet, toes, ears, nose, eyes, mouth, lips, teeth/fangs, brows, chin, jaw, and every other facial or anatomical feature must be built on the main cage through extrusion and loop-cuts (sections 1–3), even when `--xtra` is given. Extras are only for separate items that are not part of the body (clothing, armor, belts, packs, helmets, hair/horns/wings/tails only when the user's `--xtra` request allows them as accessories, and similar). If a body feature needs more detail, loop-cut and extrude the cage; never add a separate mesh for it.
- **Box-Based Build (Relaxed Rules):** Extras are **not** bound by the ring-stack, 12–16-edge, or limb-patch rules of sections 1–2. Each extra **starts as a box (cube)** that is **loop-cut** (add edge loops wherever more resolution is needed) and has **any number of faces extruded at any point** (face extrusion, inset, edge/vertex moves, scaling) to reach the silhouette and details. Edit it directly with `bmesh` (`bmesh.ops.subdivide_edges` / loop cuts, `extrude_face_region`, `transform`, `scale`). Keep it one clean manifold mesh of quads (avoid large N-gons and pole-heavy triangle fans), with no metaballs, booleans, or generative modifiers (no `SUBSURF`). Use smooth shading (section 3) except where a crisp edge is needed.
- **Mirror (Optional):** An extra **may** be mirrored but does not have to be. If symmetrical, model one half and use a Mirror modifier (`use_clip`, `merge_threshold = 0.001`) with centerline vertices clamped to `x = 0`; or model the whole mesh with no Mirror. One-sided items (a single pouch, one bandolier strap, trailing cloth) are simply built whole.
- **Fit to the Reference:** Use the extras to close silhouette gaps that the main cage cannot (cape, backpack, wings, tail, flared skirt, bulky helmet). Position each from the reference crops and name it `<name>_<accessory>`. Parent every extra to the main body object, keep them above `Z = 0` with no floating gaps or unintended intersections (a snug overlap under straps/belts is fine), and state which extras were added and why in your reply.
- **Passes:** Extras are part of the model for the N-pass loop (section 4): render and measure them with the body in every pass, and refine them alongside it. Their station values are adjusted in the same targeted way.
- **Textures:** Texture extras on the last pass only, from the same reference images (never `-geo` images). Give each extra its own UV island(s) in the shared maps, or its own set `<name>_<accessory>_<map>.png`, and assign the same Principled BSDF setup (including the Roughness-to-Metallic link and inverted-Green normal rule from section 5).

## 7. Texture-Only Passes (`--tp N`)
`--tp N` in a request means run **N** extra passes that only improve texture quality.
- **No Geometry Changes:** Do not move, add, or remove vertices, or change the topology or modifier stack. UVs, projection, blending, filling, the five maps, and the material may change.
- **Order:** With a new build, these passes come after the last modeling pass. On an existing model, they are the only passes run.
- **Each Pass:** Render textured views (front, both sides, back, three-quarter, and close-ups of weak areas), compare them with the reference images, fix the worst texture problems, and report what changed.
