## System Description
The system is a NAND gate. The AND part is made in the programmable logic (FPGA fabric), while the NOT part is done using a C program on the processing system (ZYNQ processor).

<img width="428" height="265" alt="Screenshot 2026-08-08 204228" src="https://github.com/user-attachments/assets/28f60193-6543-4651-9b7e-58744924d014" />

## Signals

| Signal Name | Width | Direction | Description |
| :--- | :---: | :---: | :--- |
| i_sw1 | 1 | Input | NAND 1st input |
| i_sw2 | 1 | Input | NAND 2nd input |
| o_led | 1 | Output | NAND output |
## Project Files
1. RTL code of the AND gate.
2. System block diagram connecting the AND gate RTL with the ZYNQ processor (using Vivado).
3. C code of the NOT gate (using SDK).
4. XDC constraints.
