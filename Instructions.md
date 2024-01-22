# Instructions

## StartDebug
Shows detailed informations about script execution and code error. The screen must be different from the one containing the script.

`StartDebug("Tag",index=0)`

## StopDebug
Stop debugging the script. You can define an analysis range.

`StopDebug()`

Ex:

    EVS:"Script":Once:0
    //
    // code
    // 
    StartDebug("lcd_debug")
    //
    // code (with detailed infos)
    // 
    StopDebug()
    //
    // code
    // 

## console
Show text on debug screen

`console string`

    console "My Text" // direct string
    console _myvar    // variable
    console Add(5,1)  // direct function

## ShowGrid
Display a grid on the screen to make it easier to create visuals. The values ​​displayed can be defined in pixels or ratio (between 0 and 1)

`ShowGrid(pixel=false)`

## stop
Stop script execution

    stop

## if
Execute an instruction if the condition is true.

`if <bool> then <instruction>`

    if Greater(5,2) then console "true"

## for
Repeat instruction.

`for variable=startindex to endindex do <instruction>`

    for index=1 to 10 do console index    // 1 2 3 4 5 6 7 8 9 10
    for index=-1 to 10 do console index   // -1 0 1 2 3 4 5 6 7 8 9 10

## jump
jump to specific label.

`jump label:`

    jump next:
    console "ignored"
    next:
    console "executed"

## storage
Store a value that can be recovered during the next game session

`store <value>`

    store _myvar     // variable
    store 50         // direct value
    store Equal(5,4) // direct function

## call
Call the specific routine.

`call "Name"`

## Script.Run
Runs a specific script with or without arguments.

`Script.Run("Name",arg=<value>,igc=false)`

`igc=false` If true, indicates that the command must be sent to all programmable blocks connected with antenna

    Script.Run("ThisScript",arg="Hello World !")

## Script.EditArg
Modify the value of the argument 'arg' of a script.

`Script.EditArg("Name",<value>,igc=false)`

`igc=false` If true, indicates that the command must be sent to all programmable blocks connected with antenna

## Script.EditOption
Modify the run option of a script.

`Script.EditOption("Name",<option>,igc=false)` Start | Stop | Once

`igc=false` If true, indicates that the command must be sent to all programmable blocks connected with antenna

## AddText

Add custom text on screen.

`AddText("text",pos=0.5:0.5,scale=1.0,font="White",align=center,color=255:255:255)`

    AddText("My text")
    AddText("My text",pos=0.5:0.1,scale=1.5,font="Monospace",color=0:120:0)

## AddIcon

Add texture on screen.

`AddIcon("name",pos=0.5:0.5,size=0.5:0.5,orient=0,align=center,height=center,color=255:255:255,preserveratio=false)`

`align` Width position "left | right | center"

`height` height position "up | down | center"

`orient` Set orientation in degre 

`preserveratio=false` preserve texture ratio for large screen

    AddIcon("SquareSimple",size=0.8:0.8)
    AddIcon("IconEnergy",size=64:64,color=0:100:200,preserveratio=true)

## AddFrame
Add a frame with a thickness of 1 pixel

`AddFrame(pos=0.5:0.5,size=0.5:0.5,align=center,height=center,color=255:255:255,background=true)`

`align` Width position "left | right | center"

`height` height position "up | down | center"

`background=true` Partially transparent background, based on the defined color

    AddFrame(color=0:120:0)

## AddBar
Add progress bar on screen. If size X is greater than size Y, the progress bar is horizontal (Otherwise vertical)

`AddBar(pos=0.5:0.5,size=0.5:0.05,<ratio>,align=center,height=center,color=255:255:255,backcol:0:5:10,bordercol=0:0:0:0)`

`align` Width position "left | right | center"

`height` height position "up | down | center"

`<ratio>` Current position of the progreess bar (between 0 to 1)

`backcol` Add colored background

`bordercol` Add colored border

    AddBar(0.8)
    AddBar(size=0.05:0.5,0.8,bordercol=0:100:200)

## AddGradBar
Add progress bar on screen, with a color gradien.

