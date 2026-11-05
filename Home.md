### Welcome to the Ender Dragon Destroys End Island wiki!

### This mod only modifies the Ender Dragon. It does not modify the End dimension.

# Configuration

_debrisUpdateInterval_ - Controls how often flying debris created by the Ender Dragon should visually update (update once per \<value\> ticks) (in vanilla Minecraft this value is always 20). Default: 4. Range: 1 ~ 20.

_debrisSpawnChance_ - Controls the debris spawn chance. Reduce this value to improve performance. This value is specified in **%**. Default: 75. Range: 0 ~ 100.

_debrisMaxDamage_ - Controls the maximum damage falling debris can deal on impact. Damage increases with fall distance, up to this limit. This value is specified in HP (1 heart = 2 HP). Default: 30. Range: 0 ~ 100.

_debrisDistanceDamage_ - Controls how many blocks falling debris must travel before reaching maximum damage. This value is specified in blocks (distance). Default: 15. Range: 1 ~ 60.

_strongerDebrisLaunch_ - Whether to use a more advanced launch velocity calculation when creating debris. Default: true.

_dragonTransparentFluids_ - Whether the Ender Dragon should fly through water and lava or destroy them. Leaving this disabled can cause visual artifacts in large bodies of water. Default: true.

_destroyWaterloggedBlocks_ - If true, waterlogged blocks become debris and fly away. If false, they are transparent to the Ender Dragon. Ignored if _dragonTransparentFluids_ is false. Default: true.

_protectBlocksWithNBT_ - If false, blocks that contain NBT data will be deleted. If true, they will be transparent to the Ender Dragon. Default: true.

_protectDragonFromEndermen_ - If true, prevents Endermen from targeting the Ender Dragon. If false, Endermen will target the Ender Dragon when damaged by it, as in vanilla. Default: true.

_loudDestruction_ - Makes the Ender Dragon's block destruction sounds much louder. Default: true.

_dragonImmuneBlocks_ - You can now customize the list of blocks the Ender Dragon cannot destroy in the config file, using block IDs or tags.

**[Detailed information about block destruction behavior can be found here.](https://docs.google.com/spreadsheets/d/e/2PACX-1vQl49q6b92GbWIzk2shL5Y4cJxWG6E8ga_8W4lbmv5j7Mf5Jh9rLUB3dA6ChGSiG0nM4Dkqn-6cwl50/pubhtml?gid=1712889867&single=true)**

# Servers

For Neoforge/Forge servers, mod version 2.1.1 or newer is recommended.

For Fabric servers, mod version 2.1.0 or newer is recommended.

All legacy mod versions below 2.0.0 should work correctly on servers.

This mod is server-side only. Players do not need to install it on their client to join.

In addition to multiplayer servers, the mod works in singleplayer.

The 1.20.1 Forge version must be installed on both the client and the server (to work with Dragon Mounts: Legacy, Ice and Fire: Dragons, or both).