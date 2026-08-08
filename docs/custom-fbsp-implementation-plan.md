# Custom FBSP Support in `ericw-tools`

## Implementation masterplan for a private, Q3-map-capable, lightstyle-aware BSP target

**Repository:** `WatIsDeze/ericw-tools`  
**Target:** a custom FBSP variety consumed by the project’s own Q2RTX fork  
**Status:** planning baseline  

> This document defines an implementation path for a project-owned FBSP format. It does not claim binary compatibility with every format called FBSP, RBSP, Qfusion BSP, Raven BSP, or Call of Duty D3DBSP. External compatibility must be verified from the exact target engine’s source and loader.

---

## 1. Objective and recommended architecture

The goal is to extend `ericw-tools` so that it can:

- parse Quake 3-style Valve 220 brush maps;
- parse `patchDef2` and `patchDef3` surfaces;
- compile ordinary brushes into a surface-oriented BSP;
- emit native patch surfaces rather than fake brushes;
- preserve materials/shaders and entity data;
- associate each final render surface with one or more lightstyle IDs;
- support runtime/ray-traced lighting in the private Q2RTX fork;
- optionally add baked-light data later without redesigning surface identity.

The recommended architecture is:

```text
.map parser
    |
    +-- brushes
    +-- patches
    +-- entities/material metadata
    |
shared brush geometry / CSG / BSP tree / portals
    |
    +-- existing Q1/Q2/Qbism surface emitter
    +-- custom FBSP surface emitter
    |
    +-- existing BSP writers
    +-- custom FBSP writer
```

Do not convert Q3 patches into Q2 `mface_t` objects. Q2 faces are edge-based planar faces; patches need a draw-vertex/draw-index/surface representation.

---

## 2. Status and dependency order

### Discovery completed

- [x] `ericw-tools` has separate Q1, Q2, Qbism, generic BSP, and BSPX abstractions.
- [x] Valve 220 brush texture parsing already exists in `common/mapfile.cc`.
- [x] The map AST currently stores brushes but no first-class patches.
- [x] The generic `mbsp_t` is Q1/Q2-oriented and has no native draw-surface model.
- [x] `qbsp/writebsp.cc` moves the compiler result into a target BSP format.
- [x] Existing BSPX code can support optional private extensions.

### Blocked decisions

- [ ] Exact binary compatibility target for the private engine.
- [ ] Whether the output must load in an existing external FBSP/RBSP engine.
- [ ] Exact style model: four fixed IDs, variable-length IDs, or style layers.
- [ ] Patch collision policy.
- [ ] Whether patches affect visibility/portal generation.
- [ ] Whether lighting is runtime-only or includes compiler-generated data.

### Intentional first-version skips

- [ ] Full q3map2 shader-script compatibility. The private renderer can resolve material names and project-specific flags.
- [ ] Exact Q3 lightmap packing and lightgrid generation. The initial requirement is surface-to-lightstyle association.
- [ ] Call of Duty `d3dbsp` compatibility. It is a separate proprietary format family.
- [ ] Unverified compatibility with standard Qfusion FBSP or Raven RBSP.
- [ ] Q3 terrain-specific surface types; patches are the first curved-surface target.

### Milestones

- [ ] M0 — Freeze the custom FBSP contract.
- [ ] M1 — Add Q3 patches to the map AST.
- [ ] M2 — Add a surface-oriented intermediate representation.
- [ ] M3 — Add custom FBSP structures and I/O.
- [ ] M4 — Emit planar brush surfaces.
- [ ] M5 — Emit native patch surfaces.
- [ ] M6 — Emit surface/lightstyle metadata.
- [ ] M7 — Integrate visibility, entities, models, and collision.
- [ ] M8 — Integrate runtime and optional baked lighting.
- [ ] M9 — Add validation, documentation, and release tooling.

---

## 3. M0 — Freeze the custom FBSP contract

Before implementation, create a companion binary specification shared by compiler and engine developers.

### 3.1 Format identity

