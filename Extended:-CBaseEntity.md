# Introduction

How to get this userdata:
```Lua
Entity()
GetEntityByIndex()
FindEntityByName()
CreateEntity()
CreateEntityNoSpawn()
```

## tostring
```Lua
tostring(entity)
```

Format entity to a proper string "entity [{index}][{classname}]".

When formating "worldspawn" entity, string "entity" will be replaced with "Worldspawn".

## Activate
```Lua
entity:Activate()
```

Activate the entity. In internal, this call `Activate()` of the entity.

## AddFlags
```Lua
entity:AddFlags(flag)
```

Adds flags to the entity.

`flag: number`

## AddSolidFlags
```Lua
entity:AddSolidFlags(solidflag)
```

Adds solid flag(s) to the entity.

`solidflag: number`

## AddSpawnFlags
```Lua
entity:AddSpawnFlags(spawnflag)
```

Adds onto the current spawnflags of an entity.

`spawnflag: number`

## CanTakeDamage
```Lua
entity:CanTakeDamage()
```

Check if current entity can take damage.

Return: `true` or `false`

## EntIndex
```Lua
entity:EntIndex()
```

Same with `entity:entindex()`. Return the index of entity.

Return: `number`

## EyeAngles
```Lua
entity:EyeAngles()
```

Returns the direction a player, npc or ragdoll is looking as a world-oriented angle.

Return: `angle`

## EyePos
```Lua
entity:EyePos()
```

Returns the position of an Player/NPC's view.

Return: `vector`

## Fire
```Lua
entity:Fire(input, value, delay, activator)
```

Fires an entity's input, conforming to the map IO event queue system.

`input: string`

`value: string or nil`

`delay: number`

`activator: player`

## GetAngles
```Lua
entity:GetAngles()
```

Gets the angles of given entity.

Return: `angle`

## GetClassname
```Lua
entity:GetClassname()
```

Returns the classname of a entity.

Return: `string`

## GetCollisionBounds
```Lua
entity:GetCollisionBounds()
```

Returns an entity's collision bounding box.

Return: `vector, vector`

## GetCollisionGroup
```Lua
entity:GetCollisionGroup()
```

Returns the entity's collision group.

Return: `number`

## GetEffects
```Lua
entity:GetEffects()
```

Returns a bit flag of all engine effect flags of the entity.

Return: `number`

## GetGravity
```Lua
entity:GetGravity()
```

Gets the gravity multiplier of the entity.

Return: `number`

## GetGroundEntity
```Lua
entity:GetGroundEntity()
```

Returns the object the entity is standing on.

Return: `entity` or `nil`

## GetKeyValue
```Lua
entity:GetKeyValue(key, isstring)
```

Gets the Hammer key value on an entity.

**BUG**: If `isstring` is set to `true`, but the value isn't a string, game will crash.

Return: `string`

`key: string`. Example: `origin`

`isstring: bool`

## GetLocalAngularVelocity
```Lua
entity:GetLocalAngularVelocity()
```

Returns the non-VPhysics angular velocity of the entity relative to its parent entity.

Return: `angle`

## GetModel
```Lua
entity:GetModel()
```

Gets the model of given entity.

Return: `string`

## GetModelBounds
```Lua
entity:GetModelBounds()
```

Returns the entity's model bounds, not scaled by `entity:SetModelScale()`.

Return: `vector, vector`

## GetModelScale
```Lua
entity:GetModelScale()
```

Gets the selected entity's model scale.

Return: `number`

## GetName
```Lua
entity:GetName()
```

Returns the map/hammer targetname of this entity.

Return: `string`

## GetOwner
```Lua
entity:GetOwner()
```

Returns the owner entity of this entity.

Return: `entity` or `nil`

## GetParent
```Lua
entity:GetParent()
```

Returns the parent entity of this entity.

Return: `entity` or `nil`

## GetPhysicsObject
```Lua
entity:GetPhysicsObject()
```

**NOT FINISHED**: _This part of code is not finished yet, using this most likely won't help you_.

Returns the entity's physics object, if the entity has physics.

Return: `number`

## GetPointer
```Lua
entity:GetPointer()
```

Return the entity pointer address.

Return: `number`

## GetPos
```Lua
entity:GetPos()
```

Gets the position of given entity in the world.

Return: `vector`

## GetRenderMode
```Lua
entity:GetRenderMode()
```

Returns the render mode of the entity.

Return: `number`

## GetSolid
```Lua
entity:GetSolid()
```

Returns solid type of an entity.

Return: `number`

## GetSolidFlags
```Lua
entity:GetSolidFlags()
```

Returns solid flag(s) of an entity.

Return: `number`

## GetSpawnFlags
```Lua
entity:GetSpawnFlags()
```

Returns the bitwise spawn flags used by the entity.

Return: `number`

## GetVelocity
```Lua
entity:GetVelocity()
```

Returns the entity's velocity.

Return: `vector`

## HasSpawnFlags
```Lua
entity:HasSpawnFlags(spawnflag)
```

Returns whether this entity has the specified spawnflags bits set.

Return: `true` or `false`

`spawnflag: number`

## Health
```Lua
entity:Health()
```

Returns the health of the entity.

Return: `number`

## Ignite
```Lua
entity:Ignite(length)
```

Sets the entity on fire.

`length: number`

## IsEffectActive
```Lua
entity:IsEffectActive(effectflag)
```

Returns whether an entity has engine effect applied or not.

Return: `true` or `false`

`effectflag: number`

