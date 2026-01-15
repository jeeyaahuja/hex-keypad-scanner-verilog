## Hexadecimal Keypad Scanner and Encoder (Verilog)

This project implements an FSM-based 4×4 hexadecimal keypad scanner in Verilog HDL.
The design scans columns, detects pressed keys via row inputs, generates a one-hot key signal,
and encodes it into a 4-bit hexadecimal output.

### Features
- FSM-based column scanning
- One-hot key detection
- Hexadecimal encoding (0–F)
- Valid signal for key detection
- Verified using simulation in Vivado

### Tools Used
- Verilog HDL
- Xilinx Vivado

### Verification
The design was verified using a custom testbench. Simulation waveforms confirm correct
key detection and encoding.

### Author
Jeeya Ahuja
