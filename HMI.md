# Human Machine Interface

## Overview
The HMI subsystem consists of two primary components, namely the _HMI-Service_ and the _HMI-App_. The _HMI-Service_ is a sub component of the TTCN-3 _Tester_ of this project. It uses the HTTP Plugin to act as a HTTP server. The _HMI-App_ is an Android application and acts as a HTTP client.

## Test Case Control

### Description
The tester is the user of the system and controls which test case is to be executed. The tester selects a test case through the _HMI-App_. This information is then relayed to the _Tester's_ business logic via the _HMI-Service_. The tester can also terminate or restart tests.

### HTTP Request Method
Actions related to the controlling of test cases are transported from the client to the server using the HTTP POST request method. Such information is submitted using the application/x-www-form-urlencoded content type.
The following key-value pair is used:
```
TestCase=$testCase&Action=$action
```
where _$testCase_ is the unique identifier of the test case and _$action_ is either _start_, _stop_ or _restart_.

## Test Cases

### Description
Once a test case has started, the _HMI-App_ regularly polls the _HMI-Service_ to keep track of the test progress and result. This information is then relayed to the tester.

### HTTP Request Method
Information related to the progress of a test case is obtaining by the client from the server using the HTTP POST request method.

### Test Case Nr. 1: Vehicle Speed Once