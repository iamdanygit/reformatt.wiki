# Documentation: **rft:Ragdoll()**
Turns any character into a ragdoll, also has a reverse function called "UnRagdoll" that has the same syntax

## Syntax:
```lua
rft_cmds::Ragdoll(humanoid: Humanoid)
```
|Argument|Desciption|
|--------|-------|
|[humanoid](https://create.roblox.com/docs/reference/engine/classes/Humanoid)|The character's humanoid that is going to be turned into a ragdoll|

## Usage:
```lua
rft_cmds:Ragdoll(pathToHumanoid)
```

## Code Samples:
```lua
local module = require(game.ServerScriptService.Reformatt)
local humanoid = game.Workspace.Dummy.Humanoid

module:Ragdoll(humanoid)
```
```lua
local module = require(game.ServerScriptService.Reformatt)
local humanoid = game.Workspace.Dummy.Humanoid

module:UnRagdoll(humanoid)
```