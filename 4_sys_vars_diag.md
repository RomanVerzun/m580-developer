## Mission-critical System Bits (%S)

System bits are used to monitor the controller's states and manage its behavior. Most bits are managed by the system itself, but some require resetting or setting from the user program.

- **%S0 (COLDSTART)**: Cold start indicator. Set to `1` for the duration of the controller's first complete cycle after power restoration with data loss, application download, or program restart. Automatically reset to `0` before the start of the next cycle.
- **%S1 (WARMSTART)**: Warm start indicator. Set to `1` upon power restoration with preserved data. Automatically reset to `0` at the end of the first complete cycle.
- **%S4 (TB10MS)**: Time base 10 ms. Asynchronous square wave (5 ms on, 5 ms off), which can be used for timekeeping independent of the PLC cycle.
- **%S5 (TB100MS)**: Time base 100 ms. Behavior is similar to %S4.
- **%S6 (TB1SEC)**: Time base 1 second. Behavior is similar to %S4.
- **%S13 (1RSTSCANRUN)**: First cycle in RUN mode indicator. Set to `1` when the controller transitions from STOP to RUN mode (including cold start with auto-run). Reset to `0` at the end of the first cycle of the MAST task.
- **%S18 (OVERFLOW)**: Indicator of overflow or mathematical error (e.g., division by zero, result out of INT/DINT/REAL bounds, root of a negative number). The bit is set to `1` when an error is detected. **Must be tested and manually reset to `0` in the application program**, otherwise, with %S78=1, the controller may go into a halt state (HALT).
- **%S20 (INDEXOVF)**: Array index overflow indicator. Set to `1` when an array index becomes less than zero or exceeds the specified size (in this case, the system forces the index to 0). Similar to %S18, **must be manually reset to `0`**.

## Important System Words (%SW)

System words provide diagnostic information about task execution time, I/O module states, and PLC memory. *(Note: for M580, the backup battery status does not apply; its function is performed by the SD card, diagnosed by separate words).*

### MAST Task Execution Time

- **%SW30 (MASTCURRTIME)**: Current execution time (in milliseconds) of the last cycle of the MAST task.
- **%SW31 (MASTMAXTIME)**: Maximum execution time (in ms) of the MAST task since the last cold start.
- **%SW32 (MASTMINTIME)**: Minimum execution time (in ms) of the MAST task since the last cold start.

### I/O Errors and Status Diagnostics

- **%SW125 (BLKERRTYPE)**: Code of the last detected system error causing a halt (e.g., `DEF0 hex` — division by zero, `DEB0 hex` — Watchdog overflow, `DEF3 hex` — index overflow).
- **%SW160 ... %SW167 (PREMRACK0 ... PREMRACK7)**: Status diagnostics of local I/O modules for racks 0 through 7. Each bit of the word corresponds to a module slot (0...15) in that rack. The bit is `0` if the module is in an error state, and `1` if it is operating normally.

### Memory and SD Card Status

- **%SW97 (CARDSTS)**: Overall status of the M580 memory SD card. A value of `0000` means that an original Schneider Electric card is installed and no errors are detected. Values like `0002` indicate an incompatible or damaged card, `0004` — incorrect removal.
- **%SW120 (SDCARD)**: Detailed diagnostics of the M580 SD card. Returns `1` if the card is healthy (SDCARD_OK), or negative error codes (`-1`, `-2`, `-3`, etc.) upon file system or write protection failures.

## Usage Patterns in ST

### Pattern 1: Initialization on Cold Start or First Cycle

Using %S0 (or %S13) to execute the initialization logic of arrays and counters exactly once at power-up.

```st
(* Executed only on the first cycle after download or data loss *)
IF %S0 THEN
    Error_Counter := 0;
    System_State := 1;
    Initialization_Done := TRUE;
END_IF;

(* Alternatively: always executed upon transition to RUN *)
IF %S13 THEN
    Run_Timer_Value := 0;
END_IF;
```

### Pattern 2: Protection against PLC Halt on Division by Zero (Resetting %S18)

Since %S18 is set by hardware on arithmetic errors, it must be checked and reset to prevent the PLC from going into an error state (HALT mode).

```st
(* Execution of a risky mathematical operation *)
Safe_Result := Variable_A / Variable_B;

(* Checking the arithmetic error flag *)
IF %S18 THEN
    %S18 := 0;               (* Mandatory reset of the system bit *)
    Safe_Result := 0;        (* Setting a safe default value *)
    Math_Error_Flag := TRUE; (* Notification for HMI/SCADA *)
END_IF;
```

### Pattern 3: Handling Array Index Overflow (Resetting %S20)

Accessing an array by a dynamic index can lead to an overflow. Using %S20 allows catching this event.

```st
(* Reading array data by variable index *)
Current_Value := Data_Array[Dynamic_Index];

(* Checking for array bounds overflow *)
IF %S20 THEN
    %S20 := 0;                (* Mandatory reset of the system bit *)
    Dynamic_Index := 0;       (* Forced return of index to the beginning *)
    Index_Error_Flag := TRUE; (* Registering the alarm *)
END_IF;
```
