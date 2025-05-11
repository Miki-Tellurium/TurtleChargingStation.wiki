## Lua methods
### Turtle Charging Station:
#### `isEnabled()`
Checks whether the turtle charging station is currently enabled
(stations can be disabled by giving them a redstone signal). 
- **Returns:** `true` if the charging station is enabled, `false` otherwise.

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
- **Returns:** `true` if the charging station is actively charging, `false` otherwise.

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
  - `side`: A string representing the side to query (e.g., `"north"`, `"south"`,`"east"`, `"west"`, `"top"`, `"bottom"`).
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




