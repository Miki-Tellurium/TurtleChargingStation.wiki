### Lua methods:

#### `getCharge()`
Returns the current internal charge level of the dynamo.
- **Returns:** `number` The current internal charge.

Example:
```lua
local dynamo = peripheral.find("thundercharge_dynamo")
local charge = dynamo .getCharge()
print("Internal charge:", charge)
```
Output:
```
Internal charge: 120
```
---
#### `isPowered()`
Checks whether the dynamo is currently powered (its charge is higher than 0).
- **Returns:** `boolean` Wether the dynamo is powered.

Example Usage:
```lua
local dynamo = peripheral.find("thundercharge_dynamo")
local powered = dynamo .isPowered()
print("Dynamo powered:", powered)
```
Output:
```
Dynamo powered: true
```
