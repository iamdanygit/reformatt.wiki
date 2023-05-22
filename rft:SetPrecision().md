# Documentation: **rft:SetPrecision()**
Changes the float point position of a number in order to shorten long numbers

## Syntax:
```lua
rft_cmds:SetPrecision(number: number, precision: number)
```
|Argument|Desciption|
|--------|-------|
|[`number`](https://create.roblox.com/docs/scripting/luau/numbers)|The number that will get shortened|
|[`precision`](https://create.roblox.com/docs/scripting/luau/numbers)|The required number of decimals|

## Usage:
```lua
rft_cmds:SetPrecision(number, precision)
```

## Code Samples:
```lua
local module = require(game.ServerScriptService.Reformatt)
local number = 25/7
local precision = 4

print(module:SetPrecision(number, precision)) -- Outputs: "3.5714"
```