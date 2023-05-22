# Documentation: **rft:Countdown()**
Initiates a countdown for a specific time

## Syntax:
```lua
rft_cmds:Countdown(seconds: number, callback: (remaining: number, isOver: boolean) -> ()?)
```
|Argument|Desciption|
|--------|-------|
|[seconds](https://create.roblox.com/docs/scripting/luau/numbers)|Seconds that the countdown lasts for|
|[callback](https://create.roblox.com/docs/scripting/luau/functions#callbacks) |Optional, function that executes as a response to each tick|

|Callback arguments:|
|-------------------|
|[remaining](https://create.roblox.com/docs/scripting/luau/numbers): How much time is left before the countdown ends|
|[isOver](https://create.roblox.com/docs/scripting/luau/booleans): Checks if the countdown has ended|

## Usage:
```lua
rft_cmds:Countdown(seconds, fuction(remaining, isOver)
	-- This code will run every tick (1 tick = 1 second)
end)
```

## Code Samples:
```lua
local module = require(game.ServerScriptService.Reformatt)
local seconds = 10

module:Countdown(seconds, fuction(remaining, isOver)
	print(remaing .. " seconds left")
	if isOver then
		print("Countdown has ended!")
	end
end)
```
```lua
local module = require(game.ServerScriptService.Reformatt)
local seconds = 10

module:Countdown(seconds, fuction(remaining, isOver)
	print(remaing .. " seconds left")
end)

print("Countdown has ended!")
```
```lua
local module = require(game.ServerScriptService.Reformatt)
local cooldown = 10
local debounce = false

if not debounce then
	debounce = true

	-- Do something
	module:Countdown(cooldown)

	debounce = false
end
```