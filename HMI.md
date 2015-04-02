# Human Machine Interface

## Overview
The HMI subsystem is in charge of relaying test progress and the test verdict to the tester. The HMI does not make any decisions. It simply displays information received from the core logic. The HMI is an Android application, compatible with devices running Android 4.0.3 onwards. Development was carried out on a Nexus 7 running Android 5.0.

***

## HMI and TTworkbench Communication

The HMI service uses the TTman client API to communicate with the TTserver to start test cases and receive status information about test cases.
Test cases relay information to the HMI service using the `action` function. The function looks as follows for relaying progress information:

```java
action("stage:$stage,timeWindow:$timeWindow")
```

where `$stage` is an integer from 1 onwards and `$timeWindow` is an integer from 0 onwards. The current stage is passed to the service. The time window determines how long the tester has to reach the conditions to pass the current stage. A time window value of 0 indicates a test case stage that does not have a time limitation.

The HMI-service parses received information using the Java MessageFormat class.

***

## App Configuration

The App uses two configuration files, namely _sources.xml_ and _config.properties_. These files must be located in ```Android/data/com.testingtech.car2x.hmi/files/```.

The XML file is used by the App to load a list of all supported test cases. The file contents can be adjusted in order to:

* Add & remove test cases
* Group test cases
* Order test cases
* Use custom test case titles
* Use custom stage labels

The App does not validate the XML file. Validation can however be carried out externally before using the file, using the following schema:

```xml
﻿<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" elementFormDefault="qualified">
  <xs:element name="testCases">
    <xs:complexType>
      <xs:sequence>
        <xs:element ref="group" maxOccurs="unbounded"/>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
  <xs:element name="group">
    <xs:complexType>
      <xs:sequence>
        <xs:element ref="testCase" maxOccurs="unbounded"/>
      </xs:sequence>
      <xs:attribute name="name"  type="limited-string-length" use="required"/>
    </xs:complexType>
  </xs:element>
  <xs:element name="testCase">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="title" type="limited-string-length"/>
        <xs:element ref="stageLabel" maxOccurs="9"/>
      </xs:sequence>
      <xs:attribute name="id" type="test-case-id" use="required"/>
    </xs:complexType>
  </xs:element>
  <xs:element name="stageLabel">
    <xs:complexType mixed="true">
      <xs:simpleContent>
        <xs:extension base="limited-string-length">
          <xs:attribute ref="stageId" use="required"/>
        </xs:extension>
      </xs:simpleContent>
    </xs:complexType>
  </xs:element>
  <!-- declaring simple types -->
    <xs:simpleType name="test-case-id">
    <xs:restriction base="xs:string">
       <xs:pattern value="([A-Z_0-9])+"/>
    </xs:restriction>
  </xs:simpleType>
  <xs:simpleType name="limited-string-length">
    <xs:restriction base="xs:string">
      <xs:minLength value="1"/>
      <xs:maxLength value="100"/>
    </xs:restriction>
  </xs:simpleType>
    <!-- declaring custom attributes -->
  <xs:attribute name="stageId">
    <xs:simpleType>
        <xs:restriction base="xs:integer">
            <xs:minInclusive value="1"/>
            <xs:maxInclusive value="9"/>
        </xs:restriction>
    </xs:simpleType>
</xs:attribute>
</xs:schema>
```

***

## App Log

The App logs status information as well as errors to a local log file. The file is called ```Log.txt``` and is located in ```Android/data/com.testingtech.car2x.hmi/files/```.

***

## Building the App

The App was developed with Android Studio v1.1. It is dependant on several JAR libraries, consisting of primarily the TTman Client API from Testing Technologies IST GmbH.

Carry out the following steps to include the libraries:

1. Create a ```libs/``` folder under the project root folder
2. Copy all dependant JARs into the created folder
3. Add the JARs to the project build path

***
