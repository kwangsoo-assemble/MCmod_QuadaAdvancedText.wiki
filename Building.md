# Building

```
./gradlew build      # JDK 25 · common, mod and plugin modules · unit tests run too
```

The build has three modules: common, mod and plugin.
It needs JDK 25, and the unit tests run too.

- Client mod: `fabric/build/libs/quada_advanced_text-<version>+26.4.jar`
- Server plugin: `paper/build/libs/quada_advanced_text-paper-<version>+26.4.jar`
- Mod Menu is compile-only.
  Put it in `fabric/.libs/` under the `modmenu_jar` name from `gradle.properties`.
