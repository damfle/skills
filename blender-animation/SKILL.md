---
name: blender-humanoid-animation
description: "Author, bake, organise and export skeletal animation clips for a rigged humanoid character in Blender, driven through the official Blender Lab MCP server, with the deliverable being a GLB that plays correctly in engines (three.js, Godot, Unity, Unreal, Babylon, model-viewer). Use when asked to animate a character, build a walk/run/idle/attack clip, fix glTF animation that doesn't play, bake IK or constraints, set up NLA tracks, or export animated GLB. Covers the glTF animation model (what survives export and what does not), clip naming, action/NLA organisation, procedural pose authoring, baking with visual keying, loop seams, morph-target animation, and a version-safe exporter wrapper. Triggers: \"animate the character\", \"walk cycle in Blender\", \"export animated GLB\", \"glTF animation not playing\", \"bake IK for glTF\", \"NLA tracks export\", \"loop seam\", \"root motion\"."
license: ISC
---

# Blender Humanoid Animation → GLB — Agent Skill

Everything here serves one constraint: **the GLB is the deliverable, and glTF 2.0 only stores a
small, fixed subset of what Blender can do.** You author in Blender, but you author *towards*
what a glTF animation channel can carry. Anything outside that subset must be baked before
export — or it silently disappears and the character stands in its rest pose in the engine.

Assumes the model exists and is rigged (see the companion `blender-humanoid-modeling` skill:
`Body` mesh, `Rig` armature, Rigify-style bones with `.L`/`.R`).

---

## 0. How this skill is organised

| Layer | Where | Purpose |
|---|---|---|
| The glTF animation model | §1 | What can and cannot be exported — the design constraint |
| Names that reach the engine | §2 | Clip, action, track naming |
| Pipeline & gates | §3 | Six phases, each with a verifiable gate |
| The animation kit | §5 | `new_clip`, `key_pose`, `stash`, `bake_clip`, `loop_check`, `clip_inventory`, `gltf_export` |
| Rig readiness | §6 | Quaternions, rest pose, control bones, scale |
| Authoring | §7 | Pose dictionaries, walk/run/idle math, root motion |
| Baked motion | §8 | IK, constraints, drivers, physics, driven shape keys |
| Export & validation | §9–§11 | Exporter kwargs, re-import smoke test, QA |
| Troubleshooting | §12 | Symptom → cause → fix |

---

## 1. The glTF animation model — the design constraint

**A glTF animation is a list of channels. A channel targets exactly one of four properties of one
node, or the morph weights of one mesh.**

| Target | Stored as | Blender source |
|---|---|---|
| `translation` | vec3 keyframes | object/bone location |
| `rotation` | **quaternion** keyframes | object/bone rotation |
| `scale` | vec3 keyframes | object/bone scale |
| `weights` | float array per keyframe | shape key values |

Everything else about animation is *not* in the format:

| Blender feature | Exported? | What to do |
|---|---|---|
| Object/bone **location, rotation, scale** F-curves | ✅ | — |
| Shape key **value** animation | ✅ only with `export_morph_animation` (and morphs on) | keep the key named, animate `value` |
| **Constraints** (IK, Copy Rotation, Limit, Damped Track…) | ❌ **not stored** | bake to keys, or remove after baking |
| **Drivers** on bones / shape keys / properties | ❌ | bake to keys (`bake_pose_drivers` pattern in §8) |
| **Modifiers** with animation (Hook, Lattice, Mesh Deform, Armature-object drivers) | ❌ | bake to shape keys or bone keys |
| **Physics / cloth / soft-body / particle cache** | ❌ | bake to shape keys or bone keys |
| **Material, light, camera, world** animation | ❌ in core glTF | only via `KHR_animation_pointer` — assume "no" unless the target engine supports it |
| Custom properties (`["foo"]`), keyed | ❌ | move into a bone if it must animate |
| **Bezier easing, handle types, F-curve modifiers** (noise, cycles, generator) | ❌ as such | the exporter samples the *evaluated* curve at every frame — the F-curve modifier's effect is captured, but as LINEAR/HERMITE keys, not as a live modifier |
| **NLA strip timing / repeat / blend** | ❌ | NLA is only a *container* for naming clips; the exported animation is the baked result |
| Non-deform **control bones** | ✅ they export as nodes | decide: keep them (BoneCollections/constraints are gone, the nodes are inert) or delete after baking (§6) |

**Interpolation, times, precision**

