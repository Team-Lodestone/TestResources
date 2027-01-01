# TestResources

Generic test resources for Lodestone.Tests

## General format

Test resources are split into `input` and `output` folders. The contents
of the `output` folder should never be uploaded. The `input` folder is further
categorized by the overall phase a resource is for.

Examples of this are: `Pre-Classic`, `Classic`, `Indev`, `Infdev`, `Alpha`, `Beta`, `Release`.

Resources are further split by the game version and the asset type.
For example, a test world for Alpha 1.1.2_01 may be found in `Alpha/a1.1.2_01/worlds/WORLD_NAME.zip`.

All test resources should be compressed before being uploaded either with `ZIP` or `DEFLATE` (GZIP).

## Credits

Worlds provided by third parties are both credited via `Co-authored-by` (when possible) and the following credits below:
> [!IMPORTANT]
> This does NOT mean that the authors shown are the sole creators of the provided worlds

|                                             File                                             |                                                  Authors                                                  | Info                                                                                                                                                                                                      |
|:--------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------:|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|          [mca_server_level.dat](input/Classic/c0.0.14a/worlds/mca_server_level.dat)          |                       [The Minecraft Architect](https://theminecraftarchitect.com/)                       | [Requested Minecon 2010 level conversion](https://theminecraftarchitect.com/java-edition-worlds/community-worlds#minecon-2010-server-world)                                                               |
| [mca_server_level-decompressed](input/Classic/c0.0.14a/worlds/mca_server_level-decompressed) |                       [The Minecraft Architect](https://theminecraftarchitect.com/)                       | [Requested Minecon 2010 level conversion](https://theminecraftarchitect.com/java-edition-worlds/community-worlds#minecon-2010-server-world)                                                               |
|          [mca_server_level-mv2](input/Classic/c0.0.14a/worlds/mca_server_level-mv2)          | [The Minecraft Architect](https://theminecraftarchitect.com/), [Dexrn](https://github.com/DexrnZacAttack) | [Requested Minecon 2010 level conversion](https://theminecraftarchitect.com/java-edition-worlds/community-worlds#minecon-2010-server-world). World manually converted to MineV2 via hex editing by Dexrn. |