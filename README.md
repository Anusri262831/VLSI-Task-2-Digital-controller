Task 2 – Write Verilog: Digital Controller

1. Project Overview
This project implements a simple digital controller using Verilog HDL. The design is based on the truth table developed in Task 1.

2. Objective
To implement a synthesizable combinational logic module and verify its functionality using a Verilog testbench.

3. Tools Used
- AMD Xilinx Vivado 2025.1
- Verilog HDL
- Vivado Behavioral Simulation

4. Input and Output Signals

| Signal | Description |
|---|---|
| reset | Reset input |
| enable | Enable input |
| a | Input A |
| b | Input B |
| y | Output |

5. Logic Expression

y = (~reset) & enable & a & b

The output becomes HIGH only when reset is LOW and enable, a, and b are HIGH.

6. Design Implementation
The design is implemented using a Verilog continuous assignment (`assign`). It is a combinational logic circuit and does not require a clock signal.

7. Testbench
A separate testbench named `digital_controller_tb.v` is used to:
- Apply all 16 possible binary input combinations.
- Check the output response.
- Perform three additional validation tests.

8. Validation
1. Normal Case: reset=0, enable=1, a=1, b=1. Expected output = 1.
2. Missing Input Case: a is set to Z during simulation. Expected output = X.
3. Constraint Violation Case: reset is set to X during simulation. Expected output = X.

Observed outputs and PASS/FAIL results are recorded in `validation-template.csv`.

9. Assumptions and Limitations
- All normal input signals are expected to be binary (0 or 1).
- The design is combinational; no clock is used.
- Z and X values are used only for additional simulation validation.
- No specific hardware implementation or physical FPGA testing is included.
- The design follows the supplied practice dataset and Task 1 logic specification.

10. Project Files
- digital_controller.v – Verilog design source.
- digital_controller_tb.v – Testbench source.
- digital_controller_tb_behav.wcfg – Waveform configuration.
- Waveform.jpeg – Simulation waveform evidence.
- Validation.jpeg – Validation evidence.
- validation-template.csv – Validation results.

11. Conclusion
The digital controller was implemented using Verilog HDL and tested through Vivado behavioral simulation. The simulation results are documented as validation evidence.
