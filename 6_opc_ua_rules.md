## Data Dictionary Basics

The Data Dictionary is a symbol database embedded in the controller that allows the OPC UA server to discover Control Expert application variables and translate them into OPC UA address space nodes.

- **Activation:** To publish variables, the data dictionary must be enabled in the Control Expert project settings: `Tools > Project Settings > General > PLC embedded data`, by checking the `Data dictionary` box.
- **Selecting Variables for Publication:** To avoid overloading the server by publishing all application variables, it is recommended to check the `Only HMI variables` box. After this, only variables with the `HMI variable` attribute activated in the Data Editor will be transmitted to the OPC UA server.
- **Preventing Communication Disruptions:** During online application changes (CCOTF), the data dictionary is updated, which may cause a temporary disconnection with OPC UA clients. To prevent this, enable the `Preload on build changes` option, which allows the server to pre-load the new variable structure.
- **Publishing Private Variables:** To access private variables within Function Blocks (DFB) and Program Units (PU), the `Include DFB/PU private variables` option must be activated.

## Supported and Unsupported Data Types

The OPC UA server supports the translation of most standard IEC 61131-3 data types, as well as user-defined types.

- **Supported Elementary Data Types (EDT):** BOOL, EBOOL, INT, DINT, UINT, UDINT, REAL, BYTE, WORD, DWORD, DATE, TIME, TOD, DT, STRING.
- **Supported Complex Types:** User-defined structures (DDT), Device structures (Device DDT), one-dimensional and multi-dimensional arrays (ARRAY).
- **Located and Unlocated Variables:** The server supports both unlocated variables (memory allocated by the system) and located variables with explicit topological addressing. Located objects include State RAM (`%MW`, `%M`, `%S`, `%SW`, `%KW`), as well as physical inputs and outputs (`%I`, `%IW`, `%Q`, `%QW`).
- **Array Limitations:** Multi-dimensional arrays are fully supported, with the OPC UA server generating a separate node for each array element (e.g., for `ARRAY[0..1, 0..1]`, nested nodes like `anArray[0,0]` will be created).
- **Unsupported Types:** Generic data types (`ANY_ARRAY_x`) are not supported by the OPC UA server. Pointers and references (`REF_TO` type) to application variables are also unavailable for reading or writing from the OPC UA client side.

## Structure (DDT) Limitations

When publishing complex user-defined data types (DDT), it is necessary to consider how the server forms the address space.

- **Node Generation:** For each structure field (or element within an array), the server creates a separate, independent OPC UA node. If a structure contains nested arrays or other structures, the total number of nodes created is calculated by multiplying all elements. This can quickly exhaust system limits (e.g., 100,000 nodes for the BMENUA0100 module).
- **EBOOL and BOOL Limits within Structures:** In the OPC UA server architecture, each logical `BOOL` or `EBOOL` element within a DDT structure in the controller is physically mapped to a memory byte. From the OPC UA client side, it is strictly required to write only values of `0` (FALSE) or `1` (TRUE) to these nodes. Writing other values (e.g., `255`) will lead to unpredictable behavior.

## Best Practices for OPC UA

To ensure high performance, save memory, and provide ease of use in SCADA/MES systems, the following design rules are applied:

- **Use of Structures (DDT) and Arrays:** Always group scattered variables into arrays or structures (DDT). The more structured the data is in Control Expert, the more optimized bulk read/write requests the OPC UA server will generate during execution.
- **Data Dictionary Minimization:** Strictly filter variables. Enable the `HMI variable` attribute only for data that is truly required at the upper level. A smaller data dictionary size proportionally reduces its loading time (Acquisition Time) by the server during restarts or application updates.
- **Tag Tree Optimization:** The Device Alias name is used as the root folder in the OPC UA address space. In flat networks with multiple controllers, always use unique prefixes in controller names so that servers can unambiguously distinguish data sources from one another.
- **Accessing Individual Array Elements:** If a SCADA system needs to read or write only one element from a large array, create a separate specific tag in the client referencing exactly that element (e.g., `MyArray[index]`). Reading the entire array for the sake of one element causes unnecessary network load.
- **Settings for Safety Controllers:** If the application is running in a Safety Controller, disable the `Usage of Process Namespace` option in the Data Dictionary settings (unless access to these variables is required) to significantly reduce the data dictionary size and speed up server operation.