- glTF stores key times in **seconds**, not frames: `seconds = frame / scene.render.fps`. Set
  30 fps (or the brief's fps) **before** authoring. Changing fps afterwards rescales every clip.
- Two ways to get keys in the file: the exporter **samples** the evaluated pose each frame
  (`export_force_sampling=True`, the sane default) producing LINEAR keys, or reads F-curves
  directly when sampling is off (ACTIONS mode only, and it must convert Bezier → CUBICSPLINE).
  **Sampled LINEAR at 1 key/frame is the compatible choice**; unsampled cubic is a file-size win
  that you should only take when you have verified playback.
- Rotation is **quaternion** in the file; Euler bones are converted during sampling. An
  Euler + constraint rig is fine *as long as it gets sampled*.

**What is lost regardless of exporter settings**

- No "loop" flag: an engine loops a clip if the caller says so. A loop-safe clip therefore
  **starts and ends on the same pose**.
- No "root motion" concept: whatever the `root` bone's translation channel does is what happens.
  In-place clips keep `root` at origin; root-motion clips animate the `root` bone (not the
  armature object — the object is the skeleton node and moving it is also valid, pick one and
  stick to it for the whole set).
- **4 bone influences per vertex** by default; more need custom attributes and are rarely
  supported. Keep the weight budget at 4 (§6).

---

## 2. Names that reach the engine

In glTF, the **animation name** is what the user code asks for (`mixer.clipAction("Walk")`). The
exporter takes it from the **action name** (ACTIONS / ACTIVE_ACTIONS modes, possibly merged) or
from the **NLA track name** (NLA_TRACKS mode). So the clip name *is* an API surface: name it like
one.

| Data-block | Convention | Example |
|---|---|---|
| Action | clip name in **PascalCase**, no prefix, no timing suffix | `Walk`, `Run`, `Idle_Loop`, `Attack_Heavy` |
| NLA track | **identical to the action** | `Walk` |
| NLA strip | identical to the track | `Walk` |
| Shape keys | PascalCase, `Basis` first | `Basis`, `Eyes_Blink`, `Mouth_Smile` |
| Multi-character files | character name prefix (actions are global in `bpy.data.actions`) | `Hero_Walk`, `Goblin_Walk` |

**Note on the companion modeling skill:** it used a `Rig` prefix for actions. That rule exists so
an action is identifiable in the Outliner; it is *wrong for delivery*, because it leaks into
engine clip names as `Rig_Walk`. **Clip names drop the prefix.** The rig object is `Rig`; the clips
are `Walk`, `Run`… If you already created `Rig_Walk`, rename the action (`act.name = "Walk"`) and
rename its NLA track and strip in the same script — partial renames create the `.001` mess.

Also: an action with **zero users** is garbage-collected on save. Set `act.use_fake_user = True`
on every clip you are not currently holding active, or stash it into an NLA track (§8).

---

## 3. Pipeline and gates

| Phase | Output | Gate |
|---|---|---|
| 0. Preflight | fps, armature, existing actions, scale | fps set; armature scale = 1; every clip named per §2 |
| 1. Rig readiness | clean export skeleton | quaternion bones; rest pose = bind pose; controls either baked or deleted; weights ≤ 4 |
| 2. Authoring | keyed clips `Idle_Loop`, `Walk`, `Run` | every clip keys **every** deform bone at its first frame |
| 3. Baking | constraints/drivers/physics reduced to keys | zero constraints left on exported bones; baked action has keys on every channel |
| 4. Loop & QA | loop seams, root motion, durations | `loop_check` passes; duration matches brief; no stray `root` drift |
| 5. Organisation | active clip + the rest stashed | every action has fake user or a track; one clip at a time is active |
| 6. Export & validation | `Character_Animated.glb` | re-import shows the same names, frame-accurate durations, ≥ 1 channel per clip |

---

## 4. Preflight (Phase 0)

```python
import bpy, math, json
from mathutils import Euler, Quaternion

s = bpy.context.scene
rig = bpy.data.objects.get("Rig")
print("RESULT preflight " + json.dumps({
  "fps": s.render.fps / s.render.fps_base,
  "frame_range": [s.frame_start, s.frame_end],
  "rig": rig.name if rig else None,
  "rig_scale": list(rig.scale) if rig else None,
  "bones": len(rig.data.bones) if rig else 0,
  "deform_bones": sum(1 for b in rig.data.bones if b.use_deform) if rig else 0,
  "constraints": sum(len(pb.constraints) for pb in rig.pose.bones) if rig else 0,
  "actions": [(a.name, a.use_fake_user, tuple(round(x) for x in a.frame_range))
              for a in bpy.data.actions],
  "active_action": (rig.animation_data.action.name
                    if rig and rig.animation_data and rig.animation_data.action else None),
  "nla_tracks": [t.name for t in rig.animation_data.nla_tracks]
                if rig and rig.animation_data else [],
  "shape_keys": [k.name for k in (bpy.data.objects["Body"].data.shape_keys.key_blocks)]
                if "Body" in bpy.data.objects and bpy.data.objects["Body"].data.shape_keys else [],
  "armature_mods": [m.type for m in bpy.data.objects["Body"].modifiers]
                   if "Body" in bpy.data.objects else [],
}))
```

Decide, and say it out loud:

- **fps** — 24 for film, 30 for web/games (default here), 60 for action. Set it now.
- **Clip list** — agree on names and durations up front: e.g. `Idle_Loop` 3 s, `Walk` 1.0 s,
  `Run` 0.7 s.
- **In-place or root-motion** — and which axis is forward (−Y in Blender, +Z forward in glTF after
  the exporter's Y-up conversion; the exporter handles the conversion — verify by re-import).
- If there's a `Rig_` prefix on actions or a `Walk.001`, rename per §2 before anything else.

```python
s.render.fps = 30; s.render.fps_base = 1.0
```

---

## 5. The animation kit — paste once per session

```python
import bpy, math, json
from mathutils import Euler, Vector

_R = lambda: bpy.data.objects["Rig"]

def new_clip(name, rig=None):
    """Create an action, leave it active, return it. Renames collisions loudly."""
    rig = rig or _R()
    if rig.animation_data is None: rig.animation_data_create()
    act = bpy.data.actions.new(name)
    if act.name != name:
        raise RuntimeError(f"action name collision: wanted {name!r}, got {act.name!r}")
    rig.animation_data.action = act
    try:  # slotted actions (4.4+): a slot is created on first key; nothing to do here
        act.use_fake_user = True
    except Exception:
        pass
    return act

def key_pose(rig, frame, pose, key_loc=False):
    """pose: {bone: (rx, ry, rz)_deg} or {bone: {"rot": (deg), "loc": (x,y,z)}}.
    Sets QUATERNION rotation and inserts keys. Bones absent from pose are untouched."""
    for name, val in pose.items():
        pb = rig.pose.bones.get(name)
        if pb is None:
            print(f"WARN: no bone {name!r}")
            continue
        loc, rot = (val.get("loc"), val.get("rot", (0, 0, 0))) if isinstance(val, dict) else (None, val)
        pb.rotation_mode = 'QUATERNION'
        pb.rotation_quaternion = Euler([math.radians(a) for a in rot], 'XYZ').to_quaternion()
        pb.keyframe_insert("rotation_quaternion", frame=frame, group=name)
        if loc is not None or key_loc:
            if loc is not None: pb.location = loc
            pb.keyframe_insert("location", frame=frame, group=name)

def key_rest(rig, frame):
    """Key every pose bone back to rest at `frame` — the safest first/last key of a clip."""
    key_pose(rig, frame, {pb.name: (0, 0, 0) for pb in rig.pose.bones}, key_loc=True)

def clip_from_poses(name, frames, loop=True, rig=None):
    """frames: [(frame, pose_dict), ...]. If loop, the last pose must equal the first."""
    rig = rig or _R()
    act = new_clip(name, rig)
    for f, pose in frames:
        key_pose(rig, f, pose)
    if loop and frames and frames[-1][1] != frames[0][1]:
        key_pose(rig, frames[-1][0], frames[0][1])   # force a clean seam
    act.use_fake_user = True
    return act

def stash(act, rig=None):
    """Push a clip to its own muted NLA track (Blender's 'Stash') and clear the active action."""
    rig = rig or _R()
    ad = rig.animation_data
    tr = ad.nla_tracks.new(); tr.name = act.name
    strip = tr.strips.new(act.name, int(act.frame_range[0]), act)
    strip.name = act.name
    tr.mute = True
    ad.action = None
    act.use_fake_user = True
    return tr

def unbake(action, rig=None):
    """Drop constraints + drivers in favour of a baked action (see §8)."""
    rig = rig or _R()
    for pb in rig.pose.bones:
        for c in list(pb.constraints):
            pb.constraints.remove(c)

def loop_check(act, rig=None, tol=1e-4):
    """Compare evaluated pose at the first and last frame of an action."""
    rig = rig or _R()
    ad = rig.animation_data
    prev = ad.action
    ad.action = act
    scene = bpy.context.scene
    f0, f1 = (int(round(x)) for x in act.frame_range)
    def snap(f):
        scene.frame_set(f)
        dg = bpy.context.evaluated_depsgraph_get()
        ev = rig.evaluated_get(dg)
        return {pb.name: pb.matrix.copy() for pb in ev.pose.bones}
    a, b = snap(f0), snap(f1)
    worst = max((max(abs(a[n][i][j] - b[n][i][j]) for i in range(4) for j in range(4))
                 for n in a), default=0.0)
    ad.action = prev
    return dict(action=act.name, frames=[f0, f1], max_delta=round(worst, 6), loop_ok=worst < tol)

def clip_inventory(rig=None):
    """Everything an engine would see, per action."""
    rig = rig or _R()
    fps = bpy.context.scene.render.fps / bpy.context.scene.render.fps_base
    out = []
    for act in bpy.data.actions:
        f0, f1 = act.frame_range
        n_ch = len(act.fcurves) if hasattr(act, "fcurves") else sum(
            len(layer.strips) for layer in act.layers)   # 4.4+ layered actions (coarse)
        out.append(dict(name=act.name, frames=[round(f0), round(f1)],
                        seconds=round((f1 - f0) / fps, 3),
                        fcurves=n_ch, fake_user=act.use_fake_user,
                        stashed=any(st.name == act.name for t in (rig.animation_data.nla_tracks
                                  if rig.animation_data else []) for st in t.strips)))
    return out

def gltf_export(path, selection=None, **kwargs):
    """Version-safe exporter: drops kwargs your Blender build does not know, and reports them."""
    valid = set(bpy.ops.export_scene.gltf.get_rna_type().properties.keys())
    good = {k: v for k, v in kwargs.items() if k in valid}
    dropped = sorted(set(kwargs) - valid)
    bpy.ops.object.select_all(action='DESELECT')
    for o in (selection or []):
        o.select_set(True)
    bpy.context.view_layer.objects.active = (selection or [None])[0]
    bpy.ops.export_scene.gltf(filepath=path, **good)
    return dict(path=path, used=sorted(good), dropped=dropped)

print("ANIM KIT READY:", [n for n in ("new_clip","key_pose","key_rest","clip_from_poses",
      "stash","unbake","loop_check","clip_inventory","gltf_export") if n in globals()])
```

If a name in the kit is missing from your Blender build (slotted actions, `act.fcurves`), check
with `search_api_docs` / `get_python_api_docs` and patch the kit once — don't patch per script.

---

## 6. Phase 1 — Rig readiness for export

Five things to fix before authoring, because fixing them later invalidates keys.

1. **Rotation mode = QUATERNION on every pose bone.** Euler is fine to *author* with, but the
   kit writes quaternions; mixing modes mid-session makes baked channels jump. Do it once:
   ```python
   for pb in rig.pose.bones:
       pb.rotation_mode = 'QUATERNION'
       pb.rotation_quaternion = (1, 0, 0, 0)
   ```
2. **Rest pose = bind pose.** `rig.data.pose_position = 'REST'` must show the modelling pose;
   clear all pose transforms (Alt-G/R/S or code) *before* creating the first clip, or every clip
   inherits a hidden offset.
3. **Scale = 1 on the armature** and on the mesh. Non-uniform scale on a skinned armature
   produces shearing that engines will faithfully reproduce. `bpy.ops.object.transform_apply(scale=True)`
   with only the armature selected; same for `Body`.
4. **Decide the control-bone question.** An IK control rig (control bones + constraints, no
   deform flag) cannot work in glTF: constraints don't exist there. Two valid exports:
   - **Deform-only skeleton** — bake the motion, delete or hide non-deform bones, export
     `export_def_bones=True` *or* just delete them. Cleanest for engines.
   - **Full skeleton, constraints baked** — keep every bone as an inert node. Larger, but the
     bone list matches Blender's. Never export IK constraints *unbaked*.
   If non-deform bones are **parents** of deform bones, `export_def_bones=True` drops the parents
   and the hierarchy breaks — use `export_hierarchy_flatten_bones=True` with it, or delete the
   controls after baking, or keep `export_def_bones=False`.
5. **Weight budget.** Check with `weight_stats` from the modeling skill: 4 influences max.
   `export_all_influences=True` needs extensions and is usually wrong.

```python
def export_readiness(rig=None, body=None):
    rig = rig or _R(); body = body or bpy.data.objects["Body"]
    return dict(
        scale_one=all(abs(v - 1) < 1e-5 for v in rig.scale),
        body_scale_one=all(abs(v - 1) < 1e-5 for v in body.scale),
        quat_all=all(pb.rotation_mode == 'QUATERNION' for pb in rig.pose.bones),
        constraints=sum(len(pb.constraints) for pb in rig.pose.bones),
        drivers=sum(len(pb.bones.driver_add) for pb in [] ),  # placeholder; see below
        rest_ok=rig.data.pose_position,
        non_deform=[b.name for b in rig.data.bones if not b.use_deform][:8],
    )
```
(Count drivers properly with `bpy.types.Armature.driver_add` — simpler: iterate
`rig.animation_data.drivers` and `body.data.shape_keys.animation_data.drivers` and print them.)

**Gate 1:** `scale_one`, `body_scale_one`, `quat_all` are True; `constraints == 0` or every
constraint is covered by a bake in Phase 3; `rest_ok == 'POSE'` during authoring.

---

## 7. Phase 2 — Authoring clips

**The rule that prevents 90 % of glTF bugs: every clip keys every deform bone on its first frame.**
A bone with no key in `Walk` keeps whatever pose the engine played before — the "arm stuck in the
previous attack" bug. `key_rest(rig, 0)` as the opening key is the cheap, total fix.

### 7.1 Pose dictionaries

A clip is a list of `(frame, pose)` where `pose` maps bone name → XYZ Euler degrees in **bone
local space** (Y along the bone, as Blender defines it). The kit converts to quaternions.

```python
rig = _R()
rig.animation_data_create()
idle = clip_from_poses("Idle_Loop", [
    (0,  {"spine": (2, 0, 0), "chest": (-1, 0, 0), "head": (0, 0, 3),
          "upper_arm.L": (0, 0, 2), "upper_arm.R": (0, 0, -2)}),
    (30, {"spine": (3, 0, 0), "chest": (-2, 0, 0), "head": (0, 0, -2),
          "upper_arm.L": (0, 0, 4), "upper_arm.R": (0, 0, -4)}),
    (60, {"spine": (2, 0, 0), "chest": (-1, 0, 0), "head": (0, 0, 3),
          "upper_arm.L": (0, 0, 2), "upper_arm.R": (0, 0, -2)}),
], loop=True)
```

Which local axis does what depends on the bone's roll. **Probe once per rig** and write the signs
down; do not re-derive them per clip:

```python
PROBE = {"thigh.L": (20, 0, 0), "upper_arm.L": (20, 0, 0), "spine": (20, 0, 0)}
for bone, rot in PROBE.items():
    key_pose(rig, 0, {bone: rot}); bpy.context.scene.frame_set(0)
    # render two frames and look: does the limb swing forward (+) or back (−)?
```
Save the answer as a `SIGNS = {bone: {"pitch": +1, "yaw": 0, "roll": 0}}` dict and multiply it
into every authoring pose. Two minutes here saves an hour of "why is the walk backwards".

### 7.2 Procedural walk cycle

A walk is a low-frequency gait plus a two-per-cycle bounce. `stride` = thigh pitch amplitude in
degrees, `sway` = hip sway, `bounce` = vertical travel of `pelvis` in metres:

```python
def make_walk(name="Walk", frames=32, stride=26.0, arm=22.0, bounce=0.022):
    rig = _R(); act = new_clip(name, rig)
    for f in range(frames + 1):
        t = 2 * math.pi * f / frames
        pose = {}
        # legs: opposite phase, knee flexes on the back-swing
        for side, ph in (("L", 0.0), ("R", math.pi)):
            th = math.sin(t + ph)
            pose[f"thigh.{side}"] = ( stride * th, 0, 0)
            pose[f"shin.{side}"]  = (-max(0.0, -math.sin(t + ph - 0.6)) * 42.0, 0, 0)
            pose[f"foot.{side}"]  = (-12.0 * math.sin(t + ph + 0.9), 0, 0)
        # arms: opposite to same-side leg
        for side, ph in (("L", math.pi), ("R", 0.0)):
            pose[f"upper_arm.{side}"] = (arm * math.sin(t + ph), 0, 0)
            pose[f"forearm.{side}"]   = (-max(0.0, math.sin(t + ph)) * 30.0, 0, 0)
        # torso: pelvis bounces at 2x, sways at 1x, counter-rotates
        pose["pelvis"] = {"rot": (0, 0, 4.0 * math.sin(t + math.pi / 2)),
                          "loc": (0, 0, bounce * abs(math.sin(t)))}
        pose["spine"]  = (-3.0, 0, -3.0 * math.sin(t + math.pi / 2))
        pose["chest"]  = (-2.0, 0, -2.0 * math.sin(t + math.pi / 2))
        pose["head"]   = (1.0, 0, 2.0 * math.sin(t + math.pi / 2))
        key_pose(rig, f, pose, key_loc=True)
    key_pose(rig, frames, {pb.name: (0, 0, 0) for pb in rig.pose.bones
                           if pb.name.startswith(("thigh", "shin", "foot", "upper_arm",
                                                  "forearm", "pelvis", "spine", "chest",
                                                  "head"))},
             key_loc=False)
    return act
```

(The last block is belt-and-braces: with the sine functions, frame `frames` reproduces frame 0
exactly, so the seam is already clean. Keep an explicit assertion instead if you prefer.)

**Frame counts that read well at 30 fps:** idle 60–90 (2–3 s, slow breathing), walk 30–32 (≈1 s per
two steps), run 18–22 (≈0.7 s), attack 12–20 (snappy), jump 30–45 (crouch–air–land).

### 7.3 Root motion

```python
# in-place: keep root at origin; no keyframe needed on root at all
# root-motion: animate the ROOT BONE (not the armature object), forward = -Y in Blender
def add_root_motion(act, distance, frames, rig=None):
    rig = rig or _R()
    prev = rig.animation_data.action; rig.animation_data.action = act
    pb = rig.pose.bones["root"]
    pb.location = (0, 0, 0); pb.keyframe_insert("location", frame=0, group="root")
    pb.location = (0, -distance, 0); pb.keyframe_insert("location", frame=frames, group="root")
    rig.animation_data.action = prev
```

One convention per project: either every clip is in-place (engine moves the character), or every
clip carries root motion. Mixing produces drift that looks like a bug in the engine, not in the
clip.

---

## 8. Phase 3 — Baking what glTF can't store

Bake whenever the motion comes from something other than a keyframe on a bone: IK, Copy Rotation,
Limit Location, Damped Track, drivers, physics, follow-path, geometry-node instances, or a
non-deform control rig.

```python
def bake_clip(name, frames, rig=None, clear_constraints=True):
    """Bake the evaluated (constrained) pose into a fresh action named `name`."""
    rig = rig or _R()
    rig.animation_data_create()
    for pb in rig.pose.bones:                      # select everything armature-side
        pb.bone.select = True
    bpy.context.view_layer.objects.active = rig
    rig.select_set(True)
    bpy.ops.object.mode_set(mode='POSE')
    bpy.ops.pose.select_all(action='SELECT')
    act = bpy.data.actions.new(name); act.use_fake_user = True
    rig.animation_data.action = act                # bake target
    with bpy.context.temp_override(active_object=rig, object=rig, selected_editable_objects=[rig]):
        bpy.ops.nla.bake(
            frame_start=frames[0], frame_end=frames[1], step=1,
            only_selected=False, visual_keying=True,
            clear_constraints=clear_constraints, clear_parents=False,
            use_current_action=False, bake_types={'POSE'},
        )
    bpy.ops.object.mode_set(mode='OBJECT')
    return act
```

**`visual_keying=True` is the whole point** — it writes the *evaluated* transform, which is what
the constraints were producing. Without it you bake the unconstrained channels and the motion
vanishes.

- **Constraints on non-deform control bones**: bake, then delete the controls (or leave them
  inert). A glTF engine plays the baked deform bones; the controls are decoration.
- **Shape-key drivers** (facial expression driven by a bone, e.g. a "jaw" bone opening a mouth
  shape): glTF can't evaluate the driver. Bake it:
  ```python
  def bake_shapekey_drivers(body, frames):
      sk = body.data.shape_keys
      if sk is None: return
      for kb in sk.key_blocks[1:]:
          # read the driver's evaluated value each frame via the depsgraph, then key kb.value
          for f in range(frames[0], frames[1] + 1):
              bpy.context.scene.frame_set(f)
              dg = bpy.context.evaluated_depsgraph_get()
              ev = body.evaluated_get(dg)
              kb_ev = ev.data.shape_keys.key_blocks[kb.name] if ev.data.shape_keys else None
              kb.value = (kb_ev.value if kb_ev else kb.value)
              kb.keyframe_insert("value", frame=f)
      # remove drivers after baking so they don't fight the keys
      if sk.animation_data:
          for d in list(sk.animation_data.drivers):
              sk.animation_data.drivers.remove(d)
  ```
  (A driven `kb.value` reads the *driver result*, not the driven value; if the numbers look
  wrong, drive a dummy property instead and read the driver's `evaluate` — the reliable
  mechanical trick is a manual driver in Python, not an F-curve. Verify with the depsgraph.)
- **Physics / cloth caches**: bake to shape keys (`bpy.ops.object.simulation` caches aren't
  exportable). For most characters: don't; note it as out of scope.
- **Modifiers that deform** (Lattice, Hook, Mesh Deform): apply them per frame into shape keys
  (there's no clean generic path) or replace them with bones. `export_apply=True` applies
  modifiers at export — but **drops shape keys** (§9).

**Gate 3:** after baking, `constraints == 0` on deform bones (or documented), and
`clip_inventory` shows a channel count > 0 for every clip. Then delete the source controls and
the source actions, not just the constraints.

---

## 9. Phase 6 — Organising clips and exporting

### 9.1 Before export

- One active action at a time (the one you last looked at) — the rest stashed (`stash()`), each on
  **its own muted NLA track with the same name as the action**.
- Every action `use_fake_user = True`.
- Scene frame range set to a representative clip, and `scene.frame_set` on frame 0 so the exporter
  starts from a neutral pose.
- Delete or hide everything that is not `Body` + `Rig` (plus any prop rigged to the skeleton):
  `Mark_*` empties, cameras, lights, the `Lookdev` collection.

### 9.2 Export call (version-safe via the kit)

```python
out = "/Users/you/characters/Character_Animated.glb"
res = gltf_export(
    out,
    selection=[bpy.data.objects["Body"], bpy.data.objects["Rig"]],
    export_format='GLB',
    export_animations=True,
    export_animation_mode='ACTIONS',        # one glTF animation per action
    export_anim_single_armature=True,       # "Export all Armature Actions" — every action on Rig
    export_frame_range=False,               # each action's own range, not the scene's
    export_force_sampling=True,             # 1 key per frame, LINEAR — the compatible default
    export_frame_step=1,
    export_reset_pose_bones=True,           # unkeyed bones don't carry over from previous clip
    export_optimize_animation_size=True,    # drop duplicate keys; keep the next one for safety
    export_optimize_animation_keep_anim_armature=True,
    export_anim_slide_to_zero=True,         # negative-frame actions start at 0 s, not 0.5 s
    export_def_bones=False,                 # keep True only if no non-deform parent of a deform bone
    export_skins=True, export_all_influences=False,
    export_morph=True, export_morph_animation=True,   # shape keys → morph targets + weights channel
    export_apply=False,                     # True would DROP shape keys
    export_yup=True,
)
print("RESULT export", json.dumps(res))
```

Why these choices:

| Option | Why |
|---|---|
| `export_animation_mode='ACTIONS'` | Default, best-supported, one glTF animation per action, names = action names. `NLA_TRACKS` exports one per track and always samples — use it when you need *blend groups* (adjacent tracks with blending merge into one animation), or when you want exact control of names via track names. `SCENE` exports whatever the timeline shows — one clip, rarely what you want. |
| `export_anim_single_armature=True` | "Export all Armature Actions". Without it, actions with no track and no active assignment can be missed. |
| `export_frame_range=False` | With `True` every clip gets clipped to the scene playback range — the classic "all my clips are 1 second long" bug. |
| `export_force_sampling=True` | Guarantees constraints, drivers, F-curve modifiers and layered actions are all captured, and that every engine gets LINEAR keys it interpolates identically. Turn it off only for a deliberate file-size experiment. |
| `export_reset_pose_bones=True` | Stops unkeyed bones inheriting the previous clip's pose. |
| `export_optimize_animation_size=True` | Removes constant/duplicate keys — cuts size a lot. If an engine shows pops because a constant channel was dropped, set the `keep` variant or turn it off for that export. |
| `export_apply=False` | `True` bakes modifiers and **silently discards shape keys** — a well-known trap. Apply modifiers before authoring morphs. |

Always run the export call, then read `used` and `dropped` from the helper's return: a dropped
kwarg means your Blender build renamed or removed that option — look it up with
`get_python_api_docs "bpy.ops.export_scene.gltf"` before deciding it doesn't matter.

If the target engine wants **one clip with many takes** or names like `Rig|Walk`, switch to
`NLA_TRACKS` (track names *are* the clip names) and unmute the tracks. Never ship both an active
action and an unmuted track for the same clip.

---

## 10. Phase 6 — Validation (do not skip)

The export succeeded if — and only if — a fresh Blender shows the clips back.

```python
# Run in a scratch scene, NOT the source file (save first, or use execute_blender_code_for_cli)
import bpy, json
bpy.ops.wm.read_factory_settings(use_empty=True)
bpy.ops.import_scene.gltf(filepath="/Users/you/characters/Character_Animated.glb")
fps = bpy.context.scene.render.fps / bpy.context.scene.render.fps_base
acts = [(a.name, tuple(round(x, 1) for x in a.frame_range)) for a in bpy.data.actions]
rigs = [o for o in bpy.data.objects if o.type == 'ARMATURE']
meshes = [o for o in bpy.data.objects if o.type == 'MESH']
print("RESULT roundtrip " + json.dumps({
  "clips": [(n, round((r[1] - r[0]) / fps, 3)) for n, r in acts],
  "animations": len(bpy.data.actions),
  "objects": [o.name for o in bpy.data.objects],
  "armatures": [(r.name, len(r.data.bones)) for r in rigs],
  "skinned_meshes": [m.name for m in meshes if any(md.type == 'ARMATURE' for md in m.modifiers)],
  "morphs": [k.name for k in meshes[0].data.shape_keys.key_blocks] if meshes and meshes[0].data.shape_keys else [],
  "bones_no_keys": sorted(set(b.name for r in rigs for b in r.data.bones)
                          - set(fc.data_path.split('"')[1] for a in bpy.data.actions
                                for fc in a.fcurves if '"' in fc.data_path)) if acts else [],
}))
```

Checks to read off it:

- **Clip names and count** match the intended list exactly — no `Rig|Walk`, no `Walk.001`.
- **Durations** in seconds equal `frames / 30` (e.g. 32 frames → 1.067 s). A duration of
  0.0 s or one-frame clips means `export_frame_range` or the action range is wrong.
- **`bones_no_keys`** — bones that never appear in any action. Usually fine (unused toes), but a
  deform bone with no key anywhere will be stuck at rest in every clip.
- **Morph names** present if you authored shape keys; `Basis` first.
- If the roundtrip shows the character exploding or scaled oddly, the culprit is armature scale
  or a non-uniform object scale on export — go back to §6.

Then look at it, because numbers don't see the wobble: import the GLB, play `Walk` at 0.25× in the
viewport, and screenshot via the MCP tools. Finally, if the pipeline has `gltf-validator` (or the
Khronos validator web tool), run it outside Blender and fix errors it reports.

**Gate 6:** roundtrip clip list == intended list; every duration within 1 frame of target; every
clip has ≥ 1 channel; one skinned mesh, one armature, bones match; morphs present if expected.

---

## 11. QA checklist

```python
def anim_qa(rig=None, body=None, expected=None, fps=None):
    rig = rig or _R(); body = body or bpy.data.objects["Body"]
    fps = fps or bpy.context.scene.render.fps
    expected = expected or {}
    inv = clip_inventory(rig)
    checks = {
      "fps_set": fps in (24, 25, 30, 60),
      "scale_one": all(abs(v - 1) < 1e-5 for v in rig.scale)
                   and all(abs(v - 1) < 1e-5 for v in body.scale),
      "quat_all": all(pb.rotation_mode == 'QUATERNION' for pb in rig.pose.bones),
      "no_constraints": sum(len(pb.constraints) for pb in rig.pose.bones) == 0,
      "all_clips_named": all(a.name in expected for a in bpy.data.actions) if expected else True,
      "all_clips_kept": all(a.use_fake_user for a in bpy.data.actions),
      "clips_have_range": all(c["frames"][1] > c["frames"][0] for c in inv),
      "loops_clean": all(loop_check(a, rig)["loop_ok"]
                          for a in bpy.data.actions if "_Loop" in a.name or a.name in ("Walk", "Run")),
      "no_auto_suffix": not any(".0" in a.name for a in bpy.data.actions),
    }
    return dict(checks=checks, pass_count=sum(checks.values()), total=len(checks),
                inventory=inv)
```

The `loops_clean` check assumes the naming convention marks loops (`Idle_Loop`) or the short list
of cyclics — adapt it if your naming differs, but **do not drop the check**: a non-looping clip
with a loop seam is a visible hitch every second in every engine.

---

## 12. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| GLB has **zero animations** | No actions exported: action had no fake user and wasn't stashed, or `export_animations` off, or `export_frame_range` clipped everything | Stash → keep fake user → `export_anim_single_armature=True` → `export_frame_range=False`; re-export |
| Animations exist but **play as rest pose** | Motion was constraint/driver-driven and never sampled or baked | `export_force_sampling=True`, then bake explicitly (§8) |
| One long clip instead of many | `export_animation_mode='SCENE'`, or all actions merged by NLA | Use `ACTIONS`; check `export_merge_animation`; don't leave all tracks unmuted in NLA_TRACKS |
| Every clip **1 frame / 0 seconds long** | `export_frame_range=True` with a tiny scene range | `export_frame_range=False` |
| Every clip **the scene range length** | same | same |
| Names come out as `Rig|Walk` | Merged/broadcast naming modes | Use `ACTIONS` (names = action name) or `NLA_TRACKS` (names = track name) |
| **Limb stuck in a previous pose** at clip start | Bones not keyed in the clip keep the last pose | `export_reset_pose_bones=True` and key every deform bone at frame 0 |
| **Popping / snapping** in engine but smooth in Blender | Optimizer dropped a channel, or easing relied on Bezier handles | Turn off `export_optimize_animation_size` (or keep-armature variant); accept LINEAR per-frame sampling |
| **Huge file** | Sampling at 60 fps on a 3 s clip, or many bones | Lower fps if the brief allows, enable optimize, consider `export_def_bones=True` after baking, or resample with glTF-Transform |
| **Shape keys missing** from the GLB | `export_apply=True` with shape keys, or morph export off | `export_apply=False`, `export_morph=True`, `export_morph_animation=True` |
| Face moves in Blender, frozen in GLB | Shape keys driven by drivers | Bake driver values to keys (`bake_shapekey_drivers`), then remove the drivers |
| **Loop hitch** at the seam | Last frame ≠ first frame | `loop_check`; make first and last keys identical (`clip_from_poses` enforces this) |
| Character **lands offset** after root-motion clip | Mixing in-place and root-motion clips | Pick one convention; keep `root` at origin for in-place clips |
| **Scales/shears** on export | Non-unit scale on armature or mesh | Apply scale before authoring; re-check `anim_qa` |
| **Clips import but have the wrong speed** | Scene fps ≠ authoring fps, or fps changed after authoring | Set fps first; re-time actions with `bpy.ops.action.scale` if already authored |
| Clip name `Walk.001` | Duplicate action name | Delete the stale action (`bpy.data.actions.remove(act)`) and rename; never ship the suffix |
| Action disappears after save | No user | `use_fake_user = True` or stash on NLA |
| Export raises `TypeError` for an option | Option renamed/removed in this Blender | `gltf_export` helper filters; confirm the new name with `get_python_api_docs "bpy.ops.export_scene.gltf"` |
| Blender 4.4+: action shows no `fcurves` | Layered/slotted actions | Access via `act.layers`/`strips`; the exporter handles slots — don't force legacy API |

---

## 13. Safety and hygiene

- Save before baking: `Character_Anim_01.blend`, `Character_Anim_02.blend`… A bake with
  `clear_constraints=True` is irreversible in the open session; the versioned file is your undo.
- Keep an **unbaked source rig** (constraints, drivers, controls) in a separate file from the
  **export rig**. You will want to re-author a clip next week, and the baked file has no IK left.
- `execute_blender_code` runs arbitrary Python with your privileges; the MCP socket is
  localhost-only, unauthenticated. Don't port-forward it, don't run it on untrusted `.blend` files.
- Don't ship `Character_Animated.glb` until the roundtrip check in §10 has run **on the exact file**
  you're shipping. Opening it in the target engine is the only final proof — say so in the report
  and give the file path.

---

## 14. Worked example

> "Give the 1.8 m character an idle, a walk and a run, and ship an animated GLB for three.js."

1. Preflight (§4) → fps 30, `Rig` + `Body` present, no actions yet, `Rig.scale == (1,1,1)`.
2. Readiness (§6): set all pose bones to QUATERNION; clear pose; confirm rest = bind; check 4
   influences; decide **deform-only skeleton** (IK controls baked then deleted).
3. Paste the animation kit (§5); `RESULT "ANIM KIT READY"`.
4. Probe bone axes once (§7.1), record `SIGNS`.
5. `Idle_Loop`: 60 frames, three poses; `clip_from_poses(..., loop=True)`.
6. `Walk`: `make_walk(frames=32)`; render frame 8 and frame 24 to check contact and passing poses.
7. `Run`: `make_walk(frames=20, stride=38, arm=34, bounce=0.045)`; verify contact frames.
8. If the rig used IK: `bake_clip("Walk", (0, 32))` etc. into fresh actions, delete the controls,
   delete the source actions.
9. `stash(act)` every clip; set `Idle_Loop` active; `scene.frame_set(0)`.
10. `anim_qa(expected={"Idle_Loop", "Walk", "Run"})` → all True. `loop_check` for each cyclic.
11. `gltf_export(out, selection=[Body, Rig], ...)` → inspect `used`/`dropped`.
12. Roundtrip in a scratch scene (§10): 3 clips, 2.0 / 1.067 / 0.667 s, 1 armature, morphs if any.
13. Report: paths, clip table, fps, root-motion convention, and the accepted compromises ("deform
    bones only; control rig preserved in `Character_Source.blend`").

---

## 15. Customising

- **Add your engine's quirks to §9.** Unity wants one AnimationClip per action and no NLA
  surprises; Godot likes `NLA_TRACKS` with clean track names and honours a `-loop` suffix on the
  name; three.js takes whatever names the file has and leaves looping to `THREE.LoopRepeat`.
  This file's defaults are engine-neutral on purpose.
- **Put your clip list in the frontmatter `description`** (`Walk`, `Idle_Loop`…) so the skill
  fires on "add a walk cycle" without the word "glTF".
- **Split it** when it grows: `SKILL.md` (contract, pipeline, export), `scripts/anim_kit.py`
  (the §5 block), `references/gltf-options.md` (the edition table in §9), `references/diagnostics.md`.
- **Keep `gltf_export`'s kwargs filter forever.** It has already survived three Blender releases
  of option renames; the day an engine rejects a file, that helper is the first thing to read.
