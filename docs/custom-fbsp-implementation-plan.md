# Custom FBSP Support in `ericw-tools`

## Implementation masterplan for a private Q3-map-capable BSP with native 255-style surface metadata

**Repository:** `WatIsDeze/ericw-tools`  
**Target:** a custom FBSP variety consumed by the project’s own Q2RTX fork  
**Status:** planning baseline, revised to make 255-lightstyle support part of the official BSP format

> This document defines a project-owned FBSP format. It does not claim binary compatibility with every format called FBSP, RBSP, Qfusion BSP, Raven BSP, or Call of Duty D3DBSP. External compatibility must be verified from the exact target engine’s source and loader.

---

## 1. Objective and architectural direction

Extend `ericw-tools` so it can:

- parse Quake 3-style Valve 220 brush maps;
- parse `patchDef2` and `patchDef3` surfaces;
- compile brushes into a surface-oriented BSP;
- emit native patch surfaces rather than fake brushes;
- preserve materials/shaders and entities;
- associate every final render surface with any of the **255 valid lightstyle IDs**;
- make that association part of an official core FBSP lump, not BSPX;
- support runtime/ray-traced lighting in the private Q2RTX fork;
- optionally add baked-light data later without changing surface identity.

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

The revised lightstyle decision is deliberately structural:

```text
FBSP core surface data
    +-- surfaces lump
    +-- official surface-styles lump
         +-- all 255 valid style IDs supported
         +-- no BSPX dependency
```

BSPX may still be used for unrelated optional experiments, but the required lightstyle relationship is no longer an extension or optional lump.

---

## 2. Lightstyle decision — normative

### 2.1 Valid style namespace

The custom FBSP format reserves one byte for a lightstyle ID:

```text
valid lightstyles: 0..254 inclusive
unused/sentinel:   255
```

This provides **255 usable lightstyles** while retaining `255` as an unambiguous unused marker. The compiler and engine must reject or normalize any input style outside `0..254`.

Style `0` is the default/always-on style unless the engine contract explicitly changes that behavior.

### 2.2 Official core-lump requirement

The style relationship is part of the official custom FBSP format:

```text
surface_styles
```

It must appear in the format’s primary lump directory and must be preserved by every FBSP-aware reader/writer. It must not be emitted only as:

```text
BSPX
```

It must not be required to reconstruct the relationship from entity strings, shader names, or source-map ordering.

### 2.3 Sparse, ordered representation

Do not place a fixed `uint8_t styles[255]` array directly in every surface unless profiling proves that the memory cost is acceptable. That would consume 255 bytes per surface even when most surfaces use only style 0.

Use an official sparse lump with two structures:

```cpp
struct fbsp_surface_styles_header_t
{
	uint32_t version;
	uint32_t surface_count;
	uint32_t style_id_count;
	uint32_t reserved;
};

struct fbsp_surface_styles_entry_t
{
	uint32_t first_style;
	uint16_t style_count;
	uint16_t flags;
};
```

The lump then contains:

```text
header
surface_count entries
style_id_count uint8 style IDs
```

For surface `i`:

```text
style IDs = style_ids[entries[i].first_style ..
                      entries[i].first_style + entries[i].style_count)
```

Rules:

- `style_count` is at most 255;
- every style ID is in `0..254`;
- duplicate style IDs on one surface are invalid in version 1;
- style order is preserved;
- the first style may be treated as the primary style if the engine needs one;
- an empty list is legal for an explicitly unlit/non-lightmapped surface;
- ordinary lit surfaces should normally contain style `0` unless a documented material policy says otherwise.

This representation supports all 255 styles, remains compact for normal maps, and leaves room for future per-surface flags.

### 2.4 Surface-reference invariant

The `surfaces` lump remains the authoritative source of surface identity:

```text
surface ID = serialized surface-array index
```

The official `surface_styles` lump must contain exactly one entry for every serialized surface, even when that entry has `style_count == 0`.

This makes validation simple:

```text
surface_styles.surface_count == surfaces.count
```

The runtime mapping is:

```text
render surface index
    -> surface_styles entry
    -> packed style IDs
    -> current runtime lightstyle state
```

For runtime-tessellated patches, every generated triangle retains its parent surface index.

---

## 3. Status and dependency order

### Discovery completed

