# Documentation: **rft:TouchEvent()**
Replaces instance:FindFirstChild(target) for a newer version called "Find"

## Syntax:
```lua
module:Find(instance: Instance, target: string)
```
|Argument|Desciption|
|--------|-------|
|[`instance`](https://create.roblox.com/docs/reference/engine/classes/Instance)|Parent to scan for target|
|[`target`](https://create.roblox.com/docs/scripting/luau/strings)|Target's name to find|

## Usage:
```lua
module:Find(pathToInstace, "targetName")
```

## Code Samples:
```lua
local module = require(game.ServerScriptService.Reformatt)
local instance = game.Workspace.Part

if module:Find(instance, "ParticleEmitter") then
    instance.ParticleEmitter.Enabled = true -- "ParticleEmitter" is a child of instance
else
    warn("ParticleEmitter does not exist!") -- "ParticleEmitter" is NOT a child of instance
end
```