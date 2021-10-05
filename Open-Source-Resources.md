## ZonePlus v2
Construct dynamic zones and effectively determine players and parts within their boundaries.

* **Forum link:** [ZonePlus Roblox forum](https://devforum.roblox.com/t/zoneplus-v2-construct-dynamic-zones-and-effectively-determine-players-and-parts-within-their-boundaries/1017701)
* **API documentation link:** [ZonePlus Documentation](https://1foreverhd.github.io/ZonePlus/#summary)

![](https://doy2mn9upadnk.cloudfront.net/uploads/default/original/4X/5/4/1/541a9006bd96ef2f47b5d2da99e4d8de3c540720.gif)

Sample Snippets
Player enters zone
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

Item/object enters zone (v3)
```lua
-- This constructs a zone based upon a region, tracks a Zombie NPC, then listens for when the item (aka the Zombie) enters and exits the zone.
local zoneCFrame = CFrame.new()
local zoneSize = Vector3.new(100, 100, 100)
local zone = Zone.fromRegion(zoneCFrame, zoneSize)

zone.itemEntered:Connect(function(item)
    print(("%s entered the zone!"):format(item.Name))
end)

zone.itemExited:Connect(function(item)
    print(("%s exited the zone!"):format(item.Name))
end)

zone:trackItem(workspace.ZombieNPC)
```

Item/object enters zone once
```lua
-- This is a one-time use method which calls the given function when the given item enters the zone
local item = character:FindFirstChild("HumanoidRootPart")
zone:onItemEnter(item, function()
    print("The item has entered the zone!"))
end)
```