- [x] `ericw-tools` has separate Q1, Q2, Qbism, generic BSP, and BSPX abstractions.
- [x] Valve 220 brush texture parsing already exists in `common/mapfile.cc`.
- [x] The map AST currently stores brushes but no first-class patches.
- [x] The generic `mbsp_t` is Q1/Q2-oriented and has no native draw-surface model.
- [x] `qbsp/writebsp.cc` moves compiler data into a target BSP format.
- [x] Existing BSPX code can support optional private extensions.
- [x] The lightstyle requirement has been moved from optional BSPX metadata into the planned FBSP core format.

### Blocked decisions

- [ ] Exact binary identity/version accepted by the private engine.
- [ ] Whether output must load in an existing external FBSP/RBSP engine.
- [ ] Whether style order is meaningful to the lighting implementation.
- [ ] Patch collision policy.
- [ ] Whether patches affect visibility/portal generation.
- [ ] Whether lighting is runtime-only or includes compiler-generated data.

### Intentional first-version skips

- [ ] Full q3map2 shader-script compatibility. The private renderer can resolve material names and project-specific flags.
- [ ] Exact Q3 lightmap packing and lightgrid generation. The initial requirement is surface-to-lightstyle association.
- [ ] Call of Duty `d3dbsp` compatibility. It is a separate proprietary format family.
- [ ] Unverified compatibility with standard Qfusion FBSP or Raven RBSP.
- [ ] Q3 terrain-specific surface types; patches are the first curved-surface target.
- [ ] BSPX storage for required surface-style relationships. Rationale: styles are now normative core FBSP data.

### Milestones

- [ ] M0 — Freeze the custom FBSP contract, including the official 255-style lump.
- [ ] M1 — Add Q3 patches to the map AST.
- [ ] M2 — Add a surface-oriented intermediate representation.
- [ ] M3 — Add custom FBSP structures and I/O.
- [ ] M4 — Emit planar brush surfaces.
- [ ] M5 — Emit native patch surfaces.
- [ ] M6 — Emit and validate the official 255-style lump.
- [ ] M7 — Integrate visibility, entities, models, and collision.
- [ ] M8 — Integrate runtime and optional baked lighting.
- [ ] M9 — Add validation, documentation, and release tooling.

---

## 4. M0 — Freeze the custom FBSP contract

Create a companion binary specification shared by compiler and engine developers.

### 4.1 Format identity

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

### 4.2 Core lumps

A practical first target can use:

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
surface_styles
visibility
optional lighting
optional patch metadata
```

`surface_styles` is a required official lump in version 1. It is not a BSPX lump.

The exact numeric order is part of the specification. Do not copy Q3 numbering accidentally if the structures differ.

### 4.3 Official style-lump layout

Version 1 must document:

```text
lump header
surface entry array
packed style-ID array
```

Recommended layout:

```cpp
struct fbsp_surface_styles_header_t
{
	uint32_t version;
	uint32_t surface_count;
	uint32_t style_id_count;
	uint32_t reserved;
};

