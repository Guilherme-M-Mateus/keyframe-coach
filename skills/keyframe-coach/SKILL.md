---
name: keyframe-coach
description: Animate game characters and props in Blender using the 12 principles of animation adapted for games (responsiveness, loops, blending, root motion, export). Use when the user wants to animate, block, polish, review or export a character/creature/weapon animation in Blender for a game engine (Unity, Unreal, Godot, Roblox), or asks why an animation looks stiff, floaty, slidey or pops in-engine.
---

# Keyframe Coach

`SKILL_DIR` = the directory containing this file.

## Choose how to work after Step 0

1. **Live Blender**. If the official **MCP for Blender** server is available, use the host's tool discovery to find `get_addon_status`, `get_scene_info`, `execute_blender_code` and `look`. Use the names the host exposes (for example, `mcp__blender__look` in Claude Code).
2. **Headless Blender**. If the connector is missing or offline, use the local Blender executable if available. On Windows, also check `Program Files/Blender Foundation/Blender */blender.exe`.
3. **Without Blender access** (including some ChatGPT sessions). Work from supplied rig details, screenshots or clips. Ask for missing bone names before writing rig-specific code. For animation requests, provide a frame plan and a Blender Python script with local run and audit instructions. For reviews, distinguish visible issues from checks that need Blender. Ask for the audit output and rendered views to iterate. Mark any unperformed checks and exports as pending.

## Live Blender

- Start with `get_addon_status`. "Could not connect" means Blender is not running or the add-on's server is off. Don't launch or repair it yourself: work headless (below). If the user wants to watch in a live Blender, tell them to enable **Interface: MCP for Blender** in Preferences → Add-ons and click **Start MCP Server**.
- If it reports `up_to_date: false` but connects, carry on and mention `uvx mcp-for-blender install-addon` to the user.
- `get_scene_info`: scene facts as text. Use `fields: ["animation", "details"]` for actions and bones, `fields: ["settings"]` for frame range and fps, `root`/`query` to find the armature.
- `execute_blender_code`: runs bpy in the live Blender. Print what you need; work in small steps.
- `look`: inspect the live result (see Workflow step 7).
- Do not use the old third-party `blender-mcp` (ahujasid) tools such as `get_viewport_screenshot` or `get_object_info`.

## Headless and keeping runs cheap

Keep each pass reproducible and limit the number of images.

- Without the connector, keep the whole animation in one script file and make each pass a single command: rebuild, audit and, when needed, render: `blender -b -P anim.py -- out.blend && blender -b out.blend --python-expr "exec(open('<SKILL_DIR>/scripts/audit.py').read()); audit(...)"`.
- Use the host's file editor or patch tool to preserve Python indentation.
- Each image stays in context for the rest of the session. Look only once the audit is clean, and tile the key frames into one contact sheet per view (≤1024 px wide) instead of separate images: `ffmpeg -pattern_type glob -i 'f_*.png' -vf "scale=256:-1,tile=4x2" -frames:v 1 sheet.png`. Look again only after a visible change.
- Don't read `audit.py`: each line it prints says what it measured and by how much.

## Step 0: two mandatory questions (always, before any animation work)

Ask both together using the host's question tool if available, or in one chat message. Wait for the answers. Skip a question only if the user already answered it in this conversation. Do not guess or assume defaults.

1. **Export target**: Unity, Unreal, Godot, Roblox (Other → ask which).
2. **Style**: Realistic, Stylized/cartoony, Blocky/rigid-part (Roblox-like, low-poly), Anime/snappy.

Then read `references/engines.md` (the target's section only) and the matching style row in `references/principles.md`. For Roblox R6 rigs, follow the separate `roblox-blender-setup` skill if installed. Otherwise ask for the project's R6 setup and export instructions. For a creature with more than two legs, also read `references/legs.md`.

Ask these too when they matter and are not obvious from the request: is the clip a **loop** (walk, run, idle) or a **one-shot** (attack, jump)? **In-place or root motion**? Is it **player-triggered** (needs fast startup) or **AI/cinematic**? For more than two legs: which **gait** (walk, trot, gallop; creep or scuttle for insects and spiders)?

## Workflow

1. **Inspect**: `get_addon_status`, then `get_scene_info` (with `fields: ["animation", "details", "settings"]`), then find the armature, its actions, the frame range and fps. Headless: print all of that, plus each leg's lowest bone, from one script.
2. **Plan timing**: write down the key poses and the frame number of each before keying. For attacks, list startup, active and recovery frames. Use `references/principles.md` for frame counts.
3. **Block** (pose-to-pose): key only the main poses, all on the same frames, with stepped/constant interpolation so the timing reads.
4. **Breakdowns**: add in-betweens that put the limbs on arcs. Check with Motion Paths.
5. **Spline and polish**: switch to Bezier, then offset the overlapping parts (head, arms, tail, cloth) by 1–3 frames, add overshoot and settle, and fix the easing.
6. **Audit**: run `scripts/audit.py` (below) and fix what it reports.
7. **Look**: `look` with `mode: "frames"` and `frames: [...]` on the key frames, once with `view: [1, 0, 0.1]` (side) and once with `view: "camera"` (gameplay angle). Use `shading: "xray"` to see bones and `max_size: 512` for quick checks. Headless: one contact sheet per view (above).
8. **Export** using the target's settings in `references/engines.md`.

Blender 5.x: `action.fcurves` is gone. Read curves through `bpy_extras.anim_utils.action_get_channelbag_for_slot(action, obj.animation_data.action_slot)`.

## Audit

`scripts/audit.py` reads the animation data and reports concrete problems: loop seams that don't match, foot sliding, feet clipping through the floor, leftover linear keys, scale keys the engine will drop, every bone keyed on the same frames (no overlap), and left/right twinning. It changes nothing. Run it with `execute_blender_code`, or headless as above whenever Blender is available. Replace `<SKILL_DIR>` with the absolute skill path visible to Blender (use forward slashes on Windows). If Blender runs elsewhere, provide the audit file and use its path on that machine.

```python
exec(open("<SKILL_DIR>/scripts/audit.py").read())
audit("Armature", engine="unity", loop=True, feet=["foot.L", "foot.R"])
```

Pass `feet` as the lowest bone of every leg, all of them (front paws are often named hand or wrist); the foot checks are skipped without it. Treat its output as hints, not verdicts: a linear key on a mechanical motion or a held pose on purpose is fine. Tell the user what it found and what you will change before changing it.
