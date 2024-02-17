**Note.** This documentation is still in progress, as there are currently no official release for Pico. Things may change in the future.

## Introduction

**Pico** is a ClassiCube plugin written in C that provides essential building commands for *singleplayer mode*. The most important additions includes:

+ Undoing
+ Copy/pasting
+ Repeating commands
+ Brushes
+ All basic drawing commands: /Fill, /Outline, /Tree, etc.
+ Many convenient commands: /Ascend, /ReachDistance, /Mark, etc.

The plugin does *not*, however, provide any features that would require storing persistent metadata about your maps (portals, message blocks, bots, etc.) or anything that would involve scripting (killer blocks or animated blocks, for example). It only lets you build faster and in a more convenient way. Moreover, it is not intended for use in multiplayer.

## Getting started

The easiest way to get started is to just do `/Help <command>` for each command provided by the plugin, but it's worth knowing how each help message is organized. Here's an example of what you get when doing `/Help circle`:

```
/Circle <radius> <axis> [mode] @ +
Draws a circle.
+ radius: positive non-zero integer.
+ axis: X, Y or Z.
+ mode: solid (default) or hollow.
```

The *first line* is the command *usage*. The following “convention” was used:

+ Parameters in angle brackets are *required*
+ Parameters in square brackets are *optional*
+ The `@` at-sign is a placeholder for an *optional* block or brush
+ The trailing `+` indicate that appending a `+`-sign will repeat the command (in the same way as `/Static` does on MCGalaxy)

The *second line* is a description of what the command does, and the remaining lines will explain what's expected for each parameter. Here are some valid examples for `/Circle` (more details will be given about brushes later):

+ `/Circle 20 Y` will draw a solid circle in the XZ-plane using the block you are currently holding
+ `/Circle 10 Z hollow @Checkered Black White` will draw a hollow circle in the XY-plane, alternating between black and white
+ `/Circle 10 Y +` will repeat drawing a solid circle in the XZ-plane