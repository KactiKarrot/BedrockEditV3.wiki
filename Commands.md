
# Commands
[General Commands](#general-commands)

[Navigation Commands](#navigation-commands)

[Selection Commands](#selection-commands)

[Clipboard Commands](#clipboard-commands)

[Direct World Manipulation Commands](#direct-world-manipulation-commands)

[Shape Generation Commands](#shape-generation-commands)

## General Commands
### Help
 Displays help for BedrockEdit commands (Can also be run as `./?`)
```
./help <page: int>
./help [commandName: Command]
```
| Argument | Usage |
|--|--|
| page | Page of help to show |
| commandName | Specific command to show help for |

### Version
Prints the running version of BedrockEdit (Can also be run as `./ver`)
```
./version
```

### Welcome
Toggles the welcome message shown to all players on join
```
./welcome
```

### Wand
Sets or gives the wand item. The wand is used for setting positions. Use 'default' as the itemName to reset to the default wooden axe. If the itemName isn't given, the player running the command is a copy of the current wand item.
```
./wand [itemName: Item]
```
| Argument | Usage |
|--|--|
| itemName | Item to set as wand |

### Toggle Edit Wand
Toggles whether use of the edit wand it enabled. Useful to turn off when done editing for a while. Default state is on. (Can also be run as `./togglewand`)
```
./toggleeditwand
```

### Toggle Outline
Toggles the particle outline shown around selections. Default state is off. (Can also be run as `./toggleparticles`)
```
./toggleoutline
```

### Undo
Undoes the last BedrockEdit command from history.
```
./undo [times: int] [player: Player]
```
| Argument | Usage |
|--|--|
| times| Number of commands to undo (defaults to 1) (NOT DONE) |
| player | Player to undo commands for (defaults to self) (NOT DONE) |

### Redo
Redoes the last BedrockEdit command from history.
```
./redo [times: int] [player: Player]
```
| Argument | Usage |
|--|--|
| times| Number of commands to undo (defaults to 1) (NOT DONE) |
| player | Player to redo commands for (defaults to self) (NOT DONE) |

### Clear History
Clears command history.
```
./clearhistory [player: Player]
```
| Argument | Usage |
|--|--|
| player | Player to clear history for (defaults to self) (NOT DONE) |

## Navigation Commands (NOT DONE)
### Unstuck
Escape from being stuck in a block
```
./unstuck
```

### Ascend
Go up a floor. (Can also be run as `./asc`)
```
./ascend [levels]
```
| Argument | Usage |
|--|--|
| levels | Number of levels to ascend (defaults to 1) |

### Descend
Go down a floor. (Can also be run as `./desc`)
```
./descend[levels]
```
| Argument | Usage |
|--|--|
| levels | Number of levels to descend(defaults to 1) |

## Selection Commands
### Pos1
Sets Position 1. When run with no arguments its sets to the player's current position  (Can also be run as `./p1`)
```
./pos1 facing [-lp]
./pos1 position <pos: x y z>
```
| Argument | Usage |
|--|--|
| facing | Get position of block player is looking at |
| -l | Include liquids |
| -p | Include passables (such as vines) |
| position| Get position of given coordinates |
| pos | Position to set Position 1 to (supports ~ notation) |

### Pos2
Sets Position 2. When run with no arguments its sets to the player's current position  (Can also be run as `./p2`)
```
./pos2 facing [-lp]
./pos2 position <pos: x y z>
```
| Argument | Usage |
|--|--|
| facing | Get position of block player is looking at |
| -l | Include liquids in the position selection (normally passes through) |
| -p | Include passables (such as vines) in the position selection (normally passes through) |
| position| Get position of given coordinates |
| pos | Position to set Position 2 to (supports ~ notation) |

### Shift
Shifts the selection
```
./shift [distance: int] [direction: me|facing|forward|right|backward|left|north|east|south|west|up|down]
```
| Argument | Usage |
|--|--|
| distance| Amount of blocks to shift selection (defaults to 1) |
| direction | Direction to shift (defaults to me/facing/forward) |

### Shrink
Shrinks the selection
```
./shrink [amount: int] [direction: me|facing|forward|right|backward|left|north|east|south|west|up|down] [oppositeAmount: int]
```
| Argument | Usage |
|--|--|
| amount| Amount of blocks to shrink selection (defaults to 1) |
| direction | Direction to shrink in. If shrinking North, the South side will move in 1 block (defaults to me/facing/forward) |
| oppositeAmount | Amount to shrink from the opposite direction (defaults to 0) |

### Expand
Expands the selection
```
./expand [amount: int] [direction: me|facing|forward|right|backward|left|north|east|south|west|up|down] [oppositeAmount: int]
```
| Argument | Usage |
|--|--|
| amount| Amount of blocks to expand selection (defaults to 1) |
| direction | Direction to expand in. If expanding North, the South side will move out 1 block (defaults to me/facing/forward) |
| oppositeAmount | Amount to expand from the opposite direction (defaults to 0) |

### Inset
Shrinks the selection in all directions
```
./shrink [amount: int]
```
| Argument | Usage |
|--|--|
| amount | Amount of blocks to inset selection (defaults to 1) |

### Outset
Expands the selection in all directions
```
./outset [amount: int]
```
| Argument | Usage |
|--|--|
| amount | Amount of blocks to outset selection (defaults to 1) |

### Deselect
Deselects selection (Can also be run as `./desel`)
```
./deselect
```

## Clipboard Commands
### Copy
Copies the selected area to the player's clipboard (Can also be run as `./cp`)
```
./copy
```

### Cut
Cuts the selected area to the player's clipboard
```
./cut [leaveBlock: Block]
```
| Argument | Usage |
|--|--|
| leaveBlock | Block to leave in place of selection (defaults to air) |

### Paste
Pastes the clipboard
```
./paste [-ap]
```
| Argument | Usage |
|--|--|
| -a | Don't paste air |
| -p | Paste starting with lowest coordinate at Position 1 instead of relative to player |

### Rotate
Rotates the clipboard
```
./rotate <rotationAngle: angle>
```
| Argument | Usage |
|--|--|
| rotationAngle | Angle to rotate (must be 90, 180, or 270) |

### Mirror
Mirrors the clipboard (Can also be run as `./flip`)
```
./mirror <mirrorAxis: x| z>
```
| Argument | Usage |
|--|--|
| mirrorAxis | Axis to mirror over |

## Direct World Manipulation Commands
### Set
Sets the selected region to the given or held block. If no block is given, this sets the block in the player's hand. If the player isn't holding a block, it sets air.
```
./set [tileName: Block]
```
| Argument | Usage |
|--|--|
| tileName | Block to set |

### Remove
Removes the selected region by setting it to air (Can also be run as `./rm`)
```
./remove
```

### Move
Moves the selected region (Can also be run as `./mv`)
```
./move [distance: int] [direction: me|facing|forward|right|backward|left|north|east|south|west|up|down] [-a]
```
| Argument | Usage |
|--|--|
| distance| Amount of blocks to move (defaults to 1) |
| direction | Direction to move (defaults to me/facing/forward) |
| -a | Doesn't move air blocks |

### Stack
Stacks the selected region
```
./stack [amount: int] [direction: me|facing|forward|right|backward|left|north|east|south|west|up|down] [offset: int] [-a]
```
| Argument | Usage |
|--|--|
| amount | Number of times to copy selected region (defaults to 1) |
| direction | Direction to stack (defaults to me/facing/forward) |
| offset | Amount of blocks between each copy (defaults to 0) |
| -a | Doesn't stack air blocks |

## Shape Generation Commands
### Cube
Generates a rectangular prism or cube between Position 1 and Position 2. (Can also be run as `./box`)
```
./cube [mode: hollow | filled] [tileName: Block]
```
| Argument | Usage |
|--|--|
| mode | Whether the cube is hollow or filled in (defaults to filled) |
| tileName | Block to build cube out of |

### Walls
Generates four walls between Position 1 and Position 2,
```
./walls [tileName: Block]
```
| Argument | Usage |
|--|--|
| tileName | Block to build walls out of |

### Cylinder
Generates a cylinder or circle between Position 1 and Position 2, (Can also be run as `./cyl`)
```
./cylinder [direction: ud | ns | ew] [mode: thick | thin | filled] [fillFaces: boolean] [tileName: Block]
```
| Argument | Usage |
|--|--|
| direction | Direction the faces of the cylinder will face (defaults to ud) |
| mode | Whether the cylinder has thick or thin edges, or is filled in (defaults to filled) |
| fillFaces | Whether faces should be filled in |
| tileName | Block to build cylinder out of |

### Ellipsoid
Generates an ellipsoid or sphere between Position 1 and Position 2, (Can also be run as `./sphere`)
```
./ellipsoid [mode: thick | thin | filled] [tileName: Block]
```
| Argument | Usage |
|--|--|
| mode | Whether the ellipsoid has thick or thin edges, or is filled in (defaults to filled) |
| tileName | Block to build ellipsoid out of |

### Dome
Generates a dome between Position 1 and Position 2.
```
./dome [mode: thick | thin | filled] [fillFaces: boolean] [tileName: Block]
```
| Argument | Usage |
|--|--|
| mode | Whether the dome has thick or thin edges, or is filled in (defaults to filled) |
| fillFaces | Whether faces should be filled in |
| tileName | Block to build ellipsoid out of |

### Pyramid
Generates a pyramid between Position 1 and Position 2. (Can also be run as `./pyr`)
```
./pyramid [mode: hollow | filled] [fillFaces: boolean] [tileName: Block]
```
| Argument | Usage |
|--|--|
| mode | Whether the pyramid should be hollow or filled in (defaults to filled) |
| fillFaces | Whether faces should be filled in |
| tileName | Block to build pyramid out of |

### Cone
Generates a cone between Position 1 and Position 2.
```
./cone [mode: hollow | filled] [fillFaces: boolean] [tileName: Block]
```
| Argument | Usage |
|--|--|
| mode | Whether the cone should be hollow or filled in (defaults to filled) |
| fillFaces | Whether faces should be filled in |
| tileName | Block to build cone out of |