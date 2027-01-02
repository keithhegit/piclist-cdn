# Rust 版 Blender MCP：让 AI 客户端驱动 Blender - GitHub

> 说明：本条来源是代码仓库，不是视频或音频，**没有口播，也没有 ASR 逐字稿**。下面收录的是攻略所依据的**仓库原文**（英文原文，未翻译、未改写），不是听写稿。
> 仓库：https://github.com/EL4CTEO/rust-blender-mcp ，main 分支提交 `bac19e5`，最新发布 v0.8.0。核对日期：2027-01-02（上海时间）。

## 仓库原文：README.md

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/EL4CTEO/rust-blender-mcp/main/docs/wordmark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/EL4CTEO/rust-blender-mcp/main/docs/wordmark-light.png">
    <img src="https://raw.githubusercontent.com/EL4CTEO/rust-blender-mcp/main/docs/wordmark.png" alt="rust-blender-mcp" width="520">
  </picture>
</p>

<p align="center"><b>Blender MCP, in Rust. 30x faster tool calls.</b></p>

<p align="center">
  <a href="https://trendshift.io/repositories/396745" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/396745/daily?language=Rust" alt="EL4CTEO/rust-blender-mcp: #4 Rust repository of the day on Trendshift" width="250" height="55"></a>
</p>

<p align="center">
  <a href="https://github.com/EL4CTEO/rust-blender-mcp/actions/workflows/ci.yml"><img src="https://github.com/EL4CTEO/rust-blender-mcp/actions/workflows/ci.yml/badge.svg" alt="ci"></a>
  <a href="https://crates.io/crates/rust-blender-mcp"><img src="https://img.shields.io/crates/v/rust-blender-mcp?color=ce412b" alt="crates.io"></a>
  <a href="https://www.npmjs.com/package/@el4cteo/rust-blender-mcp"><img src="https://img.shields.io/npm/v/%40el4cteo%2Frust-blender-mcp?color=ce412b" alt="npm"></a>
  <img src="https://img.shields.io/badge/Blender-4.2%2B-265787" alt="Blender 4.2+">
  <img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="Apache-2.0">
</p>

- **21 typed tools** for modelling, materials, UVs, baking, animation, rendering and export, so the model rarely has to write Python. `batch` runs up to 200 of them in one round trip, all or nothing.
- **Every change is a transaction**: one undo step, a diff of the scene in the reply, and a rollback if it fails.
- **It renders**: any pass, several cameras or saved viewpoints into one folder, in the background with progress and cancel, and every output checked before it counts.
- **It can see**: one image with labelled angles, the camera, the viewport, wireframe, clay, face orientation, material or UV diagnostics, a zoomed crop, a texture, or a difference between two images.
- **Safe by default**: Python runs under a guarded policy, or not at all with `--exec off`.
- Windows, Linux and macOS. Blender 4.2 or newer.

## Speed

<p align="center"><img src="https://raw.githubusercontent.com/EL4CTEO/rust-blender-mcp/main/docs/speed.gif" width="760" alt="Startup 19 ms against 1.0 s, a line of Python 1.3 ms against 53 ms, reading the scene 0.25 ms against 53 ms, a viewport screenshot 50 ms against 424 ms, 100 objects built in 440 ms against 5.5 s, 100 cubes in one batch 246 ms against 540 ms as typed calls"></p>

Measured against [mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) 2.4.1 with both servers on the same Blender 5.3 (Windows 11). Reproduce it with [`docs/bench.mjs`](docs/bench.mjs); the chart is drawn by [`docs/speed_chart.py`](docs/speed_chart.py). Startup, scripts, scene reads and building were re-measured for this release on a headless Blender; the screenshot and Python server rows are from the earlier run.

## Install

Rust Blender MCP works best with the latest stable Blender release.

```sh
npm install -g @el4cteo/rust-blender-mcp   # or: cargo install rust-blender-mcp
rust-blender-mcp install                   # adds the extension to Blender
claude mcp add --scope user blender -- rust-blender-mcp
```

