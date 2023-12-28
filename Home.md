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

You can comment your code with "//"

It is possible to create "routines" and call a routine at any time.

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

You can add many arguments to your script and call this script with instruction.

Important: You can define only one script per screen

ex: Create first script

    EVS:"MyFirstScript":Stop:MyArg
    AddText(MyArg)

And the second script

    EVS:"MySecondScript":Once
    ProgramBlock.Run(Me,"MyFirstScript","Hello World !")
    
Here, the first script is stopped and the second script run the first script with the argument MyArg="Hello World !"

You can run the first script directly from the programmable block. Use this argument example in the terminal block: -run "FirstScript" "Hello World !"

### Routines

You can create routine in the code

    EVS:"Test":Once
    CallRoutine("MyRout_1")
    
    ROUT:"MyRout_1"
    console "run MyRout_1"
    CallRoutine("MyRout_2")
    
    ROUT:"MyRout_2"
    console "run MyRout_2"

Another more complex example

    EVS:"Test":Once
    for i=1 to 5 do CallRoutine("MyRout_1")
    
    ROUT:"MyRout_1"
    for j=1 to 5 do CallRoutine("MyRout_2")
    
    ROUT:"MyRout_2"
    console "i=" & i & " : j=" & j

### Variables

Variable have a scope : simple 'var' and pesistant 'pers'.

the "var" are reset each time the script is executed.

the "pers" keep the last assigned value and are reset if the script or world is reloaded.

A variable must be declared before being used.

***

There are predefined variables:

Me : id of the current programmable block defined by Tag

PixelX : the ratio value of 1 pixel (ex: Large screen 1024*512 pixel: 1 / 1024 = 0.0009765625)

PixelY : the ratio value of 1 pixel (ex: Large screen 1024*512 pixel: 1 / 512 = 0.001953125)

***

You can use "&" to concat value.

    EVS:"Test":Start
    var myvar = 10
    pers mypers = 0
    
    myvar = Add(myvar,1)
    mypers = Add(mypers,1)
    console "var: " & myvar     // result on debug screen : var: 11
    console "pers: " & mypers   // result on debug screen : pers: 1    pers: 2    pers: 3    ...

In this example, each time the script is executed, "myvar" is cleared/declared and incremented by 1, and will always display the value "11". "mypers" will increment by 1 each time the script is executed.

***

A variable can contain several values and form an array, with the separator ";". You can call each value with "var[index]".

You can also assign a new value to one of the elements of the array "var[1]=50"

    EVS:"Test":Once
    var myvar=10;20;30
    Console myvar       // 10;20;30
    Console myvar[1]    // 10
    Console myvar[3]    // 30
    myvar[1]=50
    console myvar[1]    // 50

***

A variable can have distinct components and form a structure. You can access and modify the values of each component.

`var MyVar=value1:value2:value3`

    EVS:"Test":Once
    var MyStruct="Paul":38
    console MyStruct:1   // Paul
    console MyStruct:2   // 38
    // edit component
    MyStruct:1=41
    console MyStruct:1   // 41
    
Structures can be defined as an array with the ';' separator.

    EVS:"Test":Once
    var MyStruct="Paul":38;"Julien":12
    console MyStruct[2]:1  // Julien

### Getting started

Create your first script with this code:

    EVS:"Test":Once
    // ====================
    // My first script
    // ====================
    var hello="Hello World !"
    
    // add a border
    AddFrame(pos=0.5:0.5,size=0.5:0.5,color=0:120:200)
    
    // add text
    AddText(hello,pos=0.5:0.5,color=150:150:150)
    

1. Place the code in public text of block's screen
2. Change "content" TextAndImage to Script
3. Add the Tag defined in the programmable block script to the name of the block (ex: LCD_1 [EVS])
4. Recompile the programmable block

If you change the code (in Public Text) or options (in Custom Data), you need to recompile the programmable block.

### Programmable block argument

You can pass parameters to the programmable block for the following reasons:

1. run specific script with argument(s) ex: `-run "MyFirstScript" "Hello world !"`
2. edit run option of a script ex: `-edit -option "MyfirstScript" "Once"`
3. edit script argument(s) ex: `-edit -arg "MyFirstScript" "Hello baby :)"`
4. edit return value of a script ex: `-edit -return "MyFirstScript" "value"`
4. send command to other programmable block connected with antenna ex: `-send -run "MyFirstScript" "Hello world !"`


