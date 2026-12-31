# Keyframe Coach

**A Blender game animation skill for Antigravity CLI, Claude Code, Codex and ChatGPT.**

Keyframe Coach applies the 12 principles of animation to games. It plans timing, blocks key poses, polishes motion, audits the animation, checks rendered views and exports to your engine. It handles bipeds, quadrupeds, insects and spiders.

![Human reference vs Claude without the skill vs Claude with Keyframe Coach](assets/compare-test1.gif)

<sub>Recreating a human-made walk cycle from a GIF. Same model (Claude Opus 5.5), same prompt, same fox.</sub>

---

## Contents

- [What it does](#what-it-does)
- [Results](#results)
- [Requirements](#requirements)
- [Install](#install)
- [Usage](#usage)
- [The audit script](#the-audit-script)
- [What's inside](#whats-inside)
- [Limitations](#limitations)
- [License](#license)

## What it does

- **Asks before it animates.** Export target (Unity, Unreal, Godot, Roblox) and style (realistic, cartoony, blocky, anime), plus loop vs one-shot, in-place vs root motion, and the gait for creatures with more than two legs, when it matters.
- **Animates like an animator.** Timing is planned in frames, then blocked pose-to-pose, then broken down onto arcs and polished with overlap, follow-through and easing.
- **Any number of legs.** Gait guides for quadruped walks, trots and gallops, insect tripods and spider tetrapods: step order, time on the ground, body motion.
- **Checks its own work.** A read-only audit script finds loop seams, feet sliding while planted, feet clipping through or hovering above the floor, quaternion flips, scale keys your engine will drop, and missing overlap.
- **Looks at the result** from the side and from the gameplay camera, instead of trusting the numbers, using one contact sheet per view to keep runs cheap.
- **Exports correctly** for Unity, Unreal, Godot and Roblox (scale, leaf bones, loops, root motion, bone-scale support).

## Results

Two tests on Claude Opus 5.5 with v0.1.0 of the skill, each run once with and once without it, using the same low-poly fox model.

### Test 1: recreate a human-made animation from a GIF

![Test 1 comparison](assets/compare-test1.gif)

| | No skill | With Keyframe Coach |
|---|---|---|
| Clip length | Guessed (24 frames) | Measured the reference (17 frames at 24 fps), made 16 |
| Tail carriage | Model's default, hanging down | Raised to match the reference |
| Framing and lighting | Close | Matched by comparing rendered frames with the reference |
| Paw contacts | Paws skate: they slide back at different speeds | Constant slide on all four paws, front paws roll and curl |
| Turns | 13 | 44 |

### Test 2: a walk cycle from scratch, rendered as a looping GIF

![Test 2 comparison](assets/compare-test2.gif)

| | No skill | With Keyframe Coach |
|---|---|---|
| Staging | High camera, flat light, droopy tail | Three-quarter view, warm key light, cool backlight, real shadows |
| Legs | Small, subtle swings | Bigger swings, planted paws on a smooth arc, tail segments lagging |
| Turns | 12 | 18 |

**Honest take:** the skill clearly improves staging, reference matching and correctness (loops, contacts), at roughly 1.5–3× the turns. It doesn't match the human animator's stride and paw flick yet. These are single runs, not a benchmark. v0.2.0 cuts the turns and images a run needs and removes most false audit flags, but hasn't been re-run against this comparison.

## Requirements

- Use [Antigravity CLI](https://antigravity.google/docs/skills/) (`agy`), Codex, ChatGPT with [Skills enabled](https://help.openai.com/en/articles/20001066-skills-in-chatgpt), or [Claude Code](https://claude.com/claude-code).
- Running animations and audits requires [Blender](https://www.blender.org/) 4.2 or newer (tested on 5.2). For headless work, put `blender` on your `PATH` or give the assistant the executable path.
- For live editing, follow the optional [MCP for Blender setup](#live-blender-optional).

## Install

### Antigravity CLI (agy)

From the root of a checkout containing `.antigravity-plugin/plugin.json`, run the following commands. The [native plugin manifest](https://antigravity.google/docs/build-plugins/) loads the same skill, references and audit script as the other clients.

```bash
agy plugin validate . --strict
agy plugin install .
agy plugin list --json
```

Check that `keyframe-coach` is enabled and listed under `skills`. Start `agy` in your Blender project, or run `/skills reload` in an existing session. Try this prompt.

```text
/keyframe-coach Plan a stylized in-place walk loop for my Blender rig for Godot.
```

### Codex

From the root of this checkout, run these commands with the Codex CLI and start a new session. Codex reads the existing [Claude-compatible marketplace](https://developers.openai.com/codex/plugins/build).

```bash
codex plugin marketplace add .
codex plugin add keyframe-coach@keyframe-coach
```

Try `$keyframe-coach:keyframe-coach Make an in-place, stylized walk loop for my Blender rig for Godot.`

### ChatGPT

From the root of a checkout containing this port, package the committed skill with its references and audit script.

```bash
git archive --format=zip --output=keyframe-coach.zip HEAD:skills keyframe-coach
```

In **Plugins → Skills → Add → Upload from your computer**, select `keyframe-coach.zip`. Availability depends on your plan and workspace settings. Try asking “Use Keyframe Coach to review this walk cycle for foot sliding” with a clip attached.

Uploading the skill does not connect ChatGPT to your local Blender. Without Blender access, the assistant can review supplied frames, plan motion and provide scripts to run locally. Share the audit output and rendered views for feedback.

### Claude Code

```bash
claude plugin install keyframe-coach --marketplace Guilherme-M-Mateus/keyframe-coach
```

That registers this repo as a marketplace and installs the plugin at user scope. Inside a session, the same in two steps: `/plugin marketplace add Guilherme-M-Mateus/keyframe-coach`, then `/plugin install keyframe-coach@keyframe-coach`.

The skill shows up as `/keyframe-coach`.

To update to a new release: `claude plugin marketplace update keyframe-coach`, then start a new session.

### Live Blender (optional)

Install the [official connector](https://pypi.org/project/mcp-for-blender/) with `uvx mcp-for-blender install-addon`. In Blender, enable **Interface: MCP for Blender** under Preferences → Add-ons and click **Start MCP Server**.

Register the server with your local client and restart the client.

- Antigravity CLI users can check `agy mcp list` first. If the server is missing, run `agy mcp add blender uvx mcp-for-blender`. If it is disabled, run `agy mcp enable blender`.
- Codex CLI uses `codex mcp add blender -- uvx mcp-for-blender`.
- Claude Code uses `claude mcp add blender uvx mcp-for-blender`.

## Usage

In Claude Code, invoke it directly:

```text
/keyframe-coach Make a run cycle for the wolf rig, root motion, exported for Unreal.
```

You can also ask in natural language in any supported client.

```text
Animate a sword slash for my knight, snappy, for Unity.
Polish this walk cycle: it looks stiff.
Make a looping scuttle for this spider, in place, for Godot.
Why does my walk cycle slide in Unity?
```

## The audit script

`scripts/audit.py` is read-only and runs inside Blender (through the MCP connector, or headless):

```python
# <skill-dir> is the installed skill folder, which holds scripts/audit.py
exec(open("<skill-dir>/scripts/audit.py").read())
audit("Armature", engine="unity", loop=True, feet=["foot.L", "foot.R"])
```

```bash
blender -b walk.blend --python-expr "exec(open('skills/keyframe-coach/scripts/audit.py').read()); audit('Armature', loop=True, feet=['foot.L', 'foot.R'])"
```

Example output:

```text
Audit 'rootAction' on root: frames 1-33 @ 24 fps, 87 curves
OVERLAP/TWINNING not checked: keys every 1-2 frames (baked or scripted)
FOOT BELOW FLOOR (b_LeftHand_011): lowest point (skinned mesh) 4.290 under the floor (armature origin) at frame 19; it clips through (often a swing leg that doesn't fold enough)
FOOT BELOW FLOOR (b_RightHand_08): lowest point (skinned mesh) 4.297 under the floor (armature origin) at frame 3; it clips through (often a swing leg that doesn't fold enough)
FEET checked: b_LeftFoot02_018, b_RightFoot02_022, b_LeftHand_011, b_RightHand_08 (in-place)
```

| Check | What it catches |
|---|---|
| Loop seam | Start and end values don't match, or hand-keyed end handles jump or stall the motion at the seam |
| Foot slide | The planted end of the foot (heel or toe) moves while on the floor: drifts (root motion) or slides unevenly (in place). It measures movement during planted frames, not just floor contact |
| Foot below floor | The foot's skinned mesh dips under the floor (the armature origin), e.g. a swing leg that doesn't fold |
| Foot not on floor | A listed foot never comes down to the floor: it hovers, or it isn't a foot bone. Gives the gap |
| Quaternion flip | A limb swinging the long way round between keys |
| Scale keys | Squash and stretch your engine (Roblox, Unity Humanoid) will drop |
| No overlap / twinning | Every bone keyed on the same frames; left and right keyed alike (skipped when keys are every 1-2 frames) |
| Constraints | IK and other constraints that need baking on export (only when `engine` is set) |
| Interpolation | Leftover linear or constant keys |

Pass `feet=[...]` with the lowest bone of every leg (any number of legs; front paws are often named hand or wrist); the foot checks are skipped without it. Each line says what it measured and by how much. Treat its output as hints, not verdicts.

Self-test: `blender -b --factory-startup --python-exit-code 1 --python tests/test_audit.py`.

## What's inside

```text
keyframe-coach/
├── .antigravity-plugin/
│   └── plugin.json       # Antigravity CLI manifest
├── .claude-plugin/
│   ├── plugin.json       # Plugin manifest
│   └── marketplace.json  # Lets this repo install itself as a marketplace
├── skills/keyframe-coach/
│   ├── SKILL.md          # Workflow, questions, connector and headless setup, audit usage
│   ├── agents/openai.yaml # Codex and ChatGPT display metadata
│   ├── references/
│   │   ├── principles.md # The 12 principles for games, style dials, frame budgets
│   │   ├── engines.md    # Export settings for Unity, Unreal, Godot, Roblox
│   │   └── legs.md       # Gaits for quadrupeds, insects and spiders
│   └── scripts/
│       └── audit.py      # Read-only animation audit
├── tests/
│   └── test_audit.py     # Headless self-test for the audit
├── .github/              # Social preview image
└── assets/               # README comparison GIFs
```

## Limitations

- The foot checks treat the armature origin as the floor, so a clip that walks down stairs, or a rig whose origin isn't at its feet, gets false floor flags.
- The multi-leg guidance is tested on one fox (4 legs) and one spider (8 legs); six-legged gaits are untested.
- Roblox R15 and custom skinned rigs are untested; R6 rigs use the separate `roblox-blender-setup` skill.
- Motion quality still trails a human animator, especially stride length and secondary detail.
- Results above are single runs on one model.

## License

[MIT](LICENSE)
