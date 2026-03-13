## Task Cycle Architecture

The architecture of the Modicon M580 PLC supports multitasking. To optimize application performance, code must be correctly distributed among the available tasks based on their priority and execution time.

- **MAST (Master Task):**
  - **Purpose:** The main program task used for most calculations and control. It handles both implicit exchanges (polling local and remote I/O) and explicit exchanges (communication functions, DTM).
  - **Time Constraints:** Can be cyclic (continuous execution) or periodic (period from 1 to 255 ms). The hardware Watchdog is 250 ms by default (configurable from 10 to 1500 ms).
- **FAST (Fast Task):**
  - **Purpose:** A periodic task with a higher priority than MAST. Intended for short-duration processing critical to response time (e.g., fast sensor logic or PID control).
  - **Time Constraints:** Period from 1 to 255 ms (default is 5 ms). Watchdog is configurable from 10 to 500 ms (default is 100 ms). Code must execute as quickly as possible to avoid blocking lower-priority tasks. The SFC language is prohibited in the FAST task.
- **AUX (Auxiliary Tasks - AUX0, AUX1):**
  - **Purpose:** Background periodic tasks with the lowest priority (up to 2 AUX tasks are available in M580). Ideal for slow processes that do not affect core control (background mathematical calculations, diagnostics).
  - **Time Constraints:** Period from 10 ms to 2550 ms (10 ms steps). Watchdog is configurable from 100 to 5000 ms.

**Rule:** Each I/O variable must be bound strictly to one task to avoid unpredictable application behavior.

## Memory Optimization & Data Alignment

### Data Alignment in Structures (DDT)

In Modicon M580, the Control Expert compiler uses strict rules for aligning basic elements (bytes) in memory for user-defined data types (DDT). Optimizing the layout of fields in a DDT avoids the appearance of "empty" bytes (padding) and significantly saves memory:

- `BOOL` and `BYTE` types are aligned on even or odd bytes (1 byte).
- `INT`, `WORD`, `UINT` types are aligned strictly on even byte boundaries (2 bytes).
- `DINT`, `UDINT`, `REAL`, `TIME`, `DATE`, `TOD`, `DT`, `DWORD` types are aligned on double word boundaries (4 bytes).

**Refactoring Recommendation:** Group variables of the same size together. For example, first declare all `BOOL` variables, then all `INT`, and finally `DINT`/`REAL`. Mixing types (e.g., `BOOL`, then `DINT`, then `BOOL` again) will force the compiler to insert empty hidden bytes for correct double word alignment.

### Located and Unlocated Variables

- **Unlocated variables:** Memory is allocated automatically by the controller's operating system. They are identified only by a symbolic name. This is the preferred method for all internal calculations and storing intermediate states, as it provides more efficient memory management.
- **Located variables (%MW, %M):** Memory is fixed and linked to topological addressing or State RAM. Using %MW / %M addresses is recommended only when truly necessary: for communication with external HMI/SCADA via Modbus, using State RAM mechanisms, or physical I/O binding.

## Execution Speed Optimization

### REAL vs. Integer Types

Floating-point operations (`REAL`) are slower and require more CPU resources compared to integer types (`INT`, `DINT`).

- If a variable accumulates small values over a long time (e.g., counters), the `REAL` format can lead to precision loss (occurrence of denormalized numbers — DEN, which do not guarantee accuracy and can slow down processing).
- **Refactoring Recommendation:** Whenever possible, replace `REAL` with `DINT` (by scaling values by 10, 100, or 1000) for incremental counters and simple mathematical operations.

### Loop Optimization (FOR, WHILE, REPEAT)

Loops in the ST language are executed entirely within a single task scan. Incorrect use of loops is the primary reason for hardware Watchdog triggers (cycle time overflow), resulting in a fatal PLC stop (HALT mode).

- **WHILE and REPEAT:** Never use `WHILE` or `REPEAT` loops to wait for external events or synchronize processes (e.g., waiting for an input change). This will immediately cause the controller to hang.
- If it is impossible to guarantee an exact completion time for a `WHILE` / `REPEAT` loop in the algorithm, use alternative methods (execution through a state machine on each MAST scan).
- **Early Exit:** Always use the `EXIT` instruction to interrupt loop iterations (`FOR`, `WHILE`, `REPEAT`) as soon as the logical condition is met. This will save task execution time.

## Code Structure Best Practices

### Encapsulation in DFB (Derived Function Blocks)

The "copy-paste" approach for repeating code fragments is prohibited. Any reusable logic (e.g., valve control, motor signal processing) must be packaged into a user-defined function block (DFB).

- **Memory Savings:** The executable code (algorithm) of a DFB is loaded into the PLC memory only once. Regardless of how many times a DFB instance is called, the system allocates memory only for storing the variable data of that specific instance. This significantly reduces the total amount of generated code.
- **Isolation:** DFB supports internal (Private) variables that are inaccessible from outside and do not clutter the application's global namespace. This ensures logic safety and eliminates side effects from accidental overwriting of global data.
