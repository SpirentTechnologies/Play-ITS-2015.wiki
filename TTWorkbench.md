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

Every subtask of a testcase represents a test state.

Testing steering wheel angle sensor
Insert key and change to ignition state “accessory” (ignition_status “accessory”)
Turn the wheel most left
Turn the wheel most right
Return the wheel to the middle state
Testing headlamp status
Insert key and change to ignition state “run”
Turn the headlamp off (optional)
Turn the headlamp on
Turn the headlamp off
Testing engine speed
Insert key and change to ignition state “start”
Set to gear level “N” ; no gear
Press the gas pedal und keep the engine speed over 2500 rpm for more the 10 seconds
Release the gas pedal
Testing full brake with speed over 60 km/h 
Insert key and change to ignition state “start”
Speed up to over 60 km/h 
Keep speed for 10 sec and full brake (pedal status )
Testing open door with speed over 50 km/h (release maybe Car2x message ?)
Insert key and change to ignition state “start”
Speed up to over 50 km/h
Carefully open the door on driver side
Close door
Activate hand brake (already existing app task)
Insert key and change to ignition state “accessory”
Release hand brake (optional)
Activate hand brake
Speed up and slow down to 30 km/h
Insert key and change to ignition state “start”
Speed up to 50 km/h
Slow down to under 30 km/h
Keep speed between 10 and 30 km/h for 5 seconds
Simple speed up and stop
Insert key and change to ignition state “start”
Speed up to 30 km/h
Slow down to 0 km/h
Activate hand brake
Pull key
Reverse
Insert key and change to ignition state “start”
Change to gear reverse
Speed up to about 10 km/h
Hold the speed for 10 sec
Slow down and stop
