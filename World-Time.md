World Time is a scripter utility procedure which returns the time of the world given. 

It supports 12 hour and 24 hour time format. Optionally it displays the time period.

1. The first argument must be a world. 
2. The second must be either 12 or 24 depending on what time format you want. 
3. The last one is a boolean which is optional, if set to true the time period will be shown.

Examples:

|Tag|Returns|
|---|-------|
|`<proc[world_time].context[<player.world>\|12\|true]>`|`02:10AM Night`|
|`<proc[world_time].context[<player.world>\|12]>`|`02:10AM`|
|`<proc[world_time].context[<player.world>\|24\|true]>`|`18:03 Day`|
|`<proc[world_time].context[<player.world>\|24]>`|`18:03`|