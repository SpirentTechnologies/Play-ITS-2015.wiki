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

| # |                 Name                | Stage |             Description           |        Key      |    Value    |
|---|-------------------------------------|-------|-----------------------------------|-----------------|-------------|
| 1 | Testing steering wheel angle sensor |   1   | Change to motor state “accessory” | ignition_status | "accessory" |
|   |      |       |               |     |       |
|   |      |       |               |     |       |
|   |      |       |               |     |       |
|   |      |       |               |     |       |