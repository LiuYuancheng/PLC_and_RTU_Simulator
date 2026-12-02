# Python Virtual PLC/IED Simulator With IEC 61850 MMS Communication Support for OT Cyber Twin Development

**Project Design Purpose** : In this project, I extended my previous [Python-based Virtual PLC/RTU/MU/IED Simulator Library](https://www.linkedin.com/pulse/python-virtual-plc-rtu-simulator-yuancheng-liu-elkgc) by introducing support for the IEC 61850 MMS (Manufacturing Message Specification) communication protocol. The original simulator library provides communication interfaces for industrial control systems using protocols includes `Modbus-TCP`, `Siemens-S7Comm`, `MQTT`, `IEC60870-5-104`, `BACnet`, `OPCUA-TCP` and `IEEE 1815-2021 DNP3.0`. After integrating IEC 61850 MMS communication capabilities, the simulator can expose simulated IED data attributes and exchange measurement, status and control-related information with external SCADA systems, HMI applications and other OT components, then it can be used for developing virtual representations of real-world industrial devices, such as WAGO PLCs (e.g., PFC100 and PFC200 series), within a software-based OT Cyber Twin environment.

The implementation consists of two main components:

- **IEC 61850 MMS Comm Library** : The library provides the minimal, dependency-free fundamental communication functions required for establishing IEC 61850 MMS client-server associations using Python's standard libraries (`socket` + `struct`). The lib is full compatible for Windows, Linux and macOS and does not require a C/C++ compiler, external IEC 61850 SDK or specialized development toolchain.
- **PLC/IED Simulator Framework** : The framework provides simulation layer for modelling operational behaviours of industrial OT field devices via VM/Docker. The framework allows multiple virtual OT devices to be instantiated and integrated into a larger OT Cyber Twin environment by processing  IEC 61850 MMS data exchange requests, interface with physical-world simulation modules, and executing the user-defined control logic. 

```python
# Author:      Yuancheng Liu
# Created:     2026/11/24
# Version:     v_0.0.2
# Copyright:   Copyright (c) 2026 Liu Yuancheng
# License:     MIT License
```

**Table of Contents** 

[TOC]

------

### 1. Project Introduction

There are several different type of good Python IEC61850 lib such as the [MZ-libiec61850](https://github.com/mz-automation/libiec61850) or [iec61850](https://pypi.org/project/iec61850/) which provides the full or part function of the IEC61850 MMS communication, but most of the them needs the  C/C++ or require platform-specific development environments, compilers, SDKs, or additional dependencies. This can make them less convenient when the primary objective is to quickly deploy a lightweight protocol simulator across different cyber-range nodes or virtual machines. 

The main objective of this project is to implement the MMS communication protocol from scratch using Python's standard library, for building the software based cyber twin system, allowing the PLC/IED simulation program to use its MMS server and client function to connection on , enabling two-way communication on Windows, Linux and macOS based VM without requiring external IEC 61850 libraries, C++ compilers or specialized protocol SDKs. The use case of the server and client module integrated in each components in the cyber twin system is shown in the below diagram:

![](doc/img/s_02.png)

As part of software based PLC simulation Library, the lib module need to provide below features: 

- **Dependency-free implementation:** Use Python standard libraries such as `socket`, `struct`, `threading` and `socketserver`. 
- **Cross-platform compatibility:** Support Windows, Linux and macOS.
- **MMS Client-server architecture:** Provide both MMS client and MMS server implementations.
- **IEC 61850 data access:** Support reading and writing IED data attributes from internal (process level) and external (network level). 
- **IED simulation:** Provide an internal data model for simulating IEC61850 logical devices and logical node attributes.
- **Protocol transparency:** Construct and decode protocol messages directly using BER encoding and parsing.
- **Concurrent communication:** Allow multiple clients to connect to the server through independent threads.

>  Important note : the library implements a subset of the IEC 61850 MMS communication stack. It is not a complete IEC 61850 implementation covering all IEC 61850 services and profiles.