Use a project-specific identity during development. Do not make an incompatible file look like ordinary Q3, RBSP, or FBSP and rely on the loader to guess.

Define:

```text
ident
version
endianness
feature flags
lump count
lump directory structure
```

Every loader must reject unsupported major versions and validate all offsets, lengths, counts, and indexes.

### 3.2 Core lumps

A practical first target can use the following conceptual lumps:

```text
entities
materials/shaders
planes
nodes
leafs
leafsurfaces
leafbrushes
models
brushes
brushsides
drawverts
drawindexes
surfaces
visibility
surface styles
optional lighting
optional patch metadata
```

The exact numeric order is part of the specification. Do not copy Q3 numbering accidentally if the structures differ.

### 3.3 Core surface types

At minimum define:

```text
planar polygon
triangle list
native patch
```

Reserve numeric values for future types, but reject unknown types unless the engine has an explicit skip policy.

### 3.4 Patch contract

Specify:

- control-point matrix order;
- width/height semantics;
- valid dimensions and maximum dimensions;
- `patchDef2` versus `patchDef3` behavior;
- control-point texture-coordinate storage;
- world/model coordinate policy;
- whether patches can belong to inline models;
- whether patches affect visibility;
- whether patches are renderable, collidable, and shadow-casting independently.

Recommended initial behavior:

```text
store original control grid;
renderer tessellates at load time;
patches do not seal the world;
collision is an explicit separate policy.
```

### 3.5 Lightstyle contract

Recommended first version:

```text
up to four uint8 style IDs per serialized render surface
255 = unused slot
```

Do not assume standard Q3 has native Q2-style slots. If more than four styles may be required, use variable-length records from version 1.

### 3.6 M0 completion criteria

- [ ] Header and lump table documented.
- [ ] Every structure has fixed-width field definitions.
- [ ] Byte order and alignment rules documented.
- [ ] Count/offset limits documented.
- [ ] Surface type table documented.
- [ ] Style semantics documented.
- [ ] Invalid-file rejection rules documented.
- [ ] One hand-authored binary fixture exists.
- [ ] The private engine can identify and reject the fixture correctly.

---

## 4. M1 — Add Q3 patches to the map AST

Likely files:

```text
include/common/mapfile.hh
common/mapfile.cc
```

### 4.1 Add first-class patch types

Use a representation similar to:

```cpp
struct patch_control_point_t
{
	qvec3d xyz;
	qvec2d st;
};

enum class patch_type_t
{
	patch_def2,
	patch_def3,
};

struct patch_t
{
	parser_source_location location;
	patch_type_t type = patch_type_t::patch_def2;
	std::string texture;
	int32_t contents = 0;
	int32_t surface_flags = 0;
	int32_t value = 0;
	uint32_t width = 0;
	uint32_t height = 0;
	std::vector<patch_control_point_t> control_points;
};
```

Add patches to entities:

```cpp
std::vector<brush_t> brushes;
std::vector<patch_t> patches;
```

If stable source ordering is needed, also retain an ordered primitive list using `std::variant`.

### 4.2 Parser dispatch

Inside an entity, after the opening primitive brace:

1. peek the next token;
2. dispatch `patchDef2` and `patchDef3` to patch parsing;
3. dispatch all other primitives to existing brush parsing;
4. require every expected closing delimiter;
5. report source locations on malformed input.

Do not skip nested patch data as unknown content.

### 4.3 Patch header and matrix validation

Parse:

```text
( width height contents flags value ... )
```

Validate:

- dimensions are positive;
- dimensions do not exceed a configured maximum;
- `width * height` cannot overflow `size_t`;
- exactly that many control points are present;
- all numeric values are finite;
- unsupported optional fields are rejected or preserved explicitly.

### 4.4 Control-point ordering

Add an asymmetric 3×3 fixture with unique positions and unique `s,t` values. Verify that the in-memory matrix is not transposed or reversed.

### 4.5 Coordinate policy

Choose exactly one place to apply entity origins and transformations. Recommended:

```text
surface IR contains final world/model-space coordinates;
source entity origin remains available as metadata;
```

