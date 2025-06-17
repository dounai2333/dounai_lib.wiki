# Introduction

CSO2 is not a perfect game, it come with issues and bugs, some of them are harmless, and some of them are fatal.

So, this page is for the known issues / bugs that I discovered and fixed, I wish this page will help you if you need the fixes.

## Server-side issues

**99% OF KNOWN SERVER-SIDE ISSUES HAS ALREADY BEEN FIXED BY dounai_lib, EXECUTE THIS CODE BELOW:**

```Lua
dounai_lib.c.BaseGameFixes()
```

[See Wiki](https://github.com/dounai2333/dounai_lib/wiki/New-functions:-C#basegamefixes), this page will not list the same content.

## Client-side issues

Due to dounai_lib is a server-side lib, so client-side fixes is not possible. Ask the server admins for fixes!

1. "snd_mute_losefocus" command take no effect.
2. Game refuse to render new particles while the current amount is still normal.

### Custom map only issues:

1. Game doesn't properly precache the sounds in **`ambient_generic`** entities, resulting player cannot hear the sound in first time when playing.
2. Player settings "Music Volume" doesn't affect entity **`ambient_generic`** with flag "Play everywhere", the sound will always play in maximum volume.
3. **`game_text`** entity is not working.
4. When a map has too many small corner (usually it's a dark place), and player settings "Lighting" is "Ultra", their game will crash at loading screen.