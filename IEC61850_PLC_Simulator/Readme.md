# Python Virtual PLC/IED Simulator With IEC 61850 MMS Communication Support for OT Cyber Twin Development

**Project Design Purpose** : In this project, I extended my previous [Python-based Virtual PLC/RTU/MU/IED Simulator Library](https://www.linkedin.com/pulse/python-virtual-plc-rtu-simulator-yuancheng-liu-elkgc) by introducing support for the IEC 61850 MMS (Manufacturing Message Specification) OT communication protocol. The original simulator library provides communication interfaces for industrial control systems simulation using protocols includes `Modbus-TCP`, `Siemens-S7Comm`, `MQTT`, `IEC60870-5-104`, `BACnet`, `OPCUA-TCP` and `IEEE 1815-2021 DNP3.0`. After integrating `IEC 61850 MMS` communication capabilities, the simulator can expose simulated IED data attributes and exchange measurement, status and control-related information with external SCADA systems, HMI applications and other OT components, then it can be used for developing virtual representations of real-world industrial devices, such as WAGO PLCs (e.g., PFC100 and PFC200 series), within a software-based OT Cyber Twin system .

The implementation consists of two main components:

- **IEC 61850 MMS Comm Library** : The library provides the minimal, dependency-free fundamental communication functions required for establishing IEC 61850 MMS client-server associations using Python's standard libraries (`socket` + `struct`). The lib is full compatible for Windows, Linux and macOS and does not require a C/C++ compiler, external IEC 61850 SDK or specialized development toolchain.
- **PLC/IED Simulator Framework** : The framework provides simulation layer for modelling the operational behaviours of industrial OT field devices via VM/Docker. The framework allows multiple virtual OT devices to be instantiated and integrated into a larger OT Cyber Twin environment by processing IEC 61850 MMS data exchange requests, interface with physical-world simulation modules, and executing the user-defined control logic. 

```python
# Author:      Yuancheng Liu
# Created:     2026/11/24
# Version:     v_0.0.3
# Copyright:   Copyright (c) 2026 Liu Yuancheng
# License:     MIT License
```

**Table of Contents** 

[TOC]

- [Python Virtual PLC/IED Simulator With IEC 61850 MMS Communication Support for OT Cyber Twin Development](#python-virtual-plc-ied-simulator-with-iec-61850-mms-communication-support-for-ot-cyber-twin-development)
    + [1. Project Introduction](#1-project-introduction)
      - [1.1 MMS Client-Server for Cyber Twin](#11-mms-client-server-for-cyber-twin)
      - [1.2 Lib Main Features and Functions](#12-lib-main-features-and-functions)
    + [2. IEC 61850 MMS Protocol Background Knowledge](#2-iec-61850-mms-protocol-background-knowledge)
      - [2.1 IEC 61850 MMS Protocol Packet Structure](#21-iec-61850-mms-protocol-packet-structure)
      - [2.2 IEC 61850 MMS Data Object Structure](#22-iec-61850-mms-data-object-structure)
    + [3. Design of Virtual IEC61850 MMS PLC Simulator](#3-design-of-virtual-iec61850-mms-plc-simulator)
      - [3.1 Main MMS Basic Function Modules Design](#31-main-mms-basic-function-modules-design)
      - [3.2 MMS Client and Server Module Design](#32-mms-client-and-server-module-design)
      - [3.3 PLC Simulator Framework Cyber-Twin Integration](#33-plc-simulator-framework-cyber-twin-integration)
    + [4. Use and Configuration Example](#4-use-and-configuration-example)
      - [4.1 Python Modules and Example Programs](#41-python-modules-and-example-programs)
      - [4.2 Implement the PLC  Module](#42-implement-the-plc--module)
      - [4.3 Implement the HMI Connector Module](#43-implement-the-hmi-connector-module)
    + [5. Related Reference](#5-related-reference)

------

### 1. Project Introduction

There are several different types of good Python IEC61850 libs such as the [MZ-libiec61850](https://github.com/mz-automation/libiec61850) or [iec61850](https://pypi.org/project/iec61850/) which provides the full or part function of the IEC61850 MMS communication, but most of the them needs the  C/C++ or require platform-specific development environments, compilers, SDKs, or additional dependencies. This can make them less convenient when people wants to quickly deploy a lightweight protocol simulator across different cyber-range nodes or virtual machines. 

The main objective of this project is to implement the IEC61850 MMS communication protocol from scratch using Python's standard library, for building the software based cyber twin system, allowing the different PLC/RTU/IED/MU simulation program to use its MMS server and client function to connection on , enabling two-way communication on Windows, Linux and macOS based VM without requiring external IEC 61850 libraries, C++ compilers or specialized protocol SDKs.

#### 1.1 MMS Client-Server for Cyber Twin

MMS is an application-layer messaging protocol originally standardized in ISO 9506. In IEC 61850 systems (such as a digital twin or cyber twin system), it provides services that allow client applications to access and manage data exposed by an IED device ( via MMS server). The use case example of the server and client module integrated in each components in the cyber twin system is shown in the below diagram:

![](doc/img/s_02.png)

- **MMS Server:** Runs on an IED/PLC/RTU/MU/SensorNode or virtual devices and exposes its logical devices, data objects and attributes to the SCADA network or higher layer wireless network.
- **MMS Client:** Runs on a SCADA system, HMI, engineering workstation or another application that needs to access the IED's information.

#### 1.2 Lib Main Features and Functions 

As part of software based PLC simulation Library, the lib module need to provide below features: 

- **Dependency-free implementation:** Only use Python standard libraries such as `socket`, `struct`, `threading` and `socketserver`. 
- **Cross-platform compatibility:** Support different platforms include Windows, Linux and macOS.
- **MMS Client-server architecture:** Provide both MMS client and server implementations.
- **IEC 61850 data access:** Support reading and writing IED data attributes from internal (process level) and external (network level). 
- **IED/PLC simulation:** Provide an internal data model for simulating IEC61850 logical devices and logical node attributes.
- **Protocol transparency:** Construct and decode protocol messages directly using BER encoding and parsing.
- **Concurrent communication:** Allow multiple clients to connect to the server through independent threads.

>  Important note : the library implements a subset of the IEC 61850 MMS communication stack. It is not a complete IEC 61850 implementation covering all IEC 61850 services and profiles.



------

### 2. IEC 61850 MMS Protocol Background Knowledge

The IEC 61850 is an international standard series developed for communication and automation in electrical power utility systems, particularly substations. An important feature of IEC 61850 is its standardized the information model : Instead of exposing device parameters only as vendor-specific registers or memory addresses, an IEC 61850-compatible IED organizes its information into logical devices, logical nodes, data objects and data attributes. So the OT devices with the IEC61850 supported provide a consistent way for the other client applications, such as SCADA systems and engineering tools, to access information from different devices.

#### 2.1 IEC 61850 MMS Protocol Packet Structure

The Manufacturing Message Specification (MMS defined in IEC 61850-8-1) protocol is used for client–server communication between substation devices (such as IEDs, RTUs, and SCADA gateways) over an Ethernet / TCP/IP network. Unlike time-critical GOOSE (which map directly to Layer 2 Ethernet), MMS runs over the full ISO/OSI protocol stack on top of TCP/IP (typically on TCP port 102). The main IEC 61850-8-1 MMS packet structure is shown below:

![](doc/img/s_03.png)

The main layer's function of a IEC61850 MMS is shown below :

| **Layer / Header**                | **Typical Size** | **Key Bytes & Bits Usage**                                   |
| --------------------------------- | ---------------- | ------------------------------------------------------------ |
| **Session Layer** (ISO 8327)      | Variable         | Uses ASN.1 / ISO 8327 encoding (e.g., `CN` Connect, `AC` Accept, or Give Token / Data Transfer markers) to manage session state |
| **Presentation Layer** (ISO 8823) | Variable         | Negotiates abstract/transfer syntax (ASN.1 Basic Encoding Rules — BER) and wraps the MMS APDU |
| **MMS PDU** (ISO 9506)            | Variable         | Encoded in ASN.1 BER TLV (Tag – Length – Value): **Tag byte**: Class (2 bits: Universal/Application/Context/Private), **P/C bit** (1 bit: `0` = Primitive, `1` = Constructed), **Tag Number** (5 bits, or multi-byte if `11111`) ,  **Length byte(s)**: Short form (`bit 7 = 0`, 7-bit length) or Long form (`bit 7 = 1`, lower 7 bits = number of subsequent length bytes),  **Value**: MMS service PDU (e.g., `initiate`, `read`, `write`, `informationReport`) and data values |

When we capture a IEC61850 MMS's parameter data read message (read the value of `GGIO1$SP$IntSP1$setVal` ) from a device used the communication module: 

![](doc/img/s_04.png)

Data can be down load from this link: [Download PCAP Link](https://github.com/LiuYuancheng/PLC_and_RTU_Simulator/blob/main/IEC61850_PLC_Simulator/doc/IEC61850_rw_example.pcapng) ,  For the MMS section, below is the detail functions: 

| PCAP Section                                                 | Functional Role                 | Wire/Encoding Behaviour                                      |
| ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| MMS `confirmed-RequestPDU`                                   | Confirmed client request        | ASN.1 BER context-constructed tag for a service expecting a response |
| MMS `invokeID: 11`                                           | Request/response correlation ID | Matches this `Read` request (`11`) to its corresponding `confirmed-ResponsePDU` (`invokeID: 11`) |
| MMS `confirmedServiceRequest: read (4)`                      | Service type selector           | Selects MMS **Read** service (tag `4`) to read data attributes from an IED |
| MMS `domain-specific` (`IED1LD0` / `GGIO1$SP$IntSP1$setVal`) | Target IEC 61850 data object    | Identifies logical device `IED1LD0` and item `GGIO1$SP$IntSP1$setVal` (setpoint value in `GGIO1`, `SP` functional constraint) |

#### 2.2 IEC 61850 MMS Data Object Structure

The IEC 61850 information object model (save in PLC/IED/RTU internal memory) uses a hierarchical structure to represent the functions and data of an electrical device. The detailed structure is shown in the below diagram and we use the GGIO value in the previous section data reading ask an example to mark the function of each section : 

![](doc/img/s_05.png)

The main elements include:

- **Logical Device (LD):** Represents a functional grouping of information within an IED. An IED may contain one or more logical devices.
- **Logical Node (LN):** Represents a specific function or functional component within a logical device. Examples include measurement, protection, control and general I/O functions.
- **Data Object (DO):** Represents a group of related information associated with a logical node.
- **Data Attribute (DA):** Represents an individual value or property within a data object, such as a measurement, status, description or configuration parameter.

The different logic node, the general function and representation are: 

**XCBR** (Circuit Breaker) , **XSWI** (Switch / Disconnector),  **MMXU** (Measurement), **PDIF**(Differential Protection), **PTOC** (Time Overcurrent Protection), **PDIS** (Distance Protection), **PSCH** (Protection Scheme Communication) , **RBRF** (Breaker Failure Protection), **GAPC** (Generic Automatic Process Control), **LPHD** (Physical Device Information), **LLN0** (Logical Node Zero), **GGIO** (Generic Process I/O logical node)



------

### 3. Design of Virtual IEC61850 MMS PLC Simulator

This section presents the detailed design of the Virtual IEC61850 MMS PLC Simulator, including its IEC61850 MMS communication modules and integration with an OT cyber-twin environment. The cyber twin system will follow the ISA-95 architecture and the PLC simulator module will be set in the level 1 : Controller LAN as shown below : 

![](doc/img/s_10.png)

#### 3.1 Main MMS Basic Function Modules Design 

The communication lib provides below basic functions : 

**3.1.1 BER encoding and decoding** 

The ASN.1 Basic Encoding Rules (BER), which are used to encode and decode MMS protocol messages to support short-form and long-form BER lengths and provides recursive protocol parsing through nested TLV(Tag-Length-Value) structures with below methods : 

- `tlv()` : Construct (encode) BER Tag-Length-Value elements. 
- `parse_tlv()` / `parse_all()` : Decode single or multiple BER element.
- `dig()` : Navigate through nested BER structures. 
- `enc_int()` : Encode integers using BER two's complement representation

**3.1.2 MMS data type conversion**

Function to conversion between Python data types and MMS data representations : 

```python
# mapping between Python data types and MMS data representations.
MMS_TYPE_ALIASES = {
    'bool': 'boolean', 'boolean': 'boolean',
    'int': 'integer', 'integer': 'integer',
    'uint': 'unsigned', 'unsigned': 'unsigned',
    'float': 'float', 'float32': 'float',
    'double': 'double', 'float64': 'double',
    'str': 'string', 'string': 'string', 'visible-string': 'string',
    'octets': 'octets', 'octet-string': 'octets',
}
```

- `normalize_type()`: Normalizes type aliases such as `int`, `float32`, `str` and `octet-string`.
- `types_compatible()`: Checks whether two MMS types are compatible.
- `encode_data()`: Converts Python values into MMS BER Data elements.
- `decode_data()`: Converts MMS Data elements into Python values.
- `format_value()`: Formats values for logging and display.
- `parse_value()`: Converts command-line text into typed Python values.

**3.1.3 Session, Presentation and ACSE (X.227)**

Function implement the protocol layers responsible for establishing, maintaining and releasing MMS communication: 

- **Session layer** : Support MMS operations include `CONNECT`, `ACCEPT`, `DATA`, `FINISH`, `DISCONNECT`
- `build_cp_type()` :  Presentation layer CP-type (connect request) carrying the ACSE AARQ (Association request).
- `build_cpa_type()` : Presentation layer CPA-type (connect accept) carrying the ACSE AARE (Association response).
- `build_pres_data()` : Presentation layer user-data (context id 3 = MMS) with the ACSE  RLRQ(Release request).
- `build_pres_acse()` : Presentation layer user-data (context id 1 = ACSE) with RLRQ/RLRE(Release response).

**3.1.4 MMS association negotiation**

Functions implements the MMS Initiate Request and Initiate Response with the default communication parameters setting Maximum MMS PDU ( 64,000 bytes), Outstanding requests (10) , Nesting level(5). 

**3.1.5 IED data model**

The server-side data objects implementation.

- **Main classes** : `Transport`, `MmsError`, `MmsAccessError`, `IedModel`, `MmsHandler` and `Iec61850MmsServer`.
- **IedModel** : Each data model contains found elements (`item_name` , `data_type`, `initial_value`, `writable_permission`) which support thread-safe data access through `threading.RLock ` and data type compatibility checking. 
- **MmsHandler** : The request handler plugin uses Python's `socketserver.BaseRequestHandler` manages individual client connections, after plug in the server's `model` (IedModel) object must be init. 

#### 3.2 MMS Client and Server Module Design  

The MMS server and client are wrapper modules of the basic function to provide the IEC61850 MMS data exchange in software function call level, the workflow is shown below. 

![](doc/img/s_06.png)

The server object will run in a sub thread of each IED/PLC/RTU/MU module and the client can run in the main thread of each console thermal or HMI to periodically fetch the data from or send the parameter change command from or to the server.

**3.2.1 IEC61850 MMS Server Module**

The server class provides the external server interface, it stand up a fake IED exposing a domain / variable data model (Default model includes standard `LLN0` variables `vendor`, `swRev`, `Beh$stVal`) and  added the Standard IEC 61850 data-access error codes returned per variable. The functions include:

| Method                           | Function                                                     |
| -------------------------------- | ------------------------------------------------------------ |
| `addModel()`                     | Register an IED and initialize standard attributes (iedName, vendorName='IDE_Simulator', version='0.0.1', state=1) |
| `addLogicNode()`                 | Add an IED variable (iedName, item, mms_type, value, writable=False) |
| `startService()`/`stopService()` | Start/Stop the MMS server.                                   |
| `getIDEModelObj()`               | Retrieve the internal IED model                              |
| `getParamterVal()`               | Retrieve a variable value (type, value)                      |
| `setParamterVal()`               | Update a variable value.                                     |

**3.2.2 IEC61850 MMS Client Module**

The client implements the data fetching interface and is designed as a reusable plug-in component that can be embedded into other Python applications. The current client API provides below primary functions:

| Method            | Function                                                     |
| ----------------- | ------------------------------------------------------------ |
| `connect()`       | Establish TCP connection and MMS association, this function need to be called once before any read or write function. |
| `read()`          | Read one IED variable with the input (domain, item)          |
| `read_many()`     | Read multiple IED variables with the input [(domain, item), ...] |
| `write()`         | Write one IED variable with the input (domain, item, mms_type, value). |
| `write_auto()`    | Write a value with automatic data type detection with the input (domain, item, text, mms_type=None) |
| `get_domains()`   | Retrieve logical device names                                |
| `get_variables()` | Retrieve variables in a domain                               |
| `close()`         | Gracefully release the MMS association                       |



#### 3.3 PLC Simulator Framework Cyber-Twin Integration

The PLC Simulator Framework runs on virtual machines (VMs) and simulate the functions and communication interfaces of industrial PLCs, IEDs and RTUs within the Level 1 OT Controller LAN. The framework connects the simulated electrical equipment in the `Level 0 Physical World Simulator` with the SCADA and engineering applications at Level 2. It continuously retrieves simulated electrical signals from sensors, Merging Units (MUs), meters and other field devices through UDP-based communication. Based on the received data, the simulated controllers execute predefined control logic and update the operating states of the corresponding electrical equipment.

The cyber twin integration is organized into three main components: Communication Modules and Data Exchange Buses, IED/PLC/RTU Station Simulator , and Automatic Control Sequence and Ladder Logic Modules shown in the below diagram : 

![](doc/img/s_07.png)

**3.3.1 Communication Modules and Data Exchange Buses Configuration**

The Communication Module handles external data exchange and real-time interfacing among the different OT levels of the Cyber Twin in three simulated different buses (Process, Station and SCADA) with two protocol (UDP-based SV and IEC61850 MMS) in a cyber twin : 

- **UDP-based Simulated SV Signal Exchange – Process Bus** : The simulated process bus connects the Level 0 Physical World Simulator with the Level 1 IED, PLC and RTU simulator instances. The Physical World Simulator provides simulated electrical signals, including voltage, current, equipment status and other measurement values, through a UDP server. The virtual IED/PLC/RTU devices run corresponding UDP SV clients to receive these simulated signals. They can also send control-related messages through the same simulated process-bus interface to update the states of physical equipment, such as circuit breakers, contactors and relays.
- **IEC 61850 MMS Communication – Station Bus** : IEC 61850 MMS provides the data exchange mechanism among all the Level 1 controller devices. At the simulated station bus, PLCs and RTUs can access data exposed by other controller devices and issue permitted control commands. The MMS server running on each device exposes its data model and supported attributes, while the MMS client accesses information from other devices.
- **IEC 61850 MMS Communication – SCADA Bus** : IEC 61850 MMS provides the data exchange mechanism  between the Level 1 controller devices and the Level 2 control applications. At the simulated SCADA bus, the SCADA HMI and engineering workstations operate the MMS clients. They connect to the MMS servers hosted by the Level 1 PLC/IED/RTU devices to retrieve measurement values, monitor equipment status and send supported control commands.

**3.3.2 IED/PLC/RTU Station Simulation Framework**

The IED/PLC/RTU Station Simulation Framework is the main execution component of the Level 1 OT Controller LAN. Each virtual controller runs in a VM and represents an individual field-control device or station controller in the simulated power grid. The framework consists of the following functional elements:

- **UDP SV Signal I/O Client:** Receives simulated electrical measurements and equipment status from the Level 0 Physical World Simulator through the simulated process bus. It also exchanges the required control signals for updating the physical-world simulation.
- **IEC 61850 MMS Server:** Exposes the device's logical-node data structure, input measurements, output parameters and equipment status to other MMS clients.
- **IEC 61850 MMS Client:** Retrieves data from other simulated IEDs, PLCs or RTUs and sends supported control requests through the station bus.
- **Input and Output Parameter Dictionary:** Maintains the internal data attributes used by the communication modules and control logic. It provides a common interface between incoming measurements, internal processing and outgoing control commands.
- **Control Logic and Data Processing:** Executes the device-specific operating sequence, evaluates input conditions and updates the corresponding output parameters.

The communication and control relationships among the simulated devices are summarized below:

| Communication path        | Data access and control relationship                         |
| ------------------------- | ------------------------------------------------------------ |
| Process Bus – IED/RTU/PLC | All controller devices can retrieve simulated SV data and exchange field-device control signals with the Physical World Simulator |
| Station Bus – PLC to IED  | PLC can retrieve IED data and send control commands; IED accepts control commands from authorized PLC/RTU devices |
| Station Bus – PLC to RTU  | PLC can retrieve RTU data and send control commands; RTU accepts control commands from the PLC |
| Station Bus – RTU to RTU  | RTUs can exchange data with each other, but cannot directly control one another |
| Station Bus – RTU to IED  | RTU can retrieve IED data and send permitted control commands |
| SCADA Bus – HMI to PLC    | SCADA and engineering clients can retrieve PLC data and send supported control commands |

**3.3.3 Automatic Control Sequence and Ladder Logic Modules**

The Automatic Control Sequence and Ladder Logic Modules provide the control intelligence for the virtual IED, RTU and PLC devices. The project uses Python-based scripts to interpret and execute simplified Ladder Logic Diagrams (LD) and predefined automatic control sequences. The control logic continuously performs the following operations :

![](doc/img/s_08.png)

- **Read input parameters:** Retrieve the latest measurements and status information from the input parameter dictionary. These values may originate from the Physical World Simulator through the UDP process bus or from other controller devices through IEC 61850 MMS.
- **Evaluate operating conditions:** Execute the configured ladder logic or automatic control sequence to evaluate predefined conditions, interlocks and equipment status.
- **Update output parameters:** Modify the corresponding output values in the controller's data dictionary when the required operating conditions are satisfied.
- **Execute control actions:** Send the updated control commands through the simulated process bus to change the state of the corresponding physical equipment in the Physical World Simulator.
- **Publish updated information:** Make the latest measurement, status and output parameters available through the device's IEC 61850 MMS server for access by other controllers and SCADA applications.

For example, consider a power-generation system in which an IED monitors the electrical connection between a generator and a transformer. If the IED detects a power outage or an abnormal condition on the main power link, its configured control sequence can activate the backup power connection by issuing a breaker operation command. The command is passed to the Physical World Simulator, which updates the corresponding breaker state and the simulated power-flow condition.



------

### 4. Use and Configuration Example

The IEC 61850 MMS PLC Simulator Framework has been integrated into my **Power Grid OT Cyber Twin Simulation System** ([Related project: Power Grid OT Simulation System](https://www.linkedin.com/pulse/power-grid-ot-simulation-system-yuancheng-liu-dpplc)). It is used to simulate the monitoring state of power-generation (different power generators and transformers in the power station) and the battery-based energy storage system (BESS) as shown below : 

![](doc/img/s_09.png)

BESS system in cyber twin : https://www.linkedin.com/pulse/design-battery-energy-storage-systembess-power-grid-ot-yuancheng-liu-ytbsc

#### 4.1 Python Modules and Example Programs

The project provides several Python modules and baseline test programs. The below examples demonstrate how to initialize the MMS communication library, implement a virtual PLC/IED server, and develop an HMI connector to read and write device parameters.

| Program File                        | Execution Env | Description                                                  |
| ----------------------------------- | ------------- | ------------------------------------------------------------ |
| `src/iec61850MmsComm.py`            | python 3.7+   | Core library implementing IEC61850 MMS client/server APIs used to simulate data and command interactions between PLC/RTU/IED and SCADA software. |
| `src/iec61850MmsCommTest.py`        | python 3.7+   | This module is the test case program for the IEC61850 library <iec61850MmsComm.py>, it will start a server in sub-thread and init 2 clients to test the internal and external data read and write function. |
| `src/Log.py`                        | python 3.7+   | Execution log data generation module.                        |
| `testCase/iec61850PlcServerTest.py` | python 3.7+   | A simple PLC simulation program use the IEC61850 MMS lib module  to simulate a PLC/RTU with one IEC61850 MMS server and one execution logic to handle variable read and changeable value set from client side. |
| `testCase/iec61850PlcClientTest.py` | python 3.7+   | A simple HMI connector simulation program use the IEC61850 MMS lib module  to start one IEC61850 MMS client to read and write data from the connected IEC61850 MMS server side. |



#### 4.2 Implement the PLC  Module

To embed an IEC 61850 MMS server into the virtual PLC program. In this example, the MMS server runs in a separate Python thread, while the main PLC thread executes the control logic.

**4.2.1 Initialize the IEC 61850 MMS Server**

The first step is to create a server thread and initialize the MMS server instance. The example below creates a logical device named `IED1LD0`, identifies the simulated device as `WAGO_PFC200`, and registers its data attributes using the predefined `DEFAULT_MODEL` dictionary.

```python
class Iec61850MmsServerThread(threading.Thread):
    def __init__(self, ip='0.0.0.0', port=102):
        threading.Thread.__init__(self)
        self.server = mmsComm.Iec61850MmsServer(host=str(ip), port=int(port))
        self.modelName = 'IED1LD0'
        self.server.addModel(self.modelName, vendorName='WAGO_PFC200')
        # Add all the parameters
        for item, (mmsType, initVal, writable) in DEFAULT_MODEL[self.modelName].items():
            self.server.addLogicNode(self.modelName, item, mmsType, initVal, writable)

    def run(self):
        self.server.startService()

    def getLnVal(self, itemName):
        return self.server.getParamterVal(self.modelName, itemName)

    def setLnVal(self, itemName, val):
        self.server.setParamterVal(self.modelName, itemName, val)
```

**4.2.2 Execute the PLC Control Logic**

After initializing the server thread, the PLC simulator can start its main execution loop. In a real Cyber Twin deployment, the input measurements would be obtained from the Physical World Simulator through the simulated process bus. For this simplified example, random values are generated to represent simulated electrical measurements.

```python
serverThread = Iec61850MmsServerThread()
serverThread.start()
time.sleep(1)
print("[_] IEC61850MMS server is running ...")
print("[_] Start the PLC ladder logic loop")
count = 0
while True:
    count += 1
    print("[_] PLC ladder logic loop %d" % count)
    time.sleep(0.2)
    # Simulate PLC read IED sensor value from real physical device
    num1 = round(random.uniform(0, 100), 1)
    num2 = round(random.uniform(0, 100), 1)
    # Set the PLC measurement parameters
    serverThread.setLnVal('MMXU1$MX$Hz$mag$f', num1)
    serverThread.setLnVal('MMXU1$MX$TotW$mag$f', num2)
    serverThread.setLnVal('MMXU1$MX$PhV$phsA$cVal$mag$f', num1+num2)
    rst = (num1 + num2) <= 100
    serverThread.setLnVal('XCBR1$CO$Pos$ctlVal', rst)
    # get the client set GGIO parameters
    ggio1 = serverThread.getLnVal('GGIO1$MX$AnIn1$mag$f')
    ggio2 = serverThread.getLnVal('GGIO1$SP$IntSP1$setVal')
    serverThread.setLnVal('GGIO1$SP$AnSP1$setMag$f', ggio1[1]+ggio2[1])
    time.sleep(0.2)
```

#### 4.3 Implement the HMI Connector Module

The HMI connector acts as an IEC 61850 MMS client. It establishes an association with the virtual PLC server and provides functions to discover the available logical devices, read measurement values and write parameters.

**4.3.1 Initialize the MMS Client and Connect to the PLC**

The following example initializes the MMS client and connects to the local PLC simulator listening on TCP port 102.

```python
print("[_] Init the IEC61850MMS client")
client = mmsComm.Iec61850MmsClient('127.0.0.1', 102)
client.connect()
domanName = client.get_domains()
```

**4.4.2 Read and Write PLC Measurement and Status Parameters**

The `read()` function allows the HMI client to retrieve the current value of a specified data attribute from the PLC server. In addition to reading data, the HMI client can write values to attributes that have been configured as writable in the server's data model. The data read and write function call example is shown below:

```python
print("[_] Test verify the PLC internal logic")
val1 = client.read('IED1LD0', 'MMXU1$MX$Hz$mag$f')
showTestResult('float', val1[0], 'client read measurement : MMXU1$MX$Hz$mag$f')
val2 = client.read('IED1LD0', 'MMXU1$MX$TotW$mag$f')
showTestResult('float', val2[0], 'client read measurement : MMXU1$MX$TotW$mag$f')
val3 = client.read('IED1LD0', 'MMXU1$MX$PhV$phsA$cVal$mag$f')
showTestResult('float', val3[0], 'client read measurement : MMXU1$MX$PhV$phsA$cVal$mag$f')
showTestResult(round(val1[1]+val2[1], 1) , round(val3[1], 1), 'client read measurement : MMXU1$MX$PhV$phsA$cVal$mag$f')
val4 = client.read('IED1LD0', 'XCBR1$CO$Pos$ctlVal')
showTestResult(('boolean',val1[1]+val2[1]<=100) , val4, 'client read control : XCBR1$CO$Pos$ctlVal')
print("[_] Test verify the PLC internal logic")
num1 = round(random.uniform(0, 100), 1)
client.write('IED1LD0', 'GGIO1$MX$AnIn1$mag$f', 'float', num1)
num2 = random.randint(0, 100)
client.write('IED1LD0', 'GGIO1$SP$IntSP1$setVal', 'int', num2)
time.sleep(2)
val5 = client.read('IED1LD0', 'GGIO1$SP$AnSP1$setMag$f')
showTestResult(round(num1+num2, 1), round(val5[1], 1), 'client read control : XCBR1$CO$Pos$ctlVal')
```



------

### 5. Related Reference 

- https://softwaretoolbox.com/resources/what-is-iec61850
- https://www.typhoon-hil.com/documentation/typhoon-hil-software-manual/References/iec_61850_mms_protocol.html
- https://github.com/LiuYuancheng/PLC_and_RTU_Simulator

#### 5.1 AI Generated Conclusion

The integration of IEC 61850 MMS support into the Python Virtual PLC/RTU/MU/IED Simulator Library marks a significant step forward in the development of accessible, high-fidelity Operational Technology (OT) cyber twins. By extending a single, modular Python framework to encompass a diverse array of industrial protocols—from Modbus-TCP and DNP3 to the more complex, object-oriented structure of IEC 61850—this project provides a versatile and powerful tool for cybersecurity professionals, researchers, and engineers.

The ability to simulate a wide range of industrial devices, now including substation automation components like IEDs and Merging Units, within a unified environment dramatically lowers the barrier to entry for creating realistic testbeds. This enhanced simulator enables the accurate emulation of modern power system communication, allowing for the development of sophisticated Intrusion Detection Systems (IDS), the safe testing of exploit payloads, and the validation of security controls against a protocol that is foundational to the smart grid.

Ultimately, by democratizing access to complex protocol simulation, this work empowers the OT security community to build more resilient and secure cyber-physical systems. Future work will focus on expanding the simulator's capabilities to include other facets of the IEC 61850 standard, such as GOOSE and Sampled Values, further enhancing its utility as a comprehensive tool for securing the next generation of industrial control systems.

------

> last edit by LiuYuancheng (liu_yuan_cheng@hotmail.com) by 12/05/2026 if you have any problem, please send me a message. 