## IsFlagSet
```Lua
entity:IsFlagSet(flag)
```

Checks if given flag(s) is set or not.

Return: `true` or `false`

`flag: number`

## IsOnFire
```Lua
entity:IsOnFire()
```

Returns whether the entity is on fire.

Return: `true` or `false`

## IsOnGround
```Lua
entity:IsOnGround()
```

Returns whether the entity is on ground or not.

Return: `true` or `false`

## IsValid
```Lua
entity:IsValid()
```

Returns whether the entity is a valid entity or not.

An entity is valid if:
1. It is not a nil.
2. It is not the worldspawn entity.

Return: `true` or `false`

## IsWeapon
```Lua
entity:IsWeapon()
```

Checks if the entity is a weapon or not.

Return: `true` or `false`

## IsWorld
```Lua
entity:IsWorld()
```

Returns if this entity is the map entity `Entity[0] worldspawn`.

Return: `true` or `false`

## OnGround
```Lua
entity:OnGround()
```

Returns true if the entity is on the ground, and false if it isn't.

Return: `true` or `false`

## ReadNetvar
```Lua
entity:ReadNetvar(type, address, ispointer)
```

Read the networked variable of entity. `ispointer` is only for string variables.

Return: `any`

`type: string`. Example: `int`, `float` or `vector`

`address: number`. Example: `0xF4`

`ispointer: bool`

## RemoveFlags
```Lua
entity:RemoveFlags(flag)
```

Removes specified flag(s) from the entity.

`flag: number`

## RemoveSolidFlags
```Lua
entity:RemoveSolidFlags(solidflag)
```

Removes solid flag(s) from the entity.

`solidflag: number`

## RemoveSpawnFlags
```Lua
entity:RemoveSpawnFlags(spawnflag)
```

Removes a spawnflag from the current spawnflags of an entity.

`spawnflag: number`

## SetAbsVelocity
```Lua
entity:SetAbsVelocity(velocity)
```

Sets the entity's velocity.

`velocity: vector`

## SetAngles
```Lua
entity:SetAngles(angle)
```

Sets the angles of the entity.

`angle: angle`

## SetCollisionBounds
```Lua
entity:SetCollisionBounds(mins, maxs, nofire)
```

Sets the collision bounds for the entity.

If `nofire` is `true`, it will not fire the event and doesn't make game update variables.

`mins: vector`

`maxs: vector`

`nofire: bool`

## SetCollisionGroup
```Lua
entity:SetCollisionGroup(group)
```

Sets the entity's collision group.

`group: number`

## SetGravity
```Lua
entity:SetGravity(gravity)
```

Sets the gravity multiplier of the entity.

`gravity: number`

## SetKeyValue
```Lua
entity:SetKeyValue(key, value)
```

Sets Hammer key values on an entity.

`key: string`

`value: string`

## SetLocalAngularVelocity
```Lua
entity:SetLocalAngularVelocity(angvel)
```

Sets the entity's angular velocity (rotation speed).

`angvel: angle`

## SetName
```Lua
entity:SetName(targetname)
```

Sets the mapping name (targetname) of the entity.

`targetname: string`

## SetParent
```Lua
entity:SetParent(parent)
```

Sets the parent of this entity, making it move with its parent. This will make the child entity non solid, nothing can interact with them, including traces.

`parent: entity`

## SetPos
```Lua
entity:SetPos(pos)
```

Moves the entity to the specified position.

`pos: vector`

## SetRenderMode
```Lua
entity:SetRenderMode(rendermode)
```

Sets the render mode of the entity.

`rendermode: number`

## SetSolid
```Lua
entity:SetSolid(solid)
```

Sets the solidity of an entity.

`solid: number`

## SetSolidFlags
```Lua
entity:SetSolidFlags(solidflag)
```

Sets solid flag(s) for the entity. This overrides any other flags the entity might have had. Use `entity:AddSolidFlags()` for adding flags.

`solidflag: number`

## SetSpawnFlags
```Lua
entity:SetSpawnFlags(spawnflag)
```

Sets the spawnflags to set of an entity. This overrides any other flags the entity might have had. Use `entity:AddSpawnFlags()` for adding flags.

`spawnflag: number`

## SetTakeDamage
```Lua
entity:SetTakeDamage(takedamage)
```

Sets the entity's take damage flag.

`takedamage: number`

## SetTeam
```Lua
entity:SetTeam(team)
```

Sets the entity or player to the chosen team.

`team: number`

## SetVelocity
```Lua
entity:SetVelocity(velocity)
```

Sets the entity's velocity.

`velocity: vector`

## Spawn
```Lua
entity:Spawn()
```

Initializes the entity and starts its networking. If called on a player, it will respawn them.

## TakeDamage
```Lua
entity:TakeDamage(damage)
```

Applies the specified amount of damage to the entity.

`damage: number`

## Team
```Lua
entity:Team()
```

Returns the entity or player's team ID.

## WaterLevel
```Lua
entity:WaterLevel()
```

Returns an integer that represents how deep in water the entity is.

0: The entity isn't in water.

1: Slightly submerged (at least to the feet).

2: The majority of the entity is submerged (at least to the waist).

3: Completely submerged.

Return: `number`

## WriteNetvar
```Lua
entity:WriteNetvar(type, address, value, ispointer)
```

Write the networked variable of entity to given value. `ispointer` is only for string variables.

`type: string`. Example: `int`, `float` or `vector`

`address: number`. Example: `0xF4`

`value: any`

`ispointer: bool`
