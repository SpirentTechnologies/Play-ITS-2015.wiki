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

## Test Cases
Every test cases contains a specified number of stages. Every stage defines one task for the tester. The tester gets a specific timespan to solve the task. Stages are implemented as sub functions, which receive some parameters to define the target state. These function request the Filter specifice values to know if the target states are reached.
### Test case structure
Abstract implementation of a sub function / stage
```
function f_ABSTRACT_REQUEST(p_abstract, p_variance, p_time_out){
   var verdicttype v_ret := none	
   filterPort.send(m_FilterAbstractRequestStart);
   t_TC_Global.start(p_time_out);
		
   alt {
      [] filterPort.receive(mw_FilterResponseAbstractRequest(p_abstract, p_variance)) {
          //target value reached
          v_ret := pass
      }
      [] filterPort.receive {
          //received some other thing
          v_ret := fail;
          repeat;
      }
      [] t_TC_Global.timeout {
          //time out-> stage failed
          if (v_ret != fail){ 
            v_ret := inconc;
          }
      }
  }
			
  filterPort.send(m_FilterAcceleratorPedalStop);
  if (v_ret != pass) {
	setverdict(v_ret);
	f_tearDown();
  }
  return v_ret;
  }
``` 
### Test case list
Here we list a bunch of test cases we defined. Our first "Hello World" test case is an easy check whether the driver speed up the car to more than 50 km/h in a defined timespan.

|                 Name                | S |             Description           |        Key      |    Value    | Timespan |
|-------------------------------------|---|-----------------------------------|----------------|-------------|-------|
| Test steering wheel angle |   1   | Change ignition state to “accessory” | ignition_status | "accessory" |40 s|
|  |   2   | Turn the wheel most left | steering_wheel_angle  | -600° | 20 s|
|  |   3   | Turn the wheel most right | steering_wheel_angle  | +600° | 20 s|
|  |   4   | Return the wheel to the middle state | steering_wheel_angle  | -90° - +90°  | 20 s|
| Test open door with speed over 50 km/h  | 1  | Change ignition state to “start” | ignition_status | "start" | 40 s|
|  |   2   | Speed up to over 50 km/h | vehicle_speed   | >50 km/h | 60 s|
|  |   3   | Carefully open the door on driver side | door_status   | valueA: driver, valueB: True | 30 s|
|  |   4   | Close door | door_status  | valueA: driver, valueB: False | 30 s|
| Test headlamp status|   1   | Change ignition state to “run” | ignition_status | "run" | 40 s|
|  |   2   | Turn the headlamp off (optional) | headlamp_status   | False | 20 s|
|  |   3   | Turn the headlamp on | headlamp_status   | True | 20 s|
|  |   4   | Turn the headlamp off | headlamp_status   | False | 20 s|
| Test engine rotation speed | 1  | Change ignition state to “start” | ignition_status | "start" | 40 s|
|  |   2   | Set transmission gear position to | gear_lever_position   | "neutral" | 20 s|
|  |   3  | Press gas pedal, keep engine speed over 2500 rpm for more than 10 seconds | engine_speed   | >2500 | 60 s |
|  |   4  | Release the gas pedal | accelerator_pedal_position   | 0% | 20 s |
| Test full brake with speed over 60 km/h |   1   | Change ignition state to “start” | ignition_status | "start" | 40 s |
|  |   2   | Speed up to over 60 km/h | vehicle_speed  | >60 km/h | 60s |
|  |   3   | Full brake | brake_pedal_status | True | 30 s |
| Activate parking brake | 1  | Change ignition state to “accessory” | ignition_status | "accessory" | 40 s |
|  |   2   | Release parking brake (optional) | parking_brake_status  | False | 20 s |
|  |   3  | Activate parking brake | parking_brake_status  | True | 20 s |
| Speed up to 50 & slow down to 30 km/h | 1  | Change ignition state to “start” | ignition_status | "start" | 40 s|
|  |   2   | Speed up to 50 km/h | vehicle_speed | ~50 km/h | 60 s |
|  |   3   | Slow down to under 30 km/h | vehicle_speed | <30 km/h | 60 s |
|  |   4  | Keep speed between 10 and 30 km/h for 5 seconds | vehicle_speed | >10 AND <30 km/h | 60s |
| Speed up to 30 & stop | 1  | Change ignition state to “start” | ignition_status | "start" | 40 s |
|  |   2   | Speed up to 30 km/h | vehicle_speed | ~30 km/h | 60 s |
|  |   3   | Slow down to 0 km/h | vehicle_speed | 0 km/h | 60 s |
|  |   4   | Activate parking brake | parking_brake_status | True | 20 s |
| Drive in reverse | 1  | Change ignition state to “start” | ignition_status | "start" | 40 s |
|  |   2   | Change to gear reverse | gear_lever_position | "reverse" | 20 s |
|  |   3   | Speed up to about 10 km/h | vehicle_speed | ~10 km/h | 40 s |
|  |   4   | Hold the speed for 10 sec | vehicle_speed | ~10 km/h | 40s |
|  |   5   | Slow down and stop | vehicle_speed | 0 km/h | 40 s |
|  |   6   | Activate parking brake | parking_brake_status | True | 20 s |
| OBD2 testcase | 1  | Change ignition state to “start” | battery_status | "12.0" | 40 s|
|  |   2   | Speed up the engine to 2500 | engine_speed  | 2500 rpm | 40 s |