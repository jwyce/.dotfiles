---
name: baku
description: Drive headless Blender 5.3 with Baku (the `ba` CLI). Open a .blend once in a named session. Edit it in Psychoscript (bpy-style JavaScript) with one "ba script" call per round, then save. Review stills with "ba render.frame" and contact sheets with "ba render.contact_sheet". Cut PNG sequences with WAV audio into MP4. Use for scene builds, edits, animation, rendering and asset work through ba.
---

# Baku

**Two or more independent shots or fixes? Start them together.** Seed the board once, then dispatch the ready work immediately. Tasks coordinate workers; they don't launch them.
```sh
printf '%s' '[{"title":"Sleeve clip","to":"pose"},{"title":"Floor glare","to":"look"}]' | ba tasks add-batch --as lead
ba tasks ready
```
Share one absolute BAKU_RUNTIME_DIR. Give each worker a distinct `ba --session NAME`, scratch directory and output. Without delegation, issue those CLI calls concurrently yourself. Serialize edits to the same live scene or shared file. Mark finished cards done and dispatch newly unblocked work.

**Before Cycles:** check the whole motion in one `await ba.spatial.clearance({pairs:[{a:"Hand",b:"Coat"}],frame_start:1,frame_end:36})`. Inspect `worst_frame` and `failing_frames` (intersections), then preview with `await ba.render.contact_sheet({path:"check.png",frames:[1,18,36],preset:"workbench"})`. Avoid per-frame script loops.

```sh
ba script scene.js --root .
ba render.frame --path still.png
ba render.contact_sheet --json '{"path":"sheet.png","views":[{"location":[3,-5,2],"target":[0,0,0]}],"tile_width":480,"tile_height":320}'
ba --session NAME session.shutdown
```

**Updates (CLI only):** `ba update --check` checks the signed release without writing files.
Run `ba update` to install, `--channel stable|dev` to switch or `--force` to reinstall.
After updating, run `ba changelog --since <prev>` for release notes, or use `ba update --notes`.
For custom locations use `--prefix DIR --install-dir DIR` (`BAKU_PREFIX`, `BAKU_INSTALL`).
Refresh this skill from `current/skills/baku` after updating.

Baku keeps one warm Blender 5.3 per named session. Script it in Psychoscript (bpy-style JavaScript: `D` is `bpy.data`, `C` is `bpy.context`, no Python). Call commands in the same program with `await ba.<group>.<command>({...})`. Commands act on the live scene; the saved `.blend` is only what `session.open` reads and `session.save` writes.

**Editing a film?** Start with `ba edit help mix` and `ba edit get --project DIR`. Use only native `ba edit` for inspection, mixing, mastering, retakes and verification. No Python or external media tools.

**Pooled MCP:** start with `session_open({session:"film7-shot04",path})` or `session_reset({})` before your first script. Both replace a named scene or return a new id if unnamed. Reuse the returned id in `script_run({session,code})` and `job_wait({session,job_id})`. Reconnect with `session_list({})`, never by reopening. Use one `request_key` per open/reset and reuse it for retries within 24 hours. An unused anonymous foreground reset expires after 10 minutes.

## The loop

1. **Search and reuse first.** Run `ba extension list --query "<task>"` (MCP: `ba_describe {topic:"extensions",query:"<task>"}`), then use matching operations via `ba.extensions.use`. Check asset libraries, real Blender Cloth (`bake.physics` with `kind:"CLOTH"`) and `ba fluid presets` (JS: `ba.fluid.presets()`). Never hand-code complex anatomy, footwear, tailored garments or fluids with JS vertex math.
2. **Open once, read once.** Unless already open, use `ba.session.open({path})` or `ba.session.reset({width,height,fps})` for an empty scene. Inspect with `ba.scene.inspect({})`, then work live. **Before Cycles**, aim for a <1 s check on the key objects: `ba.camera.project({objects,exact:true,occlusion:true})` for cropping and visibility, `ba.scene.overlaps({objects,exact:true})` for intersections. Check a `render.frame` with `preset:"wireframe"` or `"workbench"`; fix problems first.
3. **Keep the script as source.** Keep edits in Psychoscript ES modules, one `script.run` per round. Use `snapshot.save` before risky changes and `snapshot.restore` to roll back. Save reusable hero assets separately from each shot’s `.blend`; rerender only changed shots or frame ranges. Keep milestone files, not a numbered `.blend` per experiment.
4. **Review four angles in one sheet.** Pass `views` to `render.contact_sheet` for Hero, Macro Close-Up, Side Silhouette and Ground Contact without creating cameras. Inspect clipping, seams, silhouette and floating feet before a full sequence.
5. **Render, conform, shut down.** Submit top-level `render.sequence --background`, then `job.wait` once. After success use `ba edit conform` for PNG shots, holds and WAV trim/fade/pad. Save edits and run `ba --session <name> session.shutdown` (MCP: `session_shutdown`) to free GPU memory.

**Sculpt:** Save a base snapshot. Keep pin or curve recipes and replay from that base: `await ba.mesh.sculpt_strokes({object:"Head",space:"world",strokes:[{op:"inflate",at:[0.03,-0.08,0.04],radius:0.025,strength:0.004,mirror:"x"}]})`. Use `curve:[[x,y,z],...]` instead of `at` for a strip. Coordinates and radii are metres; default space is object-local. Edge-distance falloff protects nearby folds. Use `mask_group` for weights and `preserve_volume:true` for Taubin smoothing. MCP: `ba_describe({command:"mesh.sculpt_strokes",full:true})` then `ba_exec`.

**Textures:** `ba texture extract photo.png --box 20,30,400,410 --tileable --delight --pbr-out mat` or `ba texture delight photo.png --pbr-out mat`.
**UV bake:** `ba texture project model.glb --material Skin --views cameras.json --delight --pbr-out face`. With script `root` use `await ba.texture.project({mesh:"model.glb",views:"cameras.json",out:"face",pbr:true})`; also `extract` and `delight`. MCP: `ba_describe({command:"texture.project"})`.
**Frame QA:** `ba image stats frame.png --luma-above 200 --mask 'r>80,g<25,b<40'` reports glints and red coverage. Spot freezes with `ba image diff --sequence 'frame_*.png'`; add `--box x0,y0,x1,y1` to crop either check. With script `root`: `await ba.image.stats({path:"frame.png"})` and `await ba.image.diff({a:"before.png",b:"after.png"})`.