Test worldspawn and at least one moved inline model to prevent double application.

### 4.6 Valve 220

Reuse the existing brush-side Valve 220 parser. Add tests for:

- two projection axes;
- shifts;
- rotation;
- scales;
- texture name;
- derived texture vectors.

Patch `s,t` values are explicit control-point values and do not use brush-side Valve 220 projection axes.

### 4.7 M1 completion criteria

- [ ] Existing Q2 map parsing is unchanged.
- [ ] A minimal Valve 220 Q3 brush map parses.
- [ ] `patchDef2` parses.
- [ ] `patchDef3` parses.
- [ ] Malformed patches fail with useful diagnostics.
- [ ] Dimensions and control points survive round-trip/export tests.
- [ ] Existing tests remain green.

---

## 5. M2 — Add a surface-oriented intermediate representation

Likely new files:

```text
include/qbsp/surface_ir.hh
qbsp/surface_ir.cc
```

### 5.1 Suggested types

```cpp
enum class surface_type_t
{
	planar,
	triangle_list,
	patch,
};

struct surface_vertex_t
{
	qvec3f xyz;
	qvec2f st;
	qvec2f lightmap_st;
	qvec3f normal;
	std::array<uint8_t, 4> color{255, 255, 255, 255};
};

struct surface_style_set_t
{
	std::array<uint8_t, 4> styles{255, 255, 255, 255};
};

struct surface_ir_t
{
	surface_type_t type;
	uint32_t shader_index;
	uint32_t first_vertex;
	uint32_t vertex_count;
	uint32_t first_index;
	uint32_t index_count;
	uint32_t patch_width;
	uint32_t patch_height;
	int32_t model_index;
	surface_style_set_t styles;
	contentflags_t contents;
	surfflags_t surface_flags;
};
```

The final design may use separate arrays for style, source, collision, and material metadata.

### 5.2 Ownership

The IR must own or reference final:

```text
vertices
indexes
surfaces
materials/shaders
style metadata
patch source metadata
```

It must not depend on temporary windings that are freed after BSP construction.

### 5.3 Planar brush surfaces

For every visible brush side:

1. obtain its final winding;
2. discard tiny/degenerate windings using existing policies;
3. calculate the normal;
4. calculate texture coordinates from resolved texture vectors;
5. triangulate deterministically;
6. append vertices and indexes;
7. emit a surface record;
8. assign material and initial style metadata.

Start without aggressive vertex sharing. Correctness comes before compression.

### 5.4 Patch surfaces

For every patch:

1. apply the chosen coordinate policy;
2. append control points in the documented order;
3. emit a native patch surface;
4. set width/height;
5. preserve `s,t`;
6. assign material/style/source metadata;
7. optionally generate a separate collision mesh.

### 5.5 Surface identity

The final surface ID must be the position in the serialized draw-surface array:

```text
surface ID = final serialized surface index
```

Style metadata and runtime ray-tracing triangles must reference this ID.

---

## 6. M3 — Add the custom FBSP concrete format

Likely files:

```text
include/common/bspfile_fbsp.hh
common/bspfile_fbsp.cc
include/common/bspfile.hh
common/bspfile.cc
```

### 6.1 Concrete container

Add a dedicated concrete type rather than forcing the format through Q2 structures:

```cpp
struct fbsp_t
{
	std::vector<fbsp_model_t> models;
	std::vector<fbsp_shader_t> shaders;
	std::vector<fbsp_plane_t> planes;
	std::vector<fbsp_node_t> nodes;
	std::vector<fbsp_leaf_t> leafs;
	std::vector<uint32_t> leafsurfaces;
	std::vector<uint32_t> leafbrushes;
	std::vector<fbsp_brush_t> brushes;
	std::vector<fbsp_brushside_t> brushsides;
	std::vector<fbsp_drawvert_t> drawverts;
	std::vector<uint32_t> drawindexes;
	std::vector<fbsp_surface_t> surfaces;
	std::vector<uint8_t> visibility;
	std::vector<fbsp_surface_style_t> surface_styles;
	std::string entities;
};
```

