# Instructions
***
All instructions have whitespace as parameter separator.
You can use functions as parameter
## Console
<details>
<summary>Show</summary>
Show text on debug screen

`Console string`

```
Console "My Text"
Console Add(2,5)
```
</details>

## DoTrue, DoFalse
<details>
<summary>Show</summary>

execute an instruction if the condition is true or false.

You can use Test(), Any() and All()

`DoTrue bool <instruction>`

`DoTrue bool <instruction>`

```
DoTrue true Console("true")
DoTrue Test(5,>,2) Console("5 is greater than 2")
```

</details>

## DoFor
<details>
<summary>Show</summary>

Repeat an instruction.

`DoFor $var startindex endindex <instruction>`

```
DoFor $i 1 10 Console($i)  (result: 1 2 3 4 5 6 7 8 9 10)
DoFor $i 1 -5 Console($i)  (result: 1 0 -1 -2 -3 -4 -5)
```

</details>

## Jump
<details>
<summary>Show</summary>

Jump to specific label.

`Jump label:`

```
jump label:
! instruction ignored
label:
! instruction executed
```

</details>

## AddText
<details>
<summary>Show</summary>

Add text on screen.

`AddText string pos=X,Y size=num font=string align=c|l|r col1=R,G,B,A col2=R,G,B,A value=num`

`string` : Text

`pos=numX,numY` : position on screen, can be in pixel or ratio between 0 to 1 (default: pos=0.5,0.5)

`size` : Scale size (default: size=1.0)

`font` : Text font (default: font="White")

`align` : Text alignment left|right|center or l|r|c (default: align=c)

`col1` : Primary text color in R,G,B,\A (\Alpha is optionnal, 255 by default. default: col1=255,255,255,255)

`col2` : Secondary text color, if 'value' is used, in R,G,B,\A (default: col2=0,0,0,0) 

`value` : Ratio between 0 to 1 (Used with col1 and col2 to create gradient color)

Gradient example: 'col1=255,0,0 col2=0,255,0 value=0.5' result color: 128,128,0

```
AddText "My text" pos=0.5,0.5
AddText "My text" pos=0.1,0.5 size=1.5 font="Monospace" align=l col1=255,0,0 col2=0,255,0 value=0.5
```

</details>