struct fbsp_surface_styles_entry_t
{
	uint32_t first_style;
	uint16_t style_count;
	uint16_t flags;
};
```

The serialized byte layout is:

```text
fbsp_surface_styles_header_t
fbsp_surface_styles_entry_t[surface_count]
uint8_t style_ids[style_id_count]
```

The writer must ensure:

```text
surface_count == serialized surfaces count
first_style + style_count <= style_id_count
style_count <= 255
all style_ids <= 254
```

### 4.4 Core surface types

At minimum define:

```text
planar polygon
triangle list
native patch
```

Reserve numeric values for future types, but reject unknown values unless the engine has an explicit skip policy.

### 4.5 Patch contract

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

### 4.6 Lighting contract

Separate these concepts:

```text
surface-to-style relationship       -> required surface_styles lump
baked samples/lightmaps              -> optional lighting lump or defined core lump
runtime lightstyle brightness        -> engine state, not BSP geometry
```

The presence or absence of baked light data must not change how the runtime finds a surface’s styles.

### 4.7 M0 completion criteria

- [ ] Header and lump table documented.
- [ ] `surface_styles` is defined as an official core lump.
- [ ] All 255 valid style IDs are supported.
- [ ] `255` is documented as unused/sentinel, not a valid style ID.
- [ ] Every structure has fixed-width field definitions.
- [ ] Byte order and alignment rules documented.
- [ ] Count/offset limits documented.
- [ ] Surface type table documented.
- [ ] Invalid-file rejection rules documented.
- [ ] One hand-authored binary fixture exists.
- [ ] The private engine validates the style-lump/surface-count relationship.

---

## 5. M1 — Add Q3 patches to the map AST

Likely files:

```text
include/common/mapfile.hh
common/mapfile.cc
```

### 5.1 Add first-class patch types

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

### 5.2 Parser dispatch

Inside an entity:

1. peek the next token;
2. dispatch `patchDef2` and `patchDef3` to patch parsing;
3. dispatch other primitives to existing brush parsing;
4. require every expected closing delimiter;
5. report source locations on malformed input.

Do not skip nested patch data as unknown content.

### 5.3 Patch validation

Validate:

- dimensions are positive;
- dimensions do not exceed a configured maximum;
- `width * height` cannot overflow `size_t`;
- exactly that many control points are present;
- all numeric values are finite;
- unsupported optional fields are rejected or preserved explicitly.

### 5.4 Control-point ordering

Add an asymmetric 3×3 fixture with unique positions and unique `s,t` values. Verify that the in-memory matrix is not transposed or reversed.

### 5.5 Coordinate policy

Choose exactly one place to apply entity origins and transformations. Recommended:

```text
surface IR contains final world/model-space coordinates;
source entity origin remains available as metadata.
```

Test worldspawn and at least one moved inline model.

### 5.6 Valve 220

Reuse the existing brush-side Valve 220 parser. Add tests for axes, shifts, rotation, scales, texture names, and derived texture vectors.

Patch `s,t` values are explicit control-point values and do not use brush-side Valve 220 projection axes.

### 5.7 M1 completion criteria

- [ ] Existing Q2 map parsing is unchanged.
- [ ] A minimal Valve 220 Q3 brush map parses.
- [ ] `patchDef2` parses.
- [ ] `patchDef3` parses.
- [ ] Malformed patches fail with useful diagnostics.
- [ ] Dimensions and control points survive round-trip/export tests.
- [ ] Existing tests remain green.

---

## 6. M2 — Add a surface-oriented intermediate representation

Likely new files:

```text
include/qbsp/surface_ir.hh
qbsp/surface_ir.cc
```

### 6.1 Suggested types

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
	std::vector<uint8_t> styles;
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

The style vector must contain unique IDs in `0..254`. It may be empty only when the surface is explicitly unlit/non-lightmapped.

### 6.2 Ownership

The IR must own or reference final:

```text
vertices
indexes
surfaces
materials/shaders
surface style vectors
patch source metadata
```

It must not depend on temporary windings that are freed after BSP construction.

### 6.3 Planar brush surfaces

For every visible brush side:

1. obtain its final winding;
2. discard tiny/degenerate windings using existing policies;
3. calculate the normal;
4. calculate texture coordinates from resolved texture vectors;
5. triangulate deterministically;
6. append vertices and indexes;
7. emit a surface record;
8. assign material and style metadata.

Start without aggressive vertex sharing. Correctness comes before compression.

### 6.4 Patch surfaces

For every patch:

1. apply the chosen coordinate policy;
2. append control points in the documented order;
3. emit a native patch surface;
4. set width/height;
5. preserve `s,t`;
6. assign material/style/source metadata;
7. optionally generate a separate collision mesh.

### 6.5 Surface identity

The final surface ID must be the position in the serialized draw-surface array:

```text
surface ID = final serialized surface index
```

The style vector for that surface is copied into the official `surface_styles` lump during serialization.

### 6.6 Style normalization

Before serialization:

- reject IDs greater than 254;
- remove duplicates deterministically or reject them, according to the contract;
- preserve intended ordering;
- ensure every surface gets one style entry;
- ensure no style entry refers to a nonexistent surface.

---

## 7. M3 — Add the custom FBSP concrete format

Likely files:

```text
include/common/bspfile_fbsp.hh
common/bspfile_fbsp.cc
include/common/bspfile.hh
common/bspfile.cc
```

### 7.1 Concrete container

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
	fbsp_surface_styles_t surface_styles;
	std::vector<uint8_t> visibility;
	std::string entities;
};
```

`fbsp_surface_styles_t` should contain the official header, per-surface entries, and packed style IDs described in M0.

