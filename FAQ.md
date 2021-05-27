# I have an Intel/AMD GPU, why is it not working?

This is a known incompatibility with the Intel/AMD GPU drivers for Windows. Until I get access to hardware to test it on, your options are to either use Linux (which just works, since unlike Windows it doesn't go out of its way to be hostile to developers) or get a Nvidia card.

Some older AMD drivers (17.12.1) are known to work properly, but may not be compatible with your GPU.

Update: for AMD users, a workaround is available [here](https://jenkins.daporkchop.net/job/PorkStudios/job/FarPlaneTwo/job/dev%252Famd-performance-workaround/) which may improve framerates a bit, but it still isn't perfect so don't expect a stable 60FPS.

# Why is generation so slow?

TL;DR: install [CubicWorldGen](https://www.curseforge.com/minecraft/mc-mods/cubicworldgen) and use the "Custom Cubic" world type, it's much faster.

A Level-of-Detail renderer needs to be able to compute low-quality versions of the distant terrain. Unfortunately, Minecraft's standard terrain generation code provides no way to generate low-quality terrain. This means that terrain has to be generated at maximum quality, and then repeatedly simplified in order to get the low-quality version to render. This basically means that generation becomes exponentially slower as it gets further away from the player. Additionally, due to the way Minecraft's code works, this process has to be singled-threaded, so it can't take advantage of multiple CPU cores.

I solved this problem by inventing "rough generators". Basically, I'm able to (ab)use the terrain generator's internals to immediately estimate what the terrain at certain points might look like, without having to compute every point in between. The problem with this is that it requires me to manually add support for every generator type, which is lower-priority than actually getting the mod working well and the compatibility issues worked out. So, at the moment, the only generator type with an experimental rough generator is the `CustomCubic` generator, added by [CubicWorldGen](https://www.curseforge.com/minecraft/mc-mods/cubicworldgen). Rough generators for other terrain generators, including the vanilla Overworld/Nether/End generators, will be added before the first stable release, and developers of other terrain generation mods will be able to add compatibility themselves.

# Will this be updated past Minecraft 1.12.2?

Yes, absolutely! However, I won't begin working on an update until the 1.12.2 version is stable enough for me to make a full release. Once I'm ready to update, I'll probably jump directly to whatever the newest version of the game is at that time.

# Will this be ported to Fabric?

I'm not sure yet. For more information, [see here](https://github.com/PorkStudios/FarPlaneTwo/issues/16#issuecomment-843987965).

# Will this be backported to Minecraft 1.7.10?

Most likely, yes.

# I can't find Cubic Chunks v1188+! Where do I get it?

Version 1188 and above are currently only available if you compile the mod from source, or download the `-all.jar` from [Jenkins](https://jenkins.daporkchop.net/job/OpenCubicChunks/job/CubicChunks/).

Note that if you're on Windows, you should go into the Cubic Chunks config and disable `useShadowPagingIO` before opening a world, otherwise it will take forever to save.