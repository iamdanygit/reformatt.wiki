# Documentation: **rft:Find()**

## Syntax:
```lua
module:Find(instance: Instance, target: string)
```

## Usage:
```lua
module:Find(pathToInstace, "targetName")
```

## Code Samples:
```lua
local module = require(game.ServerScriptService.Reformatt)
local instance = game.Workspace.Part

if module:Find(instance, "ParticleEmitter") then
    instance.ParticleEmitter.Enabled = true
else
    warn("ParticleEmitter does not exist!")
end
```