### 7.2 Official structures

The exact names may change, but the format must have equivalent structures:

```cpp
struct fbsp_surface_styles_t
{
	uint32_t version;
	std::vector<fbsp_surface_styles_entry_t> entries;
	std::vector<uint8_t> style_ids;
};
```

The concrete BSP object owns this data directly. It is not stored in `bspdata_t::bspx.entries`.

### 7.3 Registration

Update:

- `bspdata_t` variant;
- concrete format declaration;
- `bspversions`;
- load detection;
- write dispatch;
- format printing;
- `bspinfo`;
- `bsputil` lookup.

### 7.4 Serialization safety

Add:

- fixed-width fields;
- structure-size assertions;
- checked multiplication for counts and sizes;
- file-size bounds checking;
- invalid-index checking;
- maximum-count checks;
- lump overlap checks;
- patch width/height checks;
- shader/style index checks;
- exact `surface_styles.surface_count == surfaces.size()` validation.

Do not rely on native compiler packing.

### 7.5 Patch encoding

Recommended first version:

```text
patch surface stores original control points in drawverts;
patch width/height identify the matrix;
engine tessellates at runtime.
```

If both control-grid and pre-tessellated forms are supported, add an explicit surface flag or format feature bit.

---

## 8. M4 — Emit planar brush surfaces

Likely files:

```text
qbsp/fbsp_surface.cc
qbsp/fbsp_write.cc
qbsp/writebsp.cc
```

### 8.1 Keep Q2 and FBSP emitters separate

Reuse brush geometry and BSP construction, but introduce a separate FBSP surface emitter. Do not add conditionals throughout Q2 edge/surfedge emission.

### 8.2 Visibility/material policy

Document whether normal faces, sky, nodraw, hint/skip, water/translucent, mirrors, detail walls, and collision-only faces are emitted and how their flags map to FBSP materials.

### 8.3 Triangulation

Begin with deterministic fan triangulation for convex windings:

```text
(v0, v1, v2)
(v0, v2, v3)
...
```

If generated polygons can be non-convex, use a robust triangulator or ensure the compiler supplies convex surfaces.

### 8.4 Texture coordinates and normals

Choose and document whether `s,t` are raw world-unit coordinates or normalized coordinates. Initially store face normals. Add smoothing/phong support later through an explicit policy.

### 8.5 Leaf surfaces

Recommended structure:

```text
surfaces are global;
leafsurfaces stores surface indexes;
multiple leaves may reference one surface.
```

Validate every leafsurface index during writing and loading.

### 8.6 Inline models

For each brush entity:

- generate a model record;
- emit model-local or world-space surfaces according to the contract;
- preserve origin semantics;
- calculate bounds;
- support patches in the same model if required;
- keep source entity/model IDs for debugging.

---

## 9. M5 — Emit native patch surfaces

Each parsed patch becomes one surface record containing:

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

Do not make a fake `func_detail` brush the primary representation.

### 9.1 Runtime tessellation

For a quadratic 3×3 patch:

```text
B(u,v) = sum(i=0..2) sum(j=0..2)
         Bernstein2(i,u) * Bernstein2(j,v) * P[i][j]
```

For larger Q3-style grids, split into 3×3 quadratic subpatches with shared boundaries.

Define parameter ranges, endpoint handling, subdivision/LOD, winding, normals, and texture interpolation.

### 9.2 Bounds

At minimum, bound all control points. For stronger correctness, account for interior Bezier extrema or conservatively expand the bound.

### 9.3 Normals

Use analytic derivatives when evaluating:

```text
dP/du
dP/dv
normal = normalize(cross(dP/du, dP/dv))
```

Provide a fallback for degenerate derivatives.

### 9.4 Parent surface identity

Every runtime tessellated triangle retains the serialized parent surface ID. This is required for style lookup, materials, debugging, ray-tracing attribution, and optional baked-light lookup.

---

## 10. M6 — Emit and validate the official 255-style lump

This milestone replaces the earlier BSPX-oriented style plan.

### 10.1 Serialization algorithm

After final surface ordering is fixed:

1. allocate one `fbsp_surface_styles_entry_t` per surface;
2. obtain the normalized style vector for each surface;
3. append the vector to the packed `style_ids` array;
4. set `first_style` and `style_count`;
5. set any per-surface style flags;
6. set `surface_count = surfaces.size()`;
7. write `surface_styles` as a normal FBSP lump.

