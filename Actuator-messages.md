Action messages are messages that will trigger something on the device and/or actuators.

### Move actuators
Moves a set of actuators   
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
```
{
"action": "setAngle",
"actuators": [
   {"id": 4, "angle": 240 },
   {"id": 2, "angle": 20 }
]}
```
**Note:** Max angle is 300