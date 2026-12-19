# MCmod_QuadaAdvancedText

Text effects for Minecraft 26.4.1, from one Fabric client mod and one Paper plugin.

Effects ride in the vanilla `insertion` field of a text style, as a spec that starts with `qat:`.
Servers, proxies and the vanilla protocol carry it unchanged.
Text without a `qat:` insertion is drawn exactly as vanilla.
Players without the mod just see plain vanilla text.

```
/tellraw @s {text:"Wave",insertion:"qat:effect=wave a=2;scale=2"}
```

It animates every frame in chat, titles, the action bar, item names and lore, text displays and signs.

## Pages

- [Spec syntax](Spec-Syntax): the form of a `qat:` spec and its five axes.
- [Effects](Effects): the 15 formula effects, the code effects, and the `typewriter` and `scramble` reveals.
- [Custom effects](Custom-Effects): adding or overriding effects with a resource pack, and the formula language.
- [Shadows](Shadows): shadow types, outlines, glow, sign glow and text sprites.
- [Dyes](Dyes): rainbow, gradient, metal and pulse colors.
- [Settings](Settings): the keys of `config/quada_advanced_text.json`.
- [Server plugin](Server-Plugin): MiniMessage tags, the Java API and `/qat test`.
- [Building](Building): how to build the mod and the plugin.
- [History](History): the releases.

The short overview lives in the [README](https://github.com/kwangsoo-assemble/MCmod_QuadaAdvancedText#readme).

## Credits

- The look and default values of the effects are ported from the text effects of our own 1.21.8 core resource pack shaders.
- A few effects (bounce, circle, turbulence, wiggle, swing, pendulum, glow, glitch slices) borrow only ideas from the documentation of other text effect mods.
  All code is new.
