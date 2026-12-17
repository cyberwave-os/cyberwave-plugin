# Environment management

Read this for environment creation, scene building, catalog twins, primitives, areas, waypoints, transforms, property edits, layout validation, and object deletion.

## Establish context

1. Use `cw_get_environment_context` if an environment is already selected.
2. Otherwise resolve workspace/project/environment through the registration/context workflow.
3. Create a missing environment with `cw_create_environment(execute=false)` first, show the resolved workspace/project and proposed name, then execute when the user's request authorizes creation.
4. Refresh `cw_get_environment_context` and retain the created environment UUID.

Do not create a second environment merely because its name differs slightly. List and resolve first.

### A real site from an address or coordinates

When the user asks for a real place, use `cw_create_environment_from_location` with `address` or `latitude` and `longitude`, and `size_m` (the side of the square, 50-1000 m; over 500 m it is built as a grid of tiles, under one terrain). It builds buildings, roads, railway and tram tracks, platforms and canopies. Without `environment_uuid` it creates a new environment.

To add the site to an environment the user already has, pass its `environment_uuid` and no `name`, `workspace_uuid` or `project_uuid`. If the environment has a geo location, the location is kept and the site is placed by it; the address or point may then be omitted to build around that location. A site built there before with the same `site_key` is replaced; give each site its own `site_key` to keep several in one environment. Edits to its buildings or roads are lost unless someone locked them; objects added by hand stay.

1. Call it with `execute=false`, show the resolved place, the other matches and the data sources, and confirm the site. If the first match is wrong, call again with the right match's coordinates. For an existing environment, also show where the site lands, and say that an earlier site is replaced, with edits to buildings or roads that are not locked.
2. Call it with `execute=true`. The run is asynchronous: call `cw_get_environment_generation` with the returned `generation_uuid` until `done` is true.
3. On success, report the counts and warnings (for an existing environment, also what was kept and replaced), show the attribution, and continue from the returned `environment_uuid`. Where the site rises 1 m or more, the ground is a `cyberwave/terrain` heightfield and the summary's `terrain` block names its source, height range and what it fitted; objects stand on the terrain's height at their position, not on its bbox top. Each building stands on a pad at its floor (the street its wall faces, else the median ground under it), the terrain around roads and pads follows them smoothly, and a building's `plinth` reaches down to lower ground at a wall while its facade starts at the floor. Roads follow the terrain through `z` on their points, and the terrain is cut and filled to meet them; a street's carriageways and sidewalks share one level across, and main roads climb at most 12% (minor and service roads 25%, paths unlimited) where the terrain is steeper; a map bridge becomes a `bridge_path` between the roads at its ends. Tracks follow the terrain the same way, fitted before roads so a crossing road meets the track: a main line climbs at most 4% (light rail 7%, tram 10%), a track on its own bed keeps its own level beside a road while a tram shares the street's, and a railway bridge runs straight between the tracks at its ends. Roads, tracks and bridges already in the environment, drawn by hand too, are refitted the same way, a track without a map railway tag to the main-line grade: lock a road, track or bridge to keep its heights, and the terrain meets it instead. `layers=['terrain']` gives an environment drawn by hand its terrain without adding map objects, `layers=['buildings']` keeps the site's terrain (it cannot level it, so it reports new buildings sunk on a slope), a run with `roads` rebuilds the terrain too (it is cut to the roads), and `terrain=false` keeps the ground flat. The terrain's `surface` parameter sets what it shows: `aerial_photo` (the default: its uploaded photo, else live satellite imagery), `road_map` or `plain`, and a run that rebuilds the terrain keeps it; change it with a `cw_edit_environment` update, never by removing the photo.

### Conversation continuity is not control authority

The environment's Edit and Monitor views share visible assistant history in the
current page session, including the workflow editor. Context labels identify
where a request originated; a delayed reply still belongs to that context.
Changing view does not move a running job, approve an old proposal, or authorize
physical control. Monitor remains read-only, including retained training cards.
Switching from an editing turn to Monitor requests a cooperative assistant stop;
an action already executing may finish. Robot/controller and training-job stops
are separate explicit operations. Recheck target and runtime before continuing
an action after a handover. Do not claim independent browser tabs or page reloads
restore this in-memory conversation.

