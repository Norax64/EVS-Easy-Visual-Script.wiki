### Block data

Get detailed information about ingame blocks. The return format can be of two different formats:

1. A simple structure `<value1>:<value2>:etc...`

2. A structure array `<value1>:<value2>;<value1>:<value2>;etc...`

## AirVent.Infos

Return structure array:

[Array] 1:BlockName(string) 2:CanPressurize(bool) 3:Depressurize(bool) 4:Status(string) 5:Ratio(num) 6:Percent(num) 

(Status: Depressurized|Depressurizing|Pressurized|Pressurizing)

`AirVent.Infos(blocks="",format=true,subgrid=false)`

## Battery.Infos

Return simple structure:

1:IsCharging(bool) 2:Timeleft(string) 3:Working(num) 4:Total(num) 5:Auto(num) 6:Recharge(num) 7:Discharge(num)

`Battery.Infos(blocks="",format=true,subgrid=false)`

## Battery.Input

Return simple structure:

1:Current(num) 2:Max(num) 3:Ratio(num) 4:Percent(num)

`Battery.Input(blocks="",format=true,subgrid=false)`

## Battery.Output

Return simple structure:

1:Current(num) 2:Max(num) 3:Ratio(num) 4:Percent(num)

`Battery.Output(blocks="",format=true,subgrid=false)`

## Battery.Stored

Return simple structure:

1:Current(num) 2:Max(num) 3:Ratio(num) 4:Percent(num)

`Battery.Stored(blocks="",format=true,subgrid=false)`

## Block.Infos

Return structure array:

[Array] 1:BlockName(string) 2:IsWorking(bool) 3:Mass(num) 4:OwnerId(id) 5:OwnerFactionTag(string)

`Block.Infos(blocks="",subgrid=false)`

## Block.DamageInfos

Return structure array:

[Array] 1:BlockNameat the start of the script 2:AccumulatedDamage(num) 3:BuildIntegrity(num) 4:BuildLevelRatio(num) 5:CurrentDamage(num) 6:DamageRatio(num) 7:MaxIntegrity(num)

`Block.DamageInfos(blocks="",subgrid=false)`

## Block.DetailedInfos
Display information from the control terminal view.

Return each row as an array:

`Block.DetailedInfos("block",subgrid=false)`

## Block.CustomInfos
Display information from the control terminal view (modded infos).

Return each row as an array:

`Block.CustomInfos("block",subgrid=false)`

## Block.GetList
Gets a list of all blocks defined by the search criteria.

Return an array of id:

`Block.GetList(blocks="",type="",grid="",subgrid=false)`

