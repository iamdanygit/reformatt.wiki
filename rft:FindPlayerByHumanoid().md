# Documentation: **rft:FindPlayerByHumanoid()**
Returns the Player by passing along the Player's Humanoid

## Syntax:
```lua
rft_cmds:FindPlayerByHumanoid(humanoid: Humanoid)
```
|Argument|Desciption|
|--------|-------|
|[`humanoid`](https://create.roblox.com/docs/reference/engine/classes/Humanoid)|Player's Humanoid object|

## Usage:
```lua
local player = rft_cmds:FindPlayerByHumanoid(pathToHumanoid)
```

## Code Samples:
```lua
local module = require(game.ServerScriptService.Reformatt)
local humanoid = game.Workspace.Dummy.Humanoid
local player = module:FindPlayerByHumanoid(humanoid)

if player then
    print(player.Name .. " is a player") -- The Humanoid corresponds to a Player
else
    print("Humanoid is NOT a player") -- The Humanoid doesn't correspond to a Player
end
```