## Plan the scene

Translate the request into a short object inventory with stable semantic names/IDs, types, approximate sizes, and explicit positions. In Cyberwave's Z-up frame, positions are `[x, y, z]`; Euler rotations are `[roll, pitch, yaw]` in radians unless the tool schema says otherwise. A procedural primitive's `z` is its centre on create and update, the value read back; a create whose `z` is within 0.35 m of a support's top or the ground plane lands on it. An update that changes `parameters` or size keeps the primitive's base unless its `z` differs from the current centre.

Use the right kind:

- catalog twin: robot, sensor, or reusable catalog asset
- procedural primitive: tangible floor, wall, platform, obstacle, box, stairs, enclosure, or support surface
- area: intangible safety/no-go, patrol, inspection, staging, target/search, or coverage zone
- waypoint: named navigation location on the navigable floor

Do not model physical walls/floors as areas. Do not put ground-robot route waypoints at table/rack height.

## Discover assets and primitives

The dashboard and environment editor share an `@` context picker. **In this
environment** selects existing instances/geometry; **Catalog** selects an asset
definition, searchable by name or full slug. Selections carry exact UUIDs and
catalog slugs, not implicit scene mutations. Creation and editing both accept
`context_refs` on the existing agent message/creation APIs; the backend resolves
catalog UUIDs and enforces object ACLs and token workspace scope. Client labels
are not authority. A catalog asset reference must be instantiated and resolved
to a real twin before robot-specific training or control.

If a prompt combines scene setup with behavior, inspect/reuse a compatible policy
after setup or prepare a simulation-only skill-teaching proposal. Explain missing
task source/adapters; never treat scene completion as skill completion. Training
approval, controller binding, motion, and catalog publication remain separate.
Continue with [Policy training and evidence](policy-training.md) for that part
of the request; the same flow applies during creation and editing.

1. For common curated catalog objects, call `cw_list_primitives` first.
2. Use `cw_search_catalog` for broader or multi-object lookup; batch queries when the schema supports it.
3. Treat results as candidates, not scene edits. Select the exact returned catalog/procedural identifier.
4. Prefer a catalog result with matching capabilities and a maintained setup guide. Do not substitute a vaguely similar robot without telling the user.

## Create and edit

Prefer `cw_edit_environment` for normal multi-object or intent-level scene edits. Copy current `scene_edit_operation_hint` values from catalog search results, give every non-ground object and waypoint an explicit position, and create support surfaces before operations that snap to them.

For an ordinary world-space twin move, use a twin update/transform operation with top-level `position` and `rotation`; omit `attachment`. Use `attachment` only to dock the moving twin to a different parent twin and never set `parent_twin_uuid` to the moving `twin_uuid` itself.

Creating twins, procedural primitives, areas and waypoints, transforming or resizing them, and updating their properties are all `cw_edit_environment` operations; read them back with `cw_list_environment_entities`. Use `cw_set_area_image` for area images, `cw_set_primitive_texture` to put a library `preset` (a surface such as concrete, polished_concrete, brick, plaster, floor_tiles, wood_planks, diamond_plate, asphalt, gravel or hazard_stripes, or a prop image such as wooden_crate or steel_drum_blue, which restyles the primitive and brings the prop's color but does not create or resize it; an unknown key fails with the library keys that match its words) or an uploaded image on a texture-capable primitive (ground, box, work table, wall, cylinder and other templates whose parameters include `texture`; it stores the image and sets the primitive's `texture` parameter, so never write a `texture.attachment_id` by hand), and `cw_delete_environment_object` for deletes (`object_ids` removes up to 500 procedural primitives in one request and one confirmation). A waypoint whose `metadata.photo` names a photo shows a photo the user added in the editor: keep `metadata.photo` as it is when you update that waypoint, and never write a `metadata.photo.attachment_id` by hand.

For catalog twins, use the `registry_id` returned by current MCP catalog search because that MCP contract explicitly accepts it. Give the twin an explicit position during creation when possible.

