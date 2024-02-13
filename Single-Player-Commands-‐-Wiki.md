**Note.** This documentation is still in progress, as there are currently no official release for SPC. Things may change in the future.

## Introduction

*Single Player Commands* is a ClassiCube plugin written in C that provides essential building commands for *singleplayer mode*. The most important additions includes:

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
+ axis&f: X, Y or Z.
+ mode&f: solid (default) or hollow.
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

## Undoing

**TL;DR.** Use `/Undo` to undo, `/Redo` to redo. Don't enable physics.

There are 6 *undo*-related commands:

+ `/Undo`
+ `/Redo`
+ `/Later <duration>`
+ `/Earlier <duration>`
+ `/UndoList`
+ `/Checkout <operation>`

### Limitations

1. It is not possible to undo physics. It's highly recommended not to turn block physics on (the plugin will disable them automatically when loading), as it may cause strange behaviour when undoing.
2. You cannot undo the default `/Cuboid` command (included with ClassiCube). It is recommended to use `/Z`, instead.
3. The block database is cleared when you quit the game and when you change map (like most programs, actually, but unlike MCGalaxy which has persistent undo storage).

### Undo

When you do any draw operation such as `/Fill`, `/Tree`, etc. it will be recorded in the block database, which has [the structure of a tree](https://en.wikipedia.org/wiki/Tree_(data_structure)). For example, after loading a new world and running `/Z`, the block database will look like:

```mermaid
graph TD;
    root["# (0)"]-->cuboid1["Z (1)"]
    style cuboid1 color:aqua
```

Where `#` is the name of the root. The number between parenthesis is the operation identifier (it will auto increment). If you do `/Undo`, the Z will be undone, and your position in the tree will be updated accordingly.

```mermaid
graph TD;
    root["# (0)"]-->cuboid1["Z (1)"]
    style root color:aqua
```

If you do another operation, ie. place a block, it will create another operation from the current node, etc.

```mermaid
graph TD;
    root["# (0)"]-->cuboid1["Z (1)"]
    root-->place2["Place (2)"]
    place2-->fill3["Fill (3)"]
    style fill3 color:aqua
```

The `/Undo` command always perform the same movement in the tree: it ascends. Undoing from the last position will bring you back to `Place`.

```mermaid
graph TD;
    root["# (0)"]-->cuboid1["Z (1)"]
    root-->place2["Place (2)"]
    place2-->fill3["Fill (3)"]
    style place2 color:aqua
```

### Redo

The `/Redo` command will revert the last movement in the block database structure. When used after `/Undo`, it descends back. In addition, it can also be used to revert `/Later <duration>`, `/Earlier <duration>`, and `/Checkout <operation>`.

### Later/earlier

These commands allow you to travel through time, relatively to where you stand in the undo tree. For example, let's say this is the block database:

```mermaid
graph TD;
    root["# (9:01 AM)"]-->cuboid1["Z (9:19 AM)"]
    root-->place2["Place (10:00 AM)"]
    place2-->fill3["Fill (10:23 AM)"]
    place2-->tree4["Tree (10:43 AM)"]
    tree4-->fill5["Fill (11:05 AM)"]
    style place2 color:aqua
```

If you do `/Earlier 1min`, it will sets the map to its state 1 minute before you placed that block, checking out the operation `Z (9:19 AM)`.

```mermaid
graph TD;
    root["# (9:01 AM)"]-->cuboid1["Z (9:19 AM)"]
    root-->place2["Place (10:00 AM)"]
    place2-->fill3["Fill (10:23 AM)"]
    place2-->tree4["Tree (10:43 AM)"]
    tree4-->fill5["Fill (11:05 AM)"]
    style cuboid1 color:aqua
```

Now, if you do `/Later 2h`, it navigates 2 hours after you did that `Z`, which is `9:19 AM + 2 hours = 11:19 AM`, resolving to `Fill (11:05 AM)`.

```mermaid
graph TD;
    root["# (9:01 AM)"]-->cuboid1["Z (9:19 AM)"]
    root-->place2["Place (10:00 AM)"]
    place2-->fill3["Fill (10:23 AM)"]
    place2-->tree4["Tree (10:43 AM)"]
    tree4-->fill5["Fill (11:05 AM)"]
    style fill5 color:aqua
```

If you accidentally `/Later` or `/Earlier` to an operation and want to come back where you were, just do `/Redo`.

### Checkout

The `/Checkout <operation>` command will checkout an operation from its identifier. For example, `/Checkout 0` will checkout the root.

```mermaid
graph TD;
    root["# (0)"]-->cuboid1["Z (1)"]
    root-->place2["Place (2)"]
    place2-->fill3["Fill (3)"]
    place2-->tree4["Tree (4)"]
    tree4-->fill5["Fill (5)"]
    style root color:aqua
```

### UndoList

The `/UndoList` command does not perform any movement in the block database. It will just print the terminal operations (in red below).

```mermaid
graph TD;
    root["# (0)"]-->cuboid1["Z (1)"]
    root-->place2["Place (2)"]
    place2-->fill3["Fill (3)"]
    place2-->tree4["Tree (4)"]
    tree4-->fill5["Fill (5)"]
    style root color:aqua
    style fill5 color:red
    style fill3 color:red
    style cuboid1 color:red
```