# Server plugin (Paper)

The plugin is optional.
`/tellraw` with a `qat:` insertion works without it.
The plugin adds effects with MiniMessage tags.

| Tag | Meaning |
|---|---|
| `<effect:wave:a=2:f=1>…</effect>` | add one effect |
| `<shadow_type:outline:c=#000000>…</shadow_type>` | shadow |
| `<dye:rainbow:sat=0.7>…</dye>` | dye |
| `<scale:2>…</scale>`, `<offset:-3>…</offset>` | scale, and up or down |
| `<qat:'effect=wave;scale=2'>…</qat>` | a whole spec |

- Inner tags inherit the outer axes.
  The inner one wins on the same axis (`effect` stacks).
- It works together with the standard `<insert:…>`.
  Both survive, because it goes into the original insertion slot.
- The standard `<shadow:…>`, `<color>`, `<gradient>` and `<rainbow>` stay vanilla.
  The names do not clash.
- Legacy `§a`, `§l` and `§x§R§R§G§G§B§B` are turned into tags, so you can mix them.
  The `&` form works only when enabled.

## Java API

```java
Component c = QatText.parse("§aGreen <effect:wave:a=3>wave</effect>");  // legacy + standard + QAT tags
TagResolver qat = QatText.resolver();                                    // plug into another MiniMessage
String tags = QatText.legacyToTags("&aGreen", true);                     // including the & form
```

- The plugin registers its `TagResolver` in the Bukkit `ServicesManager`.
  Other plugins can find it without a compile dependency.
- [CommandHelper quadaFork](https://github.com/kwangsoo-assemble/MCplugin_CommandHelper_quadaFork) 3.3.5.2 uses it, so `msg()`, `title()`, items and text displays accept QAT tags.

## Command

- `/qat test [-a] <text>` (op) sends the text to yourself as chat, title and action bar.
  `-a` turns on the `&` form.
