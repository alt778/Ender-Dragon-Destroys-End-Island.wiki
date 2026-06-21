### Welcome to the Ender Dragon Destroys End Island wiki!

### This mod only modifies the Ender Dragon. It does not modify the End dimension.

# Configuration
_debrisUpdateInterval_ - How often flying debris created by the Ender Dragon should visually update. Smaller values usually mean more frequent visual synchronization (smoother), but worse network performance. Default: 4. Range: 1 ~ 20.

_debrisSpawnChance_ - Controls the debris spawn chance. Reduce this value to improve performance. Default: 75. Range: 0 ~ 100.

_dragonTransparentFluids_ - Whether the Ender Dragon should fly through water and lava or destroy them. Leaving this disabled can cause visual artifacts in large bodies of water. Default: true.

_destroyWaterloggedBlocks_ - If true, waterlogged blocks become debris and fly away. If false, they are transparent to the Ender Dragon. Ignored if __dragonTransparentFluids__ is false. Default: true.

_protectBlocksWithNBT_ - If false, blocks that contain NBT data will be deleted. If true, they will be transparent to the Ender Dragon. Default: true.

_loudDestruction_ - Makes the Ender Dragon's block destruction sounds much louder. Default: true.

**[Configuration documentation can be found here.](https://docs.google.com/spreadsheets/d/e/2PACX-1vQl49q6b92GbWIzk2shL5Y4cJxWG6E8ga_8W4lbmv5j7Mf5Jh9rLUB3dA6ChGSiG0nM4Dkqn-6cwl50/pubhtml?gid=1712889867&single=true)**

# Servers

For servers, mod version **2.1.1** or newer is recommended.

All legacy mod versions below **2.0.0** should work correctly on servers.

This mod is server-side only. Players do not need to install it on their client to join.

??? - Installing the mod on both the server and client may cause lag, so it is recommended to install the mod on the server only.

# Complementary Shaders Compatibility

If debris created by the Ender Dragon appears white when using Complementary Shaders, disable fog in the shader settings:

Shader Pack Settings → Atmosphere → Fog → OFF