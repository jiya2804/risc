# RISC-V 5-Stage Pipelined Processor Core

A high-performance, cycle-accurate **5-Stage Pipelined RISC-V (RV32I)** processor core designed in SystemVerilog. The microarchitecture is engineered to optimize instruction throughput by resolving data dependencies via **register forwarding** and minimizing control stalls using a dynamic **Branch Target Buffer (BTB)**.

Through these microarchitectural optimizations, the core's average **CPI (Cycles Per Instruction) improved from 1.8 to 1.3** on nested-loop benchmarks.

---

## 📖 Microarchitecture Overview
The processor implements the classic Hennessy-Patterson 5-stage RISC pipeline:
- Register Forwarding from EX/MEM and MEM/WB.
- Load-Use Hazard Stall logic (1-cycle bubble).
- Dynamic Branch Prediction with 16-entry BTB and 2-bit saturating counters.

---

## 🚀 Running the Simulator
Ensure you have Python installed, then run:
```bash
py tests/run_tests.py
```
