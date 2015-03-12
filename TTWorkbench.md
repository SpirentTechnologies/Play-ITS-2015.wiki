# TTWorkbench Component

## Description
The TTWorkbench component is the main component, which contains the logical rules for the test cases. It consists of the testcase management tool TTman and a group of testcases which are defined in TTCN-3. On one side the testcases communicate with the [Filter](https://github.com/TestingTechnologies/Play-ITS-2015/wiki/Filterer), which return requested values. 
On the other side TTman communicates with the HMI, which delegates orders of the main component to the user. Additionally the user can choose in the HMI which test case will be executed. So the comunication between main component and HMI is bidirectional.
Internally the testcases inform TTman over their status by actions.

##Filter Communication
### Request

As request a TTCN-3 record is created. This record is parsed to an universal JSON message by an external plug-in and send to the Filter. The request record contains following parameters:

| type          | Key       | Comment          |
|---------------|-----------|------------------|
| charstring    | reqType   | "start" or "stop"|
| reqData[]     | reqData   | list of reqData  |

The type reqData is an own defined data type record:


| type          | Key       | Comment   |
|---------------|-----------|-----------|
| charstring    | key       |           |
| integer       | intervall | optional  |
 


### Response 

As response the Filter sends a JSON message, which is parsed to a TTCN-3 record by an external plug-in.


As response the TTworkbench receives following values:

| type          | Key       | Comment   |
|---------------|-----------|-----------|
| charstring    | OpenXCKey |           |
| charstring    | OpenBD2Key|           |
| union         | valueA    |           |
| boolean       | valueB    | optional  |
| timeStamp     | timeStamp |           |

## HMI communication
The communication with the HMI is done by the component TTman. At the beginning TTman is started by the HMI. TTman receives the testcase selection from the HMI and executes the specific testcase. 
 After the execution and validation the result is returned by actions:

`action("verdict:" & int2str(f_verdictToInt(v_ret)));`

## Test Case
Here we list a bunch of test cases we defined. Our first "Hello World" test case is an easy check whether the driver speed up the car to more than 50 km/h in a defined timespan.

| # |                 Name                | Stage |             Description           |        Key      |    Value    | Timespan |
|---|-------------------------------------|-------|-----------------------------------|-----------------|-------------|-------|
| 1 | Testing steering wheel angle sensor |   1   | Change ignition state to “accessory” | ignition_status | "accessory" | |
|  |  |   2   | Turn the wheel most left | steering_wheel_angle  | -600° | |
|  |  |   3   | Turn the wheel most right | steering_wheel_angle  | +600° | |
|  |  |   4   | Return the wheel to the middle state | steering_wheel_angle  | -90° - +90°  | |
| 2 | Testing headlamp status|   1   | Change ignition state to “run” | ignition_status | "run" | |
|  |  |   2   | Turn the headlamp off (optional) | headlamp_status   | False | |
|  |  |   3   | Turn the headlamp on | headlamp_status   | True | |
|  |  |   4   | Turn the headlamp off | headlamp_status   | False | |
| 3 | Testing engine speed | 1  | Change ignition state to “start” | ignition_status | "start" | |
|  |  |   2   | Set transmission gear position to | transmission_gear_position   | "neutral" | |
|  |  |   3  | Press gas pedal, keep engine speed over 2500 rpm for more the 10 seconds | engine_speed   | >2500 | ~10s |
|  |  |   4  | Release the gas pedal | accelerator_pedal_position   | 0% | |
| 4 | Testing full brake with speed over 60 km/h |   1   | Change ignition state to “start” | ignition_status | "start" | |
|  |  |   2   | Speed up to over 60 km/h | vehicle_speed  | >60 km/h | >10s |
|  |  |   3   | Full brake | brake_pedal_status | True |  |
| 5 | Testing open door with speed over 50 km/h  | 1  | Change ignition state to “start” | ignition_status | "start" | |
|  |  |   2   | Speed up to over 50 km/h | vehicle_speed   | >50 km/h | |
|  |  |   3   | Carefully open the door on driver side | door_status   | valueA: driver, valueB: False | |
|  |  |   4   | Close door | door_status  | valueA: driver, valueB: False | |
| 6 | Activate hand brake | 1  | Change ignition state to “accessory” | ignition_status | "accessory" | |
|  |  |   2   | Release parking brake (optional) | parking_brake_status  | False | |
|  |  |   3  | Activate parking brake | parking_brake_status  | True | |
| 7 | Speed up and slow down to 30 km/h | 1  | Change ignition state to “start” | ignition_status | "start" | |
|  |  |   2   | Speed up to 50 km/h | vehicle_speed | ~50 km/h | |
|  |  |   3   | Slow down to under 30 km/h | vehicle_speed | <30 km/h | |
|  |  |   4  | Keep speed between 10 and 30 km/h for 5 seconds | vehicle_speed | >10 AND <30 km/h | ~5s |
| 8 | Simple speed up and stop | 1  | Change ignition state to “start” | ignition_status | "start" | |
|  |  |   2   | Speed up to 30 km/h | vehicle_speed | ~30 km/h | |
|  |  |   3   | Slow down to 0 km/h | vehicle_speed | 0 km/h | |
|  |  |   4   | Activate parking brake | parking_brake_status | True | |
| 9 | Reverse | 1  | Change ignition state to “start” | ignition_status | "start" | |
|  |  |   2   | Change to gear reverse | transmission_gear_position  | "reverse" | |
|  |  |   3   | Speed up to about 10 km/h | vehicle_speed | ~10 km/h | |
|  |  |   4   | Hold the speed for 10 sec | vehicle_speed | ~10 km/h | ~10s |
|  |  |   5   | Slow down and stop | vehicle_speed | 0 km/h | |
|  |  |   6   | Activate parking brake | parking_brake_status | True | |
| 10 | Brakes efficiency | 1  | Change ignition state to “start” | ignition_status | "start" | |
|  |  |   2   | Speed up to 50 km/h | vehicle_speed  | ~50 km/h | |
|  |  |   3   | Hold the speed for 10 sec | vehicle_speed | ~50 km/h | ~10s |
|  |  |   4   | Brake fully to full stop | brake_pedal_status  | True| |
|  |  |   5   | Check the distance | odometer  | X + 50m | |