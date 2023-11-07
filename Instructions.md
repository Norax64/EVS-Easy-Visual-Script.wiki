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

## DoTrue
<details>
<summary>Show</summary>

execute an instruction if the condition is true.

You can use Test(), Any() and All()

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

`AddText string pos=numX,numY size=num font=string align=c|l|r col1=numR,numG,numB col2=numR,numG,numB value=0.5`

```
jump label:
! instruction ignored
label:
! instruction executed
```

</details>

