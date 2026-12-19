# Dyes (`dye`)

| Name | Look | Parameters (default) |
|---|---|---|
| `rainbow` | flowing rainbow | `f=0.33 len=24 angle=45 sat=0.7 val=1` |
| `gradient` | gradient between several colors | `colors=#…,#…`, `angle=0` (0 horizontal, 90 vertical), `f=0` (0 = still), `len=12`, `hue=0` (1 = HSV blend) |
| `metal` | metal bands (the glyph cell split into 8 rows) | `preset=gold` (`silver` `copper` `gray`), or `light`, `mid`, `dark` |
| `pulse` | cycles between colors over time | `colors`, `f=0.5` |

Colors are set per vertex.
With an `angle`, they change diagonally even inside one glyph.
Shadows, outlines and underlines follow the dye.
A shadow given `c` keeps that color.