`cargo install` builds the server only: on first use it downloads the bridge of the same version from the GitHub release and loads it only if its SHA-256 matches.

Sketchfab and Poly Pizza need your own key: add it in Blender under **MCP > Model Libraries** (sidebar, **N**). Poly Haven needs none.

Any other client: `{"mcpServers": {"blender": {"command": "rust-blender-mcp"}}}`.

Open Blender and ask for something. `rust-blender-mcp doctor` checks the whole chain.
In Blender, open the 3D Viewport sidebar with **N** and select **MCP** to see
the bridge status, connected clients, and Blender PID.

## Tools

| | |
|---|---|
| See | `scene` `inspect` (datablocks, the Blender API, mesh data) `look` `measure` (distances, rays, sections and mesh checks) |
| Build | `object` `modifier` `mesh_edit` (and raw geometry) `set` |
| Shade | `material` `nodes` `uv` `bake` `assets` (Poly Haven, Sketchfab, Poly Pizza) |
| Animate and render | `animate` `stage` `render` |
| Files and sessions | `file` (open, save, export, import, validate) `undo` `session` |
| Anything else | `exec` (Python, as a transaction) `batch` (many calls, one undo step) |

Also four prompts (`game_asset`, `product_render`, `print_ready`, `review_scene`) and three resources (`blender://scene`, `blender://file`, `blender://instances`).

## Options

