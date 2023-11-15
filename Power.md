# Power

Get infos about power (output, input, stored)

### Output

Power output (include batteries, reactors, solar panel, wind turbine and hydrogen engine)

Return a structure like this : {Current=num,Max=num,Ratio=num,Percent=num}

`Power.Output(list|tag=string:unit=kilo|mega|giga:subgrid=bool)`

`list|tag=string` Find blocks based on the tag name or list ids (for ids you must to use array[] see
[Grid.GetBlocks](https://github.com/Norax64/AVS-Advanced-Visual-Script/wiki/Grid/#getblocks) for example)

`unit=kilo|mega|giga` Return a formated number (default unit=mega)

`subgrid=bool` Include subrid (default subrid=false)

    var TotalPowerOutput=Power.Output() // get total power output for all energy blocks on this grid
    console "Current Output: " & TotalPowerOutput.Current
    console "Max Output: " & TotalPowerOutput.Max
    console "Ratio: " & TotalPowerOutput.Ratio
    console "Percent: " & TotalPowerOutput.Percent

***

### Input

Power input, only for batteries

Return a structure like this : {Current=num,Max=num,Ratio=num,Percent=num}

Exactly same parameters as [Power.Output()](#output)

    var myvar=Power.Input(tag="battery")
    Console myvar.Current & "/" & myvar.Max & " MW (" & myvar.Percent & " %)"

***

### Stored

Power stored, only for batteries

Return a structure like this : {Current=num,Max=num,Ratio=num,Percent=num}

Exactly same parameters as [Power.Output()](#output)

    var myvar=Power.Stored(tag="battery")
    Console myvar.Current & "/" & myvar.Max & " MWH (" & myvar.Percent & " %)"
