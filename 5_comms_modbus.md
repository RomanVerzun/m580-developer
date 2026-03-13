## Communication Blocks

To implement Explicit Messaging via Modbus RTU (RS485) in the Control Expert environment, standard Elementary Functions (EF) are used:

- **READ_VAR**: Reads variables (words or bits) from a remote Modbus device (Slave).
- **WRITE_VAR**: Writes variables (words or bits) to a remote Modbus device (Slave).

**Block Inputs:**

- `ADR` (type `ANY_ARRAY_INT`): The address of the target device. It is generated using the `ADDM` function.
- `OBJ` (type `STRING`): The type of object to be polled. Specified as a string, for example, `'%MW'` for Holding Registers or `'%M'` for Coils.
- `NUM` (type `DINT`): The starting address (the number of the first register or bit) in the remote device.
- `NB` (type `INT`): The number of elements to be read or written.
- `GEST` (type `ARRAY [0..3] OF INT`): Management Parameter array responsible for execution status and timeouts.
- `EMIS` (type `ANY` — only for `WRITE_VAR`): A local array or variable containing the data to be transmitted to the remote device.

**Block Outputs:**

- `RECP` (type `ANY` — only for `READ_VAR`): A local array or variable where the data read from the remote device will be stored.

## Management Parameter Array

The operation of any communication block strictly requires a management array of four consecutive words (`ARRAY [0..3] OF INT`), which defines timeout settings and stores system exchange statuses.

**Structure of `GEST` (ARRAY [0..3] OF INT):**

- **Word 0 (`GEST`): Management and execution status.**
  - **Least Significant Byte (LSB):**
    - **Bit 0 (Activity bit):** The key bit. Set to `1` by the system when the function starts. Returns to `0` when the exchange is successfully completed or interrupted due to an error/timeout. Access in ST: `GEST.0`.
    - **Bit 1 (Cancel bit):** Setting this to `1` by the user cancels the current exchange.
  - **Most Significant Byte (MSB):** Exchange number. Incremented by the system each time the activity bit transitions from `1` to `0`.
- **Word 1 (`GEST`): Error reporting (Report).**
  - **Least Significant Byte (Communication report):** If equal to `0`, the transmission occurred without network errors.
  - **Most Significant Byte (Operation report):** If equal to `0`, the operation code is correct. Other values (e.g., `1` or `2`) indicate errors in processing the request by the Slave device or an incorrect response format. Ideally, `GEST` should be `0` upon completion of the exchange.
- **Word 2 (`GEST`): Timeout.** Defined by the user before calling the function. Specified in hundreds of milliseconds.
  - Example: `20` = 2000 ms (2 seconds).
  - A value of `0` means infinite waiting (strongly discouraged as the port will "hang" if communication is lost).
- **Word 3 (`GEST`): Data Length.**
  - For `READ_VAR`: The system records the size of the data actually read (in bytes) here upon completion of the operation.
  - For `WRITE_VAR`: The user can specify the data length before sending (though the block often calculates it automatically based on the `NB` input).

## Address Formation

To convert a text path to a Slave device into the address array format (`ANY_ARRAY_INT`) expected by the `ADR` input, the **`ADDM`** function is used.

For a Modbus Serial (RS485) network connected to a BMXNOM0200 module in the local rack, the address string is formed using the following template: `'rack.slot.channel.slave_address'`

**Where:**

- `rack` — rack number (for the main rack, it is `0`).
- `slot` — the number of the slot where the communication module is installed (e.g., `2`).
- `channel` — the module's channel number (for RS485 on a BMXNOM0200, this is typically `0` or `1`).
- `slave_address` — the Modbus address of the remote device (from `1` to `247`).

**Usage Example:** `ADDM('0.2.1.15')` — targets local rack `0`, communication module in slot `2`, channel `1`, device with Modbus ID `15`.

## ST Example

Below is a ready-to-use Modbus device polling pattern in Structured Text. The polling is triggered by a condition (e.g., by a timer or impulse) and strictly verifies that the communication channel is free (activity bit is 0).

```st
(* Preliminary variable declaration (in Data Editor):
   Management_Param : ARRAY [0..3] OF INT;
   Read_Buffer      : ARRAY [0..9] OF INT;
   Trigger_Poll     : BOOL; (* Polling start flag *)
   Comm_Error_Count : INT;
*)

(* Step 1: Timeout initialization (e.g., 25 * 100 ms = 2.5 seconds) *)
Management_Param[2] := 25;

(* Step 2: Checking the activity bit and starting the read *)
(* Reading 10 registers (%MW100...%MW109) from device with address 15 on port 0.2.1 *)
IF (Management_Param[0].0 = 0) AND Trigger_Poll THEN

    READ_VAR(
        ADR  := ADDM('0.2.1.15'),
        OBJ  := '%MW',
        NUM  := 100,
        NB   := 10,
        GEST := Management_Param,
        RECP => Read_Buffer
    );

    (* Reset the trigger to avoid calling the block on every scan *)
    Trigger_Poll := FALSE;
END_IF;

(* Step 3: Processing results after exchange completion *)
(* If using a falling edge detector (F_TRIG) or the built-in FE macro *)
IF FE(Management_Param[0].0) THEN
    (* If the activity bit dropped to 0, check the report word *)
    IF Management_Param[1] = 0 THEN
        (* Exchange successful, data in Read_Buffer is current *)
        ; (* Data processing logic can be added here *)
    ELSE
        (* Exchange ended with an error (timeout, broken connection, Slave exception) *)
        Comm_Error_Count := Comm_Error_Count + 1;

        (* Optional: clear the buffer on communication error *)
        (* Note: In ST, you might need a loop or MOVE block to clear an array, 
           shown here conceptually as setting a range to 0 *)
        (* Read_Buffer := (others => 0); *)
    END_IF;
END_IF;
```
