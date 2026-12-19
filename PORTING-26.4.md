# Carry On — unofficial Minecraft 26.4 Fabric port

This is an experimental source port of the uploaded Carry On 2.12.2 / Minecraft 26.3 tree, prepared on 2026-12-19 for Lemon1999's `26.4-fabric` branch. The original author credits and LGPLv3 license remain intact. It is not an official release from Tschipp.

## Build target

- Minecraft 26.4 (exact target; 26.4.1 is not claimed to be supported)
- Java 25, Gradle 9.8.0 (already present in the original wrapper)
- Fabric Loader 0.20.1, Fabric API 0.169.4+26.4, Loom 1.19.7
- Mod Menu 22.0.0-rc.2 and Cloth Config 26.4.173 are optional integration dependencies; they are not bundled into the mod.
- Proposed version: 2.13.0-alpha.1

The Fabric subproject compiles the shared Common sources directly. Forge and NeoForge are retained as reference sources but are not configured or ported. The original CurseForge/Modrinth publishing convention is not applied to Fabric on this branch; use local builds rather than upstream publishing tasks or Jenkins. The fork's issue and source URLs are set in the Fabric metadata.

## Build on Windows

Install a Java 25 JDK and confirm `java -version`. Open PowerShell in the repository root and run:

```powershell
.\gradlew.bat :Fabric:build --no-configuration-cache --stacktrace
```

If successful, the mod jar (not the sources or javadoc jar) should be in `Fabric/build/libs/`. Use the matching Fabric Loader and Fabric API on both client and server. For development, run `.\gradlew.bat :Fabric:runClient` or `.\gradlew.bat :Fabric:runServer` (the server requires accepting Minecraft's EULA before startup).

## Validation status

The source patch was prepared using the 26.4 migration references and a static review. The build attempt failed before Gradle could start because the environment could not resolve services.gradle.org; Java 25 was also unavailable locally. No Java compilation, mixin application, game launch, or runtime compatibility is verified. No JAR has been produced. Further compile or runtime fixes may be necessary. Do not use this port on a valued world without a backup.

Suggested tests in a disposable world: pick up/place blocks and containers with items, block sounds, mob pickup/placement/stacking, first- and third-person rendering, keybinds, hotbar/inventory restrictions, death/respawn and save/reload, command permission checks for operator and non-operator, multiplayer client/server synchronization, and optional Mod Menu/Cloth Config screens. Confirm that a dedicated server starts without loading client-only classes.

## References

- Fabric 26.4 migration: https://fabricmc.net/2026/12/08/264.html
- Vanilla migration primer: https://github.com/neoforged/.github/blob/main/primers/26.4/index.md
- Fabric API release: https://www.curseforge.com/minecraft/mc-mods/fabric-api/files/10273003
- Loom releases: https://github.com/FabricMC/fabric-loom/releases
- Key mapping contexts: https://github.com/FabricMC/fabric-api/pull/5691
