# [AVS] Advanced Visual Script

This mod allows you to easily create a custom screen with text, texture and progress bar.

The code is simple to write if you use notepad+ with syntax highlighting and snippets (see this section).


## Script anatomy

The script is composed of variables, instructions, functions and block data.

Options are available in custom data of block.

You can comment your code with "//" or multi line comment with "\*//" and "//\*"

### Options

`UpdateSecond=second` Time in second to refresh script and screen (default: UpdateSecond=1)

`BackgroundColor=R,G,B` Sreen background color (default: BackgroundColor=0,0,0)

`DebugTextPanel=string` Name of a simple text panel to show debug infos of the script execution ([Console](https://github.com/Norax64/AVS-Advanced-Visual-Script/wiki/Instructions#console) instruction show info on debug screen)

`ShowGrid=bool` Show a custom grid to help you to place elements on screen (default: ShowGrid=true)

`GridType=ratio|pixel` If ShowGrid=true, draw a grid with pixel or ratio between 0 to 1 (default: GridType=ratio)

### Variables

There are two types of variable : variable 'var' and pesistant 'pers'.

the "var" are reset each time the script is executed.

the "pers" keep the last assigned value and are reset if the script or world is reloaded.

A variable must be declared before being used.

You can use "&" to concat string.

    var MyVar=10
    pers MyPers=0
    
    MyVar=Math(MyVar,+,1)
    MyPers=Math(MyPers,+,1)
    Console "var: " & MyVar     // result on debug screen : var: 11
    Console "pers:" & MyPers    // result on debug screen : pers: 1    pers: 2    pers: 3    ...

In this example, each time the script is executed, "MyVar" is cleared/declared and incremented by 1, and will always display the value "11". "MyPers" will increment by 1 each time the script is executed.

***

A variable can contain several values and form an array, with the separator ";". You can call each value with "var[index]".

You can also assign a new value to one of the elements of the array "var[1]=50"

    var MyVar=10;20;30
    Console MyVar       // 10;20;30
    Console MyVar[1]    // 10
    Console MyVar[3]    // 30
    MyVar[1]=50
    Console MyVar[1]    // 50

***

A variable can have distinct components and form a structure. You can access and modify the values of each component.

`var MyVar={Name=Value,Name2=Value}` Content must be inside '{}' and each components are separated by ','

    var MyStruct={Name="Paul",Age=38}
    Console MyStruct.Name   // return Paul
    Console MyStruct.Age    // return 38
    // edit component
    MyStruct.Age=41
    Console MyStruct.Age    // return 41

***

You can perform direct operation on variable with "+=" "-=" "*=" "/="

    var myvar=10
    myvar += 1
    Console myvar  // result: 11

### Getting started

Create your first script with this code:

    // ====================
    // My first script
    // ====================
    var hello="Hello World !"
    // add the text to screen
    AddText hello pos=0.5;0.5 size=1 align=c color=150;150;150
    // add a border
    AddFrame pos=0.5;0.5 size=0.5;0.5 col1=0;100;220

1. Place the code in public text of block's screen
2. Change "content" TextAndImage to Script
3. Load [AVS] Adv. Visual Script

If you change the code (in Public Text) or options (in Custom Data), you need to reload the script. Change the current script to another and reload [AVS] Adv. Visual Script.




