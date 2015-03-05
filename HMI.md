# Human Machine Interface

## Overview
The HMI subsystem consists of two primary components, namely the _HMI-Service_ and the _HMI-App_. The _HMI-Service_ is a standalone Java application that communicates with the _TTman_ server to manage test cases. The _HMI-App_ is an Android application. The _HMI-Service_ and _HMI-App_ communicate via Java sockets.

## Test case control
The tester is the user of the system and controls which test case is to be executed. The tester selects a test case through the _HMI-App_ and starts it. This information is then relayed to the _Core's_ business logic via the _HMI-Service_. The tester can also terminate or restart tests.

The following message format is sent from the client to the server:

| Variable name | Value |
| --- | --- |
| testCaseId | e.g. TC_VEHICLE_SPEED_OVER_50 |
| timestamp | YYYY-MM-dd HH:mm:ss |
| command | start or stop |

Any test case control message leads to an acknowledgement being sent back from the server to the client, with the following format:

| Variable name | Value |
| --- | --- |
| testCaseId | e.g. TC_VEHICLE_SPEED_OVER_50 |
| timestamp | YYYY-MM-dd HH:mm:ss |
| response | ACK |

## Test case status
Once a test case has started, the _HMI-Service_ pushes event notifications originating from the _Core_ to the _HMI-App_. Notifications consist of either verdict or non-verdict test status information. Non-verdict information provides details of a test that is still in progress.

The following table describes the message format:
| Variable name | Value |
| --- | --- |
| testCaseId | e.g. TC_VEHICLE_SPEED_OVER_50 |
| timestamp | YYYY-MM-dd HH:mm:ss |
| statusType | verdict or non-verdict |
| status (verdict) | pass, fail or inconclusive |
| status (non-verdict) | e.g. stage1, stage2, ... |

Note that some test cases may require 1 or more conditions to be fulfilled. Stages are used to highlight which conditions have been met at a specific point in time.

## Test cases

### Description
Once a test case has started, the _HMI-App_ regularly polls the _HMI-Service_ to keep track of the test progress. This status information is then relayed to the tester.

### HTTP Request Method
Information related to the progress status of a test case is obtained by the client from the server using the HTTP GET request method.
The following key-value pair is sent in the URL of the GET request:
```
?TestCase=$testCase
```
where _$testCase_ is the unique identifier of the test case.
The response containing the status information is encapsulated in JSON and has the following base structure:
```JSON
{
  "TestCase": "$testCase",
  "Progress": {
    "Status": "$status",
    "Notification": "$notification"
  },
  "Metadata": {}
}
```
Explanation:

|  Key | Value(s)  | Description   |
|---|---|---|
|  $testCase | e.g. _vehicle_speed_once_  | Unique identifier of the test case  |
|  $status | _inProgress_, _done_, _failed_  | Status of the test case  |
|  $notification | e.g. _Please driver faster_ or _CAN not responding_  | Contains either an instruction or other notification for the tester if the test is in progress or an error message if the test failed  |
|  Metadata | e.g. { vehicle_speed: "50" }  | _Metadata_ contains additional information that is specific to each test case and relevant to the tester.   |

### Test Case Nr. 1: Vehicle Speed Once
#### Description
__ID__: vehicle_speed_once
This test requires the tester to reach a speed of 50 km/h with the System Under Test (SUT) i.e. the test vehicle.
#### Start Test
The client starts the test by sending a POST request with the following content:
```
TestCase=vehicle_speed_once&Action=start
```
#### Get progress
Assuming that the test is in progress and that the vehicle has a speed lower than the target speed, the response on a progress request would consist of the following information:
```JSON
{
  "TestCase": "vehicle_speed_once",
  "Progress": {
    "Status": "inProgress",
    "Notification": "Please drive faster"
  },
  "Metadata": {
    "vehicle_speed": "40"
  }
}
```