Use the actual contract-defined structures and names once M0 is complete.

### 6.2 Registration

Update:

- `bspdata_t` variant;
- concrete format declaration;
- `bspversions`;
- load detection;
- write dispatch;
- format printing;
- `bspinfo`;
- `bsputil` lookup.

### 6.3 Serialization safety

Add:

- fixed-width fields;
- structure-size assertions;
- checked multiplication for counts and sizes;
- file-size bounds checking;
- invalid-index checking;
- maximum-count checks;
- lump overlap checks;
- patch width/height checks;
- shader/style index checks.

Do not rely on native compiler packing. Serialize fields explicitly if the project’s stream helpers do not guarantee the required layout.

### 6.4 Patch encoding

Recommended first version:

```text
patch surface stores original control points in drawverts;
patch width/height identify the matrix;
engine tessellates at runtime.
```

If both control-grid and pre-tessellated forms are supported, add an explicit surface flag or format feature bit.

---

## 7. M4 — Emit planar brush surfaces

Likely files:

```text
qbsp/fbsp_surface.cc
qbsp/fbsp_write.cc
qbsp/writebsp.cc
```

### 7.1 Keep Q2 and FBSP emitters separate

Reuse brush geometry and BSP construction, but introduce a separate FBSP surface emitter. Do not add conditionals throughout Q2 edge/surfedge emission.

### 7.2 Visibility/material policy

Document whether each category is emitted:

- normal faces;
- sky;
- nodraw;
- hint/skip;
- water/translucent;
- mirrors;
- detail walls;
- collision-only faces.

The FBSP target may map these to material/content flags without using Q2 texture-info semantics.

### 7.3 Triangulation

Begin with deterministic fan triangulation for convex windings:

```text
(v0, v1, v2)
(v0, v2, v3)
...
```

If generated polygons can be non-convex, use a robust triangulator or ensure the compiler supplies convex surfaces.

### 7.4 Texture coordinates and normals

Choose and document whether `s,t` are raw world-unit coordinates or normalized coordinates. The private renderer and compiler must agree.

Initially store face normals. Add smoothing/phong support later through an explicit policy.

### 7.5 Leaf surfaces

Recommended structure:

```text
surfaces are global;
leafsurfaces stores surface indexes;
multiple leaves may reference one surface.
```

Validate every leafsurface index during writing and loading.

### 7.6 Inline models

For each brush entity:

- generate a model record;
- emit model-local or world-space surfaces according to the contract;
- preserve origin semantics;
- calculate bounds;
- support patches in the same model if required;
- keep source entity/model IDs for debugging.

---

## 8. M5 — Emit native patch surfaces

### 8.1 Native mapping

Each parsed patch should become one surface record containing:

```text
surface type = patch
shader/material index
first vertex
vertex count
patch width
patch height
control-point xyz
control-point st
contents/surface flags
model/entity association
```

Do not make the fake `func_detail` brush the primary representation.

### 8.2 Runtime tessellation

For a quadratic 3×3 patch:

```text
B(u,v) = sum(i=0..2) sum(j=0..2)
         Bernstein2(i,u) * Bernstein2(j,v) * P[i][j]
```

For larger Q3-style grids, split into 3×3 quadratic subpatches with shared boundaries.

The evaluator must define:

- parameter range;
- endpoint handling;
- subdivision count/LOD;
- winding direction;
- normal calculation;
- texture interpolation.

### 8.3 Bounds

At minimum, bound all control points. For stronger correctness, account for interior Bezier extrema or conservatively expand the bound.

Incorrectly small bounds cause culling and shadow errors.

### 8.4 Normals

Use analytic derivatives when evaluating:

```text
dP/du
dP/dv
normal = normalize(cross(dP/du, dP/dv))
```

Provide a fallback for degenerate derivatives.

### 8.5 Parent surface identity

Every runtime tessellated triangle must retain the serialized parent surface ID. This is required for:

