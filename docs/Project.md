# FPGA-Based Hardware Packet Router

**FPGA-Based Hardware Packet Router with Longest-Prefix-Match Forwarding and Fair Traffic Scheduling**

DSD lab project, 4th semester, NIT Warangal.

## Overview

This project is a packet router implemented in Verilog on a Digilent Nexys 4 DDR board (Xilinx Artix-7 FPGA). Packets arrive on an input port, the router decides which output port each one should leave from, holds it in a queue, and sends it on in an order that is fair between competing traffic.

The router has four real ports, which are UART serial links to laptops acting as hosts. It also has virtual ports implemented inside the FPGA. Virtual ports are fed by an on-chip traffic generator and drained by an on-chip sink, so the router can be tested at the speed of its own logic, which a UART link cannot approach. The number of ports is a Verilog parameter.

## How a packet moves through the router

**Ingress (packet in)**

UART RX -> framing -> parse and validate -> longest-prefix-match lookup

- UART RX and framing turn the incoming serial bytes into whole packets.
- Parse and validate checks the checksum, TTL and length, and drops invalid packets. It also separates control packets from data packets.
- Longest-prefix-match (LPM) lookup finds the most specific route that matches the destination address and outputs the egress port. The routing table can be updated live, while the router keeps forwarding traffic.

**Egress (packet out)**

queues -> Deficit Round Robin scheduler -> framing -> UART TX

- Queues hold packets waiting for an output port.
- The Deficit Round Robin (DRR) scheduler decides which queue is served next. It gives each flow a fair share of the output bandwidth, even when packet sizes differ.
- Framing and UART TX put the packet back on the wire.

**Control**

A keepalive mechanism modelled on BFD (RFC 5880) detects when a neighbouring link has failed. It sits on top of the working data path and is built last.

## Verification

A Python reference model implements the same algorithms (LPM, DRR and the keepalive logic) in software. The same test vectors are run through the model and through the Verilog simulation, and the outputs are compared. Every block has its own unit testbench, and a system-level testbench exercises the whole router.

## Evaluation

The router is evaluated on throughput, latency and fairness (Jain's fairness index). Because UART is far too slow to stress the pipeline, load tests use the on-chip traffic generator to drive the router at full speed. Large parameter sweeps are run in cycle-accurate simulation, and a smaller set of runs on the board confirm that hardware matches simulation and the Python model.

**Live demonstration.** While the on-chip generator drives the router at full speed, a single message is sent in over a real UART port from a laptop. The router must forward it correctly despite the load, and its time inside the router is measured.

## Research questions

The project is designed to produce measurements for a paper, so its main tunable values are Verilog parameters that can be swept:

1. How do LPM table structures trade off area, lookup latency and update cost when the table is updated live?
2. How does the DRR quantum affect fairness and latency?
3. How do keepalive interval and packet loss affect failure-detection time?