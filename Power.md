# Power

Get infos about power (output, input, stored)

### Output

Power output (include batteries, reactors, solar panel, wind turbine and hydrogen engine)

Return a structure like this : {current=value,max=value,ratio=value,percent=value}

`Power.Output(name|group|id=string:unit=kilo|mega|giga:subgrid=bool)`

`name|group|id=string` Find blocks based on the tag name, the group name or list of ids (for ids you must to use array[] see
[Grid.GetBlocks](https://github.com/Norax64/AVS-Advanced-Visual-Script/wiki/Grid/#getblocks) for example)

`unit=kilo|mega|giga` Return a formated number (default unit=mega)

`subgrid=bool` Include subrid (default subrid=false)

    var TotalPowerOutput=Power.Output() // get total power output for all energy blocks on this grid
    console "Current Output: " & TotalPowerOutput.current
    console "Max Output: " & TotalPowerOutput.max
    console "Ratio: " & TotalPowerOutput.ratio
    console "Percent: " & TotalPowerOutput.percent

***

### Input

Power input, only for batteries

Return a structure like this : {current=value,max=value,ratio=value,percent=value}

Exactly same parameters as [Power.Output()](#output)

    var myvar=Power.Input(name="battery")
    Console myvar.current & "/" & myvar.max & " MW (" & myvar.percent & " %)"

***

### Stored

Power stored, only for batteries

Return a structure like this : {current=value,max=value,ratio=value,percent=value}

Exactly same parameters as [Power.Output()](#output)

    var myvar=Power.Stored(name="battery")
    Console myvar.current & "/" & myvar.max & " MWH (" & myvar.percent & " %)"
