# Introduction

These are small group of functions piece together and be a useful library.

For example, you need a timer that will execute something after 3 seconds, but running `EventManager:RegisterTimer()` and creating special function is annoying.

You can now do this instead:
```Lua
local message = "I'm the message that will show after 3 seconds!"

dounai_lib.timer.Simple(3, function()
    print(message) -- Output: "I'm the message that will show after 3 seconds!"
end)
```

Or, you need every entities in the game, however the original `GetEntityList()` is awful.

You can now do this instead:
```Lua
-- Contain every single valid entity current in the game, including worldspawn, players, networked-entities and server-side only non-networked entities.
local entities = dounai_lib.ents.GetAll()

-- Print all entities to console. using `ipairs` will gain better performance and are more secure.
for k, v in ipairs(entities) do
    print(v)
end
printf("Current game has %d entities!", #entities)
```

# Table of contents

Libraries are needed to use another page to properly format.

1. [cfg](https://github.com/dounai2333/dounai_lib/wiki/New-library:-cfg)
2. [csv](https://github.com/dounai2333/dounai_lib/wiki/New-library:-csv)
3. [ents](https://github.com/dounai2333/dounai_lib/wiki/New-library:-ents)
4. [player](https://github.com/dounai2333/dounai_lib/wiki/New-library:-player)
5. [timer](https://github.com/dounai2333/dounai_lib/wiki/New-library:-timer)

# Util

## SecondToTime
```Lua
dounai_lib.util.SecondToTime(sec)
```

Formats second to a clock time that matches on the scoreboard (900 -> 15:00).

Return: `string`

`sec: number`
