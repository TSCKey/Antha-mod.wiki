# Building from Source

This page is for people who want to change the mod. To play it, download it from the [releases page](https://github.com/TSCKey/Antha-mod/releases/latest).

- `common/` has the game code, assets and data. Every loader compiles it into its own jar.
- `fabric/`, `forge/` and `neoforge/` only hook it up to their loader.
- Where Minecraft versions differ, the code has Stonecutter comments such as `//? if >=1.21 {`. The files are checked in as 1.21.1.
- The data files are in the 1.21.1 format too. `gradle/data-1.20.gradle.kts` converts them for 1.20.1, and `gradle/data-26.1.gradle.kts` for 26.1.2.
- What works differently in 26.1.2 is in `common/src/modern/` and `neoforge/src/modern/`. A file there takes the place of the shared one with the same path.
- `stonecutter.properties.toml` has all version numbers.
- The scripts in `tools/` make models, textures and structures. Edit and run them instead of what they write:
  `build_ark.py`, `build_staffs.py`, `build_slayed.py` (the Slain, his goats and items), `build_slayed_arena.py`,
  `build_miraj.py` (Al-Mi'raj as a hare and as the beast) and `build_dragon_island.py`.

The build needs Java 25, and downloads other Java versions when a Minecraft version needs them.

To try a boss in creative, run `/gamerule anthaPunishCreative false` in the game (`antha:punish_creative` on 26.1.2). Bosses then fight creative players
instead of executing them. The world remembers it; `true` turns it back on.

| Command (swap in another loader or Minecraft version)          | What it does                          |
|----------------------------------------------------------------|---------------------------------------|
| `gradlew :fabric:1.21.1:runClient`                             | Starts the game with the mod          |
| `gradlew :fabric:1.21.1:runGametest`                           | Runs the in-world tests               |
| `gradlew :fabric:1.21.1:runClientCheck -Pcheck=staff`          | Plays a scenario and takes pictures   |
| `gradlew build`                                                | Builds all jars into `*/versions/*/build/libs` |
