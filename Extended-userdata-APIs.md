# Introduction

Extended APIs are not in the global `dounai_lib` variable, they are directly extended and are ready-to-use.

For example, you can directly use them without refer to `dounai_lib`:
```Lua
-- This will get the entity at index 2 (normally is the listenserver host)
local player = Entity(2)
-- Make this player have blink effect for 5 seconds, the effect color is set to green, and blink 2 times in a second.
player:Blink(Color(0, 255, 0), 5, 2)
```

The `player:Blink()` is the simplified version of following code in original:
```Lua
local player = GetPlayerByIndex(2)
player:SetBlinkColor(0, 1, 0)
player:SetBlink(2)

EventManager:RegisterTimer("PlayerBlink", 5, player:GetUserID(), false)

function PlayerBlink(userid)
    local player = GetPlayerByUserId(userid)
    if player then
        player:SetBlink(0)
    end
end
```

# Table of contents

Most of extended APIs are needed to use another page to properly format.
1. [CBaseCombatWeapon](https://github.com/dounai2333/dounai_lib/wiki/Extended:-CBaseCombatWeapon)
2. [CBaseEntity](https://github.com/dounai2333/dounai_lib/wiki/Extended:-CBaseEntity)
3. [CCSPlayer](https://github.com/dounai2333/dounai_lib/wiki/Extended:-CCSPlayer)
4. [Others](https://github.com/dounai2333/dounai_lib/wiki/Extended:-Others)
5. [QAngle](https://github.com/dounai2333/dounai_lib/wiki/Extended:-QAngle)
6. [Vector](https://github.com/dounai2333/dounai_lib/wiki/Extended:-Vector)
