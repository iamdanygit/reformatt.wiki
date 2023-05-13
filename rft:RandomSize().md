# Documentation: **rft:RandomSize()**
Generates and sizes an instance to a random size determined by two minumum and maximum values

## Syntax:
```lua
rft_cmds:RandomSize(instance: BasePart, min: Vector3, max: Vector3, tween: boolean, seconds: number, delayTime: number, easingStyle: Enum.EasingStyle, easingDirection: Enum.EasingDirection)
```
|Argument|Desciption|
|--------|-------|
|[`instance`](https://create.roblox.com/docs/reference/engine/classes/BasePart)|BasePart that is going to be resized|
|[`min`](https://create.roblox.com/docs/reference/engine/datatypes/Vector3)|Minumum Vector3 size range|
|[`max`](https://create.roblox.com/docs/reference/engine/datatypes/Vector3)|Maximum Vector3 size range|
|[`tween`](https://create.roblox.com/docs/scripting/luau/booleans)|Boolean whether or not to be tweened|
|[seconds](https://create.roblox.com/docs/scripting/luau/numbers)|Time in seconds the tween lasts for|
|[delayTime](https://create.roblox.com/docs/scripting/luau/numbers)|Time in seconds to delay before tweening|
|[easingStyle](https://create.roblox.com/docs/reference/engine/enums/EasingStyle)|EasingStyle to tween|
|[easingDirection](https://create.roblox.com/docs/reference/engine/enums/EasingDirection)|EasingDirection to tween|

## Usage:
```lua
rft_cmds:RandomSize(pathToBasePart, Vector3.new(x, y, z), Vector3.new(x, y, z), boolean, number, number, Enum.EasingStyle, Enum.EasingDirection)
```

## Code Samples:
```lua
local module = require(game.ServerScriptService.Reformatt)
local instance = game.Workspace.Part

module:RandomSize(instance, Vector3.new(2, 2, 2), Vector3.new(4, 4, 4), true, 2, 0, Enum.EasingStyle.Linear, Enum.EasingDirection.InOut)
```
```lua
local module = require(game.ServerScriptService.Reformatt)
local instance = game.Workspace.Part

module:RandomPos(instance, Vector3.new(2, 2, 2), Vector3.new(4, 4, 4), false)
```