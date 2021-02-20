### VEH File Format

Represents a vehicle preset for use in Starsiege.

Compressed using the LZ-Huffman-based algorithm inside of the game.

Each file begins with any one of the three tags:
    * HERC
    * TANK
    * FLYR

The contents contain references to the following fields, with IDs found in associated script files:
    * Engine - datEngine.cs
    * Reactor - datReactor.cs
    * Computer - datIntMounts.cs
    * Shields - datEngine.cs
    * Armor - datArmor.cs
    * Sensors - datSensor.cs
    * Special 1 and 2 - datIntMounts.cs
    * Mounts 1 to 6 - datWeapon.cs
    * Skin - filename to a file in the skins folder

### See Also
VEH files can also be embedded in any of the following files:
    * [MIS files](MIS)
    * [Save games](Starsiege save games)

Other files which contain LZ-Huffman compressed data:
    * [Save games](Starsiege save games)
    * [VOL files](VOL)
    * [DTB files](DTB)
    * [DIL files](DIL)

The core game engine:
    * [Darkstar Game Engine](darkstar)