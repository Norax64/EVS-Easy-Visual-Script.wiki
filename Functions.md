## Math
Perform a simple mathematical operation

`Math(num,operator,num)`

`operator` + - * /

```
Math(5,+,4)
Math(MyVar,/,2)
```

## Test
Test two values, and return true or false

`Test(value,operator,value)`

`operator` = <> > >= < <= && ||

```
Test(4,>,8) // return false
Test(5,>,2) // return true
Test(true,||,false) // return true
Test("text1",=,"text2") // return false
```

```
var MyVar1=10
var MyVar2=20
Console Test(MyVar1,<,MyVar2) // result on debug screen : true
```

## All
Test if all values meet a condition

`All(values,operator,value)`

`operator` = <> > >= < <=

```
var MyVar=5;4;7;3;6;10
Console All(MyVar,<,15) // result on debug screen : true (All values are less than 15)
```

## Any
Test if one of several values meets a condition

`Any(values,operator,value)`

`operator` = <> > >= < <=

```
var MyVar=5;4;7;3;6;10
Console Any(MyVar,=,15) // result on debug screen : false (No value equals 15)
```