Twin creation inherits saved asset service settings without cloning input templates.
When using the HTTP fallback, `POST /api/v1/twins` returns
`control_setup_inherited: true` if it adopted those settings. A null primary
`controller_policy_uuid` then does not mean inputs are missing: read the twin's
control profile before proposing changes. Do not attach an arbitrary legacy
keyboard after creation; that can invalidate the inherited setup. Explicit asset
defaults remain supported. On older servers without this field, inspect the
returned assignment and control profile instead of assuming inheritance.

Use `snap`/`snap_target` against exact existing IDs for floors, tables, racks, or walls. A rack, shelf, cart or cabinet lists `support_levels` in the environment context (1 = lowest); add `level: N` to the snap target to land on that shelf instead of the top. Spatial feedback checks these primitives part by part, so an object standing on a shelf is not an overlap. Use overlap avoidance/clearance options where available instead of estimating repeated nudges.

Keep template-specific scalar sizes under `parameters` (for example,
`parameters: {"size": 0.15}` for a fiducial marker). Top-level `size`/`dimensions`
describe a three-dimensional object transform and require a vector or dimensions
object; they are not substitutes for the template's scalar input.

### Procedural walls, stairs, buildings and PV tables

Read the current returned template schema and examples; use parameters rather than scaling a compiled bounding box. Dimensions are meters in local XY, with Z up. A parameter-only edit retains the existing ground anchor; an explicit transform is still a move.

- `cyberwave/staircase` (`stairs` alias) is a solid, static flight ascending local +X. Parameters are `step_count` (1–63), `step_height`, `step_depth`, `width`, and optional `landing_depth` (0 omits it). It is not the existing `cyberwave/ladder`. The same bounded box list drives visuals and MuJoCo collision; adding stairs does not mean a locomotion policy can climb them.
- `cyberwave/wall_loop` keeps its rectangular wall-centerline `width`/`depth` convention. Outer dimensions add one `thickness`; clear interior dimensions subtract it. Corners meet flush. `open_side` and `door_side` accept `none`, `front` (−Y), `back` (+Y), `left` (−X), or `right` (+X), before the primitive's rotation.
- A loop doorway is a real opening in visual and collision geometry. Configure `door_width`, `door_height`, and signed `door_offset` (local +X on front/back, +Y on left/right). Keep it below wall height and strictly between corners; it cannot be on the omitted side. The standalone legacy `door_opening` placeholder does **not** subtract a hole from another wall.
- `cyberwave/wall_path` accepts ordered local `[x, y]` `points`, `height`, `thickness`, and `closed`. Use 2–64 points (at least 3 for a loop); segments must exceed thickness and must not reverse onto themselves. `width` is a legacy thickness alias, not path length. Right-angle joins are flush; angled joins are box overlaps, not precision CAD miters. The inspector provides a metric footprint preview, point list, and **Apply footprint** action. `bend_radius` rounds every corner with a tangent arc (also on `safety_fence_path` and `conveyor_path`); a low curved wall is a kerb.
- `cyberwave/pv_array` (`solar panel`, `photovoltaic` and `solar farm` find it) is one PV table: modules on their mount. `modules_along` columns run along local X and `modules_across` rows rise toward +Y at `tilt_deg` (0–90), facing −Y; `orientation` `portrait` puts the module's long side up the slope. `lower_edge_height` is the modules' lowest edge above the table's base. `mount` is `two_post` (ground field, raised agri-PV), `single_post` (carport), `wall_bracket` (noise barrier: rafters and braces against the wall face behind the table, no posts; the origin is on that face) or `none` (modules only: a ballasted flat roof, flush on a metal roof at its pitch, or frameless flat on a wall face at 90°). `east_west` puts a second half back to back, facing +Y. Frames stand every `post_spacing` with optional `purlins` and `braces`; a brace is a knee brace from the tallest post up to the rafter, so the ground under a raised table stays open (an open-space system over grazing is `two_post` with `lower_edge_height` around 2.2). Build a field from one table and `repeat` it along the row and across rows at the row pitch; a long row is several tables (256 boxes each). A module's address is the primitive's id with its row (from the −Y edge) and column (from −X); `compiled.summary.pv_array.modules` lists each one's world `center` and facing `normal`. Each half collides as one slab and its posts block; the ground beneath stays passable between posts for a robot lower than the lower edge. For a row drawn as one slab, the `solar_panel` texture preset shows modules.
- `cyberwave/building` (`house`, `warehouse`, `office` and `factory` find it) is a solid, closed exterior: `height` to the eaves, `floors`, `windows` `punched`, `ribbon` or `none`, and a door. `footprint` `rectangle` takes `length` along X and `width` along Y, its door on the −Y facade, and a `flat`, `gable`, `shed` or `sawtooth` roof. `round` takes a `diameter`, `polygon` a closed outline of outer `points` with the door on the first edge; both take a `flat` roof. Its windows and door are drawn, not openings or colliders: a robot cannot enter it, so build a warehouse floor robots drive in from `wall_loop` or `wall_path`.

