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



------

### 2. IEC 61850 MMS Protocol Background Knowledge

The IEC 61850 is an international standard series developed for communication and automation in electrical power utility systems, particularly substations. An important feature of IEC 61850 is its standardized the information model. Instead of exposing device parameters only as vendor-specific registers or memory addresses, an IEC 61850-compatible IED organizes its information into logical devices, logical nodes, data objects and data attributes. So the OT devices with the IEC61850 supported provide a consistent way for the other client applications, such as SCADA systems and engineering tools, to access information from different devices.

#### 2.1 IEC 61850 MMS Protocol Packet Structure

The Manufacturing Message Specification (MMS defined in IEC 61850-8-1) protocol is used for client–server communication between substation devices (such as IEDs, RTUs, and SCADA gateways) over an Ethernet / TCP/IP network. Unlike time-critical GOOSE or Sampled Values (which map directly to Layer 2 Ethernet), MMS runs over the full ISO/OSI protocol stack on top of TCP/IP (typically on TCP port 102). the main packet structure is shown below:

![](doc/img/s_03.png)

The main layer's function of a IEC61850 MMS is shown below:

| **Layer / Header**                | **Typical Size** | **Key Bytes & Bits Usage**                                   |
| --------------------------------- | ---------------- | ------------------------------------------------------------ |
| **Session Layer** (ISO 8327)      | Variable         | Uses ASN.1 / ISO 8327 encoding (e.g., `CN` Connect, `AC` Accept, or Give Token / Data Transfer markers) to manage session state |
| **Presentation Layer** (ISO 8823) | Variable         | Negotiates abstract/transfer syntax (ASN.1 Basic Encoding Rules — BER) and wraps the MMS APDU |
| **MMS PDU** (ISO 9506)            | Variable         | Encoded in ASN.1 BER TLV (Tag – Length – Value): **Tag byte**: Class (2 bits: Universal/Application/Context/Private), **P/C bit** (1 bit: `0` = Primitive, `1` = Constructed), **Tag Number** (5 bits, or multi-byte if `11111`) ,  **Length byte(s)**: Short form (`bit 7 = 0`, 7-bit length) or Long form (`bit 7 = 1`, lower 7 bits = number of subsequent length bytes),  **Value**: MMS service PDU (e.g., `initiate`, `read`, `write`, `informationReport`) and data values |

When we capture a IEC61850 MMS's parameter data read message (read the value of `GGIO1$SP$IntSP1$setVal` ) from a device: 

![](doc/img/s_04.png)

For the MMS section, below is the detail functions: 

| PCAP Section                                                 | Functional Role                 | Wire/Encoding Behaviour                                      |
| ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| MMS `confirmed-RequestPDU`                                   | Confirmed client request        | ASN.1 BER context-constructed tag for a service expecting a response |
| MMS `invokeID: 11`                                           | Request/response correlation ID | Matches this `Read` request (`11`) to its corresponding `confirmed-ResponsePDU` (`invokeID: 11`) |
| MMS `confirmedServiceRequest: read (4)`                      | Service type selector           | Selects MMS **Read** service (tag `4`) to read data attributes from an IED |
| MMS `domain-specific` (`IED1LD0` / `GGIO1$SP$IntSP1$setVal`) | Target IEC 61850 data object    | Identifies logical device `IED1LD0` and item `GGIO1$SP$IntSP1$setVal` (setpoint value in `GGIO1`, `SP` functional constraint) |

#### 2.2 IEC 61850 MMS Data Model

The IEC 61850 information model uses a hierarchical structure to represent the functions and data of an electrical device. Such as the GGIO value in the previous section data reading example: 

![](doc/img/s_05.png)

The main elements include:

- **Logical Device (LD):** Represents a functional grouping of information within an IED. An IED may contain one or more logical devices.
- **Logical Node (LN):** Represents a specific function or functional component within a logical device. Examples include measurement, protection, control and general I/O functions.
- **Data Object (DO):** Represents a group of related information associated with a logical node.
- **Data Attribute (DA):** Represents an individual value or property within a data object, such as a measurement, status, description or configuration parameter.

The different logic node, the function main function and representation are: 

**XCBR** (Circuit Breaker) , **XSWI** (Switch / Disconnector),  **MMXU** (Measurement), **PDIF**(Differential Protection), **PTOC** (Time Overcurrent Protection), **PDIS** (Distance Protection), **PSCH** (Protection Scheme Communication) , **RBRF** (Breaker Failure Protection), **GAPC** (Generic Automatic Process Control), **LPHD** (Physical Device Information), **LLN0** (Logical Node Zero), **GGIO** (**Generic Process I/O** logical node)



------







Related Reference : 

- https://softwaretoolbox.com/resources/what-is-iec61850
- https://www.typhoon-hil.com/documentation/typhoon-hil-software-manual/References/iec_61850_mms_protocol.html

