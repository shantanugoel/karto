# MapTo3D Architecture

MapTo3D converts real-world geographic areas into watertight, 2-manifold, FDM-printable STL plaques in pure Blood, paired with a native desktop studio GUI and a scriptable CLI.

## Workspace & Capability Boundaries

Blood's `caps` manifest rules enforce a strict separation between pure geometry/rendering and external I/O:

| Package | `caps` | Responsibility |
|---|---|---|
| `pkg/core` | `[]` | Coordinates, projections, Overpass/Nominatim JSON parsing, geometric stroke font, 2.5D heightfield rasterization, DFM sanitizer, conformal quadtree mesher, binary/ASCII STL codec, independent mesh + DFM verifier. |
| `pkg/render` | `[]` | Pure software Z-buffer 3D rasterizer, orbit camera, layer-by-layer Z cross-section clipping, multi-color/clay/elevation/DFM-issue shading, 2D slippy-map tile compositor and footprint overlay, P6 PPM export. |
| `pkg/mapdata` | `[.Fs, .Process, .Env, .Clock]` | Typed `service MapHttp` and `service MapCache` interfaces, Nominatim place search, Overpass fetching with mirror fallback, OSM PNG tile decoding via `pkg/image`, disk cache, and offline `Stub`/`Mem` test layers. |
| `pkg/app` | full host (entry `app.main`) | Composition root (`std.sys.Host`, `MapHttp.Curl`, `MapCache.Disk`, `ui.WindowHost`), CLI subcommands, and the native `pkg/ui` desktop app (`MapTo3D Studio`). |

## Geometry Pipeline & Manifold Guarantee

Direct extrusion of raw OpenStreetMap polygons produces self-intersections, sliver walls, and T-junctions. Instead, `pkg/core` builds geometry on a quantized 2.5D integer-layer heightfield:

