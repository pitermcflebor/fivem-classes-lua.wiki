# Client-side
## Init
```lua
local player = Player(
    source    -- number, this can be -1 for self player or >0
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