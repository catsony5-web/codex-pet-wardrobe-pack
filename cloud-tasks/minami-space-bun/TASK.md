# Cloud Task: Minami Space Bun

Create a new, independent Codex custom pet named `minami-space-bun`.

## Required Inputs

- `cloud-tasks/minami-space-bun/references/source.png`: user-provided design reference.
- `cloud-tasks/minami-space-bun/references/concept-preview.png`: approved high-resolution character preview and primary visual reference.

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

- Display name: `Minami Space Bun`
- Pet id: `minami-space-bun`
- Premium polished 2.5D anime chibi collectible style.
- Compact sprite-safe proportions with a large expressive head and small full body.
- Glossy blue-black hair arranged in two round space buns.
- Wispy straight bangs and two loose face-framing strands.
- Dark gray knit cardigan over a white collared blouse.
- Narrow charcoal ribbon tie.
- Long charcoal pleated skirt.
- Gray slouch socks and black loafers.
- Tiny cheek beauty mark.
- Default posture keeps both hands behind the back with a slight forward head tilt.
- Signature expression begins as a calm tiny pout and can soften into a warm closed-eye smile.
- No rabbit plush, tote bag, casual joggers, logos, readable text, or extra accessories.

Keep the face, hair, outfit, proportions, palette, and material finish consistent in every row and look cell.

## Standard Motion Direction

- `idle` (6): planted hands-behind-back breathing loop; tiny blink and head tilt; calm pout briefly softens into a gentle closed-eye smile; first and last frames nearly match.
- `running-right` (8): compact right-facing travel cadence; alternating steps, long skirt follow-through, and small space-bun bounce.
- `running-left` (8): true left-facing counterpart with readable alternating cadence and preserved outfit orientation.
- `waving` (4): shy one-hand wave while the other hand remains behind the back; no wave marks.
- `jumping` (5): small crouch, lift, apex, descent, and soft landing; skirt and buns use delayed follow-through.
- `failed` (8): deflated crouch or seated pout that recovers toward the start; no detached symbols or effects.
- `waiting` (6): patient approval/input pose, leaning forward slightly with an expectant head tilt and hands clasped; distinct from idle.
- `running` (6): focused task-processing loop, such as straightening the tie, concentrating, and giving a tiny ready nod; do not show literal foot-running.
- `review` (6): composed output-review loop with a small nod and restrained warm smile; no papers, screens, or floating symbols.

Motion should be smooth and clearly readable without size popping, baseline jitter, pose overlap, detached effects, or inert repeated frames.

## Look Directions

Generate all 16 required clockwise directions. Use head turn, pupils, nose, face surface, bangs, and space-bun perspective together. Cardinals must be unmistakable. Keep the body upright and avoid rotating the whole sprite as a shortcut.

## Extraction Contract

- Generate row strips on flat pure `#00FF00`.
- No background, scenery, floor, cast shadow, text, labels, grid, guide marks, blur, glow, speed lines, dust, or detached effects.
- Keep every full-body pose separated, centered, unclipped, and readable at `192x208`.
- Do not use chroma-key green inside the pet.

## Deliverables

- `pets/minami-space-bun/pet.json`
- `pets/minami-space-bun/spritesheet.webp`
- `pets/minami-space-bun/spritesheet.png`
- `pets/minami-space-bun/validation.json`
- `previews/minami-space-bun-contact-sheet.png`
- `minami-space-bun-codex-pet.zip`
- Complete retained final QA artifacts under `runs/minami-space-bun/` as required by `hatch-pet`
- Updated `pets/manifest.json`
- Updated README pet table, preview section, validation example, installation example, and changelog

Run the repository pack validator and pet validator before finishing. The final ZIP must contain a single top-level `minami-space-bun` folder. Commit the completed, validated deliverables to the current branch.
