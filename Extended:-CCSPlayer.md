# Introduction

How to get this userdata:

```Lua
Entity()
Player()
GetPlayerByIndex()
GetPlayerByUserId()
GetActiveRandomPlayer()
entity:ToCSPlayer()
```

## tostring
```Lua
tostring(player)
```

Format player to a proper string "player [{index}][{nickname}]".

## AddAssists
```Lua
player:AddAssists(assist)
```

Adds the provided amount to the player's assist count.

`assist: number`

## AddDeaths
```Lua
player:AddDeaths(death)
```

Adds the provided amount to the player's death count.

`death: number`

## AddFrags
```Lua
player:AddFrags(frag)
```

Adds the provided amount to the player's frag/kill count.

`frag: number`

## AddUserFlags
```Lua
player:AddUserFlags(userflag)
```

Adds cso2 user flags to the entity.

`userflag: number`

## Aimbot
```Lua
player:Aimbot(target)
```

Make player aim directly to another player.

`target: player`

## Alive
```Lua
player:Alive()
```

Checks if the player is alive.

Return: `true` or `false`

## Armor
```Lua
player:Armor()
```

Returns the player's armor.

Return: `number`

## Assists
```Lua
player:Assists()
```

Returns the amount of assists a player has.

Return: `number`

## Blink
```Lua
player:Blink(color, duration, frequency)
```

Make player have blink effect, same as original `player:SetBlink()` but a simplified version.

`color: color`. Example: `Color(255, 0, 255)`

`duration: number`

`frequency: number`

## ChatPrint
```Lua
player:ChatPrint(message, type)
```

Prints a string to the chatbox of the client, with some types.

`message: string`

`type: number`

## ConCommand
```Lua
player:ConCommand(command)
```

Runs the concommand on the player. This does not work on bots.

`command: string`

## Crouching
```Lua
player:Crouching()
```

Returns whether the player is crouching or not.

Return: `true` or `false`

## Deaths
```Lua
player:Deaths()
```

Returns the player's death count.

Return: `number`

## DrawViewModel
```Lua
player:DrawViewModel(draw)
```

Show/Hide the player's weapon's viewmodel.

`draw: bool`

## DrawWorldModel
```Lua
player:DrawWorldModel(draw)
```

Show/Hide the player's weapon's worldmodel.

`draw: bool`

## DropObject
```Lua
player:DropObject()
```

Drops any object the player is currently holding.

## Frags
```Lua
player:Frags()
```

Returns the amount of frags a player has.

Return: `number`

## Freeze
```Lua
player:Freeze(frozen)
```

Freeze the player. Frozen players cannot move, look around, or attack. Key bindings are still called.

`frozen: bool`

## GetAimVector
```Lua
player:GetAimVector()
```

Returns the direction that the player is aiming.

Return: `vector`

## GetClassID
```Lua
player:GetClassID()
```

Returns the player's class id.

Return: `number`

## GetDuckLoseSpeed
```Lua
player:GetDuckLoseSpeed()
```

Get if player should have a slower speed when crouching.

Return: `true` or `false`

## GetEntityInUse
```Lua
player:GetEntityInUse()
```

Returns the entity the player is currently using, like func_tank mounted turrets or +use prop pickups.

Return: `entity`

## GetEyeTraceSimple
```Lua
player:GetEyeTraceSimple()
```

Returns world coordinate of what the player is looking at, with a angles.

Return: `vector, angle`

## GetJumpPower
```Lua
player:GetJumpPower()
```

Returns the jump power of the player.

Return: `number`

## GetMaxSpeed2
```Lua
player:GetMaxSpeed2()
```

A real version, returns the player's maximum movement speed.

Return: `number`

## GetModel
```Lua
player:GetModel()
```

Gets the model of given entity.

Return: `string`

## GetObserverMode
```Lua
player:GetObserverMode()
```

Returns the the observer mode of the player.

Return: `number`

## GetObserverTarget
```Lua
player:GetObserverTarget()
```

Returns the entity the player is currently observing.

Return: `player`

## GetShootPos
```Lua
player:GetShootPos()
```

Returns the position of a player's view.

Return: `vector`

## GetResourcePointer
```Lua
player:GetResourcePointer()
```

Get the player statistics (scoreboard) pointer.

Return: `number`

## GetStamina
```Lua
player:GetStamina()
```

Returns the the stamina of the player.

Return: `number`

## GetStepSize
```Lua
player:GetStepSize()
```

Returns the maximum height player can step onto.

Return: `number`

## GetUserCmd
```Lua
player:GetUserCmd()
```

Get the total keys the player is current pressing.

Return: `number`

## GetUserFlags
```Lua
player:GetUserFlags()
```

Returns all cso2 user flags of given entity.

Return: `number`

## GetVehicle
```Lua
player:GetVehicle()
```

Gets the vehicle the player is driving.

Return: `entity` or `nil`

## GetViewOffset
```Lua
player:GetViewOffset()
```

Returns the view offset of the player which equals the difference between the players actual position and their view.

Return: `number`

## GetViewPunchAngles
```Lua
player:GetViewPunchAngles()
```

Returns players screen punch effect angle.

Return: `angle`

## GetWalkSpeedScale
```Lua
player:GetWalkSpeedScale()
```

Returns the player's normal walking speed multiplier.

Return: `number`

## GetWeapons
```Lua
player:GetWeapons()
```

Returns a table of the player's weapons.

Return: `table`

## Give
```Lua
player:Give(weapon)
```

Gives the player a weapon. `weapon` can be `number` or `string`.

`weapon: number or string`. Example: `160` or `weapon_awmgaussplus`

## GodDisable
```Lua
player:GodDisable()
```

Disables god mode on the player.

## GodEnable
```Lua
player:GodEnable()
```

Enables god mode on the player.

## HasGodMode
```Lua
player:HasGodMode()
```

Returns whether the player has god mode or not.

Return: `true` or `false`

## InVehicle
```Lua
player:InVehicle()
```

Returns if the player is in a vehicle.

Return: `true` or `false`

## IsAdmin
```Lua
player:IsAdmin()
```

**NOT FINISHED**: _This part of code is not finished yet, using this most likely won't help you_.

Returns whether the player is an admin or not. By default the listenserver host are always admin.

Return: `true` or `false`

## IsFrozen
```Lua
player:IsFrozen()
```

Returns whether the players movement is currently frozen.

Return: `true` or `false`

## IsListenServerHost
```Lua
player:IsListenServerHost()
```

Returns if a player is the host of the current session.

**BUG**: This will return `false` before the host player actually spawnin.

Return: `true` or `false`

## IsUserFlagSet
```Lua
player:IsUserFlagSet(userflag)
```

Checks if given cso2 user flag(s) is set or not.

Return: `true` or `false`

`userflag: number`

## KeyDown
```Lua
player:KeyDown(key)
```

Returns whether player is pressing this key.

Return: `true` or `false`

`key: number`

## Kick
```Lua
player:Kick()
```

Kicks the player from the server.

## Kill
```Lua
player:Kill()
```

Kills a player.

## Name
```Lua
player:Name()
```

Returns the players name. This is same as `player:Nick()`.

Return: `string`

## Nick
```Lua
player:Nick()
```

Returns the player's nickname. This is same as `player:Name()`.

Return: `string`

## Ping
```Lua
player:Ping()
```

Returns the player's ping to server.

Return: `number`