**Measure fit.** `await ba.spatial.clearance({a:"Foot",b:"Floor"})` returns the gap in mm, state and world points. Use `await ba.spatial.section({object:"Pipe",axis:"z",value:1})` for contours, area and perimeter in scene units. Replace axis/value with `plane:{origin:[0,0,0],normal:[1,0,1]}` for a tilted cut. MCP: look these up with `ba_describe` and call `ba_exec` with `{command,params}`. Add `--near-gap-mm 5` to lint to flag hovering props (also static) above 0.5 mm and through 5 mm.

**Optional diagnostics, never a render gate.** `ba lint --frames 1:48 --step 2` (or `await ba.scene.lint({frames:"1:48",step:2})` inside script.run) ranks evaluated crossings, buried meshes and UV anisotropy, density, winding or missing UVs. Findings exit 0 by default. Only explicit `--fail-on error` or `--fail-on warning` makes findings exit 6. Verify intent before changing geometry: a weld or mirror may be deliberate. Default checks skip static pairs and parent attachments; use `--include-static` to inspect them. Save `--save-baseline before.json` before edits and compare with `--baseline before.json` on the same frames, or use `--allowlist '[{"a":"Glass_*","b":"Frame_?","reason":"sash"}]'`. Inspect `--crops DIR` for highlighted visible crossings and UV warnings. Pairs match either order; * matches any string, ? one character. Use closed solids for sampled depth and containment. Clipping up to 0.5 mm warns as `seam`; flush faces appear in `seams` (info). Collapse and stretch skip solid materials and uniform direct-UV swatches.

**Game assets:** Bakes refresh the view layer and check UV texel-centre coverage. Save data maps with `await ba.image.save({image:im.name,path,raw:true,bit_depth:16})` (PNG 8 or 16; EXR 16 or 32). Bake tangent/object/AO/thickness/height/ID/color maps on the GPU from scene mesh objects with `ba bake.maps --low HeroLow --high HeroHigh --directory maps --maps '["normal","ao"]'` (writes `directory/{map}.{ext}`, returns paths and metrics). `await ba.export.glb({path:"hero.glb",objects:["Hero"]})` writes atomically and returns triangle, vertex, defect and Y-up bounds stats. For per-object views, pass `targets:["Hero"], stats_overlay:true` to `render.contact_sheet`.

A round from Code Mode (in a plain shell, run the same heredoc):

```js
// @input: js <<'END'
await ba.session.open({path: '/abs/shot.blend'});   // first round only
const hero = D.objects.get('Hero');
hero.location = [1, 0, 0];
await ba.session.save({path: '/abs/shot.blend'});
const still = await ba.render.frame({path: '/abs/r1.png', preset: 'workbench'});
return {luma: still.stats.mean_luma};

END
const run = await tools.shell({
  workdir: "/abs",
  command: "ba --session shot script --timeout_ms 600000 --root /abs - <<'EOF'\n" + inputs.js + "\nEOF",
});
if (run.exitCode !== 0) throw new Error(run.output);
const out = JSON.parse(run.output);
for (const p of out.previews ?? []) await tools.read({path: p});
const {result, result_file, truncated, warnings, problems} = out;
return {result, result_file, truncated, warnings, problems};
```

- **Stop on the first failure.** A failed `ba` call exits non-zero (scripts roll back by default): check `exitCode` before the next step, as the template does, and start a Bash script of `ba` calls with `set -eo pipefail`. Never render or read frames after a failed build.
- `EOF` stands alone on its line, and an empty line comes before `END`. The shell's `workdir` must already exist; on another machine, prefix `workdir` and the preview paths with its name.
- `ba script` is the CLI form of the `script.run` command (`ba describe script.run`). Its flags follow `script`: `--timeout_ms`, `--root` (absolute work directory for `fs`), `--module_paths`, `--params '{"n": 3}'` (the program reads `params.n`).
- `script.run` strips erasable TypeScript for `.ts`/`.mts` files or `typescript:true`.
- Operators take their keyword arguments as one object: `bpy.ops.mesh.primitive_uv_sphere_add({radius: 1, location: [0, 0, 1]})`, not `f(k=v)`. `references/js.md` lists the other differences from bpy.
- Return names, counts and paths. Past 32 KiB of JSON, `result` is `null`: read `result_file` in session scratch (`result_bytes` is its size) before shutdown. If `truncated` is true, logs hit `max_output_bytes` (default 4 MiB); a result over `max_result_mb` (default 64 MiB) fails the run. Return less.
- Check `warnings` and `problems` for writes that did not hold, scene issues and what a reopen loses.
- Through the `baku` MCP server (`ba mcp`) send the program as `code` to `script_run`; renders arrive attached. For long calls send `_meta.progressToken` and reset the client timeout on progress.

## Sessions

- On the CLI use `ba --session <name>`; legacy MCP selects at launch (`--session`, then `BAKU_SESSION`, then `default`); `ba_session_use({})` shows the selection, `ba_session_use({name})` switches (started on first use). A name is one live scene in one runtime root (`~/.baku`, `BAKU_RUNTIME_DIR` or `--runtime-dir`), and `session_list` sees only that root. Names are addresses, not credentials: use a unique prefix in a shared root and close only sessions you created.
- In a sandbox, where `~/.baku` is read-only or so deep a session's socket path is too long, run with `BAKU_RUNTIME_DIR=/tmp/baku` (any short folder you can write).
- Check `session.info` → `gpu.enabled`, `gpu.reason` and, after initialization, `gpu.renderer` (it may be software). On Linux `gpu: auto` needs a device it can open. If Vulkan fails to start, the session falls back to CPU (Cycles only; EEVEE and Workbench need a working GPU backend).
- Pass absolute paths: `//` is relative to the open .blend and `~` is home; an MCP server starts in its working directory.
- A session runs one command at a time. Do parallel work in a second session with another name.
- `session.open`, `session.reset` and `snapshot.restore` replace the live scene and its filepath: get `C.scene` and `D.*` again after them (old references throw "stale").
- After a Baku update, or when a result says `daemon_stale` or a call is refused naming two protocol versions: `session.save`, then `session.shutdown`, and restart the `baku` MCP server if you use one. Open the saved file in a new session to use the new build.
- `ba daemon list` lists the running sessions (MCP: `session_list`); check that a session stopped with it, not with `pgrep`.

