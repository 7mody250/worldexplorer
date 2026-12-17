# World Explorer Offline (Fabric, Minecraft Java 26.3)

Fully offline 2D biome map + 3D terrain view of your singleplayer world.
The seed and your position are read automatically from the running world.

Build (needs JDK 25 + Gradle 9.x, internet only for the first build):
    gradle build        -> build/libs/worldexplorer-offline-1.0.0.jar
    gradle runClient    -> test in dev

Install: Fabric Loader >= 0.20.1, Fabric API 0.165.0+26.3, put the jar in mods/.

Keys: M open/close | Tab 2D<->3D | drag pan (2D) / turn+move (3D) | scroll zoom / height | R recentre
