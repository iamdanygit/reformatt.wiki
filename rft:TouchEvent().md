# Documentation: **rft:TouchEvent()**
Replaces basePart.Touched:Connect(function(otherPart) for a never version called "TouchEvent"

## Syntax:
```lua
module:TouchEvent(instance: BasePart, callback: (instance: Instance, otherPart: Instance, hasHumanoid: boolean, humanoid: Humanoid, isPlayer: boolean, player: Player) -> ()?)
```
|Argument|Desciption|
|--------|-------|
|[instance](https://create.roblox.com/docs/reference/engine/classes/BasePart)|BasePart waiting to be touched|
|[callback](https://create.roblox.com/docs/scripting/luau/functions#callbacks) |Optional, function that executes as a response to touching|

|Callback arguments:|
|-------------------|
|[instance](https://create.roblox.com/docs/reference/engine/classes/Instance): BasePart getting touched|
|[otherPart](https://create.roblox.com/docs/reference/engine/classes/Instance): BasePart touching instance|
|[hasHumanoid](https://create.roblox.com/docs/scripting/luau/booleans): Checks if the otherPart has a Humanoid|
|[humanoid](https://create.roblox.com/docs/reference/engine/classes/Humanoid): If found, this refers to the otherPart's Humanoid|
|[isPlayer](https://create.roblox.com/docs/scripting/luau/booleans): Checks if the otherPart is a Player|
|[player](https://create.roblox.com/docs/reference/engine/classes/Player): If is a Player, this refers to the otherPart's Player object|

## Usage:
```lua
module:TouchEvent(pathToInstance, function(instance, otherPart, hasHumanoid, humanoid, isPlayer, player)
    -- This code will execute whenever pathToInstance is touched
end
```
```lua
function touched(instance, otherPart, hasHumanoid, humanoid, isPlayer, player)
    -- This code will execute whenever pathToInstance is touched
end

module:TouchEvent(pathToInstance, touched)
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
```lua
local module = require(game.ServerScriptService.Reformatt)
local instance = game.Workspace.Part

function touched(instance, otherPart, hasHumanoid, humanoid, isPlayer, player)
    if hasHumanoid and isPlayer then
        print(player.Name .. " has touched " .. instance.Name) -- Output: "PlayerName has touched Part"
    end
end

module:TouchEvent(instance, touched)
```