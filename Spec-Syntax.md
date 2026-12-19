# Spec syntax

```
qat:<item>;<item>;…|<original insertion>     ← «|original insertion» only when there is one
item = <axis>=<name>[ <key>=<value> …]   or   <axis>=<value>
```

| Axis | Value | Several | Example |
|---|---|---|---|
| `effect` | effect name and parameters | Stack. Position and rotation add. Scale, alpha and brightness multiply. | `effect=wave a=2` |
| `shadow_type` | shadow name and parameters | One (the last wins) | `shadow_type=outline c=#000000` |
| `dye` | dye name and parameters | One | `dye=gradient colors=#FF5555,#5555FF angle=45` |
| `scale` | 0.25 to 8 | One | `scale=2` |
| `offset` | up or down in dots (negative = up) | One | `offset=-3` |

- `effect=expr dy='sin(t*6+i*0.5)*2'` lets you write your own formula.
  Spaces and `;` are fine inside single quotes.
- A value cannot contain `|`, because what follows is read as the original insertion.
- Unknown axes, names and keys are ignored and logged once on the client.
- `scale` changes the real text width.
  The next glyph position, centering, wrapping, text display backgrounds, underline and strikethrough follow it.
- Shift-click insertion: `qat:…|/say hi` puts only `/say hi` in the chat box.
- Effect text with no original insertion does not show the hand cursor, even with Shift held.

See [Effects](Effects), [Shadows](Shadows) and [Dyes](Dyes) for the names you can use.
