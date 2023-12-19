# [EVS] Easy Visual Script

This script allows you to easily create custom scripts, with a simplified language.

You can apply actions on blocks, read and modify block properties.

You can easily create visuals on screens, add text, icons, progress bar, etc.

The code is simple to write if you use notepad+ with syntax highlighting and snippets (see this section).


## Script anatomy

The script starts with the following line: `EVS:"Script_Name":RunOption:Argument(s)`

You can defined the name, run option, and personnalized arguments.

The script is composed of variables, instructions, functions and block data.

Script and screen options are available in "custom data" of block.

You can comment your code with "//" or multi line comment with "\*//" and "//\*"

It is possible to create "routines" and call a routine with custom arguments at any time.

### Options

`UpdateSecond=second` Time in second to refresh script and screen (default: UpdateSecond=1)

`MaxSpeed=num` Max ship speed (default: MaxSpeed=100)

`BackgroundColor=R,G,B` Sreen background color (default: BackgroundColor=0,0,0)

`DebugTextPanel=string` Name of a simple text panel to show debug infos of the script execution ([Console](https://github.com/Norax64/AVS-Advanced-Visual-Script/wiki/Instructions#console) instruction show info on debug screen)

`ShowGrid=bool` Show a custom grid to help you to place elements on screen (default: ShowGrid=true)

`GridType=ratio|pixel` If ShowGrid=true, draw a grid with pixel or ratio between 0 to 1 (default: GridType=ratio)

`ShowViewport=bool` Show informations about screen viewport

`ViewportPos=X,Y` Edit viewport position

`ViewportSize=X,Y` Edit viewport size

`ViewportMargin=X,Y` Add viewport margin

### StartScript

The script starts with the following line: `EVS:"Script_Name":RunOption:Arg1:Arg2:Arg3 etc`

RunOption:

`Start` Continuous execution based on execution frequency (see Options "UpdateSecond")

`Stop` The script will not be executed. You can force the execution of a script with an instruction

`Once` The script will be executed only one time when pb script or world is reloaded

    EVS:"FirstScript":Once

### ScriptArgument

You can add many arguments to your script and call this script from another script or directly from the programmable block.

Important: You can define only one script per screen

ex: the first script (in first screen)

    EVS:"FirstScript":Stop:MyArg
    AddText(MyArg,pos={X:0.5 Y:0.5},scale=1.0)

the second script (in second screen)

    EVS:"SecondScript":Once
    Script.EditArgument("FirstScript","Hello World !")
    Script.Run("FirstScript")
    
Here, the first script is stopped and the second script run the first script with the argument MyArg="Hello World !"

You can run the first script from the programmable block. Use this argument example in the terminal block: -run "FirstScript" "Hello baby !"

### Routines

You can create routine in the code and execute this routine with custom arguments

    EVS:"Test":Once
    RunRoutine("MyRout_1","Hello ")
    
    Routine:"MyRout_1":Arg1
    Console "run MyRout_1"
    RunRoutine("MyRout_2","World ","!")
    
    Routine:"MyRout_2":Arg2:Arg3
    Console "run MyRout_2"
    Console Arg1 & Arg2 & Arg3  // Hello World !

### Variables

Variable have a scope : simple 'var' and pesistant 'pers'.

the "var" are reset each time the script is executed.

the "pers" keep the last assigned value and are reset if the script or world is reloaded.

A variable must be declared before being used.

You can use "&" to concat string.

    EVS:"Test":Start
    var MyVar = 10
    pers MyPers = 0
    
    MyVar += 1
    MyPers += 1
    Console "var: " & MyVar     // result on debug screen : var: 11
    Console "pers: " & MyPers   // result on debug screen : pers: 1    pers: 2    pers: 3    ...

In this example, each time the script is executed, "MyVar" is cleared/declared and incremented by 1, and will always display the value "11". "MyPers" will increment by 1 each time the script is executed.

***

A variable can contain several values and form an array, with the separator ";". You can call each value with "var[index]".

You can also assign a new value to one of the elements of the array "var[1]=50"

    EVS:"Test":Once
    var MyVar=10;20;30
    Console MyVar       // 10;20;30
    Console MyVar[1]    // 10
    Console MyVar[3]    // 30
    MyVar[1]=50
    Console MyVar[1]    // 50

***

A variable can have distinct components and form a structure. You can access and modify the values of each component.

`var MyVar={Name:Value Name2:Value}` Content must be inside '{}'

    EVS:"Test":Once
    var MyStruct={Name:"Paul" Age:38}
    Console MyStruct.Name   // Paul
    Console MyStruct.Age    // 38
    // edit component
    MyStruct.Age=41
    Console MyStruct.Age    // 41
    
Structures can be defined as an array with the ';' separator.

    EVS:"Test":Once
    var MyStruct={Name:"Paul" Age:38};{Name:"Julien" Age:12}
    Console MyStruct[2].Name  // Julien

***

You can perform direct operation on variable with "+=" "-=" "*=" "/="

    EVS:"Test":Once
    var myvar=10
    myvar += 1
    Console myvar  // 11
    
You can do complexe operation with this function 'Op(expression)'

### Getting started

Create your first script with this code:

    EVS:"Test":Once
    // ====================
    // My first script
    // ====================
    var hello="Hello World !"
    
    // add a border
    AddFrame(pos={X:0.5 Y:0.5},size={X:0.5 Y:0.5},color={R:0 G:120 B:200})
    
    // add text
    AddText(hello,pos={X:0.5 Y:0.5},color={R:150 G:150 B:150})
    

1. Place the code in public text of block's screen
2. Change "content" TextAndImage to Script
3. Add the Tag defined in the programmable block script to the name of the block (ex: LCD_1 [EVS])
4. Recompile the programmable block

If you change the code (in Public Text) or options (in Custom Data), you need to recompile the programmable block.
