# Codex Pet Sprite Spec

Custom pets are installed as a folder containing `pet.json` and `spritesheet.webp`.

Version 1:

```text
atlas: 1536 x 1872 px
grid: 8 columns x 9 rows
cell: 192 x 208 px
format: WebP with alpha
```

Version 2 sets `"spriteVersionNumber": 2` in `pet.json`:

```text
atlas: 1536 x 2288 px
grid: 8 columns x 11 rows
cell: 192 x 208 px
format: WebP with alpha
```

Rows:

| Row | State | Frames |
| --- | --- | ---: |
| 0 | `idle` | 6 |
| 1 | `running-right` | 8 |
| 2 | `running-left` | 8 |
| 3 | `waving` | 4 |
| 4 | `jumping` | 5 |
| 5 | `failed` | 8 |
| 6 | `waiting` | 6 |
| 7 | `running` | 6 |
| 8 | `review` | 6 |
| 9 | `look` directions `000` through `157.5` | 8 |
| 10 | `look` directions `180` through `337.5` | 8 |

Rows 9 and 10 are present only in version 2. Version 2 also uses row 0 column 6 for its neutral pose. Other unused cells in the standard rows must stay fully transparent.
