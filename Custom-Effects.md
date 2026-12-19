# Custom effects

A resource pack can add an effect, or override one of the same name, with `assets/<namespace>/qat_effects/<name>.json`.
Reload resources with F3 + T and it applies at once.
A name without a namespace is read as `quada_advanced_text`.
For other namespaces, write `effect=ns:name`.

```json
{
  "params": { "a": 1.0, "f": 1.0, "w": 0.1 },
  "margin": 2,
  "channels": { "dy": "sin(x * w - t * f * 6.25) * a" }
}
```

## Channels

| Channel | Meaning | Default |
|---|---|---|
| `dx`, `dy` | drawn position (dots) | 0 |
| `rot` | rotation around the glyph center (degrees) | 0 |
| `sx`, `sy` | drawn size. Width and the next glyph position stay. | 1 |
| `shear` | push the top edge (dots) | 0 |
| `alpha`, `bright` | alpha and brightness factors | 1 |
| `pivot_y` | height of the scale and rotation pivot (dots from the glyph top) | 4 |

## Formulas

- Values a formula reads: `t` (seconds), `i` (glyph index), `x` (position in the line, dots), `cp` (code point), parameter names, `pi`, `tau`.
- Functions: `sin cos tan abs sign floor ceil round fract sqrt exp min max pow atan2 mod step clamp mix smoothstep noise rnd hash`.
- Operators: `+ - * / % ^ ? :` and comparisons.
- `rnd(k)` is a random number from 0 to 1 that changes every 50 ms.
  The body, shadow and outline of the same glyph see the same value at the same moment.
- To only change the values of a code effect, write `{"code": "glitch", "params": {…}}`.
- `margin` is the most dots an effect moves outside the glyph cell.
- A file with a broken formula drops only that effect and logs one warning line.

You can also write a formula inline with `effect=expr`, see [Spec syntax](Spec-Syntax).
