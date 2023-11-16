# Block

Get infos about blocks

### GetInfos

Get common infos about block

Return a structure like this : {Name=string,IsWorking=bool,Mass=num,NumberInGrid=num,OwnerId=id,OwnerFactionTag=string}

`Block.GetInfos(NameOrId)`

`NameOrId` Find the first found block with name or id

    var blockInfos=Power.GetInfos("MyBlock")
    console "Working: " & blockInfos.IsWorking

***

### GetDamageInfos

Get infos about damage, integrity ...

Return a structure like this : {AccumulatedDamage=num,BuildIntegrity=num,BuildLevelRatio=num,CurrentDamage=num,DamageRatio=num,MaxIntegrity=num}

`Block.GetDamageInfos(NameOrId)`

`NameOrId` Find the first found block with name or id

    var blockInfos=Power.GetDamageInfos("MyBlock")
    console "CurrentDamage: " & blockInfos.CurrentDamage

***

### GetProperty

Get the value of specific property see [Terminal-Properties-and-Actions](https://github.com/malware-dev/MDK-SE/wiki/List-Of-Terminal-Properties-and-Actions)

`Block.GetProperty(NameOrId:property)`

`NameOrId` Find the first found block with name or id

`string property` Property name

    console "ShowInTerminal: " & Block.GetProperty("MyBlock":"ShowInTerminal")

***

### GetPropertyList

Get complete list of properties with name,type and value

return an array like this : Name,Type,Value;Name,Type,Value ...

`Block.GetPropertyList(NameOrId)`

`NameOrId` Find the first found block with name or id

    console Block.GetPropertyList("MyBlock")

***