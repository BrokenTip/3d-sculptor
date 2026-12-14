## Blender 3D Modeling Standard (Mirrored 6–8 Sided Cylinder Extrusion + Subsurf)

When generating Blender Python scripts (`bpy` / `bmesh`) for any **medium-poly or high-poly** organic, character, creature, limb, vessel, or sculpted mesh, model the way a human 3D artist builds a symmetrical low-poly control cage and subdivides it:

### 1. Topology & Base Cage Rules
- **6–8 Sides Only:** Start every cylindrical form (torso, limbs, neck, tail, handles, barrels, organic forms) from a **6-sided or 8-sided** cylinder/circle (`segments=6` or `segments=8`). Never use high-segment cylinders (16, 24, 32+) for the base mesh.
- **8-Sided Centerline Rule for Symmetrical Bodies:** For symmetrical figures, torsos, or heads, use an **8-sided** base loop oriented so vertices sit directly on the `X = 0` centerline (`x = 0` front and back). Model only the `+X` half (`x >= 0`), leaving 4 quad spans per half-ring from front centerline to back centerline.
- **Extrude & Scale Workflow:** Build volume and silhouette exclusively by extruding boundary loops or end faces (`bmesh.ops.extrude_edge_only` or `bmesh.ops.extrude_face_region`) and translating, rotating, and scaling (`bmesh.ops.scale`) each new ring to match cross-sectional proportions (including non-uniform X/Y scaling for oval limbs/torsos).
- **Single Continuous Cage:** Keep connected anatomical or structural parts as one continuous manifold quad mesh. Never use metaballs (`METABALL`), high-res primitives, or boolean unions to block out connected forms.
- **Quad-Only Discipline:** Maintain clean quad edge loops along the extrusion axis. Cap ends cleanly with quad grids or inset-and-merge patterns rather than large N-gons or pole-heavy triangle fans where smooth shading is required.

### 2. Limb Branching & T-Pose Standard
- **Extrude Limbs Directly from Torso Quads:** Never create separate limb objects or floating cylinders. Select or inset a `+X` lateral quad on the upper torso (shoulder) or lower pelvis (hip), round its 4 vertices into a clean quad socket, and extrude outward station-by-station (shoulder/hip → upper limb → elbow/knee joint loop → lower limb → wrist/ankle → hand/foot).
- **Default T-Pose for Characters & Bipeds/Humanoids:** Unless a specific pose is requested, build all characters and figures in a strict **T-pose**:
  - Body standing upright along `+Z` (feet resting on `Z = 0`), facing `-Y` (Blender's standard Front View).
  - Arms extruded horizontally straight out along `+X` (mirrored to `-X`) at shoulder height, palms facing `-Z` (downward).
  - Legs extruded straight down along `-Z` from the pelvis sockets, slightly separated from the `X = 0` centerline so inner thighs do not merge into the mirror plane.
- **Joint Loop Placement:** Place a dedicated edge loop (or tight 2-loop pair) at every anatomical bend—shoulders, elbows, wrists, hips, knees, and ankles—so the mesh is immediately rig-ready.

### 3. Symmetry, Subdivision & Modifier Stack
- **Mirror Modifier First:** For any bilaterally symmetrical object or character:
  - Model only the `+X` side (`x >= 0`), clamping all centerline vertices strictly to `v.co.x = 0.0` so no seam gap or overlap occurs.
  - Never create interior faces along the `X = 0` symmetry plane (delete any faces whose vertices all have `abs(v.co.x) < 1e-5`).
  - Add a **Mirror** modifier (`mirror = obj.modifiers.new("Mirror", "MIRROR")`) **before** Subdivision Surface, with `use_axis = (True, False, False)`, `use_clip = True`, and `merge_threshold = 0.001`.
- **Smooth via Subsurf, Not Base Density:** Add a **Subdivision Surface** modifier (`subsurf = obj.modifiers.new("Subsurf", "SUBSURF")`) **after** the Mirror modifier with `levels=2` (viewport) and `render_levels=2` or `3`, paired with smooth shading (`mesh.polygons.foreach_set("use_smooth", ...)`).
- **Supporting Loops for Sharpness:** Where crisp edges, creases, joints, or flat bases are needed, add proximity edge loops (extra short extrusions or `bmesh.ops.bevel` with `segments=2`) on the 6–8 sided cage rather than increasing radial segment count.

### 4. Script Implementation Checklist
1. Define torso/head cross-section stations along `+Z` and limb extrusion stations (`+X` for arms, `-Z` for legs) as structured lists before generating geometry.
2. Construct the base 8-sided half-torso (`x >= 0`), extrude the neck/head along `+Z`, and extrude arms (`+X`) and legs (`-Z`) directly from lateral/bottom torso quads in T-pose.
3. Clamp centerline vertices to `x = 0.0`, delete any interior faces on `X = 0`, recalculate outward normals (`bmesh.ops.recalc_face_normals`), and free the `bmesh` after writing to `bpy.data.meshes`.
4. Add `MIRROR` (with clipping enabled) first, then `SUBSURF`, enable smooth shading, and apply object transforms.
