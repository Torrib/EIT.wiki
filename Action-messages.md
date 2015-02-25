Action messages are messages that will trigger something on the device and/or actuators.
The parameters are:
* **action** - Defines an action [Insert link to all the actions]
* **actuators** - List of the actuators containing: id, speed and direction

Running actuators:
Example: 
```
{
"action": "move",
"actuators": [
   {"id": 4, "speed": 50, "direction": "clockwise" }
   {"id": 2, "speed": 70, "direction": "counterclockwise" }
]}
```
**NB**: Speed is set in percentages (between 0 and 100)
