# Blue Sapphire Ore (Fabric 1.21.11)

This project adds:
- Sapphire Ore and Deepslate Sapphire Ore blocks
- Sapphire gem item
- Overworld ore generation
- Iron-pickaxe mining requirement

## Build

Requires Java 21 and Gradle 9.x. Open this folder as a Gradle project in IntelliJ IDEA, allow Gradle to sync/download dependencies, then run the `build` task. The compiled mod will appear in `build/libs/` as `sapphire-ore-1.0.0.jar` (use the non-sources jar).

Minecraft target: 1.21.11  
Loader: Fabric 0.18.1+  
Fabric API: 0.141.1+1.21.11

Note: ore generation applies to newly generated chunks. Existing chunks will not gain new ore.