1. **Projection (`projection.blood`)**: Maps WGS84 coordinates onto a local tangent plane centered at the plaque midpoint, optionally rotated CCW by `bearing_deg` (for example `+29` for Manhattan), and scaled to millimeters inside the inner map area (`+X` right, `+Y` up, `+Z` up).
2. **Layer Quantization, Simplification & Masking (`heightfield.blood`)**: Every cell `(x, y)` stores an exact `u16` layer count (`layer * layer_height_mm`). Feature classes sit on 5 crisp, non-overlapping Z bands for predictable single-extruder or Bambu AMS printing (`Water / Base` -> `Land` -> `Parks` -> `Roads & Frame` -> `Buildings & Title`).
   - Supports whole-city radii up to `25 km` (`30 km` CLI) via 3-tier Overpass queries (`v3n <= 1.6 km`, `v3d <= 4.5 km`, `v3c > 4.5 km` fetching tagged landmark buildings and arterial roads only).
   - `SimplifyMode` (`Auto`, `Off`, `Light`, `Strong`) drops sub-nozzle tiny buildings and applies a 1-cell morphological closing to merge unprintable micro-alleys into solid blocks.
   - `AreaMask` (populated from Nominatim GeoJSON `Polygon`/`MultiPolygon` boundaries or drawn interactively with the 2D `Mask` tool) supports `RecessedBase` (default single-shell printability), `FlatSurround` (border-traced), `Cutout` (bare city-shaped plaque), and `Mounted` (`Board`, raised cutout with perimeter rim mounted on any chosen base shape).
   - `RegionShape` (`Fill`, `Rect`, `Rounded`, `Circle`, `Hexagon`, `Octagon`, `Boundary`) decouples the inset map shape from the outer `PlaqueShape` base board (`Plaque`, `Coaster`, `2x2 Art`, `None`), previewed simultaneously as orange (base) and cyan (region) outlines on the 2D map.
   - Granular `RoadClass` filtering (`Highway`, `Arterial`, `Local`, `Path`) lets users toggle each road hierarchy tier independently (CLI `--roads off|highways|main|streets|all`, `--no-highways`, `--no-main-roads`, `--no-local-roads`, `--paths`).
   - `show_coords = false` (`--no-subtitle` / `--no-coords`, or the `Subtitle` toggle in Studio) suppresses both auto GPS coordinates and custom subtitle text for a cleaner single-line nameplate banner.
   - Default `PrinterProfile.bed_max_mm` is `256.0 mm` (Bambu Lab X1C) and `min_base_mm` is `2.0 mm` for warp resistance. Curated matte palettes include `Architect` and `Terracotta` alongside `Carto`, `Nordic`, `Topo`, and `Mono`.
   - Default `ams_4color` maps to 4 filament bands (`Water / Base`, `Land & Parks`, `Roads & Frame`, `Buildings & Title`) for standard 4-slot Bambu AMS setups; `5-Band` (`--5color`) separates green `Parks` into its own band.
   - `bevel_frame` adds a 2-step 45-degree chamfered outer frame bezel, `show_coords` embosses a lat/lon subtitle below the main title, and city-scale builds apply an adaptive skyline boost so skyscrapers read clearly even at whole-city radii.
   - Optional real topographic DEM relief (`--terrain` / `Hills` toggle) fetches Mapzen Terrarium elevation PNG tiles from AWS Open Data (`mapdata.fetch_terrain_grid`) and layers terraced contour elevation steps (`terrain_step_layers`, default `3`) smoothly under roads, parks, and buildings so hills read cleanly while keeping triangle counts manageable.
   - `deflate.blood` implements pure-Blood RFC 1951 raw DEFLATE (fixed Huffman + 32K LZ77 hash table), cutting `.3mf` archives roughly 6x with zero FFI.
   - `threemf.blood` writes DEFLATE-compressed multi-color `.3mf` archives containing `<basematerials>`, `<components>`, and Bambu Studio / OrcaSlicer `Metadata/model_settings.config` extruder slot mappings. Flat plaques export monotone Z-band slabs (3 AMS swaps); hilly terrain exports semantic feature slabs so water, land, parks, roads, and buildings keep their true colors on sloped hillsides.
   - Optional embossed landmark pin (`marker_pin` / `--pin LAT,LON`), custom nameplate subtitle (`subtitle` / `--subtitle`), `tile_sub_center` for seamless `2x2` modular Bambu X1C wall-mural plates (`--tiles 2`), `Coaster` preset (`98 mm` circle, flat-topped, no buildings), and `estimate_print` (filament grams, X1C print time, AMS slots, slicer recipe).
   - **Auto Mode (`--auto` & default `Simple (Auto)` Studio UI)**: `auto_tune_config` chooses simplification, minor road filtering, and adaptive skyline boost from area radius and actual OSM building density; `terrain_relief_span_m` auto-enables terraced terrain and semantic AMS coloring when elevation span >= 45 m; `ascii_title_fallback` produces clean Latin nameplate titles even when Nominatim returns non-Latin names (for example `"渋谷区"` -> `"Shibuya"`).
   - All UTF-8 display truncation (`truncate_utf8`) uses `floor_char_boundary`, and XML escaping writes raw bytes so multi-byte place names never trap.
   - The 2D map selector uses continuous fractional Web Mercator zoom (`zoom_f` in `6.0..18.0`) with bilinear tile interpolation, optional `2x2` tile divider lines, and landmark pin beacon rendering.
3. **Baked Heightfield Lighting (`pkg/render/src/lighting.blood`)**:
   - `bake_light_field` computes horizon-based 2.5D contact ambient occlusion and raymarched directional sun shadows (with 3x3 soft filtering) directly from `hf.layers` for `Studio`, `Golden`, and `Noir` presets.
   - `render_mesh_3d_ex` samples AO/shadows per pixel across merged quadtree roofs and plazas, and supports both semantic AMS feature coloring and exact single-extruder Z-band swap preview.
3. **DFM Sanitizer (`dfm.blood`)**:
   - Retains only the largest 4-connected occupied component (`layers > 0`) to eliminate floating islands.
   - Raises all occupied cells to at least `min_base_mm`.
   - Prunes isolated 1-cell needles and clamps extreme height-to-width spires.
   - Runs a strictly monotonic fixed-point pass over every 2x2 block (including a 1-cell `0`-padded outer border) to eliminate diagonal checkerboard pinches (`min(h00, h11) > max(h01, h10)` and the symmetric diagonal). With 0 pinches remaining, every emitted edge has degree 2 and every vertex has a single manifold fan.