- style lookup;
- material lookup;
- debugging;
- ray-tracing hit attribution;
- optional baked-light lookup.

---

## 9. M6 — Emit surface/lightstyle metadata

### 9.1 Fixed four-style version

A simple dedicated lump can contain:

```cpp
struct fbsp_surface_styles_header_t
{
	uint32_t version;
	uint32_t surface_count;
};

struct fbsp_surface_styles_entry_t
{
	std::array<uint8_t, 4> styles;
};
```

Use `255` for unused slots. Keep this separate from optional baked-light payloads.

### 9.2 Variable-style version

If arbitrary style counts are needed:

```text
surface entry:
    first_style
    style_count

packed style ID array
```

Do not silently change from fixed to variable layout. Add a new version or feature flag.

### 9.3 Style source mapping

Define how input maps to style IDs:

- entity `style` keys;
- named style groups;
- compiler-generated groups;
- material defaults;
- project light database.

Keep style IDs separate from light entity IDs and current brightness/animation state.

### 9.4 Fragment inheritance

If one source face is split into multiple surfaces, all fragments should inherit the source style set unless a later lighting pass intentionally changes it.

### 9.5 Validation

Test:

- default style 0;
- four active styles;
- unused slots;
- fragments from one source face;
- patch styles;
- inline-model styles;
- count mismatch and invalid IDs.

---

## 10. M7 — Visibility, entities, models, and collision

### 10.1 Visibility

The existing portal/visibility code can be reused only after verifying that custom node/leaf/cluster semantics match its assumptions.

Define:

- solid leaf behavior;
- empty leaf behavior;
- cluster numbering;
- PVS encoding;
- leafsurface semantics;
- detail behavior.

### 10.2 Patch visibility policy

Recommended initial policy:

```text
patches render but do not seal the world;
optional compiler-only occluders can be added later.
```

Do not convert curved surfaces into structural brushes merely to force them into portal generation.

### 10.3 Collision policy

Keep these independent:

```text
renderable
collidable
casts_shadow
```

Initial options:

- no patch collision;
- conservative bounds/hull;
- tessellated triangle collision;
- engine mesh collision.

A `func_detail` proxy, if used, must be explicit and separately identified from the render patch.

### 10.4 Navigation/movement audit

If the target engine uses monster navigation or hull movement, evaluate patch/proxy interactions with:

- slopes;
- stairs;
- walkable normals;
- step-up/step-down limits;
- cornering;
- hull center/origin assumptions.

Do not let a render-only proxy accidentally become navigation geometry.

---

## 11. M8 — Lighting integration

### 11.1 Runtime/ray-traced path

The minimum required runtime path is:

```text
ray-tracing primitive
    -> parent FBSP surface index
    -> surface style entry
    -> current runtime style state
```

For patches, all tessellated triangles inherit the parent surface’s style set.

### 11.2 Optional baked-light path

If baked lighting is later required, define a new payload rather than copying Q2 `lightofs` semantics blindly:

```text
surface index
style list
sample dimensions
sample data or atlas coordinates
```

Possible implementations include per-surface blocks, a shared atlas, or engine-specific irradiance data.

### 11.3 Compiler lighting adapter

If the existing `light` tool is reused, add a surface adapter:

```text
FBSP surface IR -> light tracing geometry
```

For patches, use tessellated sampling geometry or analytic intersection. Do not assume every surface has a Q2 plane/edge chain.

### 11.4 Style defaults

Define:

```text
style 0 = default/always-on style
255 = unused
```

Do not use zero as an unused sentinel.

---

## 12. M9 — Tool integration

### `qbsp`

Add a target option such as:

```text
-fbsp
```

It must select:

- the custom target;
- material policy;
- patch policy;
- visibility policy;
- collision defaults;
- style defaults.

Reject conflicting target flags rather than choosing an arbitrary winner.

### `vis`

Ensure `vis` can either:

- operate on the custom format;
- convert safely through a documented intermediate;
- or reject unsupported operation without damaging the file.

Preserve custom surface/style data on every rewrite.

### `light`