`type=""` Filter blocks according to TypeId. You can remove "MyObjectBuilder_" ([Type-Definition-Listing](https://github.com/malware-dev/MDK-SE/wiki/Type-Definition-Listing#blocks))

`grid=""` Enter grid name if you want to search blocks on a specific grid

## Block.GetProperty
Get the value of a property. ([List-Of-Terminal-Properties](https://github.com/malware-dev/MDK-SE/wiki/List-Of-Terminal-Properties-and-Actions))

Return structure array:

[Array] 1:BlockName(string) 2:Property(string) 3:Type(string) 4:Value

`Block.GetProperty(blocks="","property",subgrid=false)`

## Block.GetPropertyList
Get all properties and values of a block. 

Return structure array:

[Array] 1:Property(string) 2:Type(string) 3:Value

`Block.GetPropertyList("block",subgrid=false)`

## Block.IniGet

Return a simple value retrieved from the custom data of a block. The text must have a recognized format in this form:

    [section]
    key=value

`Block.IniGet("block","section","key",subgrid=false)`

There is an instruction to edit/create section with key and value: [Block.IniSet](https://github.com/Norax64/EVS-Easy-Visual-Script/wiki/Instructions#block.iniset)

## Camera.Infos
Get Detected entity.

Return structure array:

[Array] 1:BlockName(string) 2:EntityName(string) 3:Type(string) 4:Relation(string) 

(Type: None|Unknown|SmallGrid|LargeGrid|CharacterHuman|CharacterOther|FloatingObject|Asteroid|Planet|Meteor|Missile) 

(Relation: NoOwnership|Owner|FactionShare|Neutral|Enemies|Friends)

`Camera.Infos(blocks="",subgrid=false)`

## Connector.Infos

Return structure array:

[Array] 1:BlockName(string) 2:Status(string) 3:ConnectedGrid(string)

(Status: Unconnected|Connectable|Connected)

`Connector.Infos(blocks="",subgrid=false)`

## Door.Infos

Return simple structure:

1:Ratio(num) 2:Percent(num) 3:Working(num) 4:Total(num) 5:Open(num) 6:Closed(num) 7:Opening(num) 8:Closing(num)

`Door.Infos(blocks="",format=true,subgrid=false`

## GasTank.Infos

Return simple structure:

1:CurrentVolume(num) 2:MaxVolume(num) 3:Ratio(num) 4:Percent(num) 5:Working(num) 6:Total(num) 7:Stockpile(num)

`GasTank.Infos(blocks="",type=hydrogen,format=true,subgrid=false)`

`type=hydrogen` hydrogen or oxygen

## Grid.ConnectedGrids

Return array of name:

`Grid.ConnectedGrids()`

## HydroEngine.Infos

Return simple structure:

1:Current(num) 2:Max(num) 3:Ratio(num) 4:Percent(num) 5:Working(num) 6:Total(num)

`HydroEngine.Infos(blocks="",format=true,subgrid=false)`

## Inventory.Infos

Return simple structure:

1:CurrentVolume(num) 2:MaxVolume(num) 3:Ratio(num) 4:Percent(num) 5:Mass(num) 6:Total(num)

`Inventory.Infos(blocks="",index=0,format=true,subgrid=false)`

`index=0` Assemblers/refineries have two inventories (index 0 for input, index 1 for output)

## Inventory.GetItem

Return simple structure:

1:Type(string) 2:Subtype(string) 3:Display(string) 4:Amount(num) 5:Icon(string)

`Inventory.GetItem(blocks="",index=0,"type","subtype",format=true,subgrid=false)`

`type` TypeId. You can remove "MyObjectBuilder_" [Type-Definition-Listing](https://github.com/malware-dev/MDK-SE/wiki/Type-Definition-Listing#components)

`subtype` SubtypeId.

Ex: MyObjectBuilder_Component/BulletproofGlass -> type="Component" subtype="BulletproofGlass"

## Inventory.GetItemList
Gets a list of items filtered by type.

Return structure array:

[Array] 1:Type(string) 2:Subtype(string) 3:Display(string) 4:Amount(num) 5:Icon(string)

`Inventory.GetItemList(blocks="",index=0,type="",format=true,empty=true,subgrid=false)`

`empty=true` If true, get empty items

## JumpDrive.Infos

Return structure array:

[Array] 1:BlockName(string) 2:CurrentStoredPower(num) 3:MaxStoredPower(num) 4:Ratio(num) 5:Percent(num) 6:Status(string) 7:JumpDistanceMeters(num) 8:MaxJumpDistanceMeters(num) 9:MinJumpDistanceMeters(num) 10:JumpDistanceRatio(num) 

(Status: Charging|Ready|Jumping)

`JumpDrive.Infos(blocks="",format=true,subgrid=false)`

## LandingGear.Infos

Return simple stucture:

1:Working(num) 2:Total(num) 3:Locked(num) 4:Unlocked(num) 5:ReadyToLock(num)

`LandingGear.Infos(blocks="",subgrid=false)`

## Piston.Infos

Return structure array:

[Array] 1:BlockName(string) 2:Position(num) 3:Status(string) 

(Status: Stopped|Extending|Extended|Retracting|Retracted)

`Piston.Infos(blocks="",subgrid=false)`

## Power.Output

Return simple structure:

1:Current(num) 2:Max(num) 3:Ratio(num) 4:Percent(num) 5:Working(num) 6:Total(num)

`Power.Output(blocks="",battery=true,format=true,subgrid=false)`

`battery=true` If true, include batteries output

## Power.Used

Return simple structure:

1:Current(num) 2:Max(num) 3:Ratio(num) 4:Percent(num) 5:Working(num) 6:Total(num)

`Power.Used(blocks="",battery=true,format=true,subgrid=false)`

`battery=true` If true, include batteries input

## Power.UsedList

Return structure array:

[Array] 1:BlockName(string) 2:Current(num) 3:Max(num) 4:Ratio(num) 5:Percent(num) 

(Ratio and Percent based on total power used)

`Power.UsedList(blocks="",battery=true,format=true,subgrid=false)`

`battery=true` If true, include batteries

## Production.Infos

Return structure array:

[Array] 1:BlockName(string) 2:IsProducing(bool) 3:IsQueueEmpty(bool) 4:CurrentProgress(num) 

(CurrentProgress only for assembler)

`Production.Infos(blocks="",subgrid=false)`

## Production.Queue

Return structure array:

[Array] 1:Item 2:Amount(num)

`Production.Queue("block",subgrid=false)`

## Projector.Infos

Return structure array:

[Array] 1:BlockName(string) 2:IsProjecting(bool) 3:TotalBlocks(num) 4:RemainingBlocks(num) 5:RemainingArmorBlocks(num) 6:Ratio(num) 7:Percent(num) 8:BuildableBlocksCount(num)

`Projector.Infos(blocks="",subgrid=false)`

## Projector.RemainingBlocks

Return structure array:

// todo: return structure array

`Projector.RemainingBlocks("block",subgrid=false)`

## Reactor.Infos

Return simple structure:

1:Current(num) 2:Max(num) 3:Ratio(num) 4:Percent(num) 5:Working(num) 6:Total(num) 7:Uranium(num)

`Reactor.Infos(blocks="",format=true,subgrid=false)`

## Rotor.Infos

Return structure array:

[Array] 1:BlockName(string) 2:Angle(num)

`Rotor.Infos(blocks="",subgrid=false)`

## Sensor.Infos

Return structure array:

[Array] 1:EntityName(string) 2:Type(string) 3:Relation(string) 

(Type: None|Unknown|SmallGrid|LargeGrid|CharacterHuman|CharacterOther|FloatingObject|Asteroid|Planet|Meteor|Missile) 

(Relation: NoOwnership|Owner|FactionShare|Neutral|Enemies|Friends)

`Sensor.Infos(blocks="",subgrid=false)`

## Ship.Infos

Return simple structure:

1:CurrentSpeed(num) 2:MaxSpeed(num) 3:BaseMass(num) 4:TotalMass(num) 5:Gravity(num)

`Ship.Infos("cockpit")`

## Solar.Infos

Return simple structure:

1:Current(num) 2:Max(num) 3:Ratio(num) 4:Percent(num) 5:Working(num) 6:Total(num)

`Solar.Infos(blocks="",format=true,subgrid=false)`

## Thrust.Infos

Return simple structure:

1:Current(num) 2:Max(num) 3:Ratio(num) 4:Percent(num) 5:MaxEffectiveThrust(num)

`Thrust.Infos(blocks="",format=true,subgrid=false)`

## Turret.Infos

Return structure array:

[Array] 1:BlockName(string) 2:IsAimed(bool) 3:HasTarget(bool) 4:EntityName(string) 5:Type(string) 6:Relation(string) 

(Type: None|Unknown|SmallGrid|LargeGrid|CharacterHuman|CharacterOther|FloatingObject|Asteroid|Planet|Meteor|Missile) 

(Relation: NoOwnership|Owner|FactionShare|Neutral|Enemies|Friends)

`Turret.Infos(blocks="",subgrid=false)`

## WindTurbine.Infos

Return simple structure:

1:Current(num) 2:Max(num) 3:Ratio(num) 4:Percent(num) 5:Working(num) 6:Total(num) 7:EffectivityRatio(num) 8:EffectivityPercent(num)

`WindTurbine.Infos(blocks="",format=true,subgrid=false)`