| Flag | Env | |
|---|---|---|
| `--exec off\|guarded\|full` | `BMCP_EXEC` | What scripts may do (default `guarded`) |
| `--read-only` | `BMCP_READ_ONLY` | Refuse anything that changes the scene or writes files |
| `--blender <path>` | `BLENDER_PATH` | Blender executable to use |
| `--pid <n>` | | Talk only to this Blender process |
| `--factory-startup` | `BMCP_FACTORY_STARTUP` | Start the Blenders this server launches without user add-ons or startup file |
| `--connect <host:port>` | `BMCP_CONNECT` | Talk to a remote bridge over TCP instead of local instances |
| `--token <token>` | `BMCP_TOKEN` | Token of that remote bridge (the `token` field of its instance file) |
| `--tcp-listen <host:port>` | `BMCP_TCP_LISTEN` | Make launched Blenders also listen on TCP (port 0 picks a free one) |
| `--sketchfab-token <token>` | `BMCP_SKETCHFAB_TOKEN` | [Sketchfab API token](https://sketchfab.com/settings/password), to import Sketchfab models (search works without it) |
| `--polypizza-key <key>` | `BMCP_POLYPIZZA_KEY` | [Poly Pizza API key](https://poly.pizza/settings/api), to search and import Poly Pizza models |

### Remote Blender

The bridge only listens on a local socket unless Blender starts with `BMCP_TCP_LISTEN` set, e.g. `BMCP_TCP_LISTEN=127.0.0.1:19876 blender`. It then also accepts TCP connections with the same framing and token handshake, and writes the bound address (`tcp`) next to the `token` in its instance file (`rust-blender-mcp instances` shows it). Keep it on a loopback address and reach it through an SSH tunnel: the token is the only protection and travels unencrypted.

```sh
ssh -N -L 19876:127.0.0.1:19876 render-box &
rust-blender-mcp --connect 127.0.0.1:19876 --token <token from the instance file>
```

## Build

```sh
cargo build --release
cargo test
cargo test --release -p rust-blender-mcp --test e2e -- --ignored   # needs Blender
```

## Star history

<a href="https://star-history.com/#EL4CTEO/rust-blender-mcp&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=EL4CTEO/rust-blender-mcp&type=Date&theme=dark">
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=EL4CTEO/rust-blender-mcp&type=Date">
    <img alt="Star history chart" src="https://api.star-history.com/svg?repos=EL4CTEO/rust-blender-mcp&type=Date" width="600">
  </picture>
</a>

## License

Apache-2.0. Not affiliated with the Blender Foundation; Blender is a trademark of the Blender Foundation.


## 仓库原文：crates/server/src/instructions.md（服务器发给模型的使用说明）

rust-blender-mcp drives a running Blender through a native bridge loaded inside it. Calls are fast (a few milliseconds), so prefer several small, verified steps over one large blind script.

Workflow
1. scene shows what exists. inspect gives every detail of one object, material, modifier or any other datablock; measure answers where things are and whether they touch.
2. Make changes with the dedicated tools first: object (create, transform, duplicate, scatter, delete, parent, join, origin, collections), set (any property), modifier, material, mesh_edit (cleanup, decimate, boolean, remesh, shading, set_geometry for raw geometry), uv, nodes (any node tree), animate, assets (Poly Haven, Sketchfab, Poly Pizza), file (open, save, import, export). Use exec for whatever they do not cover.
3. look after every meaningful change and judge the picture critically: proportions, intersections, floating parts, flipped faces, missing materials. Fix and look again. shading=face_orientation, material_id or uv_checker make flipped normals, material assignments and UV problems obvious; labels names objects in the picture and crop zooms into a detail.
4. For a presentable image, stage sets camera, lights and ground in one call; then render. render action=settings shows what a render would use and action=configure sets engine, samples, denoising, region and colour with a readback. render action=post denoises, grades and makes exposure variants of saved images without touching the scene.
5. Before handing off or exporting, run measure action=check with the profile of the destination, fix what it reports with mesh_edit, then file action=export with the matching preset.

Every changing call is one undo step and reports a diff of the scene. A failed call is rolled back and leaves nothing behind. Errors name the valid alternatives: read them instead of guessing again.

batch
- batch runs several of these calls in one round trip, as one undo step that is rolled back whole if any step fails. Use it for a known sequence of edits, not to skip looking at the result.
- scene and file show a scene revision that goes up with every change made through this server. Pass it as expected_revision so a batch refuses to run on a scene that changed since you read it (in an interactive session the user may be working too). dry_run checks the steps without running them.

exec
- End the script with an expression to get its value back.
- If unsure about an operator, type or property, ask inspect action=docs first. It reads the API of the Blender that is actually running; do not rely on memory of older versions.
- bpy.data and bmesh are more reliable than bpy.ops. Operators do work (the context is the 3D viewport) but depend on mode, selection and active object.
- Under the default guarded policy a script cannot import sys or subprocess (os is a stub with only path helpers), open files, reset or revert the scene, save files, or call operators that run scripts, open URLs or quit Blender. Use the file, bake and render tools for anything that touches the disk.

Conventions
- Units are metres unless scene says otherwise. Z is up, -Y is front.
- The object tool takes rotations in degrees. Raw properties (set, animate, exec) are in radians, as Blender stores them.
- Objects, materials and node ids are addressed by name; object lists also take globs such as "Wall*". inspect, set and animate address things as "kind:Name" or a path under bpy.data.
- Every tool takes an optional instance (a Blender pid): the call then goes to that instance, whichever is active, and render status, image and cancel see only that instance's jobs. When several agents share this server, each launches its own instance and passes instance on every later call. It goes on a batch itself, never on a step. session list, use and launch do not use it, and the active instance is shared by everyone on the server. If the active Blender dies, calls fail until session use or launch picks another. A --connect server has one Blender and refuses it.
- A session can be interactive (the user sees every change and may be working too) or headless. If no Blender is running, call session with action=launch (not available when the server was started with --connect).
- Never discard the user's unsaved work: file refuses to open or reset over unsaved changes unless told to, and file save_copy makes a checkpoint without touching the working file. With atomic=true a failed save never damages an existing file; file validate (cold_reopen=true) proves a .blend opens in a fresh Blender, and file diff lists what changed since a checkpoint.


## 仓库原文：crates/server/src/tools.rs 中各工具的描述

- `exec`：Run Python in Blender as one transaction. Returns printed output, the value of a trailing expression, and a diff of what changed in the scene. On an exception the scene is rolled back. Use it for anything the dedicated tools do not cover. Use read_only=true for scripts that only read: a read-write call always marks the file changed and adds an undo step.

- `scene`：Compact scene overview: settings, collections, and one line per object with the columns you pick. Filter by name glob, type, collection or selection. Start here to learn what exists. instances=true lists the evaluated instances. With view_layer_action it manages view layers instead: list them with their material override and per-collection exclude/holdout/indirect_only flags, create, activate, set those, or delete (each change is one undo step).

- `inspect`：Read-only lookups, picked by action. datablock (default): everything about one datablock or struct (target): its properties (those changed from default unless all=true), nested data, custom properties; works on any type through RNA introspection. docs: the Blender Python API read from the running Blender, so it matches this exact version: an operator, a type or a member for full signatures and enum values, or search by keywords (query); use it before guessing at an API. mesh: mesh geometry in bulk (object): counts and bounds, and on request vertex positions, faces, edges, normals or UVs, paged, with modifiers applied or in world space.

- `look`：See the scene. Returns one image: several orthographic angles on a labelled sheet (default), the scene camera, the user's viewport, the camera across frames, saved viewpoints or cameras on one sheet, a free view (pose), a section, image datablocks and files, or a comparison of two images with difference metrics. Diagnostic shadings (clay, face_orientation, material_id, uv_checker, wireframe) expose form, flipped normals, material assignments and UVs; labels names objects in the picture, crop zooms into a detail, clip cuts away near or far geometry. Nothing in the scene changes.

- `render`：Final render with the scene's engine (or an override): blocking still or animation (action=run, default), or a background worker from a checkpoint (start, then status, image with optional crop, cell and pass, or cancel). cameras or viewpoints render as cells, passes (with light groups and exposure variants) go to a multilayer EXR or PNGs, skip_existing resumes. settings reads the effective configuration (fields picks groups) and warns about conflicts such as GPU without a compute device; configure applies the typed fields and raw scene paths in `settings` as one undo step, returning the changes, what the engine cannot take, warnings and the effective result. post denoises, grades and makes exposure variants of saved images (files, globs) in a background Blender, reporting size, sha256 and noise of each output. For quick checks use look.

- `nodes`：Node trees as data, for shader materials, worlds, geometry nodes and the compositor. get dumps a tree as JSON; apply builds or edits one from the same JSON (nodes, values, links, group interface) in one call and lays new nodes out; describe lists a node type's sockets and properties; search finds node types by name. Prefer this over writing node code by hand.

- `file`：Files: the .blend (info, open, save, save_as, save_copy, new, deps, relink, purge, dedupe, validate, diff) and 3D exchange (export, import). save_copy leaves the working file alone (a checkpoint); atomic=true makes save_as and save_copy write a temporary file, check it and rename it into place, so a failed save never damages an existing file. Opening or starting a new file refuses to drop unsaved changes unless told to. export: presets for unity, unreal, godot, web and print; verify_reimport reads the file back and compares objects, triangles and materials; exports the given objects, else the selection with selected=true, else the whole scene. import: a 3D file, or objects or collections appended or linked from a .blend (one undo step).

- `undo`：Undo or redo steps in Blender's history and report what changed. Every mutating tool call is one step.

- `assets`：Free assets from three libraries. source=polyhaven (default): CC0 HDRIs, PBR textures and models. source=sketchfab: a large catalogue of user-made models, each with its own licence (mostly Creative Commons; some forbid commercial use); search is open, import needs a Sketchfab API token. source=polypizza: low-poly models, CC0 or CC-BY; needs a Poly Pizza API key. search lists matches with their licence; import downloads one (cached) and sets it up: an HDRI becomes the world lighting, a texture becomes a full PBR material (optionally assigned to an object), a model is added to the scene at its author's scale (check its size with measure). The import reply gives the credit line when the licence asks for one.

- `object`：Objects without a script: create primitives, lights, cameras, empties, text, curves from points or splines and collection instances; transform (yaw_only keeps objects upright); duplicate; delete; parent; join; apply transforms; move the origin; collections (move, create, rename, reparent, flags); select; show or hide; rename; convert to mesh; drop onto the surface below; drape onto chosen surface objects (rigidly by origin or lowest point, optionally tilted to the surface normal, or vertex by vertex); scatter seeded copies (linked by default) over surface meshes, avoiding exclude footprints, with structured placement data; set or remove custom properties; proxy (lighter viewport only). shared_policy decides what apply, origin, convert and join do to data shared with other objects. Takes names or globs. One undo step.

- `set`：Set properties of any datablock or struct by name: the write side of inspect. Works for objects, modifiers, materials, lights, cameras, render and scene settings, custom properties. Wrong names or values come back with the valid ones.

- `modifier`：The modifier stack of one or more objects: list it, add a modifier with its properties, change it, toggle it in viewport and render, apply it into the mesh, remove it, or reorder it. Geometry Nodes inputs are listed and set by socket name or identifier.

- `material`：Principled materials from plain values: colour, metallic, roughness, emission, alpha, transmission, and image textures per channel (correct colour spaces and normal map wired), with tiling via uv_scale, uv_offset and uv_rotation. set creates or updates and can assign to objects; linked_policy decides what happens to values aimed at texture-driven inputs. assign and list do the rest; replace swaps one material for another keeping slots; textures lists, packs, unpacks, recolours, repoints or reloads images; repair fixes imported FBX and OBJ materials; manifest gives JSON. For anything more elaborate use nodes.

- `mesh_edit`：Process meshes in one call: merge by distance, recalculate or flip normals, triangulate, tris to quads, decimate to a ratio or triangle count, subdivide, voxel remesh, fill holes, delete loose geometry, remove degenerates, limited dissolve, shade smooth/flat/auto, convex hull, boolean with another object (applied, or kept as a live modifier), symmetrize, separate loose parts or by material, and modelling on parts of a mesh: extrude, inset, bevel, set_face_material, set_sharp. select restricts an edit to faces, edges or vertices by index, material or bounding box. preserve_normals keeps custom split normals through triangulate, dissolve, decimate and shade_auto. set_geometry creates a mesh object, or replaces the geometry of an existing one, from verts and faces in one call: fast for any size, objects[0] names it. Reports counts before and after. The fixes for what measure action=check reports.

- `uv`：UVs: smart project, seam-based unwrap, cube, cylinder, sphere, lightmap pack, repack existing islands, planar projection (optionally in real-world metres per tile), transform (scale, rotate, offset existing UVs), transfer from another object, align (islands to a direction along +U), and a read-only audit (coverage, degenerate faces, islands outside 0-1, custom normals, texel density, orientation). Can write to a named UV layer. Needed before textures and baking.

- `bake`：Bake textures with Cycles: normal, ambient occlusion, diffuse, roughness, emission, combined and more, from high-poly objects onto a low-poly one or from an object's own shading. Creates the image, bakes, optionally saves it and wires it into the material. Returns a preview.

- `animate`：Keyframe animation: insert keyframes on any property (with values and interpolation), read the channels and keys of a datablock, clear them, and set the scene's frame range, frame rate and current frame. camera_path keys an orbit, a fly-through or a ride along a curve. Check the motion with look view=frames.

- `stage`：Set up a scene for a good render in one call: a camera that frames the targets (with optional 2-point architectural perspective, clip, lens shift and depth of field), studio or sun lighting sized to them, a world colour or local HDRI with rotation, a ground plane or shadow catcher, colour management (view transform, exposure, look), and engine, samples and resolution. Everything it makes is named Stage_* and replaced when called again. viewpoint_action saves the scene camera's pose, lens, shift, clipping, depth of field, resolution and colour management under a name in the .blend, and loads, lists or deletes saved viewpoints.

- `measure`：Spatial facts in world space with modifiers applied, picked by action: bounds, distance, raycast (one or a batch, with hit material), overlaps, islands, nearest surface points, camera_pick (image [x, y] to object/face/material), surface_sample (a height grid), section (a plane through meshes) and placement (ground gap, tilt, no-go overlap). Use it to place things precisely, inspect renders and find floating or interpenetrating parts. check validates meshes or the whole scene for a destination (profile general, game, print, scene or heavy) and reports problems with counts: non-manifold edges, flipped normals, zero-area faces, loose vertices, n-gons, missing UVs, unapplied scale, triangle budget, watertightness; scene profile: missing textures and libraries, wrong colour spaces, visibility mismatches, orphans; heavy: render weight. mesh_edit does the fixing. Results also come back as structured data.

- `batch`：Several tool calls in one round trip. Each step names a tool (object, set, modifier, material, mesh_edit, nodes, uv, animate, stage, scene, inspect, measure, file, exec, or render with action settings or configure) and its usual arguments, including its action. Every step is checked before any runs. By default the batch is atomic: one undo step, and if any step fails all of them are rolled back. dry_run only validates. expected_revision (the revision scene and file report) refuses to run if the scene changed meanwhile. Returns each step's result and the revision before and after.

- `session`：Manage Blender instances: list them, pick the active one, launch a new one (windowed or headless), or close a headless one.

## 仓库原文：crates/server/src/tools.rs 中的提示词与资源定义

```rust
const PROMPTS: &[(&str, &str, (&str, &str), &str)] = &[
    (
        "game_asset",
        "Model a game-ready asset and export it for an engine",
        (
            "asset",
            "What to make and for which engine, e.g. \"a wooden crate for Unity\"",
        ),
        "Build this in Blender as a game-ready asset: {arg}\n\n1. scene to see what exists. Block out the shape with object create and mesh_edit (or mesh_edit op=set_geometry for exact geometry), real-world scale in metres, origin at the bottom centre (object origin=bottom).\n2. look after each step and fix what looks wrong before adding detail.\n3. Materials with material or nodes; uv method=smart before any texture.\n4. For a high-to-low workflow, bake normal and diffuse from the detailed model onto the low-poly one.\n5. object apply for rotation and scale, then measure action=check with profile game and fix every error with mesh_edit.\n6. file action=export with the preset of the target engine, and report the triangle count and file size.",
    ),
    (
        "product_render",
        "Light and render an object like a product shot",
        ("subject", "The object or objects to present"),
        "Make a clean product render of: {arg}\n\n1. scene and look to see the subject. measure bounds if scale matters.\n2. stage with camera=iso (or a better angle), lighting=studio, ground=plane, engine=CYCLES, samples around 128, resolution 1920x1080.\n3. look view=camera shading=rendered to judge framing and light. Adjust with set (light energy, camera lens) or stage again with another angle.\n4. Improve materials if they look flat (material, or assets for Poly Haven textures and an HDRI).\n5. render to a file and describe what the image shows.",
    ),
    (
        "print_ready",
        "Make a mesh watertight and export it for 3D printing",
        (
            "object",
            "The object to prepare, and its intended size if known",
        ),
        "Prepare this for 3D printing: {arg}\n\n1. measure action=check with profile print. Read every error.\n2. Fix in this order with mesh_edit: merge, delete_loose, degenerate, fill_holes, normals. If it is still not watertight, remesh with a voxel size small enough to keep the detail.\n3. Apply modifiers and transforms (modifier apply, object apply).\n4. measure action=check again until it reports watertight with zero errors, and confirm the size in millimetres is what is wanted.\n5. file action=export with the print preset (STL in millimetres) and report volume and dimensions.",
    ),
    (
        "review_scene",
        "Inspect the open scene and report problems",
        ("focus", "Optional: what to pay attention to"),
        "Review the current Blender scene and report what should be fixed. Focus: {arg}\n\nUse scene for the inventory, look (angles, then camera if there is one) to see it, measure action=check for mesh problems, measure overlaps for interpenetrating parts, and material list for unused or default materials. Do not change anything. Finish with a short list of concrete problems ordered by importance, each with the tool call that would fix it.",
    ),
];

const RESOURCES: &[(&str, &str, &str)] = &[
    (
        "blender://scene",
        "scene",
        "Overview of the current scene: settings, collections and objects",
    ),
    (
        "blender://file",
        "file",
        "The open .blend file: path, unsaved changes, statistics",
    ),
    (
        "blender://instances",
        "instances",
        "Running Blender instances this server can reach",
    ),
];

```
