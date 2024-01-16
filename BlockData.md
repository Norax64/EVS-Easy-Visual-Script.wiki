### Block data

Get detailed information about ingame blocks. The return format can be of two different formats:

1. A simple structure `<value1>:<value2>:etc...`

2. A structure array `<value1>:<value2>;<value1>:<value2>;etc...`

## AirVent.Infos

Return structure array:

[Array] 1:BlockName(string) 2:CanPressurize(bool) 3:Depressurize(bool) 4:Status(string) 5:Ratio(num) 6:Percent(num) (Status: Depressurized|Depressurizing|Pressurized|Pressurizing)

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

