# Codex Pet Wardrobe Pack

Custom chibi pet sprites for the Codex desktop app.

This repository is prepared as a neutral public-sharing package. It intentionally avoids official character names, series names, logos, screenshots, and reference captures in package IDs and distributed assets.

## Pets

| Pet | Folder | Preview | Notes |
| --- | --- | --- | --- |
| Blue Meadow White Cat | `pets/blue-meadow-white-cat` | `previews/blue-meadow-white-cat-contact-sheet.png` | Luminous storybook white kitten with crystal-blue eyes, a cornflower charm, detailed task-state motion, and 16 look directions. |
| Minami Rabbit Casual | `pets/minami-rabbit-casual` | `previews/minami-rabbit-casual-contact-sheet.png` | v2 casual version with a high ponytail, black tote, and white rabbit plush. |
| Minami Space Bun | `pets/minami-space-bun` | `previews/minami-space-bun-contact-sheet.png` | v2 navy school-uniform version with space buns, neutral-to-smile expressions, and task-ready motions. |
| Thorny Daily v1 | `pets/thorny-daily-v1` | `previews/thorny-daily-v1-contact-sheet.png` | Original cozy daily-outfit version. |
| Thorny Shadow v1 | `pets/thorny-shadow-v1` | `previews/thorny-shadow-v1-contact-sheet.png` | Dark action-outfit version with combat-style work, review, and mishap motions. |

## Preview

![Blue Meadow White Cat contact sheet](previews/blue-meadow-white-cat-contact-sheet.png)

![Minami Rabbit Casual contact sheet](previews/minami-rabbit-casual-contact-sheet.png)

![Minami Space Bun contact sheet](previews/minami-space-bun-contact-sheet.png)

![Thorny Daily v1 contact sheet](previews/thorny-daily-v1-contact-sheet.png)

![Thorny Shadow v1 contact sheet](previews/thorny-shadow-v1-contact-sheet.png)

## Install

Copy the pet folders you want into your Codex pets directory:

```sh
mkdir -p ~/.codex/pets
cp -R pets/blue-meadow-white-cat pets/minami-rabbit-casual pets/minami-space-bun ~/.codex/pets/
```

On Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$HOME\.codex\pets"
Copy-Item -Recurse pets\blue-meadow-white-cat "$HOME\.codex\pets\"
Copy-Item -Recurse pets\minami-rabbit-casual "$HOME\.codex\pets\"
Copy-Item -Recurse pets\minami-space-bun "$HOME\.codex\pets\"
```

For direct sharing, download a root ZIP, extract it, and place its single pet folder under `~/.codex/pets`:

- [`minami-rabbit-casual-codex-pet.zip`](minami-rabbit-casual-codex-pet.zip)
- [`minami-space-bun-codex-pet.zip`](minami-space-bun-codex-pet.zip)
- [`blue-meadow-white-cat-codex-pet.zip`](blue-meadow-white-cat-codex-pet.zip)

Then open Codex settings and choose the custom pet from Appearance > Pets.

If the pet list or sprite appears stale, use Refresh in the pets settings, then tuck away and wake the pet.

## Sprite Format

Each pet folder contains:

```text
pet.json
spritesheet.webp
spritesheet.png
```

The pack supports both Codex sprite versions:

- v1: `1536 x 1872`, 8 columns x 9 rows
- v2: `1536 x 2288`, 8 columns x 11 rows, including 16 look directions
- each cell is `192 x 208`
- transparent unused cells
- `spritesheet.webp` referenced from `pet.json`

See [docs/SPRITE_SPEC.md](docs/SPRITE_SPEC.md) for the row mapping.

## Validate

```sh
python3 scripts/check_pack.py
python3 scripts/pet_assets.py validate --atlas pets/blue-meadow-white-cat/spritesheet.webp --sprite-version-number 2
python3 scripts/pet_assets.py validate --atlas pets/minami-rabbit-casual/spritesheet.webp --sprite-version-number 2
python3 scripts/pet_assets.py validate --atlas pets/minami-space-bun/spritesheet.webp --sprite-version-number 2
python3 scripts/pet_assets.py validate --atlas pets/thorny-daily-v1/spritesheet.webp
python3 scripts/pet_assets.py validate --atlas pets/thorny-shadow-v1/spritesheet.webp
```

`scripts/check_pack.py` verifies that every pet folder has a safe local `spritesheetPath`, unique IDs, manifest consistency, and a valid Codex atlas.

## Changelog

- 2026-09-04: Added `blue-meadow-white-cat`, a luminous painterly white kitten with polished task-state motion and 16 look directions.
- 2026-07-29: Added `minami-rabbit-casual` and `minami-space-bun` as high-resolution v2 pets with complete state and direction sets.
- 2026-07-29: Added v2 atlas validation and direct-share ZIP packages.
- 2026-05-02: Added `thorny-shadow-v1`, a dark action-outfit variant. The public pack now contains two installable Codex pets.
- 2026-05-02: Added `scripts/check_pack.py` to validate clone/install readiness and guard against unsafe pet metadata paths.
- 2026-05-02: Published the initial `thorny-daily-v1` cozy daily-outfit pet.

## Asset Notice

No open-source license is granted for the artwork assets in this repository. Treat the sprites as personal, non-commercial fan-work assets unless and until the designs are replaced with substantially original characters.

Code in `scripts/` may be reused for personal pet-building workflows.

## Public Sharing Caution

This pack was prepared to reduce public repository risk by using neutral names and excluding official artwork, but fan-made sprites can still raise IP concerns if they are recognizable as a protected character.

Before publishing publicly, read [docs/COPYRIGHT_AND_PUBLIC_SHARING.md](docs/COPYRIGHT_AND_PUBLIC_SHARING.md). A disclaimer does not grant permission from any rights holder.
