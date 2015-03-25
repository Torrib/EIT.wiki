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

To get info about the actuators send:
```
{
"action":"info",
"actuators":[
   {"id": 4, ...},
   {"id": 2, ...}
]
}
```

The return message will be on the form:
```
{
4 (id): {
"id": 4,
"goal_position": X,  
"moving_speed": X, 
"baudrate": X, 
"cw_angle_limit": X, 
"ccw_angle_limit": X,
"torque_limit": X,
"torque_enable": X,
"max_torque": X,
"temperature_limit": X,
"led": X,
"high_voltage_limit": X,
"low_voltage_limit": X,
"model_number": X,
"current_position": X,
"moving": X,
"current_load": X,
"current_speed": X,
"current_temperature": X,
"current_voltage": X,
"firmware_version": X,
"alarm_led": X,
"alarm_shutdown": X},
}
```

With one entry for each actuator requested (indexed by id).