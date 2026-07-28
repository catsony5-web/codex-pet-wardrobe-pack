# Cloud Task: Minami Rabbit Casual

Create a new, independent Codex custom pet named `minami-rabbit-casual`.

## Required Inputs

- `cloud-tasks/minami-rabbit-casual/references/source.png`: user-provided design reference.
- `cloud-tasks/minami-rabbit-casual/references/concept-preview.png`: approved high-resolution character preview and primary visual reference.

Use both images. The approved preview is the visual source of truth when the two references differ.

## Required Workflow

1. Load and follow the installed `hatch-pet` skill.
2. Use `$imagegen` for all normal visual generation.
3. Build a complete Codex v2 pet with an 8x11 atlas, `1536x2288`, `192x208` cells, all nine standard animation rows, and all 16 clockwise look directions.
4. Run the complete deterministic row, atlas, chroma, motion, direction, continuity, blind-direction, and final visual QA required by `hatch-pet`.
5. Repair any failed row rather than weakening validation.
6. Package only after every required gate passes.

Do not modify, replace, or reuse an existing pet. Keep the new pet independent.

## Identity Contract

- Display name: `Minami Rabbit Casual`
- Pet id: `minami-rabbit-casual`
- Premium polished 2.5D anime chibi collectible style.
- Compact sprite-safe proportions with a large expressive head and small full body.
- Long glossy blue-black hair tied in a high ponytail.
- Parted wispy bangs and face-framing strands.
- Charcoal cropped knit cardigan over a plain white crew-neck shirt.
- Light gray relaxed jogger pants with a small ruffled waistband detail.
- Black low-top sneakers.
- Simple blank black shoulder tote with the strap physically attached to the shoulder or gripped by a hand.
- One soft white rabbit plush with long ears.
- Tiny cheek beauty mark and a gentle small smile.

The rabbit plush and tote are signature props. Keep them physically connected and readable in every row and look cell. The rabbit may move from an ears-up hold to a chest hug when the action requires secure movement, but it must never float, detach, duplicate, or disappear. The tote may swing slightly but its strap must remain attached.

## Standard Motion Direction

- `idle` (6): calm standing loop holding the rabbit by both ears beside the shoulder; subtle breathing, blink, tiny smile, ponytail-tip sway, and gentle plush bob; first and last frames nearly match.
- `running-right` (8): compact right-facing travel cadence while hugging the rabbit securely to the chest; attached tote and ponytail use delayed follow-through.
- `running-left` (8): true left-facing counterpart with readable alternating steps and consistent prop placement.
- `waving` (4): one hand waves while the other arm safely cradles the rabbit; tote remains attached; no wave marks.
- `jumping` (5): small crouch, lift, apex, descent, and landing while hugging the rabbit and securing the tote strap.
- `failed` (8): deflated crouch or seated pose hugging the rabbit for comfort; recover smoothly without detached symbols.
- `waiting` (6): approval/input pose that raises the rabbit beside the face with an expectant gaze; clearly distinct from ordinary idle.
- `running` (6): focused task-processing loop that adjusts the tote strap, steadies the rabbit, and gives a ready nod; do not show literal foot-running.
- `review` (6): proud but restrained presentation of the rabbit followed by a small nod and warm smile; no detached effects or extra objects.

Motion should be smooth and clearly readable without size popping, baseline jitter, pose overlap, detached effects, or inert repeated frames.

## Look Directions

Generate all 16 required clockwise directions while she cradles the rabbit close and keeps the tote attached. Use head turn, pupils, nose, face surface, bangs, ponytail perspective, rabbit orientation, and tote overlap coherently. Cardinals must be unmistakable. Do not rotate the whole sprite as a shortcut.

## Extraction Contract

- Generate row strips on flat pure `#00FF00`.
- No background, scenery, floor, cast shadow, text, labels, grid, guide marks, blur, glow, speed lines, dust, or detached effects.
- Keep every full-body pose separated, centered, unclipped, and readable at `192x208`.
- Do not use chroma-key green inside the character, rabbit, or tote.

## Deliverables

- `pets/minami-rabbit-casual/pet.json`
- `pets/minami-rabbit-casual/spritesheet.webp`
- `pets/minami-rabbit-casual/spritesheet.png`
- `pets/minami-rabbit-casual/validation.json`
- `previews/minami-rabbit-casual-contact-sheet.png`
- `minami-rabbit-casual-codex-pet.zip`
- Complete retained final QA artifacts under `runs/minami-rabbit-casual/` as required by `hatch-pet`
- Updated `pets/manifest.json`
- Updated README pet table, preview section, validation example, installation example, and changelog

Run the repository pack validator and pet validator before finishing. The final ZIP must contain a single top-level `minami-rabbit-casual` folder. Commit the completed, validated deliverables to the current branch.
