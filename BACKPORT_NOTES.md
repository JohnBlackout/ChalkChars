# Chalk: Chars 1.0.1 -> Minecraft 1.20.1 Forge (unofficial, local use)

Resource/data-only mod, so no code changes:
- `META-INF/mods.toml` for Forge 1.20.1 using the `lowcodefml` loader (no Java classes), requires `chalk` 2.0+.
- `pack.mcmeta` pack_format 48 -> 15.
- Fabric/NeoForge metadata removed.

Needs the Chalk 2.0.4 backport (JohnBlackout/chalk, branch `port-1.20.1-forge`).
Build the jar with `python build.py` (same as upstream).