The writer must not serialize styles before surface ordering is final.

### 10.2 Style validation

For every surface:

```text
0 <= style ID <= 254
style_count <= 255
first_style + style_count <= style_id_count
```

For the entire lump:

```text
entries.size() == surfaces.size()
```

Reject duplicate style IDs unless the format contract explicitly permits them.

### 10.3 Style inheritance

If one source face is split into several surfaces, all fragments inherit the source style vector by default.

A patch receives its style vector from:

- explicit patch metadata, if supported;
- its material policy;
- its owning entity/light group;
- otherwise default style 0 for lit surfaces.

The actual precedence must be documented and tested.

### 10.4 Runtime lookup

The engine loader should expose an API equivalent to:

```text
GetSurfaceStyles(surface_index)
```

It must bounds-check `surface_index`, then return the packed style range from the official lump.

### 10.5 No BSPX dependency

The required style relationship must not be:

- copied into BSPX;
- reconstructed from a BSPX lump;
- omitted from the core file because an optional BSPX entry is available;
- silently discarded by `vis`, `light`, `bspinfo`, or `bsputil`.

BSPX remains available only for unrelated optional features.

### 10.6 M6 completion criteria

- [ ] Every surface has exactly one official style entry.
- [ ] All style IDs `0..254` can be represented.
- [ ] `255` is rejected as a valid style ID and reserved as unused/sentinel where applicable.
- [ ] The lump is written in the primary FBSP lump directory.
- [ ] The concrete `fbsp_t` owns the data directly.
- [ ] No required style data is stored in `bspdata_t::bspx`.
- [ ] Reader/writer round-trip tests pass.
- [ ] Corrupt count/range/style-ID tests fail safely.

---

## 11. M7 — Visibility, entities, models, and collision

### 11.1 Visibility

Reuse existing portal/visibility code only after verifying custom node/leaf/cluster semantics. Define solid leaves, empty leaves, cluster numbering, PVS encoding, leafsurface semantics, and detail behavior.

### 11.2 Patch visibility

Recommended initial policy:

```text
patches render but do not seal the world;
optional compiler-only occluders can be added later.
```

Do not convert curved surfaces into structural brushes merely to force them into portal generation.

### 11.3 Collision policy

Keep these independent:

```text
renderable
collidable
casts_shadow
```

Initial options are no patch collision, conservative bounds/hull, tessellated triangle collision, or engine mesh collision.

A `func_detail` proxy, if used, must be explicit and separately identified from the render patch.

### 11.4 Navigation/movement audit

If the target engine uses monster navigation or hull movement, evaluate patch/proxy interactions with slopes, stairs, walkable normals, step-up/step-down limits, cornering, and hull center/origin assumptions.

---

## 12. M8 — Lighting integration

### 12.1 Runtime/ray-traced path

The required runtime path is:

```text
ray-tracing primitive
    -> parent FBSP surface index
    -> official surface_styles entry
    -> packed style IDs
    -> current runtime lightstyle state
```

For patches, all tessellated triangles inherit the parent surface’s style vector.

### 12.2 Optional baked-light path

If baked lighting is later required, define it separately from style association:

```text
surface index
style ID
sample dimensions
sample data or atlas coordinates
```

The baked-light payload may be an official optional FBSP lump, but it must use the existing surface index and must not duplicate the style relationship in BSPX.

### 12.3 Compiler lighting adapter

If the existing `light` tool is reused, add:

```text
FBSP surface IR -> light tracing geometry
```

For patches, use tessellated sampling geometry or analytic intersection. Do not assume every surface has a Q2 plane/edge chain.

### 12.4 Style defaults

Define:

```text
style 0 = default/always-on style
valid IDs = 0..254
255 = unused/sentinel only
```

Do not use zero as an unused sentinel.

---

## 13. M9 — Tool integration

### `qbsp`

Add a target option such as:

```text
-fbsp
```

It must select the custom target, material policy, patch policy, visibility policy, collision defaults, and style defaults.

Reject conflicting target flags rather than selecting an arbitrary winner.

### `vis`

Ensure `vis` can either operate on the custom format, convert safely through a documented intermediate, or reject unsupported operation without damaging the file.

Preserve the official `surface_styles` lump on every rewrite.

