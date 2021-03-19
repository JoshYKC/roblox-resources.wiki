## ZonePlus v2
Construct dynamic zones and effectively determine players and parts within their boundaries.

* **Forum link:** [ZonePlus Roblox forum](https://devforum.roblox.com/t/zoneplus-v2-construct-dynamic-zones-and-effectively-determine-players-and-parts-within-their-boundaries/1017701)
* **API documentation link:** [ZonePlus Documentation](https://1foreverhd.github.io/ZonePlus/#summary)

![](https://doy2mn9upadnk.cloudfront.net/uploads/default/original/4X/5/4/1/541a9006bd96ef2f47b5d2da99e4d8de3c540720.gif)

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