4. **Conformal Quadtree Mesher (`mesher.blood`)**:
   - Decomposes the heightfield into uniform-height quadtree leaves (and the solid `z = 0` footprint into a binary mask quadtree), cutting triangle count roughly 5x to 15x versus raw voxels.
   - Uses exact half-grid integer vertex keys `(2*x, 2*y, z)` so leaf center-fan vertices deduplicate without floating-point drift.
   - Top leaves match neighboring height-leaf boundary splits; bottom leaves match interior bottom-leaf splits and BOTH inside/outside height-leaf splits along silhouette edges so bottom and skirt vertices coincide exactly.
   - Vertical walls between adjacent leaves use a 2-pointer merge over the sorted distinct Z heights of the 4 grid cells incident to each corner, eliminating vertical T-junctions.
   - Shared XY column vertices undergo a 7-pass Taubin contour relaxation (`smooth_columns`) along wall contour edges, clamped within `0.44 * cell_mm` and validated against flipping any incident horizontal triangle. Angled buildings, roads, rivers, and rounded borders become smooth diagonal faces while keeping vertical walls strictly vertical (`0` overhangs), watertight, 2-manifold, and Z-layer aligned.

## Independent Verification (`verify.blood`)

`verify_mesh` audits any `core.Mesh` (generated or decoded from an external STL) without trusting the generator:
- Degenerate/non-finite triangles
- Watertightness (0 boundary edges)
- 2-Manifold edges (undirected degree == 2, directed half-edge count == 1)
- 2-Manifold vertices (single connected fan component around every vertex)
- Positive signed volume and Euler characteristic
- Single connected shell count (no floating parts)
- Overhang angle check (`<= 45 deg` for downward faces above `z = 0`)
- Grounding (`min_z == 0`), printer bed fit, and layer-height Z alignment

Offending overhang triangles and problem edges are returned in `DfmReport` so the 3D viewer highlights them visually in `Issues` mode.

## MapTo3D Studio & Viewer Architecture

- **Pure UI state & view**: `studio_draw` and `studio_on_pure` hold zero I/O effects and are exercised headlessly in `studio_tests.blood` using `ui.Scene.open`, `ui.FakeShell`, and `ui.OutlineText`.
- **Non-blocking background workers**: `run_studio` opens a `std.tasks.scope` under `std.tasks.PoolTasks` with two persistent worker tasks communicating over `std.sync.Channel` (`job_worker` for Nominatim search/type-ahead, Overpass fetching, heightfield meshing, and DFM verification; `tile_worker` for streaming decoded 256x256 OSM PNG tiles). The UI loop never blocks, renders animated `ui.kit.spinner` progress indicators, and caches the parsed `OsmMap` in RAM so parameter rebuilds skip re-fetching Overpass.
- **Dynamic HiDPI viewport sizing**: Both the 2D map selector (5 shapes: `Rect`, `Rounded`, `Circle`, `Hexagon`, `Octagon`, optional frameless border, 100 m to 5000 m radius with auto-fit zoom, smooth trackpad wheel accumulation, CCW map rotation `-180..+180 deg` with bilinear tile sampling, upright crop silhouette, and live North compass badge) and the 3D preview dynamically resize with the window (`scene.slab.v.vw`/`vh`). The 2D map renders 1:1 to logical viewport pixels; the 3D preview provides an explicit `Orbit` | `Pan` toggle with 1:1 depth-scaled panning and renders at Retina `dpi` (up to `2048x1440` settled) with incremental barycentric edge stepping and an edge-aware FXAA-lite anti-aliasing pass, dropping to half resolution without AA while dragging.
- **Search & text editing**: `studio_text_field` adds Enter-to-submit, live debounced Nominatim type-ahead autocomplete (`Up`/`Down`/`Enter`/`Escape`), clear button, and double-click word / triple-click select-all selection via `ui.edit_run` and `TextField.select_all`.

## Transport Tradeoff

Blood's first-party `pkg/http` / `pkg/tls` packages are currently early pre-alpha without transparent content decompression. The live `MapHttp.Curl` layer invokes system `curl` via `std.sys.Process` argv (no shell) with `--compressed`, timeouts, and temp files for binary PNG responses and arbitrarily large Overpass POST queries. Because it sits behind `service MapHttp`, swapping to native Blood HTTP later requires replacing only one layer.
