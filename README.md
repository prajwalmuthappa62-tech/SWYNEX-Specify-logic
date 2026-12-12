# SWYNEX VLSI Design Internship - Task 01: Specify Logic

## Overview
This repository contains my work for Task 01 of the VLSI Design Internship. The goal of this task is to define the control logic, truth table, and operating assumptions for a simulated Digital Controller using the provided dataset (`practice-data.csv`).

## How the Controller Works
After checking all 16 input combinations (`T01` to `T16`) in `practice-data.csv`, the controller logic follows three rules:
- When `reset` is `1`, the output is always `0` regardless of `enable`, `input_a`, or `input_b`.
- When `reset` is `0` and `enable` is `0`, the controller stays off and the output remains `0`.
- When `reset` is `0` and `enable` is `1`, the controller performs an AND operation on `input_a` and `input_b`. The output becomes `1` only when both `input_a` and `input_b` are `1` (`T08`).

Boolean Expression:
`expected_output = (~reset) & enable & input_a & input_b`

## Clock, Reset and Input Assumptions
- **Clock:** The controller is assumed to be synchronous and triggered on the positive edge of the clock (`posedge clk`). Even though `practice-data.csv` does not include a clock column, state changes are modeled to occur on rising clock edges.
- **Reset:** Synchronous active-high reset (`reset = 1` clears the output to `0` and overrides all other inputs).
- **Signal Format:** All inputs and outputs (`reset`, `enable`, `input_a`, `input_b`, `expected_output`) are single-bit binary signals (`0` or `1`).
- **Invalid Inputs:** Blank fields or values other than `0` or `1` are flagged as invalid inputs rather than silently replaced with `0`.

## Files Included
1. `practice-data.csv` and `data-dictionary.csv` - Original input dataset and field descriptions (kept unchanged).
2. `truth-table.csv` - Complete 16-row truth table derived from the dataset with remarks for each state.
3. `validation-results.csv` - Validation test log covering normal operation (`T01`), missing input handling (`T02`), and non-binary input rejection (`T03`).

## Limitations
- Timing details such as propagation delay, setup/hold times, and clock frequency are not specified in this dataset.
- All signals are limited to 1-bit width; multi-bit bus scaling is not covered in this task.