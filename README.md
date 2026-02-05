Single-Stage Pipeline Register with Valid-Ready Handshake
Project Overview
This project implements a single-stage pipeline register (also known as a skid buffer) in SystemVerilog. The module is designed to sit between an input and output interface to facilitate data transfer while managing flow control and backpressure using the standard valid/ready handshake protocol.

Technical Background
In high-speed digital designs, registers are placed between logic blocks to reduce combinational path delays and meet timing requirements. However, simple registers can cause data loss if the downstream logic is not ready to receive data. This implementation solves that by using a handshake mechanism:

Handshake Condition: Data is transferred only when both valid and ready are high during a rising clock edge.

Backpressure: If the downstream logic (the consumer) de-asserts out_ready, this module holds the current data and eventually de-asserts in_ready to tell the upstream logic (the producer) to stop sending new data.

Implementation Details
The design is fully synthesizable and follows these core logic principles:

Registers: Uses a data register (data_reg) to store the payload and a status register (full_reg) to track if the stage contains valid data.

Flow Control: The in_ready signal is asserted if the register is currently empty OR if the downstream receiver is ready to take the data currently being held.

Reset State: Upon a low signal on rst_n, the module resets to a clean empty state (out_valid = 0).

Simulation Results
The implementation was verified using Vivado 2025.2. The behavioral simulation confirms that data integrity is maintained even when out_ready is toggled, preventing data duplication or loss during backpressure.# optoml_task