## Scripts

- **Solver frames:** reuse `face_vertices` and `face_sizes` (Int32Arrays) and stream little-endian XYZ:
  ```js
  const b = fs.read_bytes('frame.bin');
  bulk.mesh_upload({object:'Cloth', positions:new Float32Array(b.buffer,b.byteOffset,b.byteLength/4), face_vertices, face_sizes});
  ```
- **Budget:** `--timeout_ms` (default 600000, ten minutes) counts the run's own time, excluding frame, contact sheet and sequence renders, GPU queues and kernel compilation. A run past it stops with `TIMEOUT` and is rolled back, so give a long build its budget up front.
- **Save last:** put `session.save` after the round's edits (renders may follow it). A run that fails after its save leaves a file holding edits the session no longer has.
- **Rollback:** by default a failed script undoes scene edits, `fs.write`, `fs.write_bytes` and `image.save`. Check `error.details.rolled_back` and `details.files`. `details.scene` describes the restored scene only after an open, reset or snapshot restore, or when the run started empty. Copies saved during the run (`details.saved`), renders and exports persist. Posted copies, previews and log entries also persist across snapshot restores.
- **Probe without changing:** a read-only program leaves the scene and the file untouched, so return what you measured; never throw to probe. For temporary geometry or text, pass `rollback:true` to `script.run` and return your measurements normally. The scene and tracked files are restored on success too; omit `post` and persistent commands.
- **Helpers:** keep reusable functions in an ES module in the work directory. Run with `--root DIR --module_paths DIR`, write the module once with `fs.write('h.js', src)`, and from then on `import { f } from './h.js'` (a rewritten file is read again). A module imports what it uses: `import bpy from 'bpy'`, `import { Vector } from 'mathutils'`. For several directories, use `--module_paths "A:B"`.
- **fs** reads under `--root` and read-only module paths; writes under `--root` roll back on atomic failure. Use `read`/`write` for UTF-8, `fs.read_bytes(path, {offset, length})` (optional byte range) and `fs.write_bytes(path, viewOrBuffer)` for binary, plus `list`, `exists` and `stat`. To append: `fs.write(p, (fs.exists(p) ? fs.read(p) : '') + row)`.
- **Memory defaults:** `--max_objects` 2M live JS objects, `--max_strings` 4M live strings, `--max_array_length` 64M elements per array (a 4K RGBA image's pixels) (typed too; exceeding it throws `RangeError`). Raise the limit you hit separately from `--max_heap_mb` (1024 MiB).
- **Dense meshes:** use `await bulk.mesh_upload({object: ob.name, positions, face_vertices, face_sizes})` (`Float32Array` XYZ, `Int32Array` or `Uint32Array` indices and sizes). Optional: `material_indices` (`Int32Array`, one slot per face), `uvs` (`Float32Array`, UV per corner) and `colors` (`Float32Array`, linear RGBA; `color_domain:"CORNER"` in `face_vertices` order or `"POINT"` per vertex).
- `render.sequence --worker linux` (JS: `worker:"linux"`) pins every frame to one hostname, label or unique ID prefix (8+ hex); home/local pins here. No fallback.
- **Farm fluid playback:** `.bfluid` = **Baku Fluid**, a generic binary cache for water, beer, espresso, honey, blood and custom liquids. Smoke and fire use OpenVDB (`.vdb`). Save the scene beside the take, set `D.objects["Pour"]["baku_fluid_sequence_dir"] = "//take"` and `baku_fluid_layer` to `liquid` or `spray`, or use native Volume sequences. `render.sequence` transfers referenced samples; keep `sequence.json` and `.scalars` together. Inspect `ba status` for `mae_milli`, `max`, `p99_99` and `outliers_gt32`. Use `--farm-calibration strict` for a hard maximum, `off` only on trusted fleets.
- **Rigid bodies:** use `ba rigid presets` / `rigid.presets` (`rigid_preset` preview|balanced|quality) and `ba rigid solve` / `rigid.solve` (default `solver:"AUTO"`, `to_keyframes:true`) instead of a custom harness; `bake.physics` accepts `kind:"RIGID_BODY"` as a `RIGIDBODY` alias.
- **Cloth:** `ba bake.physics --kind CLOTH` automatically selects GPU when supported; `ba.cloth.solve({objects,frames,preset})` forces keyed GPU playback.
- **Soft bodies:** `ba bake.physics --kind SOFT_BODY` uses AUTO (GPU when supported, otherwise BLENDER), GPU or BLENDER; `ba.softbody.solve({objects,frames,preset})` defaults to AUTO and `ba softbody presets` / `ba.softbody.presets()` lists flesh|muscle|cushion_foam|silicone_rubber|jelly|firm_rubber.
- **Animated fluids:** use `ba fluid solve` or `ba.fluid.solve({scenario:"wall_splat_rivulets",frames:24,sequence_dir:"splat"})` instead of a Rust/JSON harness. The JS call keys a collection for `render.sequence`. Native caches include liquid and persistent instanced spray (`.bfluid`), wetting, thin film and shallow water (`.ba_mseq`); use `vdb_dir` for gas volume export (`.vdb`). Play a binary mesh cache from `ba fluid solve --out-dir` with `ba.fluid.import_sequence({sequence_dir})`, or seek with `ba.fluid.load_sequence_frame({sequence_dir,layer:"liquid",frame:8,object:"Splash"})`. See `ba_describe {topic:"physics"}`.
- **Flood release:** Build the visible set first and drive rigid analytic colliders and render objects from one track. Include both leaves, lintel, jambs, floor and moving props. Example `colliders:[{id:"L",sticky:true,shape:{Box:{center:[-.5,0,1],half_extents:[.5,.08,1]}},keyframes:[{frame:12,translation:[0,0,0]},{frame:35,translation:[-1.1,0,0]}]}]`. Source frames, metres from rest, optional `rotation:[x,y,z,w]` about a shared `pivot`. Mark each collider that should catch wet blood/water trails `sticky:true` — include inner returns, the back wall and moving props. `receivers:"auto"` is the liquid default and binds every face. Explicit box-face lists replace it; `receivers:[]` disables it. Use a single non-overlapping reservoir, vertical gravity and ≤25 mm voxels (tighten bounds or raise resolution); `meshing:{surface_scale:2}` refines sheets. Cycles Beer–Lambert optics attach automatically unless you name a layer material or set `auto_material:false`. Check every opening frame, the downstream dry hold and the retreat with `scene.overlaps` (`exact:true`, visible meshes only). Re-light the cache; don't move or smooth the liquid after solving.

### Fluid V5 recipes

Pick a **scenario** for the staging or supply your own emitters. A **preset** supplies editable physics, surface and Cycles defaults. `ba fluid presets` / `ba.fluid.presets()` returns every value.

| Preset | Density kg/m³ | Viscosity Pa·s | Tension N/m | IOR | Starting look |
|---|---:|---:|---:|---:|---|
| `water` | 1000 | .001 | .072 | 1.333 | mobile, clear |
| `blood` (`arterial_blood`) | 1060 | .0045 | .052 | 1.370 | deep garnet, ruby thin sheets |
| `thick_blood` | 1080 | .35 | .064 | 1.370 | slow, clinging crimson |
| `slime` | 1080 | .68 | .052 | 1.395 | translucent green gel |
| `goo` (`ooze`) | 1250 | 2.5 | .080 | 1.420 | dense green paste |
| `honey` | 1420 | 6 | .068 | 1.490 | amber ropes |
| `oil` | 895 | .077 | .031 | 1.465 | glossy gold |
| `milk` | 1030 | .002 | .048 | 1.345 | scattering ivory |
| `mercury` | 13534 | .00153 | .485 | — | reflective, no foam |
| `custom` | — | — | — | — | raw controls, also available without a preset |

```js
ba.fluid.solve({scenario:"blood_spray", frames:48, preset:"blood",
  viscosity:0.012, surface_tension:0.045, adhesion:{contact_angle_deg:29},
  optics:{roughness:0.031, micro_ripple_scale:0.0065}, sequence_dir:"take-01"})
```

```text
  V5: each liquid emitter may bind phase:"milk" or phase:{preset:"blood",viscosity:0.04,
    color:[0.65,0.01,0.015],absorption:[1,62,48],roughness:0.08,mixing_rate:0.6}.
  Up to three additional recipes plus the carrier. Without a phase preset inherit the carrier.
  mixing_rate in s⁻¹ (0 keeps sharp ribbons). Mixing uses one shared velocity field.
  Either foam:false or whitewater:false disables all secondary particles. Use foam:{edge_affinity:2,edge_shear_threshold:0.4,
    trapped_air_rate:18,crest_threshold:0.3,vorticity_threshold:30,dissolve_rate_s:0.8,
    clumping:0.55,bubble_radius_mm:0.6,tint:[1,0.94,0.88]} tunes cellular froth.
  Keep .scalars files with the liquid cache; auto materials read mix_color and foam_density.
```

Only supplied fields change, including inside `adhesion`, `whitewater`, `foam`, `meshing` and `optics`. For raw inputs, omit both scenario and preset or use `preset:"custom"`. Physics can be flat or under `physics`: `rest_density`, `viscosity`, `shear_thinning_index`, `yield_stress`, `surface_tension`, `flip_ratio`. `optics.absorption` is RGB extinction from absorption in m⁻¹; alternatively give `volume_absorption_color` and `volume_absorption_density`. `ior`, `roughness`, `specular`, `subsurface`, `micro_ripple_scale` (m), `micro_ripple_strength` and `foam_strength` are editable. Resolved optics travel with the cache; pass an optics patch to import_sequence or load_sequence_frame to re-light a take. CLI: `ba fluid solve --scene blood_spray --preset blood --recipe '{"viscosity":0.012,"optics":{"roughness":0.031}}'`.

- Default `max_particles:4000000` uses Narrow-Band FLIP: 12 markers/cell in a 3–4-cell liquid/solid collar, conservative Eulerian interior. `narrow_band:true|false` overrides automatic selection at 1M slots. Raise the cap to 10M for very large sheets. Check `liquid.particles_peak`, `liquid.narrow_band` (including deferred requests) and `liquid.reserved_bytes`.
- `meshing.surface_scale:2` is the default, with three curvature/bilateral SDF passes and two Taubin pairs. Check the **effective** `surface_scale` and `surface_mm`: tight VRAM or binding limits may fall back to 1. The pressure pitch stays unchanged.
- For a plate, use `layers:["shallow_water"]` with no 3D emitter. `thin_film` also supports `capillary`. Give a 512²–1024² grid, optional signed row-major `bed` offsets (m) or recessed `grout`, and `yield_pa` for contact pinning. Waves displace the mesh and normals without adding to the liquid budget. `driver` names an upright keyed Box intersecting the pool; key the visible blade from the same track. Drops use one-based solver steps (including preroll) and add mass only through `volume_ml`. Use XY metres for water and local UV metres for film.

```js
ba.fluid.solve({preset:"blood", fps:96, frames:48, layers:["shallow_water"],
  sequence_dir:"plate", shallow_water:{resolution:[512,512], origin_xy:[-.256,-.256],
  size_xy:[.512,.512], base_depth_m:.003, surface_z:.003, drag_rate:12,
  capillary:{pool:{center:[0,0],radii:[.13,.09]}, yield_pa:3.5,
    grout:{spacing:[.12,.09],width_m:.007,depth_m:.002},
    drops:[{frame:6,center:[.02,-.01],radius_m:.004,impulse_m_s:-.06,volume_ml:.05}]}}})
```

## Renders

- Engines are `C.scene.render.engine = 'BLENDER_EEVEE'` (samples: `C.scene.eevee.taa_render_samples`) or `'CYCLES'` (`C.scene.cycles.samples`).
- `ShaderNodeMix`: use `A`/`B`/`Result` by name; `ShaderNodeMath` and `ShaderNodeVectorMath` repeat `Value`/`Vector`, so use `inputs[0]` / `inputs[1]`.
- **Check `degraded_warnings`** for affected frames and fixes. On `render.frame` or `render.sequence` use `strict_warnings:true` to fail on severe degradation (e.g. EEVEE shadow overflow) and keep written frames.
- **Cycles follows the scene.** Fresh GPU sessions on macOS start on `GPU` with `AUTO` or `METAL`; other fresh scenes start on `CPU`. For GPU renders set `C.scene.cycles.device = 'GPU'` and save, or pass `device: 'GPU'` to `render.frame`, `render.contact_sheet` (preset `scene`) or `render.sequence` for one call. Check `device` on the frame or sequence result; `warnings` flag CPU use when a Cycles GPU is available.
- `ba.render.frame({path})` uses the scene's settings, including resolution percentage; `percentage: 50` overrides it (half width and height). With a `reference` image, read `reference.guide` for alignment, lighting, fine detail and local errors. Use `attach:'none'` on numeric trials, `'small'` for just the new view or `'full'` for a comparison.
- **Optional milestone copy and preview:** `script_run({session,root:"//",code:"D.objects.get('Hero').location=[1,0,0]",post:{save:"//approved.blend",preview:{reference:"//target.png"}}})`. `//` is beside the open file. Choose a fresh path; existing outputs are refused. A fresh copy and sibling PNG are saved; only the new view is attached by default. Optional `post.log:{path:"takes.jsonl",entry:{round:1,rationale:"shift right"}}` adds both paths on success. Check `post.error` before retrying: edits and completed files stand.
- **Custom angles, no scene edits:** `await ba.render.contact_sheet({path, preset:"workbench", views:[{label:"Hero",location,target,lens:50},{label:"Top",location:[0,0,6],target}]})`. Each view can set `frame`; labels sit above tiles. Omit `views` to use existing shots or cameras.
- **Use `render.contact_sheet` for grids, never host Python/PIL.** `ba.render.contact_sheet({path, frames: [1, 24, 48]})` puts many frames in one image (`tile_width` sets the tile size); `{path, images: ['/abs/a.png', '/abs/b.png']}` tiles files you already have, and `{path, images: '/abs/frames/frame_*.png', frames: [1, 48, 96]}` picks frames from a rendered sequence. Its `cells` is the path of a JSON file whose `cells` array has `mean_luma`, `blank` and, for numbered tiles, `frame`. Tiles render at tile size, so judge size-dependent effects (bloom, glare) on a full still.
- **Verified reuse:** set the same absolute `BAKU_FRAME_STORE` before starting both the daemon and editor. Eligible unchanged `render.sequence` frames can hit across runs; still renders do not. Keep `frames.json` for verified `take.add` (`kind:"sequence"`).
- A frame range renders from the shell, outside any script budget, for as long as it takes:
  `ba --session shot render.sequence --out_dir /abs/frames --frame_start 1 --frame_end 120 --encode_mp4 clip.mp4`
  Frames are written as `frame_0001.png`, ... `--percentage`, `--samples`, `--width` and `--height` override the scene for this call; the MP4 takes the scene's frame rate unless `--fps` says otherwise. `encode_mp4` takes an absolute path or one relative to `out_dir`; `--audio /abs/mix.wav` pads with silence or cuts to the exact video duration. Keep width and height even. Frame files already there are overwritten. Read `frames_rendered`, `steady_frame_ms`, `video_path` and `resolution` (`[width, height, percentage]`) from stdout JSON. The compact result keeps `blank_frames` and `warnings` when present. `--detail` adds `frames[]` with flat `mean_luma`, `clipped_pct` and `is_blank`.
- GPU renders, `ba fluid solve|bench`, `ba.fluid.solve` and GPU fluid bakes share machine-wide admission (`gpu_wait_ms`). Use `ba gpu status` to see holders and waiters. Use `ba gpu run -- PROGRAM ARGS...` for external workloads. Run Baku directly; never wrap a render or solve in another lock. To stop a render, use `job.cancel` or `session.shutdown`, never kill the client.
- To work meanwhile, add `--background`, work in another session, then call `ba --session shot job.wait --job_id <id>` once. Without `--timeout_ms` it waits until the job ends. Check `state`; on success read `result`. Never poll processes or PNGs; wait for success before assembly. Jobs are top-level only, outside `script.run`.
- The first render can spend seconds to minutes compiling shaders. Judge speed by `steady_frame_ms`, not by total time divided by frames.

## Finish a cut

Use **`ba edit` instead of raw ffmpeg** for PNG sequences, shot assembly, holds and WAV trim/fade/mux. Put matching PNGs and mono or stereo audio under `reel/` (paths below are relative to that project). One command builds and verifies H.264/AAC, default 1080p24:

```sh
ba edit conform --project reel --args '{"clips":[{"images":"frames/*.png","hold_frames":12},{"still":"card.png","duration":24}],"audio":{"path":"track.wav","trim_start":0,"trim_end":18.12,"fade_out_ms":25,"pad_to_video":true}}'
```

`images` also takes a directory or ordered paths (repeats OK). Trim times are seconds. `ba edit help conform` shows ranges, twos and `hold_until_audio_end`. For a changed single-track conform pass `--rev N`; `ba edit build --project reel` rebuilds pinned inputs, reusing unchanged segments. Run `ba edit verify --project reel` and `ba edit sheet --project reel` for QA. Movies need the Linux x64 bundle or matching `BAKU_EDIT_LIB_DIR`.

### Native audio mixing, mastering and incremental retakes

Native film mix (ba edit help mix). Use ba edit alone, including inspection. No Python, ffprobe, external mixer or manual project-file edits.
NEVER rm -rf an existing ba edit project between retakes. Keep project.json, history and caches.
render.sequence or render.frame into shots/SHOT/frames/TAKE/ seals a take (changes become TAKE~2). ba edit get lists picks and disk takes; ba edit sync imports complete ones (--pick-latest to switch).
Apply {"op":"take.pick","shot":"s","take":"alt"} even before sync. Use path instead of take to probe media; {"op":"media.set","shot":"s","path":"cuts/new"} keeps v1, v2, … and picks the new version.
Check cleaned stems without pictures: ba edit export --project reel --out check --audio-only [--stem ID | --stems ID,ID]
Only audio.json and aligned stereo 48 kHz PCM24 WAVs are written (post-FX and ducking, pre-master). Unselected keys still drive ducking.
Use audio[].path from the receipt: ba edit get --project check --args '{"wav":"stem-0.wav"}'
For source format and 48 kHz levels: ba edit get --project reel --args '{"audio":"voice.mp3"}' (alias: wav)
Meter post-FX pre-master stems: ba edit verify --project reel --stems or get --args '{"mix":true,"meter":true}' (optional "stem_ids":["bed"]); peak_sample & rms_dbfs match aligned PCM24, active_rms_dbfs spans the cue.
get --args '{"audio":"film.mp4","step_ms":250}' (also wav or "mix":true pre-AAC master); or "windows":[[0,48000]] half-open, unit samples (48 kHz), seconds or frames (file needs "rate":[30,1]); ≤4096 slices, peak_sample local, timeline_peak_sample absolute.
Audio inspection also reports clipped_samples (|x| ≥ .999), clipped_runs per channel, dc_offset (largest absolute channel mean, signed), noise_floor_p10_dbfs and estimated_snr_db (P90−P10 of 50 ms RMS, ignore a tail under 25 ms after a full frame; silence/undefined = null). Use "analyze":false for levels only.
bands_dbfs edges: 40/160/300/3000/8000 Hz. hum_peaks: strongest 30–1000 Hz DC-removed Blackman-Harris Welch peaks (Hz, main-lobe RMS dBFS, prominence ≥8 dB over local median). warnings are advisory: speech and music can also produce peaks; compare before cutting.
Optional ordered fx on stem.set (after source mapping, before trim/duck/pan; duck keys stay dry) or mastering.set (after sum, before mastering). ba edit export --out prints stem fx only. Max 16 inserts per chain, one denoise.
Example stem field: "fx":[{"kind":"highpass","hz":80,"order":4},{"kind":"notch","hz":60,"q":24,"harmonics":3},{"kind":"denoise","strength":0.6}]
kind highpass/lowpass: hz 1..23999, order 2 (default) or 4 Butterworth; optional q for order 2 only. bandpass/notch: hz, q 0.1..100; notch harmonics 1..6 including fundamental, all below 24 kHz. peaking/low_shelf/high_shelf: hz, q, gain_db ±24.
gate/compressor/deesser: threshold_db -120..0, ratio 1..100, attack_ms and release_ms 0.01..10000. Linked stereo. Gate also needs floor_db -120..0, hold_ms 0..10000, hysteresis_db 0..36. Compressor options: detector rms (default) or peak, knee_db 0..48 and makeup_db ±24 (both default 0). Deesser needs max_reduction_db 0..60, defaults hz 6500, q 2.
soft_clip: drive_db ±24 and ceiling_db -60..0 (both default 0). denoise: mode spectral, strength 0..1 (0.8), floor_db -80..0 (-24). Adaptive noise tracking waits for diffuse audio before learning a noise floor; use a notch for steady hum.
For all pinned cues and mastering settings: ba edit get --project reel --args '{"mix":true}'
Read ba edit get --project reel (current revision, shots, source handles); apply only changes at that revision with a fresh --id, then build and verify. Don't reconform a multistem timeline.
Example: existing 2-second picture at revision 1; put mono/stereo WAVs in reel/ (music ≥2 s).
```sh
ba edit apply --project reel --rev 1 --id mix1 --ops '[
  {"op":"stem.set","stem":{"id":"vo","role":"dialogue","source":"voice.wav","at":24000}},
  {"op":"stem.set","stem":{"id":"bed","role":"music","source":"music.wav","at":0,"source_in":0,"samples":96000,"gain_db":-3,"fade_in_ms":10,"fade_out_ms":12,"fade_curve":"linear","duck":{"key":"vo","duck_db":-18,"attack_ms":10,"hold_ms":80,"release_ms":250,"headroom_db":12},"silence":[[48000,54000]],"duck_ranges":[{"at":[72000,84000],"duck_db":-9}]}},
  {"op":"stem.set","stem":{"id":"hit","role":"sfx","source":"hit.wav","at":60000,"gain_db":-6}},
  {"op":"mastering.set","mastering":{"loudness_lufs":-16,"true_peak_dbtp":-1.5}}
]'
ba edit build --project reel --rev 2
ba edit verify --project reel --rev 2
```

stem.set replaces one whole cue by id. Use distinct ids to cut the same source repeatedly.
source = project-relative WAV (PCM16/24/32 or float32), MP3, M4A/AAC, FLAC or Ogg Vorbis; or media = registered audio id. Mono/stereo 8–192 kHz auto-converts to 48 kHz stereo, cached by source SHA-256.
role: dialogue (default), music, sfx, ambience. All audio positions are integer 48 kHz sample frames (48/ms).
at = signed timeline start (0); source_in = source start (0); samples = length (0/omitted: rest of source). Picture fixes end.
gain_db = trim (-120..36, default 0) times gain_ratio [1,1] (linear 0..64); pan -1 left to 1 right (0).
fade_in_ms/fade_out_ms: whole ms (0), or fade_in/fade_out in samples (0); sum ≤ samples. fade_curve: linear (default) or exponential.
Optional automation.gain / automation.pan: sorted [{ "at":0,"value":1 }] in cue-local samples, linear interpolation; gain multiplies (0..64), pan overrides (-1..1).
Optional doppler: apex (local sample 0), speed (0 m/s), closest (1 m), sound_speed (343 m/s); absolute speed below sound_speed.
duck (off unless object on bed): key = dialogue stem id (omit for all unducked dialogue); pre-gain peak above threshold_db (-30 dBFS, -120..0).
duck_db: negative trim [-60,0), default -6. attack_ms 20 / release_ms 500 exponential time constants, hold_ms 80 after trigger (0 for legacy key without duck_db); whole ms 0..10000.
headroom_db (off; 0..60) deepens attenuation for that key-over-bed peak margin (100 ms decay, key after static trim).
Legacy positive depth_db 6 and attack/release 960/24000 samples: use one spelling per control.
silence and duck_ranges default []; sorted disjoint absolute timeline [start,end) pairs per list. Hard mute wins, else deepest duck_db (-120 to <0) wins. For total silence mute every stem.
mastering.set replaces settings. loudness_lufs (off, -60..0) targets BS.1770-4 / EBU R128 integrated loudness (needs ≥400 ms measurable audio).
true_peak_dbtp (-60..0, default -1) is a ceiling, not a target. Either field enables stereo 4× look-ahead limiting. Legacy: gain_ratio [1,1], ceiling_mdbtp -1000 (milli-dBTP), static attenuation.
build and verify: movies[] reports decoded integrated_lufs (±0.2 LU when targeted), true_peak_dbtp, lag_samples (null if ambiguous), master_gain_db (static gain, before dynamic limiting), duck_events (trigger runs + explicit dips). Unattainable targets fail publication.
Picture-only retake example at revision 2 (existing shot end uses source frames [0,24)):
```sh
ba edit apply --project reel --rev 2 --id end2 --ops '[{"op":"take.add","shot":"end","take":"v2","media":{"available":[0,24],"source":{"kind":"solid","rgb":[70,100,130]}}},{"op":"take.pick","shot":"end","take":"v2"}]'
ba edit build --project reel --rev 3
ba edit verify --project reel --rev 3
```
Use clip.set for a replacement placement, stem.set for a cue. Unchanged GOPs and audio are reused byte-for-byte (copied_gops, aac_encoded:false, remixed_blocks:0).

## Multi-agent productions

Coordinate independent fixes even when driving several sessions yourself. Requires config `tasks` (on by default). Every write names your role, any name, with `--as <role>`; one store per runtime root (`~/.baku/tasks/`) is shared by every agent. `ba task --help` prints every flag; over MCP the tools are `task` (`op: add|set|note`), `put`, `wait` and `status`.

**For independent assets use scoped CLI tasks.** Director: agree world origin, units, contact planes, palette, camera and lighting ownership. Give each worker one asset, one unique session and scratch directory, and a shared absolute `BAKU_RUNTIME_DIR`. Create `ba task add "scope + acceptance criteria" --as lead --to artist --deliver Hero.blend --origin-file brief.txt`. Dispatch the agent explicitly; tasks coordinate but do not launch agents. Give a **first delivery deadline**, not just a lease: reserve time for review and assembly. Include one world-space size or contact check per part, a shared camera reference and exactly one owner for final lighting.

1. Worker: `ba task show t1`, then `ba task claim t1 --as artist`. Keep `handoff.lease` N. Renew before expiry with `ba task heartbeat t1 --as artist --lease N` (default 900 s, configurable with `--seconds`). After expiry a replacement can claim; use a fresh session and path. Roles are cooperative labels, not authentication.
2. Build just the named **Hero** root collection in a fresh scene; pack dependencies, save a standalone .blend (or deliver one self-contained .glb). Save a complete first take before polishing. Run lint, measure contacts with clearance, render and inspect. Checkpoint before expensive checks; after any daemon recovery verify the open file before trusting results. Submit on time; leave optional refinements for review. `ba task submit t1 Hero.blend --as artist --lease N` snapshots the bytes and wakes the creator. Do not edit snapshots.
3. Creator: inspect `handoff.submission.path` in another session. Check the collection, render, scale and fit. `ba task review t1 --as lead --receipt R` accepts that exact submission; `ba task reopen t1 --as lead --receipt R --reason "measured defect"` wakes the worker for a new claim. R is `handoff.submission.receipt`. Use bounded waits and inspect expiry with `ba status` after timeouts.
4. In a clean scene `ba --session shot task assemble t1 t2` appends approved collections or imports GLBs. Optional `--link` keeps .blend collections linked; retain the runtime snapshots. Pick the active camera and world in shot and save the assembly immediately. Check the combined silhouette and relative scale from the final camera, lint across assets, inspect the render and save the revision.

For unscoped notes and derivatives:
- `ba task add "<title>" --as <role> --origin-file note.txt [--to <role>] [--parent tN] [--needs tN ...]` files the user's words verbatim (`--origin TEXT` for a short one). No command changes an origin; every card shows it and its parents'.
- `ba task set tN --as <role> [--state open|doing|blocked|review|done|cancelled] [--to <role>] [--needs tN ...]` changes a task; `ba task note tN --as <role> "<text>"` wakes only its assignee.
- `ba put <name> <path> --as <role> [--from <name> ...] [--task tN]` publishes a file or folder as the next version of `<name>`, built from the latest versions of `--from`. Ordinary puts go STALE once one of those has a newer version.
- To reuse a reproducible file, select the live producer with `--session NAME` (pooled MCP: `producer: NAME`), use a new path and add `--recipe <spec>` before running the producer. List every input file in `--from` and include the engine, device and settings in the spec. A hit restores and publishes the verified file. On `hit:false`, build the file and repeat the put with `--record <key>` from that reply. Keep the producer scene and inputs fixed from probe through record. The key checks the live scene, referenced files, build, configuration and device too. Between recipe puts, byte-identical inputs stop staleness propagating. Omit the recipe for folders, undeclared dependencies or files over 512 MiB.
- `ba wait --as <role> [--job <session>:<job_id>]` is the only way to wait for another agent: it blocks, spending no turns, until work is assigned to you, someone notes your task, its needs are done, the named job ends, or a task you created is done, blocked or in review. Never poll or sleep.
- `ba status` is the shared state: open tasks, latest artifacts (STALE marked), running jobs, GPU slots and queue. Answer status questions from it.

## Default extensions and open takes

- `ba ext list` / `ba.extensions.list().items` show origin, enabled state and shadowing. The binary includes verified default packages. Project pins (`BAKU_EXTENSIONS=DIR` or `ba mcp --extensions DIR`) take precedence, including their own grants. A script root never opts in.
- `ba ext disable baku.blood-motion` or `ba ext disable --all-defaults`; use `enable` to undo. Add `--project DIR` for just that bound project. Restrictions combine with `--no-default-extensions`, repeatable `--disable-extension ID`, `BAKU_NO_DEFAULT_EXTENSIONS=1` and `BAKU_DISABLE_EXTENSIONS=id1,id2`. In script.run use `no_default_extensions:true` or `disable_extension:["id"]`. Disabled imports fail with `EXT_DISABLED`.
- **Cut:** `ba edit export --project reel --out out [--format take] [--rev N]` creates a new directory. `sources.json` indexes full selected shots and original clips. `take.json` (baku.take/1) holds exact [num,den], [start,end), scene-linear associated RGBA HALF EXRs, resolved events and stereo 48 kHz PCM24 WAVs aligned at sample zero. Render scene handles first. Joins and retimes use sampled pictures. Gain, automation, fades, pan and ducking are printed before mastering.
- **Blood Motion:** with the exported directory as script root, run `const bm = await ba.extensions.use("baku.blood-motion"); return bm.toBloodMotionEdit(".", {out:"edit.json"});` to write the PR #17 project. Keep it with the media; check with `motion project validate out/edit.json`.
- **Solved 3D camera and passes:** set a fresh script root containing the solve, use Cycles and run:

```js
const {importCamera, renderTake} = await ba.extensions.use("baku.blood-motion");
const cam = importCamera(JSON.parse(fs.read("camera.json")));
return await renderTake({range:[1,3], rate:[30000,1001], camera:"camera.json",
  passes:["beauty","shadow_mult","indirect_add","normal","stmap"], render:{camera:cam.name,samples:32}});
```

The range is absolute, end exclusive. Supply a continuous valid solve; vertical shift uses horizontal gate width. For radial camera-move pass `{map:cameraMapReceipt}` to importCamera and use that map for redistortion. `renderPass(role,{frame,path})` also accepts `matte` or `aov.Name` (authored View Layer AOV). Existing same-name compositor groups override defaults. Use a shadow catcher receiver for shadow_mult; indirect_add is diffuse indirect. Normal encodes XY about 0.5; STMap uses bottom-left UV, B/A coverage, FLOAT32. Other passes are scene-linear RGBA HALF. Use EXR picture layers with `--engine linear`. For Metal `refract` use `renderNormalLayer({frame:1,path:"n.png"})` as the sRGB normal painter layer, or bind the FLOAT EXR to `src` in `stmap` mode. For cropped renders, the take references local EXRs; feed `ROLE.windows.json` to `motion project warp-exr` to restore top-left gate placement. Linear import-take needs a plate or `--plate`. For live IPC run `prepareLive(["beauty","shadow_mult","indirect_add"])` before saving; it sets full-gate output and creates the named groups.

## Camera

- **Inspect without adding a camera:** `await ba.render.frame({path,view:{location:[0,-5,2],target:[0,0,0],lens:50}})`. World-space XYZ, optional `up` (default +Z), `clip_start` and `clip_end`. Use `render.contact_sheet({path,views:[{label:"Hero",location,target,lens:50}, ...]})` for several angles.

- `ba.camera.project({objects, occlusion: true})` measures without rendering; pass `exact: true` for the mesh's own outline (without it, bounding-box corners are projected, a looser box). Each row of `objects` has `in_frame`, `pixels: [x0, y0, x1, y1]` (from the top left), `frame_coverage`, `cropped` (the frame edges it crosses) and `occlusion` (`unoccluded_fraction`, `occluders`).
- `ba.camera.fit({objects, fill: 0.6, apply: true})` centres and frames the subjects (aim first); without `apply` it only reports. Name the subjects, not the floor or table they stand on, or the large object sets the framing. To match a target image's camera, see `references/scene.md`.
- Aim a camera: `cam.rotation_euler = Vector(target).sub(cam.location).to_track_quat('-Z', 'Y').to_euler()`.

## Traps

| You see | Do |
|---|---|
| A keyed shutter is ignored | `C.scene.frame_set(N)` before `await ba.render.frame({path})`; `render.sequence` uses the last evaluated shutter for the range |
| A per-frame shader value makes some EEVEE frames take 30-60 s | Read it through an Attribute node from a keyed scene property (`references/animation.md`) |
| `warnings`: "an F-curve animates it" | The key wins at the next frame change: `keyframe_insert` the value, or change the key |
| A keyed custom property moves in whole steps | It was made an INT: create it non-integer first (`C.scene['k'] = 0.5`), then set and key it |
| A write is refused | Read the message: unlink a linked socket, remove the driver, use a finite value in range or pick a writable property |
| An error has `details.fix` | Apply it; retry only when `retryable` is true |
| A local import fails | Check `--module_paths`; `ba script FILE` also searches beside the file |
| Glass or water renders black in EEVEE | Turn on `material.use_raytrace_refraction` and `C.scene.eevee.use_raytracing` |
| EEVEE sun and sky go black | An absorbing world volume turns suns off: put haze in a mesh volume |
| `matrix_world` is out of date | `C.view_layer.update()` after writing location, rotation or scale |

## Look up, don't guess

`ba describe <command>` with the command's full name (`ba describe script.run`, `ba describe render.sequence`) prints its parameters (`--full` adds the result schema), `ba search <words>` finds a command, `ba --session <name> schema.describe <RNA type>` uses a live session to list a Blender type's properties and sockets (`Scene`, `SceneEEVEE`, `CompositorNodeGlare`; scripts have no `bl_rna`), and `ba guide` is the full reference. Over MCP, `ba_describe {topic}` reads a guide section, e.g. `{"topic":"bpy to JS"}`. On the CLI, array and object parameters take JSON (`--frames '[1, 24]'`). An enum property takes its identifier string (`'1'`, `'BLENDER_EEVEE'`), even where `schema.describe` prints a number. `ba.scene.validate({})` lists the scene's health problems (drivers, missing images or materials) before a final save. Load a reference file when the task needs it:

- `references/js.md`: JavaScript for bpy users (collections, mathutils, operators, ID properties) and Blender 5.3 changes (sockets, the compositor, drivers).
- `references/animation.md`: actions, slots and keys, bulk keyframes, per-frame shader values, hiding over time.
- `references/scene.md`: appending and linking from library files, asset catalogs, matching a target image's camera.
