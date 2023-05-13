# Documentation: **rft:RandomColor()**
Generates and colors an instance to a random color determined by two minumum and maximum values

## Syntax:
```lua
rft_cmds:RandomColor(instance: BasePart, min: Color3, max: Color3)
```
|Argument|Desciption|
|--------|-------|
|[`instance`](https://create.roblox.com/docs/reference/engine/classes/BasePart)|BasePart that is going to be painted|
|[`min`](https://create.roblox.com/docs/reference/engine/datatypes/Color3)|Minumum Color3 color range|
|[`max`](https://create.roblox.com/docs/reference/engine/datatypes/Color3)|Maximum Color3 color range|

## Usage:
```lua
rft_cmds:RandomColor(pathToBasePart, Color3.new(R, G, B), Color3.new(R, G, B))
```

## Code Samples:
```lua
local module = require(game.ServerScriptService.Reformatt)
local instance = game.Workspace.Part

module:RandomColor(instance, Color3.new(0, 0, 0), Color3.new(255, 255, 255))
```