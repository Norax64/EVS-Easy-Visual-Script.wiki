# Instructions
***
All instructions have whitespace as parameter separator.
You can use functions inside parameter
## Console
Show text on debug screen

`Console string`

```
Console "My Text"
Console Math(5,+,2)
```

## Exit
Stop script execution

`Exit`

## DoTrue, DoFalse

Execute an instruction if the condition is true or false.

`DoTrue bool <instruction>`

`DoTrue bool <instruction>`

```
DoTrue true Console("true")
DoTrue Test(5,>,2) Console("5 is greater than 2")
```

## Jump

Jump to specific label.

`Jump label:`

```
jump label:
Console "ignored"
label:
Console "executed"
```

## AddText

Add text on screen.

`AddText string pos=X,Y size=num font=string align=c|l|r col1=R,G,B,A col2=R,G,B,A value=num`

`string` : Text

`pos=X,Y` : position on screen, in pixel or ratio between 0 to 1 (default: pos=0.5,0.5)

`size` : Scale size (default: size=1.0)

`font` : Text font (default: font="White")

`align` : Text alignment left|right|center or l|r|c (default: align=left)

`col1` : Primary color in R,G,B,\A (\Alpha is optionnal, 255 by default. default: col1=255,255,255,255)

`col2` : Secondary color, if 'value' is used, in R,G,B,\A (default: col2=0,0,0,0) 

`value` : Ratio between 0 to 1 (Used with col1 and col2 to create gradient color)

Gradient example: 'col1=255,0,0 col2=0,255,0 value=0.5' result color: 128,128,0

```
AddText "My text" pos=0.5,0.5
AddText "My text" pos=0.1,0.5 size=1.5 font="Monospace" col1=255,0,0 col2=0,255,0 value=0.5
```

## AddIcon

Add texture on screen.

`AddIcon string pos=X,Y size=X,Y orient=num align=c|l|r col1=R,G,B,A col2=R,G,B,A value=num preserveratio=bool`

`string` : Texture name (see list of vanilla texture : [MDK-SE](https://github.com/malware-dev/MDK-SE/wiki/Sprite-Listing))

`pos=X,Y` : position on screen, in pixel or ratio between 0 to 1 (default: pos=0.5,0.5)

`size=X,Y` : texture size, in pixel or ratio between 0 to 1 (default: size=0.5,0.5)

`orient=num` : orientation in degre (default: orient=0)

`align` : Texture alignment left|right|center or l|r|c (default: align=center)

`col1` : Primary color in R,G,B,\A (\Alpha is optionnal, 255 by default. default: col1=255,255,255,255)

`col2` : Secondary color, if 'value' is used, in R,G,B,\A (default: col2=0,0,0,0) 

`value` : Ratio between 0 to 1 (Used with col1 and col2 to create gradient color)

`preserveratio=bool` : preserve texture ratio for large screen (default: false)

```
AddIcon "SquareSimple" pos=0.5,0.5 size=0.8,0.8
AddIcon "IconEnergy" pos=0.5,0.5 size=64,64 col1=0,200,0 preserveratio=true
```

## AddFrame

Add AVS_frame screen.

`AddFrame pos=X,Y size=X,Y align=c|l|r col1=R,G,B,A col2=R,G,B,A value=num`

`pos=X,Y` : position on screen, in pixel or ratio between 0 to 1 (default: pos=0.5,0.5)

`size=X,Y` : frame size, in pixel or ratio between 0 to 1 (default: size=0.5,0.5)

`align` : Texture alignment left|right|center or l|r|c (default: align=center)

`col1` : Primary color in R,G,B,\A (\Alpha is optionnal, 255 by default. default: col1=255,255,255,255)

`col2` : Secondary color, if 'value' is used, in R,G,B,\A (default: col2=0,0,0,0) 

`value` : Ratio between 0 to 1 (Used with col1 and col2 to create gradient color)

```
AddFrame pos=0.5,0.5 size=0.5,0.5 col1=0,100,220
```

## AddBar

Add progress bar on screen.

`AddBar pos=X,Y size=X,Y align=c|l|r gradient=bool col1=R,G,B,A col2=R,G,B,A value=num bordercol=R,G,B,A backcol=R,G,B,A`

`pos=X,Y` : position on screen, in pixel or ratio between 0 to 1 (default: pos=0.5,0.5)

If posX is greater than posY, the progress bar is horizontal (Otherwise vertical)

`size=X,Y` : Bar size, in pixel or ratio between 0 to 1 (default: size=0.5,0.5)

`align` : bar alignment left|right|center or l|r|c (default: align=center)

`gradient=bool` if true, the progress bar is a gradient color (you need col1 and col2), Otherwise simple (default: false)

`col1` : Primary color in R,G,B,\A (\Alpha is optionnal, 255 by default. default: col1=255,255,255,255)

`col2` : Secondary color, if 'value' is used, in R,G,B,\A (default: col2=0,0,0,0) 

`value` : Ratio between 0 to 1 (Used with col1 and col2 to create gradient color)

`bordercol` : border color (default: bordercol=0,0,0,0) 

`backcol` : background color (default: backcol=0,0,0,0) 

```
AddBar pos=0.2,0.5 size=0.5,0.05 col1=255,0,0 col2=0,255,0 value=0.5
```