Either implement a custom FBSP surface adapter or explicitly support a runtime-lighting workflow in which the tool leaves the lighting payload untouched.

### `bspinfo`

Report:

- identity/version;
- lump names/counts/sizes;
- surface counts by type;
- patch dimensions;
- material count;
- style count and active slots;
- model/leafsurface counts;
- feature flags.

### `bsputil`

Support:

- `--check`;
- model information;
- extraction of custom lumps;
- removal of experimental extensions;
- rewrite without losing the custom core format.

---

## 13. Testing strategy

### 13.1 Unit tests

Add tests for:

- header/lump serialization;
- structure sizes;
- overflow and bounds checks;
- material indexes;
- surface ranges;
- patch dimensions;
- control-point ordering;
- Bezier evaluation;
- style serialization;
- style inheritance.

### 13.2 Map fixtures

Create fixtures for:

1. one Valve 220 brush;
2. one 3×3 `patchDef2`;
3. one 3×3 `patchDef3`;
4. one 5×3 patch;
5. multiple patches in one entity;
6. mixed brushes and patches;
7. nonzero entity origin;
8. inline-model patch;
9. malformed delimiters;
10. oversized dimensions;
11. invalid numeric tokens;
12. multiple style assignments.

### 13.3 Golden output

Compare decoded semantics rather than raw bytes where ordering may legitimately evolve. Record:

- header identity/version;
- lump offsets/lengths;
- counts;
- surface-type counts;
- patch dimensions;
- style entries;
- checksums of stable payloads.

### 13.4 Engine tests

Test:

- empty map load;
- one planar surface;
- one patch;
- mixed geometry;
- patch orientation;
- texture coordinates;
- bounds/culling;
- inline-model origin;
- style lookup and animation;
- ray-tracing parent IDs;
- collision/shadow policies;
- unsupported feature errors.

### 13.5 Regression tests

Run all existing Q1/Q2/Qbism tests after every FBSP change. Confirm that Valve 220 parser changes do not alter established Q2 output unexpectedly and that tools preserve existing BSPX data.

---

## 14. Common failure modes

### Fake-brush patches

Do not use a brush as the semantic patch representation. A brush may be an optional compiler/runtime proxy only.

### Lossy `mbsp_t` conversion

Do not pass patches through Q2 faces. This loses dimensions, control points, shader identity, and surface identity.

### Unverified external compatibility

Do not call the output Qfusion-compatible, Raven-compatible, or standard FBSP-compatible until the exact binary layout and loader behavior have been verified.

### Unstable surface IDs

Do not key styles by pointer, source line, or unordered-container iteration. Use final serialized surface index.

### Dropped custom data

All tools that rewrite the BSP must preserve custom lumps and fields, or reject the operation clearly.

### Double transforms

Apply entity origin exactly once and test worldspawn and inline models.

### Incorrect patch matrix order

Use an asymmetric fixture with unique positions and UVs.

### Incorrect bounds

Use conservative bounds and test interior Bezier extrema.

### Style/light identity confusion

Keep stable style IDs separate from light entity IDs and current runtime brightness.

---

## 15. Recommended source-file breakdown

### Map parsing

```text
include/common/mapfile.hh
common/mapfile.cc
```

Add patch types, entity patch storage, parsing, writing, validation, and tests.

### Surface IR

```text
include/qbsp/surface_ir.hh
qbsp/surface_ir.cc
```

Add draw vertices, indexes, surfaces, materials, style data, and source mappings.

### Format

```text
include/common/bspfile_fbsp.hh
common/bspfile_fbsp.cc
```

Add identity/version, headers, lumps, concrete container, serializers, validation, load/write dispatch, and format registration.

### QBSP output

```text
qbsp/fbsp_surface.cc
qbsp/fbsp_write.cc
qbsp/writebsp.cc
```

Add planar and patch emitters, leafsurface references, models, and style output.

### Settings/tools

```text
include/qbsp/qbsp.hh
qbsp/qbsp.cc
bspinfo/main.cc
bsputil/bsputil.cc
vis/vis.cc
light/...
```

