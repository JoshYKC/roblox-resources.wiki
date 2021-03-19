## ZonePlus v2
Construct dynamic zones and effectively determine players and parts within their boundaries.

* **Forum link:** [ZonePlus Roblox forum](https://devforum.roblox.com/t/zoneplus-v2-construct-dynamic-zones-and-effectively-determine-players-and-parts-within-their-boundaries/1017701)
* **API documentation link:** [ZonePlus Documentation](https://1foreverhd.github.io/ZonePlus/#summary)

![](https://doy2mn9upadnk.cloudfront.net/uploads/default/original/4X/f/a/c/facdfea262dcb18d6aa1f1e1205863f39bfe5e66.gif)

Sample Snippets

```lua
-- Assuming Zone script is in replicated storage
local Zone = require(game:GetService("ReplicatedStorage").Zone)
local zoneGroup = script.Parent
local zone = Zone.new(zoneGroup)

zone.playerEntered:Connect(function(player)
	print(player.Name.." has entered the zone")
end)

zone.playerExited:Connect(function(player)
	print(player.Name.." has exited the zone")
end)
```