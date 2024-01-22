# Functions

All functions that return "True" or "False" can be reversed with "!"

    var _myvar
    console Empty(_myvar)  // return True
    console !Empty(_myvar) // return False

## Add
Add two numbers

`Add(num1,num2)`

    Add(5,6) // 11

## Sub
Subtract two numbers

`Sub(num1,num2`

    Sub(5,2) // 3

## Mult
Multiply two numbers

`Mult(num1,num2`

    Mult(5,2) // 10

## Div
Divide two numbers

`Div(num1,num2`

    Div(5,2) // 2.5

## All
Test if all values meet a condition. Return True or False

`All(Array,operator,<value>` (operators: == != > >= < <=)

    All(_myArray,==,2)

## Any
Test if one of several values meets a condition. Return True or False

`Any(values,operator,value)` (operators: == != > >= < <=)

    Any(_myArray,==,2)

## Equal
Test if two values are equal

`Equal(value1,value2)`

## Unequal
Test if two values are unequal

`Unequal(value1,value2)`

## Greater
Test if the first number is greater than the second

`Greater(value1,value2)`

## GreaterEqual
Test if the first number is greater or equal than the second

`GreaterEqual(value1,value2)`

## Less
Test if the first number is less than the second

`Less(value1,value2)`

## LessEqual
Test if the first number is less or equal than the second

`LessEqual(value1,value2)`

## Empty

Test if a variable contains a value. Return true or false.

`Empty(variable)`

## Round
Round a number

`Round(number,dec=0)`

    Round(5.378,dec=2) // result : 5.38
    Round(5.5)         // result : 6 

## Trunc
Truncate a number

`Trunc(number)`

    Trunc(7.9) // result : 7

## Op
Perform a complex operation.

`Op(expression)` (operators: == != < <= > >= && || % ^ + - * /)

    Op(5 + 2 * 2) // 9
    Op(5 * (1 + 2)) // 15
    Op((5 < 2) && (8 > 5)) // True
    Op(True || False) // True
    Op(True && False) // False

## Replace
Replace one or more characters.

`Replace("CustomText","Old","New")`

    Replace("MyText","My","") // Text

## Split
Splits a string into an array of strings separated by the split delimiters.

`Split("CustomText","StringSplit",trim=true,empty=false)`

`"StringSplit"` You can use '|' to specify multiple separators

`trim=true` Remove white spaces at the start and end of each element

`empty=false` Keep empty elements

    Split("My example"," ") // My;example
    Split("Output : 5.0Mw",":|Mw") // Output;5.0

## Color
Calculate a color based on a gradient. Commonly used for progress bars

`Color(ratio,col1=255:255:255,col2=255:255:255,col3=0:0:0)`

    Color(0.5,col1=255:0:0,col2=80:80:0,col3=0:255:0) // result: 80:80:0
    Color(0.5,col1=255:0:0,col2=0:255:0) // result: 128:128:0
