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
DoTrue true Console "true"
DoTrue Test(5,>,2) Console "5 is greater than 2"
```

## DoFor

Repeat instruction.

`DoFor inexname startindex endindex <instruction>`

```
DoFor index 1 10 Console index    // 1 2 3 4 5 6 7 8 9 10
DoFor index -1 10 Console index  // -1 0 1 2 3 4 5 6 7 8 9 10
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

`AddText string pos=X;Y size=num font=string align=c|l|r col1=R;G;B;A col2=R;G;B;A ratio=num`

`string` Custom text

`pos=X;Y` Position on screen, in pixel or ratio between 0 to 1 (default: pos=0.5;0.5)

`size` Scale size (default: size=1.0)

`font` FontId (default: font="White")

`align` Text alignment left|right|center or l|r|c (default: align=left)

`col1` Primary color in R;G;B;\A (\Alpha is optionnal, 255 by default. default: col1=255;255;255;255)

`col2` Secondary color, if 'ratio' is used, in R;G;B;\A (default: col2=0;0;0;0) 

`ratio` Ratio between 0 to 1 (Used with col1 and col2 to create gradient color)

Gradient example: 'col1=255;0;0 col2=0;255;0 value=0.5' result color: 128;128;0

```
AddText "My text" pos=0.5;0.5
AddText "My text" pos=0.1;0.5 size=1.5 font="Monospace" col1=255;0;0 col2=0;255;0 value=0.5
```

## AddIcon

Add texture on screen.

`AddIcon string pos=X,Y size=X,Y orient=num align=c|l|r col1=R;G;B;A col2=R;G;B;A ratio=num preserveratio=bool`

`string` Sprite name (see list of vanilla texture : [MDK-SE](https://github.com/malware-dev/MDK-SE/wiki/Sprite-Listing))

`pos=X;Y` Position on screen, in pixel or ratio between 0 to 1 (default: pos=0.5;0.5)

`size=X;Y` Sprite size, in pixel or ratio between 0 to 1 (default: size=0.5;0.5)

`orient=num` orientation in degre (default: orient=0)

`align` Sprite alignment left|right|center or l|r|c (default: align=center)

`col1` Primary color in R;G;B;\A (\Alpha is optionnal, 255 by default. default: col1=255;255;255;255)

`col2` Secondary color, if 'value' is used, in R;G;B;\A (default: col2=0;0;0;0) 

`ratio` Ratio between 0 to 1 (Used with col1 and col2 to create gradient color)

`preserveratio=bool` preserve texture ratio for large screen (default: false)

```
AddIcon "SquareSimple" pos=0.5;0.5 size=0.8;0.8
AddIcon "IconEnergy" pos=0.5;0.5 size=64;64 col1=0;200;0 preserveratio=true
```

## AddFrame

Add AVS_frame screen.

`AddFrame pos=X;Y size=X;Y align=c|l|r col1=R;G;B;A col2=R;G;B;A ratio=num`

`pos=X;Y` Position on screen, in pixel or ratio between 0 to 1 (default: pos=0.5;0.5)

`size=X;Y` frame size, in pixel or ratio between 0 to 1 (default: size=0.5;0.5)

`align` Frame alignment left|right|center or l|r|c (default: align=center)

`col1` Primary color in R;G;B;\A (\Alpha is optionnal, 255 by default. default: col1=255;255;255;255)

`col2` Secondary color, if 'value' is used, in R;G;B;\A (default: col2=0;0;0;0) 

`ratio` Ratio between 0 to 1 (Used with col1 and col2 to create gradient color)

```
AddFrame pos=0.5;0.5 size=0.5;0.5 col1=0;100;220
```

## AddBar

Add progress bar on screen.

`AddBar pos=X;Y size=X;Y align=c|l|r gradient=bool tiles=num space=num col1=R;G;B;A col2=R;G;B;A ratio=num bordercol=R;G;B;A backcol=R;G;B;A`

`pos=X;Y` Position on screen, in pixel or ratio between 0 to 1 (default: pos=0.5;0.5)

`size=X;Y` Bar size, in pixel or ratio between 0 to 1 (default: size=0.5;0.5)

If sizeX is greater than sizeY, the progress bar is horizontal (Otherwise vertical)

`align` Bar alignment left|right|center or l|r|c (default: align=center)

`gradient=bool` If true, the progress bar is a gradient color (you need col1 and col2), Otherwise simple (default: false)

`tiles=num` Number of tiles if gradient is used (default: tiles=50)

`space=num` White space (in pixel) between tiles (default: 0)

`col1` Primary color in R;G;B;\A (\Alpha is optionnal, 255 by default. default: col1=255;255;255;255)

`col2` Secondary color in R;G;B;\A (default: col2=0;0;0;0) 

`ratio` Ratio between 0 to 1

`bordercol` Add colored border (default: bordercol=0;0;0;0) 

`backcol` Add colored background(default: backcol=0;0;0;0) 

```
AddBar pos=0.5;0.5 size=0.5;0.05 col1=255;0;0 col2=0;255;0 value=0.5
AddBar pos=0.5;0.5 size=0.5;0.05 gradient=true tiles=10 space=2 col1=255;0;0 col2=0;255;0 value=0.8 bordercol=0;100;220
```

## AddGraph

Add graphic on screen.

`AddGraph pos=X;Y size=X;Y align=c|l|r histogram=bool space=num values=num[] col1=R;G;B;A bordercol=R;G;B;A`

`pos=X;Y` Position on screen, in pixel or ratio between 0 to 1 (default: pos=0.5;0.5)

`size=X;Y` Bar size, in pixel or ratio between 0 to 1 (default: size=0.5;0.5)

`align` Bar alignment left|right|center or l|r|c (default: align=center)

`histogram=bool` If true, the graphic is a histogram, Otherwise line (default: false)

`space=num` White space (in pixel) between histogram (default: 0)

`values=num[]` array of values between 0 to 1. Ex: 0.1;0.2;0.4;0.1;0.8;0.6;0.9;0.7;0.1

`col1` Primary color in R;G;B;\A (\Alpha is optionnal, 255 by default. default: col1=255;255;255;255)

`bordercol` Add colored border (default: bordercol=0;0;0;0)  

```
var _values=0.1;0.2;0.4;0.1;0.8;0.6;0.9;0.7;0.1
AddGraph pos=0.5;0.5 size=0.7;0.5 values=_values col1=0;100;220 bordercol=0;100;220
AddGraph pos=0.5;0.5 size=0.7;0.5 histogram=true space=4 values=_values col1=0;100;220 bordercol=0;100;220
```
