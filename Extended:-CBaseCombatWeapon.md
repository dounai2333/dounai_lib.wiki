# Introduction

How to get this userdata:
```Lua
Entity()
GetWeaponByIndex()
player:GetActiveWeapon()
player:GetWeapon()
player:GetWeapons()
```

## tostring
```Lua
tostring(weapon)
```

Format weapon to a proper string "Weapon [{index}][{classname}]".

## Clip2
```Lua
weapon:Clip2()
```

Returns how much secondary ammo is in the magazine.

Return: `number`

## ForceShot
```Lua
weapon:ForceShot()
```

Force the weapon fire a bullet, even player is not current using it.

**BUG**: This doesn't work on some classic pistols and grenade launchers.

Return: `true` or `false`

## GetNextPrimaryFire
```Lua
weapon:GetNextPrimaryFire()
```

Gets the next time the weapon can primary fire.

Time is based on `CurTime()`.

Return: `number`

## GetNextSecondaryFire
```Lua
weapon:GetNextSecondaryFire()
```

Gets the next time the weapon can secondary fire.

Time is based on `CurTime()`.

Return: `number`

## GetOwner2
```Lua
weapon:GetOwner2()
```

Same as original `weapon:GetOwner()`, but using different methods.

Return: `player` or `nil`

## GetPrimaryAmmoType
```Lua
weapon:GetPrimaryAmmoType()
```

Gets the primary ammo type of the given weapon.

Return: `number`

## GetSecondaryAmmoType
```Lua
weapon:GetSecondaryAmmoType()
```

Gets the ammo type of the given weapons secondary fire.

Return: `number`

## GetWeaponID
```Lua
weapon:GetWeaponID()
```

Get the weapon item id.

Return: `number`

## GetWeaponType
```Lua
weapon:GetWeaponType()
```

Get the weapon type (is pistol or rifle).

Return: `number`

## GetWeaponViewModel
```Lua
weapon:GetWeaponViewModel()
```

Returns the view model of the weapon.

Return: `string`

## GetWeaponWorldModel
```Lua
weapon:GetWeaponWorldModel()
```

Returns the world model of the weapon.

Return: `string`

## LastShootTime
```Lua
weapon:LastShootTime()
```

Returns the time since this weapon last fired a bullet in seconds.

Time is based on `CurTime()`.

Return: `number`

## SetClip1
```Lua
weapon:SetClip1(clip1)
```

Lets you change the number of bullets in the given weapons primary clip.

`clip1: number`

## SetClip2
```Lua
weapon:SetClip2(clip2)
```

Lets you change the number of bullets in the given weapons secondary clip.

`clip2: number`

## SetNextPrimaryFire
```Lua
weapon:SetNextPrimaryFire(time)
```

Sets when the weapon can fire again.

Time is based on `CurTime()`.

`time: number`

## SetNextSecondaryFire
```Lua
weapon:SetNextSecondaryFire(time)
```

Sets when the weapon can alt-fire again.

Time is based on `CurTime()`.

`time: number`

## SetWeaponViewModel
```Lua
weapon:SetWeaponViewModel(model)
```

Set the view model of weapon.

`model: string`

## SetWeaponWorldModel
```Lua
weapon:SetWeaponWorldModel(model)
```

Set the world model of weapon.

`model: string`

## SetWeaponPrimaryAmmo
```Lua
weapon:SetWeaponPrimaryAmmo(ammo)
```

Change the primary ammo of weapon to a amount.

For ammo in the magazine, use `weapon:SetClip1()`.

`ammo: number`

## SetWeaponSecondaryAmmo
```Lua
weapon:SetWeaponSecondaryAmmo(ammo)
```

Change the secondary ammo of weapon to a amount.

For ammo in the magazine, use `weapon:SetClip2()`.

`ammo: number`