### `light`

Either implement a custom FBSP surface adapter or explicitly support a runtime-lighting workflow. The tool must preserve `surface_styles` even when it does not modify lighting.

### `bspinfo`

Report:

- identity/version;
- lump names/counts/sizes;
- surface counts by type;
- patch dimensions;
- material count;
- number of surfaces with zero, one, and multiple styles;
- total packed style-ID count;
- highest style ID used;
- model/leafsurface counts;
- feature flags.

### `bsputil`

Support:

- `--check`;
- model information;
- extraction of official core lumps;
- removal of unrelated experimental BSPX lumps;
- rewrite without losing the custom core format or `surface_styles`.

Do not provide a required-style-data path through BSPX.

---

## 14. Testing strategy

### 14.1 Unit tests

Add tests for:

- header/lump serialization;
- structure sizes;
- overflow and bounds checks;
- material indexes;
- surface ranges;
- patch dimensions;
- control-point ordering;
- Bezier evaluation;
- style-lump serialization;
- all-style-ID boundary values;
- style inheritance.

Boundary style tests must include:

```text
style 0
style 1
style 254
style 255 rejected/reserved
```

### 14.2 Map fixtures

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
12. style assignments using IDs 0, 127, and 254;
13. a surface split into multiple fragments inheriting one style vector;
14. a map with many surfaces but sparse style usage;
15. an explicitly unlit surface with an empty style vector.

### 14.3 Golden output

Compare decoded semantics rather than raw bytes where ordering may evolve. Record:

- header identity/version;
- lump offsets/lengths;
- counts;
- surface-type counts;
- patch dimensions;
- style-entry count;
- packed style-ID count;
- per-surface style vectors;
- checksums of stable payloads.

### 14.4 Engine tests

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
- style 254;
- rejection of style 255 as a valid style;
- ray-tracing parent IDs;
- collision/shadow policies;
- unsupported feature errors.

### 14.5 Rewrite/preservation tests

Run every tool that reads and writes the custom BSP:

```text
qbsp -> vis -> light -> bsputil rewrite
```

After each stage verify:

```text
surface count unchanged
surface_styles.surface_count unchanged
packed style IDs unchanged unless intentionally modified
style 254 survives
no required style data appears only in BSPX
```

### 14.6 Regression tests

Run all existing Q1/Q2/Qbism tests after every FBSP change. Confirm Valve 220 parser changes do not alter established Q2 output unexpectedly and that unrelated BSPX data remains intact.

---

## 15. Common failure modes

### Fake-brush patches

Do not use a brush as the semantic patch representation. A brush may be an optional compiler/runtime proxy only.

### Lossy `mbsp_t` conversion

Do not pass patches through Q2 faces. This loses dimensions, control points, shader identity, and surface identity.

### Unverified external compatibility

Do not call the output Qfusion-compatible, Raven-compatible, or standard FBSP-compatible until the exact binary layout and loader behavior are verified.

### Unstable surface IDs

Do not key styles by pointer, source line, or unordered-container iteration. Use final serialized surface index.

### BSPX style regression

Do not reintroduce required style data as BSPX during implementation. The official `surface_styles` lump is mandatory and must be owned by `fbsp_t`.

### Fixed 255-byte arrays without profiling

A direct `styles[255]` member per surface is simple but can be unnecessarily large. Prefer the official sparse ordered style table unless the engine specifically requires a fixed matrix.

### Invalid style sentinel handling

Do not treat `255` as both a valid style ID and an unused value. Version 1 uses IDs `0..254` and reserves `255`.

### Dropped core data

All FBSP-aware tools must preserve the official `surface_styles` lump or reject the operation clearly.

### Double transforms

Apply entity origin exactly once and test worldspawn and inline models.

### Incorrect patch matrix order

Use an asymmetric fixture with unique positions and UVs.

### Incorrect bounds

Use conservative bounds and test interior Bezier extrema.

### Style/light identity confusion

Keep stable style IDs separate from light entity IDs and current runtime brightness.

---

## 16. Recommended source-file breakdown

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

Add draw vertices, indexes, surfaces, materials, sparse style vectors, and source mappings.

### Format

```text
include/common/bspfile_fbsp.hh
common/bspfile_fbsp.cc
```

Add identity/version, headers, official `surface_styles` structures, concrete container, serializers, validation, load/write dispatch, and format registration.

