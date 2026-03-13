## Timers (TON, TOF, TP)

In the EcoStruxure Control Expert environment, timers are implemented as standard Elementary Function Blocks (EFB), which require the declaration of a unique instance before use.

**Available Timer Types:**

- **TON (On delay):** Timer to delay switching on.
- **TOF (Off delay):** Timer to delay switching off.
- **TP (Pulse):** Timer to generate a pulse of a specified duration.

**Inputs:**

- `IN` (type `BOOL`): Control signal (starts the timer).
- `PT` (type `TIME`): Preset Time for delay or duration.

**Outputs:**

- `Q` (type `BOOL`): Timer output state.
- `ET` (type `TIME`): Elapsed Time.

**ST Call Example:**

```st
(* First, a timer instance must be declared, e.g., MY_TON of type TON *)
MY_TON(IN := StartDelay, PT := t#5s, Q => Output, ET => InternalTime);

(* Alternative way to read outputs *)
MY_TON(IN := StartDelay, PT := t#5s);
Output := MY_TON.Q;
InternalTime := MY_TON.ET;
```

## Edge Triggers (R_TRIG, F_TRIG)

Edge detectors are also function blocks and require an instance declaration.

**Available Types:**

- **R_TRIG:** Rising edge detector (0 -> 1).
- **F_TRIG:** Falling edge detector (1 -> 0).

**Input:**

- `CLK` (type `BOOL`): Input signal to track the edge.

**Output:**

- `Q` (type `BOOL`): Pulse output, which takes the value 1 for one controller cycle when an edge is detected.

**ST Call Example:**

```st
(* Declared instances: R_TRIG_Inst of type R_TRIG, F_TRIG_Inst of type F_TRIG *)
R_TRIG_Inst(CLK := Sensor_Input, Q => RisingEdge_Detected);
F_TRIG_Inst(CLK := Sensor_Input, Q => FallingEdge_Detected);
```

## Counters (CTU, CTD)

Counters are implemented as EFBs. There are basic counters (working with the `INT` type) and extended ones (e.g., `CTU_DINT`, `CTD_UDINT`) that support other integer data types.

**CTU (Up counter):**

- **Inputs:**
  - `CU` (type `BOOL`): Count up input (counts on a rising edge).
  - `R` (type `BOOL`): Reset counter to 0.
  - `PV` (type `INT` / `DINT` / `UINT` / `UDINT`): Preset Value.
- **Outputs:**
  - `Q` (type `BOOL`): Flag indicating the preset value has been reached (`CV >= PV`).
  - `CV` (type same as `PV`): Current value of the counter.

**CTD (Down counter):**

- **Inputs:**
  - `CD` (type `BOOL`): Count down input (counts on a rising edge).
  - `LD` (type `BOOL`): Load initial value (copies `PV` into `CV`).
  - `PV` (type `INT` / `DINT` / `UINT` / `UDINT`): Preset Value.
- **Outputs:**
  - `Q` (type `BOOL`): Flag indicating zero has been reached (`CV <= 0`).
  - `CV` (type same as `PV`): Current value of the counter.

**ST Call Example:**

```st
(* CTU_Instance of type CTU *)
CTU_Instance(
    CU := Count_Trigger,
    R := Reset_Signal,
    PV := 100,
    Q => Limit_Reached,
    CV => Current_Count
);
```

## Math & Conversion

### Mathematical Functions

Unlike function blocks, basic mathematical operations are Elementary Functions (EF); they do not have internal states and do not require instance declarations. Functions return the result of their operation.

- `ADD`: Addition (`Result := ADD(Value1, Value2);`).
- `SUB`: Subtraction (`Result := SUB(Value1, Value2);`).
- `MUL`: Multiplication (`Result := MUL(Factor1, Factor2);`).
- `DIV`: Division (`Result := DIV(Dividend, Divisor);`).

*Note:* In ST, it is also allowed to use standard mathematical operators (`+`, `-`, `*`, `/`) directly in expressions.

### Type Conversion Functions (Type to Type)

Type conversion functions strictly follow the IEC 61131-3 standard and convert a value from one data type to another. The function name always explicitly indicates the source and target types.

- `INT_TO_REAL`: Converts an integer to a floating-point number.
- `REAL_TO_INT`: Converts a floating-point number to an integer (rounding according to the IEC 559 standard).
- `REAL_TRUNC_INT`: Converts a floating-point number to an integer by discarding the fractional part (truncating toward zero).

**ST Call Example:**

```st
(* Direct call to conversion function *)
Real_Variable := INT_TO_REAL(Int_Variable);
Int_Variable := REAL_TO_INT(Real_Variable);

(* Using a function inside a mathematical expression *)
Result_Real := ADD(Real_Variable, INT_TO_REAL(Int_Variable));
```

## Function Block Call Syntax

In the ST language within Control Expert, calls to any function blocks (EFB or user-defined DFB) follow strict formal call rules:

1. **Instance Name:** The call begins with the unique instance name of the block, followed by parentheses `()`.
2. **Passing Inputs (`:=`):** Assigning values to input parameters within the call is done using the `:=` operator (e.g., `IN1 := Var1`). The order of inputs inside the parentheses does not matter.
3. **Receiving Outputs (`=>`):** Binding variables to output parameters directly within the call is performed using the `=>` operator (e.g., `OUT1 => Result1`).
4. **Reading Outputs Outside the Call (`.`):** You may choose not to specify outputs inside the parentheses. In this case, reading the output value is done in a separate instruction using dot syntax: `<InstanceName>.<OutputName>`.

**General Syntax Template:**

```st
(* Option 1: Binding inputs and outputs within the call *)
Block_Instance(Input1 := Value1, Input2 := Value2, Output1 => Result1, Output2 => Result2);

(* Option 2: Passing inputs in the call and reading outputs via the dot *)
Block_Instance(Input1 := Value1, Input2 := Value2);
Result1 := Block_Instance.Output1;
Result2 := Block_Instance.Output2;
```