Add target selection, inspection, preservation, and optional visibility/lighting support.

### Tests

```text
tests/test_mapfile_*.cc
tests/test_qbsp_fbsp.cc
tests/maps/...
```

---

## 16. Suggested commit sequence

1. `mapfile: add first-class patch AST types`
2. `mapfile: parse patchDef2 and patchDef3`
3. `tests: add Valve 220 and patch fixtures`
4. `qbsp: add surface-oriented intermediate representation`
5. `common: add custom FBSP structures and serializers`
6. `common: register custom FBSP format`
7. `qbsp: emit planar FBSP brush surfaces`
8. `qbsp: emit native FBSP patch surfaces`
9. `qbsp: emit leafsurface and model references`
10. `qbsp: emit surface-style metadata`
11. `bspinfo: inspect custom FBSP`
12. `vis: preserve or support custom FBSP visibility`
13. `light: add FBSP surface-light adapter`
14. `tests: add golden files and corruption cases`
15. `docs: document custom FBSP workflow and binary contract`

Keep this plan’s status lists updated in dependency order. Mark completed work as done, blockers as blocked, and intentional skips with rationale.

---

## 17. Definition of done

### Compiler

- [ ] `qbsp -fbsp` accepts the documented Valve 220 map subset.
- [ ] Existing Q2/Qbism targets remain functional.
- [ ] Brush faces become native FBSP draw surfaces.
- [ ] `patchDef2` becomes a native patch surface.
- [ ] `patchDef3` becomes a native patch surface or has a documented rejection.
- [ ] Materials/shaders are indexed.
- [ ] Models, leaves, brushes, brushsides, and leafsurface references validate.
- [ ] Surface IDs are deterministic.
- [ ] Styles are emitted for every render surface.
- [ ] Unsupported features are rejected rather than silently dropped.

### Format

- [ ] Header and lump directory are versioned.
- [ ] Counts, offsets, lengths, and indexes are validated.
- [ ] Every field is documented.
- [ ] The identity cannot be mistaken for another target.
- [ ] Reserved/empty lumps have defined behavior.

### Engine

- [ ] The private Q2RTX fork loads the format.
- [ ] Planar surfaces render.
- [ ] Patches render with correct orientation and UVs.
- [ ] Patch bounds and culling are correct.
- [ ] Runtime geometry retains parent surface IDs.
- [ ] Style lookup works for planar and patch surfaces.
- [ ] Collision and shadow behavior is explicit and tested.
- [ ] Unsupported feature flags produce useful errors.

### Tooling

- [ ] `bspinfo` reports custom FBSP contents.
- [ ] `bsputil --check` validates custom files.
- [ ] `vis` preserves or explicitly rejects custom files.
- [ ] `light` preserves or explicitly supports the custom lighting workflow.
- [ ] Existing Q2/Qbism regression tests pass.

---

## 18. Final implementation direction

The safest path is:

```text
1. Freeze a private binary contract.
2. Add Q3 patches to the map AST.
3. Add a surface-oriented IR.
4. Add a concrete custom FBSP container and safe serializers.
5. Reuse brush CSG/BSP construction.
6. Add a separate FBSP planar-surface emitter.
7. Add native patch surfaces.
8. Add a dedicated surface-style table.
9. Add engine loading and runtime patch tessellation.
10. Add collision, shadows, visibility, and baked lighting independently.
```

The key invariants are:

```text
Q3 patches remain first-class surfaces.
Q2/Qbism faces are not a lossy FBSP intermediate.
Surface IDs are final serialized draw-surface indexes.
Lightstyle metadata is independent of optional baked-light data.
External compatibility is claimed only after binary verification.
Compiler-only proxies are separate from render surfaces.
Tools preserve custom data when rewriting the BSP.
```

Once stable, the same surface IR can support additional verified writers:

```text
surface IR
    +-- custom project FBSP
    +-- verified RBSP-compatible target
    +-- verified external FBSP-compatible target
    +-- future native Q3 target
```
