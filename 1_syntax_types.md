## Data Types

Below are the core data types available in the EcoStruxure Control Expert environment for Modicon M580 PLCs:

- **BOOL**: A logical data type that takes the values `0` (FALSE) or `1` (TRUE). It occupies 1 byte in memory, but the value is stored in only one bit.
- **EBOOL (Extended Boolean)**: An extended logical type. Like BOOL, it takes values `0` or `1`, but it also provides hardware support for signal edges and forcing. It occupies 1 byte of memory, which is divided into 3 bits of information:
  - Current value bit (Value);
  - History bit (History), where the system automatically copies the value at each change for correct detection of rising and falling edges;
  - Forcing bit (Forcing), indicating if the variable's value has been manually set (0 - not forced, 1 - forced).
- **INT**: A single signed integer (16 bits). Value range: -32768 to 32767.
- **DINT**: A double signed integer (32 bits). Value range: -2147483648 to 2147483647.
- **WORD**: A bit string (16 bits). Used for bitwise operations, representation in HEX (`16#0` to `16#FFFF`), OCT, or BIN formats.
- **DWORD**: A double word, bit string (32 bits). Format from `16#0` to `16#FFFFFFFF`.
- **REAL**: A single-precision floating-point number (32 bits) according to the ANSI/IEEE 754 standard.
- **TIME**: A type for expressing the duration of time intervals in milliseconds (32 bits, unsigned). Specified with the prefix `T#` or `TIME#` (e.g., `T#1H_2M_47S_295MS`). The maximum duration is approximately 49 days.

## Derived Data Types (DDT) & Arrays

### Arrays

An ARRAY is a table containing a set of elements of the same type (elementary or user-defined). Arrays can have up to 6 dimensions. Basic rules for working with arrays:

- **Declaration Syntax:** `ARRAY [<min_limit>..<max_limit>] OF <Type>`. Indexes can start with a negative number or zero (e.g., `ARRAY [-10..20] OF WORD` or `ARRAY [0..2, -1..1] OF REAL`).
- **Access Syntax in ST:** An array element is accessed via square brackets: `ArrayName[Index]`, and for a multidimensional array: `ArrayName[Index1, Index2]`.
- **Indexing Rule:** The index inside the square brackets can be a literal or a variable. Only variables of types `INT`, `DINT`, `UINT`, and `UDINT` are strictly allowed.

### User-Defined Structures (DDT)

DDT (Derived Data Type) is a data type consisting of a set of elements of different types (e.g., a group of `BOOL`, `WORD`, tables, and nested structures). Up to 15 levels of structure nesting are supported. Recursive structures are not allowed.

- **Access Syntax in ST:** Access to a specific element (field) within a structure instance is done using a period `.`: `InstanceName.ElementName`.
- If a structure element is itself an array, a period and square brackets are combined. Example: `Machine.Pattern[5]` or `Machine.Constraint.Origin.X`.

## Memory Addressing

Topological and direct addressing links program data to the physical location of I/O modules (rack, slot, channel) or to reserved PLC memory (State RAM). Addresses always start with the `%` sign.

### Localized Memory

Used for storing internal variables, flags, and registers:

- **%M** (or `%MX<i>`): Internal bits (Memory bits). By default, they are of type `EBOOL` and support edge detection.
- **%MW**: Internal memory words (Memory words). The default format is a 16-bit `INT` or `WORD` type.
- **%MD** / **%MF**: Accessing double words (32 bits, `DINT` / `REAL`). *Note for M580:* When placing 32-bit variables in addressing, word addresses `%MW` must be used, where the index `<i>` must be even (e.g., a `DINT` variable is mapped to `%MW10` and occupies memory `%MW10` and `%MW11`).
- **Extracting a bit from a word:** Direct access to a specific bit of a word is allowed via a period: `%MW<i>.<j>` (where `<j>` is the bit number from 0 to 15). Example: `%MW10.4`.

### Physical I/O

- **%I**: Physical discrete inputs (Input bit). Default type is `EBOOL`.
- **%Q**: Physical discrete outputs (Output bit). Default type is `EBOOL`.
- **%IW**: Physical input words (Input word), type `INT`.
- **%QW**: Physical output words (Output word), type `INT`. The full topological address syntax is formed according to the rule: `%<Type>\bus.drop\rack.module.channel.data` (e.g.: `%I4.2.3` or the full representation `%IW\3.2\1.4.1.5`).

## ST Syntax Rules

In the EcoStruxure Control Expert environment, the Structured Text (ST) language uses strict syntax constructions from the IEC 61131-3 standard.

**Basic Strict Rules:**

- **Semicolon:** Every instruction must end with a semicolon `;`.
- **Assignment:** The `:=` operator is used.
- **Comments:** Enclosed within `(*` and `*)` constructs. Nested comments are prohibited by the IEC 61131-3 standard by default.
- **Case Insensitivity:** Keywords, function names, and variable identifiers can be entered in any case, for example, `IF` or `if`.

### Basic Constructs

**IF...THEN...ELSIF...ELSE Condition:** The instruction executes a block of code depending on logical expressions.

```st
IF (A > B) THEN
    C := SIN(A) * COS(B);
    B := C - A;
ELSIF (A = B) THEN
    C := A + B;
ELSE
    C := A / B;
END_IF;
```

**CASE Multiple Choice:** Executes code based on an integer selector (INT, DINT, UINT, UDINT). Single values or ranges (via `..`) are supported.

```st
CASE Selector_Value OF
    1, 5:
        C := A + B;
    2:
        B := C - A;
    6..10:
        C := C * A;
ELSE
    B := C * A;
END_CASE;
```

**FOR Loop:** Executed a fixed number of times. The `BY` step is optional (default is 1). The control variable must be numeric.

```st
FOR i := 1 TO 10 BY 2 DO
    (* Instructions *)
    C := C * COS(B);
END_FOR;
```

**WHILE Loop:** Repeats code execution as long as the logical expression remains TRUE. The check is performed before the iteration.

```st
x := 1;
WHILE x <= 100 DO
    x := x + 4;
END_WHILE;
```

**REPEAT Loop:** Executes the loop at least once and terminates when the logical expression becomes TRUE.

```st
REPEAT
    x := x + 2;
UNTIL x >= 101
END_REPEAT;
```

**Early Exit (EXIT):** The `EXIT` instruction interrupts any running loop (`FOR`, `WHILE`, `REPEAT`).

```st
FOR i := 1 TO 10 DO
    IF error_flag = 1 THEN
        EXIT;
    END_IF;
END_FOR;
```
