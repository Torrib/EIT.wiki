Action messages are messages that will trigger something on the device and/or actuators.

### Move actuators
Moves a set of actuators  

Example 
```
{
"action": "move",
"actuators": [
   {"id": 4, "speed": -50 },
   {"id": 2, "speed": 70 }
]}
```
**Note:** Speed is a value between -100 and 100. -100 is max reverse and 100 is max speed.

### Set actuator position  
Sets the actuators to the given positions.  
{
"action": "setPosition",
"actuators": [
   {"id": 4, "position": 240 },
   {"id": 2, "position": 20 }
]}
```
**Note:** Max is 325