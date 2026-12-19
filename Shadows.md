# Shadows (`shadow_type`)

| Name | Look | Parameters |
|---|---|---|
| `vanilla` | vanilla shadow (default) | none |
| `none` | no shadow | none |
| `horizontal`, `vertical` | one step sideways, or down only | `c`, `alpha` |
| `outline` | 8-direction outline | `w` (default 1), `c`, `alpha` |
| `thick_outline`, `thin_outline` | thick and thin outline (`w` 1 and ½) | `c`, `alpha` |
| `glow` | soft glow | `r` (default 3, max 6), `soft`, `pulse`, `flicker`, `c` |
| `sign_glow` | glowing sign outline | `c` |

- Shadows, outlines and the bold overdraw are measured in one dot of that glyph.
  So they hug the strokes of fine-dot Korean bitmap fonts (Galmuri, Unifont) too.
- An outline turns the vanilla diagonal shadow off, so it does not show through as a thin-line copy.
- Shadow color comes from `c`, then vanilla `shadow_color`, then the vanilla default (a quarter of the text color).
- The vanilla glowing sign outline is also fixed to one glyph dot.
  There are no more gaps around Korean text (setting `signGlowFix`).

## Text sprites

- Sprites in text (`object` components: atlas sprites and player heads) have no shadow by default (setting `spriteShadowOff`).
  If that component or a parent sets vanilla `shadow_color` or a `shadow_type` (`vanilla` included), it is drawn as set.
- Text sprites are always 8 × 8 in vanilla.
  Sprites that a resource pack lists in `assets/<ns>/qat_sprites/<name>.json` are drawn like a bitmap font (setting `spriteSize`).
  - Format: `{"sprites": {"icon/kbm/": {"height": 12, "ascent": 9}}}`.
    Keys are sprite paths in that namespace.
    Prefixes work, and the longest one wins.
    With no `height`, the image height is used.
    With no `ascent`, `height` is used.
  - It uses the same math as the `bitmap` font provider.
    Scale is `height` ÷ image height.
    Width is image width × scale.
    Top is `ascent`.
    The next glyph position is the rightmost opaque column × scale + 1.
  - Animated sprites (`.png.mcmeta`) use one frame as the image.
  - Text width (`font.width`, used by centering, wrapping and Figura `client.getTextWidth`) uses the same values.