`AddBar(pos=0.5:0.5,size=0.5:0.05,<ratio>,align=center,height=center,tiles=50,space=0,col1=255:255:255,col2=255:255:255,col3=255:255:255,backcol:0:5:10,bordercol=0:0:0:0)`

`align` Width position "left | right | center"

`height` height position "up | down | center"

`tiles=50` Number of segments

`space=0` Space between each segment (in pixel)

    AddGradBar(1.0,col1=255:0:0,col2=80:80:0,col3=0:255:0,bordercol=0:100:2000)
    AddGradBar(1.0,tiles=10,space=2,col1=255:0:0,col2=80:80:0,col3=0:255:0,bordercol=0:100:2000)

## AddGraph

Add graphic on screen.

`AddGraph(pos=0.5:0.5,size=0.5:0.5,ArrayRatio,align=center,height=center,space=0,color=255:255:255,bordercol=0:100:200)`

`align` Width position "left | right | center"

`height` height position "up | down | center"

`ArrayRatio` The number of points determines the thickness and period of the graph

    var _values=0.1;0.2;0.4;0.1;0.8;0.6;0.9;0.7;0.1
    AddGraph(pos=0.5:0.5,size=0.7:0.5,_values,color=0:50:100,bordercol=0:100:200)

## Screen.Write
Write text on screen, the content of the screen is "Text and image". The defined screen must be different than the one containing the script.

`Screen.Write(blocks="",index=0,"Custom Text",newline=true,subgrid=false)`

`newline=true` Adds a newline character to the end of the text

    Screen.Write(blocks="ThisScreen","Hello world !")

## Screen.Clear
Clear text on screen

`Screen.Clear(blocks="",index=0)`

    Screen.Clear(blocks="ThisScreen")

## Screen.AddImage
Add custom image on the screen

`Screen.AddImage(blocks="",index=0,"ImageName",subgrid=false)`

    Screen.AddImage(blocks="ThisScreen",index=0,"NoEntry")

## Screen.RemoveImage
Remove an image from the screen

`Screen.RemoveImage(blocks="",index=0,"ImageName",subgrid=false)`

    Screen.RemoveImage(blocks="ThisScreen",index=0,"NoEntry")

## Block.ApplyAction
Apply action on block. [List of Available Properties and Actions](https://github.com/malware-dev/MDK-SE/wiki/List-Of-Terminal-Properties-and-Actions)

`Block.ApplyAction(blocks="","ActionName",subgrid=false)`

    Block.ApplyAction(blocks="Battery","Recharge")

## Block.SetProperty
Edit a block property. [List of Available Properties and Actions](https://github.com/malware-dev/MDK-SE/wiki/List-Of-Terminal-Properties-and-Actions)

`Block.SetProperty(blocks="","PropertyName",<value>,subgrid=false)`

    Block.SetProperty(blocks="MyDoor","Open",true)

## Block.IniSet

Edit a key in custom data of a block. The text must have a recognized format in this form:

    [section]
    key=value

`Block.IniSet("block","section","key",<value>,subgrid=false)`

`section` If the section does not exist, it will be created

There is a function to retrieve the value of a key: [Block.IniGet](https://github.com/Norax64/AVS-Advanced-Visual-Script/wiki/Ingame#block.iniget)

## Inventory.transfertItem
Transfer items from one or more source containers to a target container. [Type Definition Listing](https://github.com/malware-dev/MDK-SE/wiki/Type-Definition-Listing#components)

`Inventory.TransfertItem(source="","destination",type="",subtype="",amount=0,ignore="",subgrid=false)`

`type=""` TypeId (without 'MyObjectBuilder_') 

`subtype=""` SubTypeId

`ignore=""` Ignore tag: Filter blocks that do not contain the ignore tag

    // transfert all iron ingot from "MyCargoA" to "MyCargoB"
    Inventory.TransfertItem(source="MyCargoA","MyCargoB",type="Ingot",subtype="Iron")
    
    // transfert all components from all cargo to a cargo with "[Component]" in the name
    Inventory.TransfertItem("[Component]",type="Component")

## ProgramBlock.Run
Execute programmable block. You cannot perform this action on the same block that executes this script

`ProgramBlock.Run(blocks="",arg="",subgrid=false)`

    ProgramBlock.Run(blocks="AnotherPB",arg="Hello World !")
