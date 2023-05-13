# Documentation: **rft:KillBrick()**
Turns any brick into a killbrick that kills players upon touching it

## Syntax:
```lua
rft_cmds:KillBrick(instance: BasePart)
```
|Argument|Desciption|
|--------|-------|
|[`instance`](https://create.roblox.com/docs/reference/engine/classes/BasePart)|BasePart that is going to be turned into a killbrick|

## Usage:
```lua
rft_cmds:KillBrick(pathToBasePart)
```

## Code Samples:
```lua
local module = require(game.ServerScriptService.Reformatt)
local instance = game.Workspace.Part

module:KillBrick(instance)
```