# Documentation: **rft:TouchEvent()**

## Syntax:
```lua
module:TouchEvent(instance: BasePart, callback: (instance: Instance, otherPart: Instance, hasHumanoid: boolean, humanoid: Humanoid, isPlayer: boolean, player: Player) -> ())
```

## Usage:
```lua
module:TouchEvent(pathToInstance, function(instance, otherPart, hasHumanoid, humanoid, isPlayer, player)
    -- Run this when instance is touched
end
```

## Code Samples:
```lua
local module = require(game.ServerScriptService.Reformatt)
local instance = game.Workspace.Part

module:TouchEvent(instance, function(instance, otherPart, hasHumanoid, humanoid, isPlayer, player)
    if hasHumanoid and isPlayer then
        humanoid.Health = 0
        player:Kick("You died!")
    end
end
```

