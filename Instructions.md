# Instructions

An instruction execute a command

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
Store a value that can be used by other scripts.

`store <value>`

    store _myvar     // variable
    store 50         // direct value
    store Equal(5,4) // direct function

## CallRoutine
Call the specific routine.

`CallRoutine("Name")`

## Script.Run
Runs a specific script with or without arguments. The script must be defined in the same programmable block.

`Script.Run("Name",arg=<value>)`

    Script.Run("ThisScript",arg="Hello World !")

## Script.EditArg
Modify the value of the argument 'arg' of a script.

`Script.EditArg("Name",<value>)`

## Script.EditRun
Modify the run option of a script.

`Script.EditRun("Name",<option>)` Start | Stop | Once

## AddText

Add custom text on screen.

`AddText("text",pos=0.5:0.5,scale=1.0,font="White",align=center,color=255:255:255)`

    AddText("My text")
    AddText("My text",pos=0.5:0.1,scale=1.5,font="Monospace",color=0:120:0)

## AddIcon

Add texture on screen.

`AddIcon("name",pos=0.5:0.5,size=0.5:0.5,orient=0,align=center,color=255:255:255,preserveratio=false)`

`orient` Set orientation in degre 

`preserveratio=false` preserve texture ratio for large screen

    AddIcon("SquareSimple",size=0.8:0.8)
    AddIcon("IconEnergy",size=64:64,color=0:100:200,preserveratio=true)

## AddFrame
Add a frame with a thickness of 1 pixel

`AddFrame(pos=0.5:0.5,size=0.5:0.5,align=center,color=255:255:255,background=true)`

`background=true` Partially transparent background, based on the defined color

    AddFrame(color=0:120:0)

## AddBar
Add progress bar on screen. If size X is greater than size Y, the progress bar is horizontal (Otherwise vertical)

`AddBar(pos=0.5:0.5,size=0.5:0.05,<ratio>,align=center,color=255:255:255,backcol:0:5:10,bordercol=0:0:0:0)`

`<ratio>` Current position of the progreess bar (between 0 to 1)

`backcol` Add colored background

`bordercol` Add colored border

    AddBar(0.8)
    AddBar(size=0.05:0.5,0.8,bordercol=0:100:200)

## AddGradBar
Add progress bar on screen, with a color gradien.

`AddBar(pos=0.5:0.5,size=0.5:0.05,<ratio>,align=center,tiles=50,space=0,col1=255:255:255,col2=255:255:255,col3=255:255:255,backcol:0:5:10,bordercol=0:0:0:0)`

`tiles=50` Number of segments

`space=0` Space between each segment (in pixel)

    AddGradBar(1.0,col1=255:0:0,col2=80:80:0,col3=0:255:0,bordercol=0:100:2000)
    AddGradBar(1.0,tiles=10,space=2,col1=255:0:0,col2=80:80:0,col3=0:255:0,bordercol=0:100:2000)

## AddGraph

Add graphic on screen.

`AddGraph pos=X;Y size=X;Y align=c|l|r histogram=bool space=num values=num[] col1=R;G;B;A bordercol=R;G;B;A`

`pos=X;Y` Position on screen, in pixel or ratio between 0 to 1 (default: pos=0.5;0.5)

`size=X;Y` Bar size, in pixel or ratio between 0 to 1 (default: size=0.5;0.5)

`align` Bar alignment left|right|center or l|r|c (default: align=center)

`histogram=bool` If true, the graphic is a histogram, Otherwise line (default: false)

`space=num` White space (in pixel) between histogram (default: 0)

`values=num[]` array of values between 0 to 1. Ex: 0.1;0.2;0.4;0.1;0.8;0.6;0.9;0.7;0.1

`col1` Primary color in R;G;B;\A (\Alpha is optionnal, 255 by default. default: col1=255;255;255;255)

`bordercol` Add colored border (default: bordercol=0;0;0;0)  

```
var _values=0.1;0.2;0.4;0.1;0.8;0.6;0.9;0.7;0.1
AddGraph pos=0.5;0.5 size=0.7;0.5 values=_values col1=0;100;220 bordercol=0;100;220
AddGraph pos=0.5;0.5 size=0.7;0.5 histogram=true space=4 values=_values col1=0;100;220 bordercol=0;100;220
```
