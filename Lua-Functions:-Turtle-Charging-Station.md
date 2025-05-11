Note: Besides having its own functions the turtle charging station can also use ComputerCraft `inventory` and `energy_storage` peripherals. Check the [CC: Tweaked wiki](https://tweaked.cc/) for documentation on them.
### Lua methods:

#### `isEnabled()`
Checks whether the turtle charging station is currently enabled
(stations can be disabled by giving them a redstone signal). 
- **Returns:** `boolean` Wether the charging station is enabled.

Example:
```lua
local station = peripheral.find("turtle_charging_station")
local enabled = station.isEnabled()
print("Enabled:", enabled)
```
Output:
```
Enabled: true
```
---
#### `isCharging()`
Checks whether the turtle charging station is currently charging at least one turtle.
- **Returns:** `boolean` Wether the station is actively charging.

Example:
```lua
local station = peripheral.find("turtle_charging_station")
local charging = station.isCharging()
print("Charging:", charging)
```
Output:
```
Charging: true
```
---
#### `getSide(side)`
Returns data about the turtle on the specified side of the station, if there is one available.
- **Parameters:**
  - `side`: `string` A string representing the side to query (e.g., `"north"`, `"south"`,`"east"`, `"west"`, `"up"`, `"down"`).
- **Returns:** `table|nil` The data associated with the given side, or `nil` if no data is available.

Example Usage:
```lua
local station = peripheral.find("turtle_charging_station")
local data = station.getSide("north")
print(textutils.serialize(data))
```
Output:
```
{
  name = "Turtle1"
  fuelLevel = 1000
}
```
---
#### `getSides()`
Returns data about the turtles on all sides of the station that have data available.
- **Returns:** `table|nil` A `table` where each side is represented as a key (e.g., `"north"`, `"south"`, etc.), and the associated data for that side as the value. If no turtle is found, returns `nil`.

Example Usage:
```lua
local station = peripheral.find("turtle_charging_station")
local sides = station.getSides()
print(textutils.serialize(sides))
```
Output:
```
{
  north = {
    name = "Turtle1",
    fuelLevel = 1000
  },
  east = {
    name = "Turtle2",
    fuelLevel = 800
  }
}
```
