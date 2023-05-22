# Documentation: **rft:Overhead()**
Inserts an overhead tag above the specified Player's Humanoid

## Syntax:
```lua
rft_cmds:Overhead(humanoid: Humanoid, rankLabel: string, nameLabel: boolean?, showName: boolean?, keepOnRespawn: boolean?, textColor: Color3?)
```

|Argument|Desciption|
|--------|-------|
|[humanoid](https://create.roblox.com/docs/reference/engine/classes/Humanoid)|Player's Humanoid that is going to receive this overhead tag|
|[rankLabel](https://create.roblox.com/docs/scripting/luau/strings)|The text that is going to be displayed in the top label|
|[nameLabel](https://create.roblox.com/docs/scripting/luau/booleans)|Whether or not the name label / bottom label will be visible|
|[showName](https://create.roblox.com/docs/scripting/luau/booleans)|Whether or not should the Player's name (default Roblox name) be visible|
|[keepOnRespawn](https://create.roblox.com/docs/scripting/luau/booleans)|Whether or not the Player should keep the tag upon respawning|
|[textColor](https://create.roblox.com/docs/reference/engine/datatypes/Color3)|The color of the text displayed in the overhead tag (Color3)|

## Usage:
```lua
rft_cmds:Overhead(pathToHumanoid, text, boolean?, boolean?, boolean?, Color3?)
```

## Code Samples:
```lua
local module = require(game.ServerScriptService.Reformatt)
local humanoid = game.Workspace.Dummy.Humanoid

module:Overhead(humanoid, "Player", true, false, false)
```