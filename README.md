# GCN Accelerator — RTL to GDSII in 7 nm
A Graph Convolutional Network (GCN) accelerator taken through the full ASIC flow in a 7 nm PDK, from SystemVerilog RTL to GDSII.
## What it does
GCN inference in two steps: combination (node features x weight matrix) and aggregation (gathering information from neighbouring nodes). The sparse graph is stored in COO format so only non-zero edges are processed, and 5-bit fixed-point arithmetic trades a little precision for much lower power and area than floating point.
## Flow
SystemVerilog RTL -> ModelSim verification (pre-synthesis, post-synthesis, post-APR) -> Synopsys Design Compiler synthesis -> Cadence Innovus place-and-route with TCL scripts -> Cadence Virtuoso physical verification (DRC/LVS) -> STA for power, performance and area.
## Results
- End-to-end latency under 8 ns, about 10% latency improvement
- About 10% chip-area reduction
- Total power 91.38 mW, 582,805 gates, 264,801 cells, 407,870.7 um^2
## Lesson
In AI workloads, moving data costs more energy than computing on it. That is what motivates my interest in in-memory and neuromorphic computing.
