# Documentation: **rft:Tween()**
Tweens any BasePart or any object that is compatible

## Syntax:
```lua
rft_cmds:Tween(instance: Instance, seconds: number, delayTime: number, easingStyle: Enum.EasingStyle, easingDirection: Enum.EasingDirection, propertyTable: table, repeatCount: number, reverses: boolean)
```
|Argument|Desciption|
|--------|-------|
|[instance](https://create.roblox.com/docs/reference/engine/classes/Instance)|Instance that is going to be tweened|

## Usage:
```lua
rft_cmds:Tween(pathToInstance, number, number, Enum.EasingStyle, Enum.EasingDirection, {}, number, boolean)
```

## Code Samples:
```lua
local module = require(game.ServerScriptService.Reformatt)
local instance = game.Workspace.Part

module:Tween(instance, 2, 0, Enum.EasingStyle.Linear, Enum.EasingDirection.InOut, { Position = Vector3.new(0, 30, 0) }, 0, false)
```