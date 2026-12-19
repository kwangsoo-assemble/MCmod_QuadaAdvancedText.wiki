# Effects (`effect`)

Several `effect` items stack.
To add your own effects, see [Custom effects](Custom-Effects).

## 15 formula effects

| Name | Motion | Parameters (default) |
|---|---|---|
| `wave` | up-and-down wave | `a=1 w=0.1 f=6.25` |
| `iterate` | glyphs rise one after another | `a=1 w=0.4 f=15 space=1` |
| `flip` | glyphs flip one after another | `w=0.4 f=15 space=1` |
| `skew` | lean left and right, with an optional vertical stretch around height `y` (`f=0.667 y=8 smin=0.556 smax=1.25 sf=1.33` looks like 1.21.8 Skewing) | `a=1 f=1.33 y=4 smin=1 smax=1 sf=1.33` |
| `grow` | grow and shrink | `f=10.67` |
| `shake` | jitter | `a=1 f=26.7` |
| `fade` | fade out and back | `p=2 min=0` |
| `blink` | blink | `p=0.75` |
| `bounce` | bounce | `a=3 f=5 w=0.35` |
| `circle` | small circles | `a=1 f=4 w=0.6` |
| `turbulence` | shake and turn | `a=1.5 r=10 f=6` |
| `wiggle` | twist in place | `a=12 f=12` |
| `swing` | swing left and right | `a=15 f=4 w=0.5` |
| `pendulum` | pendulum hanging from the top | `a=20 f=3 w=0.3` |
| `pulse` | brightness pulse | `a=0.35 p=1.5 w=0` |

- `a` is the size, in dots (or degrees for angles).
- `f` is the speed.
- `w` is the phase per glyph.
- `p` is the period in seconds.

## Code effects

| Name | Look | Parameters (default) |
|---|---|---|
| `glitch` | glyphs jump sideways and up or down | `mode=line f=26.7 offset=2 p=0.3 py=0.15` |
| `glitch_digital` | the text slips in slices, with red and cyan fringes | `mode=slice slices=3 …` |
| `chromatic` | red and cyan ghosts | `dist=0.5 jit=0.3 f=10 base=white` |
| `liquid` | ripples as if under water | `a=1 f=0.833 k1=40 k2=25` |
| `noise` | rows and cells slip, and brightness flickers | `f=1.25 min=0.85 max=1.15 a=1` |
| `typewriter` | types out one glyph at a time, pausing at commas and periods | `cps=20 delay=0 pause=1 loop=0` |
| `scramble` | shows random glyphs that resolve in turn | `mode=reveal cps=20 delay=0 order=ltr rate=20 loop=0 hold=0.25` |

## Reveals: `typewriter` and `scramble`

```
/tellraw @s {text:"Opening the secret file.",insertion:"qat:effect=typewriter cps=12;effect=scramble"}
```

- `cps` is glyphs per second.
- `delay` is the wait before it starts, in seconds.
- `loop` is the rest after it finishes, before it runs again (0 = once).
- `typewriter`: spaces appear at once.
  A comma pauses for 4 glyphs, and a period for 6.
  `pause=0` turns pauses off.
- `scramble`: `mode=hide` runs it backwards and hides the text.
  `order` is `ltr`, `rtl` or `random`.
  `rate` is how many times per second the random glyphs change.
- Used together, each typed glyph stays scrambled for `hold` seconds, then resolves.
- Time counts from when that text was first drawn.
  Sending the same text again starts over.
  Closing and reopening chat carries on.
- Every glyph keeps its place from the start.
  Line width, centering and the text display background do not shift.
- ⚠ Chat text that wraps counts each line on its own.
  The second line starts together with the first.
