# Documentation: **rft:Notify()**
Sends the specified player a notification that pops up in the right corner of the screen.
**This is a <img src="https://img.shields.io/badge/-plus-6600ff" width="20" /> only feature!**

## Syntax:
```lua
rft_cmds:Notify(player: Player, title: string, text: string)
```

## Usage:
```lua
rft_cmds:Notify(pathToPlayer, string, string)
```

## Code Samples:
```lua
local module = require(game.ServerScriptService.Reformatt)
local player = game.Players.Player1

module:Notification(player, "Hello, world!", "This is just some sample text. Sample texts are usually used to preview your designs with text.")
```