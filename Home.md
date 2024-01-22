# [EVS] Easy Visual Script

This script allows you to easily create custom scripts, with a simplified language.

You can apply actions on blocks, read and modify block properties.

You can easily create visuals on screens, add text, icons, progress bar, etc.

The code is simple to write if you use notepad+ with syntax highlighting and snippets (see this section).

![](https://github.com/Norax64/AVS-Advanced-Visual-Script/blob/main/Resources/Notepad%2BEx1.png)

## Before start

1. I am French and do not have an excellent knowledge of the English language. I use Google translate most of the time. So, in advance, please forgive me for writing this guide if it is sometimes not always very clear.

2. I am not an experienced programmer in the C# language. This project was difficult for me to do. It is therefore possible that certain bugs appear.
I will try to resolve them as best I can.

## Script anatomy

The script starts with the following line: `EVS:"Script_Name":RunOption:RefreshRate`

Your code must be placed in the 'public text' of a screen, not in the 'custom data', you can define only one script per screen

You can defined the name, run option, and personnalized refresh rate (only for RunOption = Start).

The script is composed of variables, instructions, functions and block data collector.

You can comment your code with "//"

It is possible to create "routines" and call a routine at any time.

An important instruction allows you to debug your script during the execution in order to understand the sequential flow of the code and display the details of a possible error. Debugging should be set on another screen with this instruction: `StartDebug("BlockScreen",index=0)`

It is recommended to always use debugging until your script is completely finished

## Script options

When you load the base script into the programmable block, some options can be modified for your personal use (at the start of the script).

`TAG` default '[EVS]' Tag to apply to the name of the blocks containing your scripts

`MaxShipSpeedSmall` If you use a mod that change the default max ship speed (small grid).

`MaxShipSpeedLarge` If you use a mod that change the default max ship speed (large grid).

`Items` Here you can change the name of the items to translate them into your language, you can also change the default icon (For example if you install a mode like ColorFullIcon). you can add modded item at the end of the list.

     Typeid, Subtypeid, display name, custom icon

`new Item("Ore", "Cobalt", "Cobalt Ore", "")` (Remove "MyObjectBuilder_" in Typeid)


## Run option

`Start` Continuous execution based on execution frequency (RefreshRate in second)

`Stop` The script will not be executed. You can force the execution of a specific script with an instruction or directly from the programmable block

`Once` The script will be executed only one time when pb script or world is reloaded

    EVS:"FirstScript":Once
    EVS:"FirstScript":Start:1 // runned every 1 second

## Variables

You can create, modify and use variables in your script to simplify writing

Variable have a scope : simple 'var' and pesistant 'pers'.

"var" are reset each time the script is executed.

"pers" keep the last assigned value and are reset if the script or world is reloaded. 

A variable must be declared before being used, like this: 

    var _myvar1       // create variable with empty value (or empty string : var _myvar = "")
    var _myvar2 = 50  // create variable with value equal 50
    pers _myvar3 = 0  // create persistant with value equal 0

***

There are 5 types of variables : string, number, id, structure and array

`string` Ex: "My string" : Represent text enclosed in quotation marks

`num` Ex: 50 or 10.2 or 0.589785 etc. Just numbers 

`id` Ex: 152546857452156985 : Represent the unique identification of a block. Got with this instruction [Block.GetList](https://github.com/Norax64/AVS-Advanced-Visual-Script/wiki/BlockData#blockgetlist)

***

A variable can contain several values and form an array, with the separator ";". You can call each value with `variable[index]`

You can also assign a new value to one of the elements of the array `var[1]=50`

    EVS:"Test":Once
    SetDebug("lcd_debug",index=0)
    var _myvar=10;20;30
    console _myvar       // 10 20 30
    console _myvar[1]    // 10
    console _myvar[3]    // 30
    _myvar[1]=50
    console _myvar[1]    // 50

***

A variable can have distinct components and form a structure, with the separator ":". You can access and modify the values of each component. You can call each component with `var.index`

    EVS:"Test":Once
    SetDebug("lcd_debug",index=0)
    // create structure
    var _myStruct="Paul":38
    console _myStruct.1   // Paul
    console _myStruct.2   // 38
    // edit component
    _myStruct.2=41
    console _myStruct.2   // 41

For example, a color is defined by a structure of 4 or 3 'num' components (num between 0 and 255) R:G:B:A (Alpha is optionnal and can be omitted)

    var _color = 0:255:0:255
    var _color2 = 0:255:0

***

Structures can be defined as an array with the ';' separator.

    EVS:"Test":Once
    SetDebug("lcd_debug",index=0)
    var _myStruct="Paul":38;"Julien":12
    console _myStruct[1.1]  // Paul
    console _myStruct[2.1]  // Julien
    console _myStruct[2.2]  // 12

***

The "*" character allows you to search for all components base on an index in an array

    EVS:"Test":Once
    SetDebug("lcd_debug",index=0)
    var _myStruct="Paul":38;"Julien":12
    if Any(_myStruct[*.2],==,12) console "True"

***

You can use "&" to concatenate values.

    EVS:"Test":Start:1
    SetDebug("lcd_debug",index=0)
    var _myvar = 10
    pers _mypers = 0
    
    _myvar = Add(_myvar,1)
    _mypers = Add(_mypers,1)
    console "var: " & _myvar     // result on debug screen : var: 11
    console "pers: " & _mypers   // result on debug screen : pers: 1    pers: 2    pers: 3    ...

In this example, each time the script is executed, "_myvar" is cleared/declared and incremented by 1, and will always display the value "11". "_mypers" will increment by 1 each time.

***

You can directly apply an operation when editing a variable. With '+=' '-=' '*=' '/='

    EVS:"Test":Once
    var _myvar = 0
    _myvar += 5 // 5
    _myvar *= 2 // 10
    _myvar -= 3 // 7

## Predefined variables

There are predefined variables that you can use without declaring them

Sprites : Get an array of all images available for [AddIcon](https://github.com/Norax64/AVS-Advanced-Visual-Script/wiki/Instructions#addicon) and [Screen.AddImage](https://github.com/Norax64/AVS-Advanced-Visual-Script/wiki/Instructions#screenaddimage) (include modded texture)

PixelX : the ratio value of 1 pixel (ex: Large screen 1024*512 pixel: 1 / 1024 = 0.0009765625)

PixelY : the ratio value of 1 pixel (ex: Large screen 1024*512 pixel: 1 / 512 = 0.001953125)

ColWhiteTxt=100:100:100

ColGreen=0:255:0

ColGreenTxt=0:100:0

ColRed=255:0:0

ColRedTxt=100:0:0

ColYellow=80:80:0

ColYellowTxt=70:70:0

ColBlueFrame=0:50:100

ColBlueBack=0:5:10

## Parameters and separator

Each function and instruction contains parameters separated by the character ",". Certain parameters are mandatory and must appear, others are optional and can be omitted. Optional parameters contain a default value if omitted.

Ex: `Block.ApplyAction(blocks="","action",subgrid=false)` or just `Block.ApplyAction("action")`

In this instruction, two parameters are optional `blocks=""` and `subgrid=false` with their default value if omitted. But `"action"` is mandatory.

The position of parameters does not matter, you can write `Block.ApplyAction(subgrid=false,blocks="","action")`

On the other hand, regarding the mandatory parameters, the order is important because they have a search index. 

Ex: `Block.SetProperty(blocks="","property",<value>,subgrid=false)`

We cannot write `Block.SetProperty(blocks="",<value>,"property",subgrid=false)` because "property" have index 0 and "value" index 1.

***

Generally speaking, you will find most of the time the same parameters regarding the block search:

`blocks=""` Represents part of the name of one or more blocks. If string is empty ("") or parameter is omitted, the script searches for all blocks in the grid (if subgrid=false). But remember: "Battery 1" "Battery 11" -> If blocks="Battery 1" : The result returns these two blocks.

`subgrid=false` if false, only blocks on the same grid, otherwise, include all connected grids.

`format=true` if true, convert number to a string with formated value. (5000 -> 5.00 K)

Ex: 

    var _myvar = Battery.Stored() // 3.00 MW:3.00 MW:1:100%                 (1:Current 2:Max 3:Ratio 4:Percent)
    var _myvar = Battery.Stored(format=false) // 3000000:3000000:1:100      (in W not MW)

***

In most cases you cannot combine functions/instruction because they use the same separator ",".

Ex: `var _myvar = Add(5,Sub(4,2))` Not working because "," is used by Add and Sub.

Ex: `var _myvar = Add(5,Round(5.5))` Works because Round(5.5) doesn't use ","

But in some cases it is possible. Here is a list of possible combinations:

    if <function> then <instruction>
    for i=<function> to <function> do <instruction>
    console <function>
    var _myvar = <function>
    var _myvar = <function> & <function> & <function>
    storage <function>
    Op(<function> + <function> * <function>)

***

A useful feature is the built-in conditional structure, You can test a value and apply a true or false result directly inside a function or an instruction with this format: bool ? True : False

Ex:

    var _myvar = Equal(5,6) // False
    AddText(_myvar ? "It's true" : "It's false",pos=0.5:0.5,size=1.0)

In this example, the text that appears on the screen is "It's false"

An interesting function is Op() because it does not contain a separator and can therefore be used with more flexibility inside an instruction or a function.

Example with a script that animates text on the screen:

    EVS:"Anim":Start:0.1
    pers _i = 0
    AddText("Text",pos=Op(0.02 * _i):0.1)
    _i = Equal(_i,50) ? 0 : _i + 1

## Script Argument

Each script has an unique argument called 'arg'. This argument can be defined from an instruction or directly from the programmable block

ex: Create first script

    EVS:"MyFirstScript":Stop
    AddText(arg)

And the second script (on other screen)

    EVS:"MySecondScript":Once
    Script.Run("MyFirstScript",arg="Hello world !")
    
Here, the first script is stopped and the second script run the first script with the argument "Hello World !"

You can run the first script directly from the programmable block. Use this argument example in the terminal block: -run "FirstScript" "Hello World !"

## Routines

You can create routines in the code and call a routine whenever you want. Routines are interresisting if you have to repeat a piece of code several times.

    EVS:"Test":Once
    SetDebug("lcd_debug",index=0) // show degub info on a screen called 'lcd_debug' with the index 0
    call "MyRout_1"
    
    ROUT:"MyRout_1"
    console "call MyRout_1"
    call "MyRout_2"
    
    ROUT:"MyRout_2"
    console "call MyRout_2"

Another more complex example:

    EVS:"Test":Once
    SetDebug("lcd_debug",index=0)
    for i=1 to 5 do call "MyRout_1"
    
    ROUT:"MyRout_1"
    for j=1 to 5 do call "MyRout_2"
    
    ROUT:"MyRout_2"
    console "i=" & i & " : j=" & j

## Storage

Each script has unique data that can contain a value that will be saved after leaving the game and retrieved the next time the game is launched. Called "storage". You can manipulate this data like a classic variable

`storage value`

    EVS:"MyScript":Once
    if Equal(storage,"") then storage = 0  // Set storage value to 0 for the first use
    AddText("storage: " & storage)         // Show storage value
    storage = Add(storage,1)               // Increment storage value
    // Now reload your game

## Getting started

Create your first script with this code:

    EVS:"Test":Once
    // ====================
    // My first script
    // ====================
    var _txt="Hello World !"
    
    // add a border
    AddFrame(pos=0.5:0.5,size=0.5:0.5,color=ColBlueFrame) // 'ColBlueFrame' is a predefined variable
    
    // add text
    AddText(_txt,pos=0.5:0.5,color=ColWhiteTxt) // 'ColWhiteTxt' is a predefined variable
    

1. Place the code in public text of block's screen
2. Add the Tag defined in the programmable block script to the name of the block (ex: LCD_1 [EVS])
3. Enjoy

If you change the code in 'Public Text' during the execution, Changes will be applied automatically after a short period, without having to recompile the script.

## Programmable block argument

You can pass parameters directly to the programmable block, from the control terminal or the cockpit toolbar:

`-run "MyFirstScript" "Hello world !"`      Run specific script with or without argument

`-edit -option "MyfirstScript" "Once"`      Edit run option of a script

`-edit -arg "MyFirstScript" "Hello baby"`   Edit script argument

These arguments can also be used with this instruction [ProgramBlock.Run](https://github.com/Norax64/AVS-Advanced-Visual-Script/wiki/Instructions#programblockrun) for other programmable blocks on the same grid or connected grids.

***

You can also communicate with other programmable blocks if grids are connected with antennas or any type of connection, just add "-igc" to one of these commands. (IGC: Inter Grid Communication) 

Ex: `-igc -run "MyFirstScript"` Send command to all pb blocks to execute the script called "MyFirstScript"

Warning: The name of a script is very important if you communicate with -igc. If there are two programmable blocks with a script with the same name, the action will be performed on both scripts !

### Important

The script is case sensitive, so for example AddText is not equal addtext.

A block can contain several screens (cockpit for example). some instructions require to define the block name and the screen index. If there are several screens, the first starts at index 0, the second at index 1 etc.

## Performance

The script is efficient enough to execute several scripts with the same programmable block. Several actions are spread over several ticks to maintain maximum performance. 

A script can be too complex to execute if it contains too many complex instructions. You can see the complexity level of a script from the programmable block, as shown in the following image: (This is the percentage of complexity)

![](https://github.com/Norax64/AVS-Advanced-Visual-Script/blob/main/Resources/PB_infos.png)

If the percentage is greater than 95%, your script will not be executed until the end.

### Notepad++

I highly recommend using Notepad++ to write your scripts. I provide a UDL file to make the code more intuitive with specific colors. 
I also use a plugin called "Snippets" which will give you a list of all instructions and functions. With this plugin, and a simple double click on an instruction, the code will be written with all the integrated parameters.

How to instal UDL file : [Documentation](https://npp-user-manual.org/docs/user-defined-language-system/)

How to instal plugin   : [Documentation](https://npp-user-manual.org/docs/plugins/)

My files:

***


## Link

https://github.com/malware-dev/MDK-SE/wiki/Type-Definition-Listing

https://github.com/malware-dev/MDK-SE/wiki/List-Of-Terminal-Properties-and-Actions

https://github.com/malware-dev/MDK-SE/wiki/Sprite-Listing


