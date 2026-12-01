# Cursed-BTW

This repository is based on the [BTW Addon Example Mod](https://github.com/BTW-Community/BTW-gradle-fabric-example)
repository. It makes the Better Than Wolves mod usable with just a Fabric installation, without Jar modding.

## License
This project incorporates:
* A modified version of [Fabric Loom](https://github.com/FabricMC/fabric-loom) (MIT)
* A precompiled version of [Tiny Remapper](https://github.com/FabricMC/tiny-remapper) (LGPL-3.0)
* A modified version of [asm-delta-agent](https://github.com/superblaubeere27/asm-delta-agent) (MIT)
* A modified version of [asm-delta](https://github.com/superblaubeere27/asm-delta) (MIT)
* A modified version of [GrossFabricHacks](https://github.com/Devan-Kerman/GrossFabricHacks) (MPL-2.0)
* An adaption of [NoVerify](https://github.com/char/noverify-hackery) (GPL)


# Current process as I understand it
- Checkout BTW-dev repo
- Run ./gradlew.bat build
  - Creates intermediaryBTW.jar and intermediaryBTW-javadoc.jar in ./build/libs/
  - Also creates reobfuscated jar in ./reobfuscated/reobfuscatedBTW.jar
- cd to ./packaging/
- Run ./intermediary.bat (Uses intermediaryBTW.jar)
  - Runs create_patches.py with --intermediary flag
  - Creates BTW-CE-Intermediary-Distribution.zip to use for dev environment
- Run ./release.bat (Uses reobfuscatedBTW.jar)
  - Runs create_patches.py (no flags means release ig) 
  - Zips release mapped classes to ./BTW-CE.zip
- 
- **Checkout Cursed-btw repo**
- 
- Put reobfuscatedBTW.jar and fabric loader (+deps) as only things in classpath 
- main class run net.fabricmc.loader.impl.launch.knot.Knot[Client/Server]
- extract intermediaries from ./.fabric/remappedJars/minecraft-1.6.4-whatever to ./extras 
- Run ./gradlew build


- Use release.bat to get jarmodded RELEASE mapped jar
- Run fabric launcher to create the INTERMEDIARY jarmodded client and server jar
- Diff vanilla vs jarmod server INTERMEDIARY mapped jar (fabric-launcher-remapped)
Diff fabric-launcher-remapped vanilla server vs fabric-launcher-remapped jarmodded server
and same for client
the jarmod is the output of the release.bat