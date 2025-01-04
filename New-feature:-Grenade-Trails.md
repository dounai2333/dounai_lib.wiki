# Introduction

This is the first feature that I made for testing new APIs, and it works great, so I decided to keep it and default to on.

This feature create a trail following the grenade projectile that player has thrown.

By default the he grenade is red color, flashbang is white, smoke is green, you can configure them in settings.

## Note

By default, the mode specified grenades will not have trails (for example the grenades in "Hide & Seek" gamemode), if you wanna add a trail to them you have to do this:
```Lua
-- Made the cough grenade has trail and the color is orange.
dounai_lib.feature.GrenadeTrails.color.coughsmokegrenade = Color(255, 128, 0)
```

Mode specified grenades list:
```
coolgrenade_projectile (Zombie Zeta, based on flashbang)
guidedgrenade_projectile (Hide & Seek, based on hegrenade)
shocksmokegrenade_projectile (Hide & Seek, based on smokegrenade)
coughsmokegrenade_projectile (Hide & Seek, based on smokegrenade)
changesmokegrenade_projectile (Hide & Seek, based on smokegrenade)
healsmokegrenade_projectile (Hide & Seek, based on smokegrenade)
ghostsmokegrenade_projectile (Hide & Seek, based on smokegrenade)
```

## Settings
```Lua
-- These settings below are the default setting!

-- Set to 'false' will disable this feature.
dounai_lib.feature.GrenadeTrails.enable = true

-- Grenade color.
dounai_lib.feature.GrenadeTrails.color.hegrenade = Color(255, 100, 100)
dounai_lib.feature.GrenadeTrails.color.flashbang = Color(200, 200, 200)
dounai_lib.feature.GrenadeTrails.color.smokegrenade = Color(100, 255, 100)

-- trail material. Recommended to keep default.
dounai_lib.feature.GrenadeTrails.material = "sprites/laserbeam.vmt"

-- trail width, larger number = thicker.
dounai_lib.feature.GrenadeTrails.width = 15
```
