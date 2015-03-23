# Human Machine Interface

## Overview
The HMI subsystem consists of two primary components, namely the _HMI-Service_ and the _HMI-App_. The _HMI-Service_ is a standalone Java application that communicates with the _TTman_ server to manage test cases. The _HMI-App_ is an Android application. The _HMI-Service_ and _HMI-App_ communicate via Java sockets.

***

## HMI service and HMI app

### Test case control
The tester is the user of the system and controls which test case is to be executed. The tester selects a test case through the _HMI-App_ and starts it. This information is then relayed to the _Core's_ business logic via the _HMI-Service_. The tester can also terminate or restart tests.

The following message format is sent from the client to the server:

| Variable name | Type | Value |
| --- | --- | --- |
| testCaseId | String | e.g. "TC_VEHICLE_SPEED_OVER_50" |
| command | String | "start" or "stop" |

Any test case control message leads to an acknowledgement being sent back from the server to the client, with the following format:

| Variable name | Type | Value |
| --- | --- | --- |
| testCaseId | String | e.g. "TC_VEHICLE_SPEED_OVER_50" |
| timestamp | timestamp | YYYY-MM-dd HH:mm:ss |
| response | String | "ACK" |

The timestamp exists solely for development purposes.

### Test case status
Once a test case has started, the _HMI-Service_ pushes event notifications originating from the _Core_ to the _HMI-App_. Notifications consist of either verdict or non-verdict test status information. Non-verdict information provides details of a test that is still in progress.

The following table describes the message format:

| Variable name | Type | Value |
| --- | --- | --- |
| testCaseId | String | e.g. "TC_VEHICLE_SPEED_OVER_50" |
| timestamp | timestamp | YYYY-MM-dd HH:mm:ss |
| statusType | String |  "verdict" or "stage" |
| status (verdict) | integer | 1 (pass), 0 (fail) or -1 (inconclusive) |
| status (stage) | e.g. 1 (stage 1), 2 (stage 2), ... |

Note that some test cases may require 1 or more conditions to be fulfilled. Stages are used to notify the tester which stage is currently active i.e. needs to be completed. Furthermore, the timestamp is assigned by the _HMI-Service_ and not the _Core_.

The statusType and status information is provided by the _Core_ to the _HMI-Service_.

***

## HMI service and CoreTestLogic
The HMI service uses the TTman client API to communicate with the TTserver to start test cases and receive status information about test cases.
Test cases relay information to the HMI service using the `action` function. The function looks as follows for relaying progress information:

```java
action("stage:$stage,timeWindow:$timeWindow")
```

where `$stage` is an integer from 1 onwards and `$timeWindow` is an integer from 0 onwards. The current stage is passed to the service. The time window determines how long the tester has to reach the conditions to pass the current stage. A time window value of 0 indicates a test case stage that does not have a time limitation.

Here is the function used for relaying verdict information:


```java
action("verdict:$verdict")
```
where `$verdict` can have the integer values 1 (for pass), 0 (for fail) and -1 (for inconclusive).

The HMI-service parses received information using the Java MessageFormat class.

***

## Test cases

### TC_VEHICLE_SPEED_OVER_50

#### Description
This simple test case only has a single stage, namely to reach 50 km/h. The test window (time the tester has to complete the test case) is currently set to 10 seconds for development purposes.

#### Start test case

| Variable name | Value |
| --- | --- |
| testCaseId | "TC_VEHICLE_SPEED_OVER_50" |
| timestamp | 2015-03-05 12:22:40 |
| command | "start" |

#### Test case status (stage)

| Variable name | Value |
| --- | --- |
| testCaseId | "TC_VEHICLE_SPEED_OVER_50" |
| timestamp | 2015-03-05 12:22:45 |
| statusType | "stage" |
| status | 1 |

#### Test case status (verdict)

| Variable name | Value |
| --- | --- |
| testCaseId | "TC_VEHICLE_SPEED_OVER_50" |
| timestamp | 2015-03-05 12:22:58 |
| statusType | "verdict" |
| status | 1 |

***
