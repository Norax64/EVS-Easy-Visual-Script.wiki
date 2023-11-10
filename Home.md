# [AVS] Advanced Visual Script

This mod allows you to easily create a custom screen with text, texture and progress bar.

The code is simple to write if you use notepad+ with syntax highlighting and snippets (see this section).


## Script anatomy

The script is composed of variables, instructions, functions and block data.

Options are available in custom data of block.

### Options

`UpdateSecond=second` Time in second to refresh script and screen (default: UpdateSecond=1)

`BackgroundColor=R,G,B` Sreen background color (default: BackgroundColor=0,0,0)

`DebugTextPanel=string` Name of a simple text panel to show debug infos of the script execution (Console instruction show info on debug screen)

`ShowGrid=bool` Show a custom grid to help you to place elements on screen (default: ShowGrid=true)

### Variables

There are two types of variable : variable 'var' and pesistant 'pers'

the "var" are reset each time the script is executed

the "pers" keep the last assigned value and are reset if the script or world is reloaded

A variable must be declared before being used

You can use "&" to concat string

    var MyVar=10
    pers MyPers=0
    
    MyVar=Math(MyVar,+,1)
    MyPers=Math(MyPers,+,1)
    Console "var: " & MyVar     // result on debug screen : var: 11
    Console "pers:" & MyPers    // result on debug screen : pers: 1    pers: 2    pers: 3    ...

In this example, each time the script is executed, the "MyVar" variable is cleared/declared and incremented by 1, and will always display the value "11". "MyPers" will increment by 1 each time the script is executed

A variable can contain several elements and form an array, with the separator ";". You can call each element with "var[index]".

You can also assign a new value to one of the elements of the array "var[1]=50"

    var MyVar=10;20;30
    Console MyVar       // 10;20;30
    Console MyVar[1]    // 10
    Console MyVar[3]    // 30
    MyVar[1]=50
    Console MyVar[1]    // 50

### Instructions

An instruction performs a specific action, composed of parameters separated by whitespace. Some parameters have default values and can be omitted.