### QBSP output

```text
qbsp/fbsp_surface.cc
qbsp/fbsp_write.cc
qbsp/writebsp.cc
```

Add planar and patch emitters, leafsurface references, models, and official style-lump output.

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

## 17. Suggested commit sequence

1. `mapfile: add first-class patch AST types`
2. `mapfile: parse patchDef2 and patchDef3`
3. `tests: add Valve 220 and patch fixtures`
4. `qbsp: add surface-oriented intermediate representation`
5. `common: add custom FBSP structures and official style lump`
6. `common: register custom FBSP format`
7. `qbsp: emit planar FBSP brush surfaces`
8. `qbsp: emit native FBSP patch surfaces`
9. `qbsp: emit leafsurface and model references`
10. `qbsp: emit official 255-style surface metadata`
11. `bspinfo: inspect custom FBSP and style usage`
12. `vis: preserve or support custom FBSP visibility`
13. `light: add FBSP surface-light adapter`
14. `tests: add style-boundary, golden, and corruption cases`
15. `docs: document custom FBSP binary contract and workflow`

Keep this plan’s status lists updated in dependency order. Mark completed work as done, blockers as blocked, and intentional skips with rationale.

---

## 18. Definition of done

### Compiler

- [ ] `qbsp -fbsp` accepts the documented Valve 220 map subset.
- [ ] Existing Q2/Qbism targets remain functional.
- [ ] Brush faces become native FBSP draw surfaces.
- [ ] `patchDef2` becomes a native patch surface.
- [ ] `patchDef3` becomes a native patch surface or has a documented rejection.
- [ ] Materials/shaders are indexed.
- [ ] Models, leaves, brushes, brushsides, and leafsurface references validate.
- [ ] Surface IDs are deterministic.
- [ ] Every surface receives one official style entry.
- [ ] All style IDs `0..254` can be emitted.
- [ ] Style ID `255` is rejected or reserved as sentinel.
- [ ] Required style data is never emitted only through BSPX.
- [ ] Unsupported features are rejected rather than silently dropped.

### Format

- [ ] Header and lump directory are versioned.
- [ ] `surface_styles` is a required core lump.
- [ ] `surface_styles.surface_count == surfaces.count` is enforced.
- [ ] Style ranges are bounds-checked.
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
- [ ] Style 254 works end-to-end.
- [ ] Style 255 is not treated as a valid style.
- [ ] Collision and shadow behavior is explicit and tested.
- [ ] Unsupported feature flags produce useful errors.

### Tooling

- [ ] `bspinfo` reports custom FBSP contents and style usage.
- [ ] `bsputil --check` validates the official style lump.
- [ ] `vis` preserves or explicitly rejects custom files.
- [ ] `light` preserves or explicitly supports the custom lighting workflow.
- [ ] Existing Q2/Qbism regression tests pass.
- [ ] Required surface-style data survives all supported rewrite operations.

---

## 19. Final implementation direction

The safest path is:

```text
1. Freeze a private binary contract.
2. Make surface_styles a required official FBSP lump.
3. Reserve style IDs 0..254 and 255 as unused/sentinel.
4. Add Q3 patches to the map AST.
5. Add a surface-oriented IR with sparse ordered style vectors.
6. Add a concrete custom FBSP container and safe serializers.
7. Reuse brush CSG/BSP construction.
8. Add a separate FBSP planar-surface emitter.
9. Add native patch surfaces.
10. Serialize one official style entry per final surface.
11. Add engine loading and runtime patch tessellation.
12. Add collision, shadows, visibility, and baked lighting independently.
```

The key invariants are:

```text
Q3 patches remain first-class surfaces.
Q2/Qbism faces are not a lossy FBSP intermediate.
Surface IDs are final serialized draw-surface indexes.
All 255 valid style IDs are supported by the core format.
The required style relationship is not stored in BSPX.
Lightstyle metadata is independent of optional baked-light data.
External compatibility is claimed only after binary verification.
Compiler-only proxies are separate from render surfaces.
Tools preserve custom core data when rewriting the BSP.
```

Once stable, the same surface IR can support additional verified writers:

```text
surface IR
    +-- custom project FBSP
    +-- verified RBSP-compatible target
    +-- verified external FBSP-compatible target
    +-- future native Q3 target
```
