# Documentation: **rft:GenerateMap()**
Creates a voxel map with custom length, width and heigth, this also has a twin function called "GenerateTerrain", that uses the same syntax, except it creates smooth terrain instead of a voxel map.
**This is a <img src="https://img.shields.io/badge/-plus-6600ff" width="20" /> only feature!**

## Syntax:
```lua
rft_cmds:GenerateMap(width: number, height: number, length: number, position: CFrame)
```

## Usage:
```lua
rft_cmds:GenerateMap(number, number, number, CFrame)
```

## Code Samples:
```lua
local module = require(game.ServerScriptService.Reformatt)

module:GenerateMap(50, 50, 50, CFrame.new(Vector3.new(0, 60, 0)))
```