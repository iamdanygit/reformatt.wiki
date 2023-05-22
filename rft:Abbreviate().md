# Documentation: **rft:Abbreviate()**
Turns any number into a shorter number by using suffixes

## Syntax:
```lua
rft_cmds:Abbreviate(number: number, abbreviations: {}?)
```
|Argument|Desciption|
|--------|-------|
|[`number`](https://create.roblox.com/docs/scripting/luau/numbers)|The number that is going to be shortened|
|[`abbreviations`](https://create.roblox.com/docs/scripting/luau/tables)|Optional, the suffixes that the number can go through|

## Usage:
```lua
rft_cmds:KillBrick(number, table?)
```

## Code Samples:
```lua
local module = require(game.ServerScriptService.Reformatt)
local number = 19924

module:Abbreviate(number) -- Outputs: "19K"
```
```lua
local module = require(game.ServerScriptService.Reformatt)
local number = 19924
local abbreviations = {"A", "B", "C", "D", "E", "F", "G", "H", "I", "J", "K"}

module:Abbreviate(number, abbreviations) -- Outputs: "19A"
```