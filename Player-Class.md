# Client-side
## Init
```lua
local player = Player(
    source    -- number, the player server id, this can be -1 for self player or >0
)
```

## Example
```lua
--
-- Getting the player position and name
--
local player = Player(-1)

print('Player name', player:GetName())
print('Player position', tostring(player:GetPosition()))
```
# Server-side
## Init
```lua
local player = Player(
    source    -- number, the player server id
)
```
## Example
```lua
--
-- Getting the player position and vehicle
-- then deleting the vehicle
--
local player = Player(source)
local playerPosition = player:GetPosition()
if player:IsInVehicle() then
    local playerVehicle = player:GetVehicleSitting()
    playerVehicle:Delete()
else
    local playerVehicle = player:GetLastVehicle()
    playerVehicle:Delete()
end
```