### Tunnels, pipes, channels, roads, rail tracks and bridges

One path template replaces many rotated walls. Each takes centreline `points` (`[x, y]` or `{x, y, radius}`, where a point's `radius` overrides `bend_radius` at that corner; the first and last points are not corners), `bend_radius`, and `arc_segment_length` (arcs become straight pieces at most this long and turning at most 10°, or one face angle on a pipe: 22.5° at 16 faces).

- `cyberwave/tunnel_path`: `profile` `arch` (sidewalls plus an arch), `box` (flat roof) or `custom`; `width` is the clear width, clearance is `wall_height + arch_rise` (rise defaults to a semicircle); optional `floor` slab with a walkable top, `floor_thickness` 2 cm by default. Each walkable floor is a step at an open end, and the occupancy map lets a robot in only if it steps that high: a tunnel's slab, a channel's `thickness`, a resting pipe's wall.
- `cyberwave/pipe_path`: inside `diameter`, `thickness`, `faces`; resting on the ground by default, with a walkable bottom face for crawlers. Its points also take a `z` (`[x, y, z]` or `{x, y, z, radius}`) that sets the height of the pipe's base at that point, a negative `z` burying it, so one pipe climbs, runs overhead, comes down or dips underground: `[[0, 0, 0], [4, 0, 0], [4, 0, 3], [10, 0, 3], [10, 0, 0], [14, 0, 0]]` bridges a passage. A vertical run stands centred on its points, and a bend rounds in any direction. Only runs lying level on the ground are walkable. A rounded 90° bend is 4 pieces of `faces` boxes each at 16 faces (9 from 36 faces up), against a 512-box limit, so six elbows fit at 16 faces; for more, give some elbows radius 0 or use fewer faces. Placing objects along a climbing pipe follows its height, but mounts are measured straight up and a vertical run has no heading of its own, so place objects on its level runs. The other path templates refuse a non-zero `z`.
- `cyberwave/channel_path`: an open U (`width`, `depth`, `thickness`) with a walkable floor.
- `cyberwave/road_path`: `lanes` × `lane_width` of walkable asphalt, with kerbed sidewalks (`sidewalk_width` 0 omits them) that bound it like walls, and `lane_markings` `dashed`, `solid` or `none`. Markings are drawn, not colliders. `bend_radius` must exceed half the outer width. On sloping ground a point `[x, y, z]` sets the road's base height there: it rises evenly between points and its bends stay level across.
- `cyberwave/rail_path` (`railway`, `railroad` and `train track` find it): two rails `gauge` apart (1.435 m) on a walkable ballast bed `ballast_width` wide and `thickness` high (0.15 m, a step only legged robots take). The rails are colliders and bound the track like walls, so its clear width is the gauge and `wall_left`/`wall_right` mounts sit against a rail's inner face; `sleepers` every `sleeper_spacing` are drawn, not colliders. `bend_radius` must exceed half the ballast width. On sloping ground a point `[x, y, z]` sets the track's base height there, as on a `road_path`.
- `cyberwave/bridge_path`: a road deck (the road_path parameters, plus `median_width` and `railing_height` parapets) at `deck_height`, on piers every `pier_spacing`. `structure` is `girder`, `cable_stayed` (`pylon_count` 1 or 2, `pylon_shape` `H`, `A` or `single`, `stays_per_side`, `stay_pattern` `fan` or `harp`), `suspension`, `arch` (`arch_type` `through` or `deck`) or `truss`; all but girder carry the main span, `span_start` to `span_end`, without piers. `start_ramp_length` and `end_ramp_length` bring an end down to the ground at up to 15°; 0 keeps it at `deck_height` on an abutment, to meet a tunnel's or bank's floor flush. On sloping ground the points take `z`, the ground's height under each: the deck runs straight from the first point's `z` to the last's, `deck_height` above that line, and the piers stand on the ground between. Stays, cables and hangers are drawn but not colliders unless `solid_cables`. A footbridge is `lanes: 1`, `sidewalk_width: 0`, `lane_markings: none`. The occupancy map follows the deck: a robot on the ground under the bridge does not see its piers, so keep ground robots out from under it.

A 50 m S-bend tunnel is four points and a radius: `points: [[0, 0], [15.235, 0], [32.962, 10.235], [48.197, 10.235]], bend_radius: 38`. A radius that does not fit, or one below the cross-section's half-width, is refused with the largest radius that fits; so is an unrounded corner turning more than 90°. The compiled `summary.path` reports length, clear width and clearance; read it instead of measuring the bounding box.

Route planning bounds each straight piece of a path with a box along the world axes. A long run at an angle to them, by its points or by the primitive's rotation, fills its own inside, and a robot cannot be routed into it. For a tunnel or channel a robot drives through, keep the runs along world X or Y, or add points along a diagonal run at most half the clear width apart.

Use schema-provided presets as starting points, then validate the actual scene. Do not infer arbitrary window cutouts, structural engineering certification, or robot traversal capability from these primitives.

### Groups and arrangement

Organize related parts of a newly authored scene into meaningful named groups for sidebar navigation. Create the parts first, inspect their returned IDs and refresh the environment revision, then group them in a separate batch: targets must already exist when the hierarchy planner runs. Group, ungroup, translate, layout and repeat intents use the **environment** revision; individual object edits use the **object** revision. Preserve existing groups during focused edits and verify the resulting hierarchy. Leave unrelated singletons ungrouped; do not create filler objects just to meet the two-target minimum.

Use the existing `cw_edit_environment` operation list for hierarchy and layout; do not create replacement twins or rewrite the environment's full settings. Inspect the current tool schema before using these operations:

- `group`: provide a stable `id`, a `name`, and at least two exact `targets` (`{kind, id}`). Targets may include existing groups; use `parent_id` only for an existing parent.
- `ungroup`: target the exact group to remove its container while retaining its objects.
- `translate`: provide `targets` and a relative `delta: [x, y, z]`. A group moves its descendants together, preserving their relative positions.
- `layout`: provide `targets` and a supported `command`, such as `align-top`, `distribute-horizontal`, `distribute-vertical`, `distribute-depth`, `stack-horizontal`, or `stack-vertical`.
- `layout` with `command: distribute-along-path` and `path: {kind: procedural_primitive, id}` places existing targets (lamps, areas, waypoints, twins; a group places its members in order) along any path template: every `spacing_m` from `start_m`, or spread evenly. `mount` is `crown`, `floor`, `wall_left`, `wall_right` or `centreline`; a tunnel with `profile: custom` takes no wall mount (`PATH_MOUNT_NOT_SUPPORTED`), so use `centreline` with `offset.lateral_m`; `offset: {along_m, lateral_m, vertical_m}` moves each from its mount; `align: tangent` (default) turns each about the vertical to the path heading and keeps its tilt, so a fixture aimed at the floor stays aimed; `align: keep` leaves the rotation alone. For one object, update it with `along_path: {path_id, at_m, mount}`; `along_path` does not work on `create`. The path must be upright, turned only about the vertical axis; a rolled or pitched path is refused with `PATH_NOT_UPRIGHT`.
- `repeat`: copy one existing procedural primitive or group (with its subtree) along `axes: [{direction: [x, y, z], spacing_m, count}]`, where `count` includes the source; a second axis makes a grid. Copies keep the source's rotation and parameters and get ids `<id_prefix><number>`, continuing after the source's own number (`pv-w01` → `pv-w02`…) unless `start_index` is given. Use it for rows of identical objects instead of one create per copy. Create or edit the source in an earlier batch: a repeat copies it as stored before the call, so it cannot copy an object that the same call creates or edits. It counts as one operation; one call creates at most 100 objects by repeat (`REPEAT_TOO_LARGE`), and an id clash or a copy landing exactly on an existing one is refused before anything is created.

Horizontal means X, vertical means world height Z, and depth means Y—not screen-relative directions. Distribution needs at least three targets. Stacking starts from the first target. Never target both a group and one of its descendants in the same operation. Do not move locked or parent-relative objects through a group.

Spatial feedback sizes use world X/Y/Z as well: a horizontal floor has a small Z extent. Do not swap depth and height when interpreting the returned bounds.

For painted navigation lanes, use `cyberwave/floor_marker`, not a thin dynamic box. When converting an existing object, explicitly update `properties.fixed_base` to `true` and verify the stored flag and compiled physics: an existing `false` overrides the template's static default. `cw_edit_environment` accepts this property in its update properties object or as a compact top-level field, and forwards it on creation too. Preserve geometry and appearance during a physics-only edit. A small solid box remains an obstacle regardless of its name. Check endpoint clearance and the planned route before calling an inspection setup ready; preserve explicit no-go policies. Navigation bounds enclose each rotated collision sub-box separately, with a box along the world axes, so an open perimeter path is not treated as a filled yard-sized box. A tunnel, pipe or channel is bounded per straight piece and side instead, and a long diagonal box or piece still blocks the space beside it.

Read the current environment revision and supply `expected_revision` when required by the tool. On a conflict, refresh and replan; do not blindly replay a stale hierarchy. Preview before execution when supported, then re-read transforms and render a side/isometric view to verify placement, especially for hollow or irregular objects whose bounding boxes include empty space. Scene editing is not live robot control.

## Validate spatially

When missing physical/sensor/gripper data blocks simulation, use the [simulation preparation guidance](asset-and-driver-development.md#simulation-preparation). `cw_prepare_simulation_asset` supports inspect, prepare, status and preview-first apply for both catalog twins and procedural objects. Queue only user-authorized preparation, review the returned changes, and apply explicitly while stopped; do not imply that preparation has changed a running simulation or verified real-world behavior.

After material edits:

1. Refresh `cw_get_environment_context` or `cw_list_environment_entities`.
2. Run `cw_analyze_environment_layout` for fast overlap/stacking checks.
3. Run `cw_render_environment_preview` for visual validation. Use a valid single view name from the tool schema; do not invent composite view names.
4. Correct unintended intersections, floating objects, blocked routes, or hidden important assets.

One top/isometric view can miss vertical problems. Use front/side or perspective when height and stacking matter.

Reuse a healthy overview after an edit, then request one complementary view;
reserve a third focused view for unresolved ambiguity. The existing preview tool
accepts `view`, `orbit_azimuth_deg`, `orbit_elevation_deg`, `focus_twin_uuid`,
`camera_position`, `target`, `distance` or `zoom`. Reuse identical camera arguments
for before/after comparisons. Prefer the layout analyzer's inexpensive
`views=["horizontal", "front", "side"]` checks before another rendered view.
Do not render a full sweep after every small edit or mix old and current views
as if they show the same scene state. A schematic fallback is diagnostic only.

Check each component against its intended support: elevated equipment may be
mounted on a base, table or another component. Do not ground-snap every part.
For appearance-only edits, verify that dimensions and pose stayed unchanged.

## Coordinate automation from the environment

Keep the environment assistant as the user's single point of coordination.
Delegate workflow composition through the existing workflow tools with exact
scene, twin, waypoint and sensor IDs; keep the saved workflow ID when repairing
setup. Inspect available control surfaces rather than inventing controller
compatibility or key mappings. A manual workflow trigger, a controller policy
and a keyboard customization (controller settings) are separate configuration outcomes.
Report each as configured, pending or unsupported. Saving a workflow does not
mean that input bindings exist or that the workflow has run.

## Deletion

Use `cw_delete_environment_object` only after listing/resolving the exact area, waypoint, twin, or procedural primitive. State the environment and target ID/name, obtain explicit deletion authorization, then use the host confirmation flow. Refresh context afterward.

Never use `all` or a broad name match unless the user explicitly requested that exact scope and the tool's preview shows the complete target set.

## Completion evidence

Report:

- environment name and UUID/slug,
- created/changed object names and stable identifiers,
- important transforms,
- analysis/render result,
- and any unresolved visual or capability warning.

## Reusable use-case templates

Use the existing environment template and clone flows when a relevant setup exists. In the frontend, Environment settings exposes `is_template` and use-case names stored as `use-case:<slug>` tags. Preserve unrelated tags and existing visibility. Template status does not make a private environment public.

The template gallery and schematic twin tour are discovery/preview tools. Cloning creates a separate environment through the existing clone endpoint; it does not establish physical hardware readiness or run workflows. Do not invent a new MCP template command: inspect currently available tools, or use the authorized frontend/REST flow when a corresponding MCP operation is absent.


## Preparing robot-training scenes and editable assets

Use the existing environment assistant draft actions **Prepare a training scene**
and **Create an object with the agent** in edit mode. Resolve robot, task, desired
interaction, workspace and environment first. Search the catalog, use procedural
primitives for simple targets/supports, then `cw_request_asset_generation` for a
supported articulated/procedural object. Use `cw_prepare_simulation_asset` and its
review flow for missing physics; disclose estimates and validate reachability,
collisions and camera coverage before training. A ready asset is not a trained
policy or evidence of manipulation success.

The shared Add Asset UI offers **Describe the object**, **Upload a 3D file**, and
**From a photo**. Description creation uses `/asset-generations/plan` with an
optional image and `current_design` for revisions. Plans are editable, read-only
proposals. The existing `/asset-generations` build API accepts a caller workspace,
optional environment, Private/Public visibility (default private), and a matching
`design_review`. The generation record retains the reviewed design and estimates;
only a validated catalog object is published when public visibility was chosen.
The photo UI requires a photo and permits optional context; appearance does not
establish moving parts or physics. The current design planner uses the existing
supported builders; unsupported geometry must remain explicit, never a silent box.

## Move an environment between workspaces

In the dashboard, open **Environment Settings** and choose **Workspace**, then
**Save Changes**. Destinations are limited to the same organization, and the user
must own or have an active admin/owner membership in both workspaces. Staff or
organization administration alone does not grant this operation.

The API exposes eligible destinations at `GET /api/v1/environments/{uuid}/move-destinations`.
Use the standalone `PUT /api/v1/environments/{uuid}` with `workspace_uuid` plus
`name` and `description` to move. Workspace-scoped API tokens must also permit the
destination. Project routes cannot move environments across workspaces.

A move preserves the environment UUID, contents, ownership, and explicit shares;
workspace-based access follows the destination. It detaches the old project folder
and changes environment, twin, and workflow slugs (adding a suffix on collision).
Use the returned slug for navigation and update any saved slug references. Select
a destination project separately after moving.

## Move a single twin between environments

In Edit mode, select a twin and use **Move to another environment** in its inspector.
The destination must be in the same workspace. The caller needs write access to
the twin, permission to remove twins from the source, and permission to add twins
to the destination. This does not require workspace administration.

`GET /api/v1/twins/{uuid}/move-destinations` lists eligible environments.
`POST /api/v1/twins/{uuid}/move` accepts `environment_uuid` (destination) and
`source_environment_uuid` (the last observed source, to reject stale moves).
The generic twin PUT remains unable to change environments accidentally.

The move preserves the twin UUID, slug, pose, asset, calibration, driver settings,
explicit shares and twin-scoped overrides. It removes the twin from the old scene
hierarchy. Environment-scoped settings and recorded history remain in their
original environments. Undock the twin and any attached twins, clear workflow
selections referencing it, and finish active runs in both environments first.
Old source snapshots cannot reclaim a moved twin; move it back before restoring
such a snapshot.

Workspace moves also carry skill-teaching requests (including confirmed requests),
partner tasks and asset-generation records. Catalog assets remain independently
owned and are not transferred. Pending invitations associated with the environment
are revoked: a source-workspace membership offer never becomes a destination offer.
Unlink connectivity gateways and remove references from workflows outside the
environment before moving. Gateways may serve other environments and do not move
implicitly. Restoring an old snapshot cannot restore a project from another
workspace or undo a workspace move.
