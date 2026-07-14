# CNN Accelerator for CubeSat Onboard Cloud Detection

Master thesis project at University of Niš, Faculty of Electronic Engineering.

Design and FPGA implementation of a fixed-point Convolutional Neural Network (CNN) accelerator for onboard cloud detection on CubeSat platforms. The project targets the same application demonstrated by ESA's Phi-sat-1 mission (CloudScout), addressing the radiation reliability limitation of the commercial hardware used in that mission.

The thesis is structured in two parts. Part 1 delivers a complete hardware implementation and benchmarking against a CPU baseline. Part 2, if time allows, characterizes the accelerator under Total Ionizing Dose (TID) using a Co-60 source.

## Motivation

Modern CubeSats increasingly need onboard AI inference to reduce downlink bandwidth. The ESA CloudScout mission demonstrated CNN-based cloud detection on orbit using a commercial Intel Myriad 2 VPU, but that solution is not radiation-tolerant, limiting mission lifetime. This project designs a custom FPGA-based accelerator for the same task, taken through the full digital design flow, with the option to characterize its behavior under radiation exposure.

## Goals

### Part 1 — Hardware (guaranteed)
- Train and quantize a small CNN for cloud detection
- Design a fixed-point CNN inference accelerator in Verilog
- Verify the RTL against a Python software reference
- Implement the accelerator on a Xilinx Zynq Z7-20 FPGA
- Benchmark throughput and resource utilization against an ARM Cortex-A9 software baseline

### Part 2 — Radiation Characterization (if time allows)
- Characterize inference accuracy degradation under Total Ionizing Dose
- Produce accuracy-versus-dose curves using Co-60 exposure
- Identify failure modes (gradual vs sudden, weight memory vs datapath)

## Expected Outcomes

- Working FPGA accelerator implementation with full design flow documentation
- Performance comparison: FPGA accelerator vs ARM CPU inference
- Resource utilization analysis and quantization tradeoff study
- If Part 2 completes: TID-vs-accuracy characterization

## Project Structure

- software/ — Python CNN training, quantization, weight export
- hardware/ — Verilog RTL design
- verification/ — Testbenches and simulation scripts
- results/ — Benchmarking data, radiation experiment logs
- README.md — This file
- TODO.md — Working task list

## Tools and Technologies

### Software (Phase 1)
- Python 3.12
- PyTorch — CNN training and quantization
- NumPy, Matplotlib — data handling and visualization
- Jupyter — exploratory analysis

### Hardware Design (Phases 2-4)
- Verilog / SystemVerilog — RTL implementation
- Xilinx Vivado — synthesis, place and route, bitstream generation
- Xilinx Vitis — ARM software development on Zynq
- GNU Make — build automation


### Radiation Experiment (Phase 6, if applicable)
- Co-60 gamma source at the applied physics laboratory
- FPGA board (Zybo Z7-20 or EBAZ4206 as low-cost alternative)
- Custom test scripts for remote inference evaluation during irradiation

## Hardware Target

Xilinx Zynq XC7Z020 SoC (Zybo Z7-20 board), providing:
- Dual-core ARM Cortex-A9 for software baseline and control
- 53,200 LUTs, 106,400 flip-flops, 630 KB BRAM, 220 DSP slices for accelerator implementation

## Reference Prior Work

- Giuffrida et al., "CloudScout: A Deep Neural Network for On-Board Cloud Detection on Hyperspectral Images," Remote Sensing, 2020
- Pitonak et al., "CloudSatNet-1: FPGA-Based Quantized CNN for Satellite On-Board Cloud Detection," IEEE Access, 2022
- Libano et al., "Selective Hardening for Neural Networks in FPGAs," IEEE Transactions on Nuclear Science, 2019
- Garofalo et al., "PULP-NN: Accelerating Quantized Neural Networks on Parallel Ultra-Low-Power RISC-V Processors," Philosophical Transactions of the Royal Society A, 2020

## Status

Phase 1 in progress. See TODO.md for current tasks.

## Author

Sandra Miljković

Master's programs:
- Radiation Effects on Microelectronics and Photonics (RADMEP, European joint master's)
- Electronics and Microsystems (University of Niš)

Supervisor: 

## License

Academic use.
