# Grid
Get infos about grids and blocks

<details>
<summary>Show</summary>

### GetName
Get the name of the current grid

`Grid.GetName()`

```
var MyVar=Grid.Name()
```

### GetId
Get the Id of the current grid

`Grid.GetId()`

```
var MyVar=Grid.Id()
```

### GetConnectedGrid
Get list of connected grid

`Grid.GetConnectedGrid(return=name|id:link=logic|physic|mechanic|electric)`

`return=name|id` return names or the ids of found grids (default: id)

`link=logic|physic|mechanic|electric` Filter grids by connection link (default: logic)

`logic` include connector, piston/rotor

`physic` include landing gear, connector, piston/rotor

`mechanic` include piston/rotor

`electric` include connector, piston/rotor

```
Grid.GetConnectedGrid() // return list of grid id with logical link
```

### GetBlocks
Get block list

`Grid.GetBlocks(string:result=name|id:type=string:subgrid=bool)`

`string` tag name

`return=name|id` return names or the ids of found blocks (default: id)

`type=string` Filter blocks by TypeId. (default: TerminalBlock) 

You can found all TypeId at [MDK-SE](https://github.com/malware-dev/MDK-SE/wiki/Type-Definition-Listing#blocks)

ex: MyObjectBuilder_**TerminalBlock** (remove "MyObjectBuilder_")

`subgrid=bool` include/exclude subgrid. (default: false) 

```
Grid.GetBlocks("":type="BatteryBlock") // return the list of ids of all battery block on the same grid
Grid.GetBlocks("Light":result=name:subgrid=true) // returns the list of names of all blocks whose name contains "Light", and include subgrid
```

### GetBlockGroup
Get block list in group

`Grid.GetBlockGroup(string:result=name|id)`

`string` tag name

`return=name|id` return names or the ids of found blocks (default: id)

```
Grid.GetBlockGroup("g.Batteries") // return the list of ids of all blocks in the group called "g.Batteries"
```
</details>