Action messages are messages that will trigger something on the device and/or actuators.
The parameters are:
* **action** - Defines an action [Insert link to all the actions]
* **actuators** - List of the actuators containing id and speed.

Running actuators:
To:  
/device/[device id]/
Example: 
```
{
"action": "move",
"actuators": [
   {"id": 4, "speed": -50 },
   {"id": 2, "speed": 70 }
]}
```
Speed is set in percentages (between -100 and 100)
Minus speed is backwards.
