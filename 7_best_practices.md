## ST Coding Guidelines & Best Practices (IEC 61131-3 & PLCopen)

1. **I/O Mapping (Separation of Concerns):**
   - NEVER use physical I/O addresses (`%I`, `%Q`) directly inside complex logic or DFBs.
   - Always map physical inputs to unlocated internal structures (DDTs) at the very beginning of the MAST task.
   - Run all control logic using these internal DDT variables.
   - Map the internal DDT outputs to physical `%Q` addresses at the very end of the MAST task.
   - *Reason:* I/O scanning in M580 is asynchronous. Values can change mid-scan. Mapping guarantees data consistency during the logic evaluation.

2. **State Machines (CASE statements):**
   - Use `CASE` statements for sequential logic (State Machines) instead of deeply nested `IF...ELSIF` blocks.
   - Use named `CONSTANT` integers for states (e.g., `STEP_INIT := 0`, `STEP_RUN := 10`) instead of magic numbers.

3. **DFB Encapsulation (Pure Functions):**
   - A DFB (Derived Function Block) must be an isolated "black box".
   - NEVER read or write to global or located variables (`%MW`, `%M`) from inside a DFB. 
   - All data must be passed strictly via `VAR_INPUT`, `VAR_OUTPUT`, or `VAR_IN_OUT`.

4. **Watchdog & Loop Safety:**
   - Be extremely careful with `FOR` and `WHILE` loops. 
   - Avoid iterating over large arrays. If necessary, use standard array management functions (like block moves) instead of manual loops to prevent Watchdog timeouts.

5. **EBOOL vs BOOL Optimization:**
   - Use `EBOOL` ONLY for variables linked to physical I/O or variables that require explicit "Forcing" or hardware edge-tracking.
   - Use `BOOL` for all internal logic flags and state markers to save memory and reduce execution overhead.