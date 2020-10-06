# Client-side / Server-side
## Init
```lua
local ped = Ped(
    newPed,       -- boolean
    model/entity, -- string/number
    pedType,      -- number [0-29]
    x,            -- number
    y,            -- number
    z,            -- number
    heading,      -- number
    isNetwork     -- boolean
)
```
## Example
```lua
--
-- Creating a new ped and setting inside vehicle
--
local ped = Ped(
    true,                   -- new ped?
    'a_m_m_fatlatin_01',    -- model
    0.0,                    -- x
    0.0,                    -- y
    0.0,                    -- z
    0.0,                    -- w
    true                    -- is network?
)

-- previously created vehicle
vehicle:SetPedInside(ped, -1)
```