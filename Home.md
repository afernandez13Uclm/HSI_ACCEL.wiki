# HSI_ACCEL - Hyperspectral Imaging Accelerator

Welcome to the **HSI_ACCEL** project wiki. This repository provides a SystemVerilog RTL implementation of a hardware accelerator tailored for vector processing in Hyperspectral Imaging (HSI) systems. The accelerator includes a vector computation core, FIFO buffering, and an OBI-compliant wrapper for integration into RISC-V SoCs such as [X-HEEP](https://github.com/pulp-platform/x-heep).

---

## 📚 Wiki Overview

- [Architecture](./Architecture): Description of RTL modules (`hsi_vector_core`, `wrapper`, `fifo_cache`, etc.).
- [Testbenches](./Testbenches): Unit and integration testbenches with coverage and requirement validation.
- [Integration with X-HEEP](./Integration-with-X-HEEP): Steps to integrate this module using the GR-HEEP vendor system.
- [Usage with Verilator](./Usage-with-Verilator): How to compile and simulate the accelerator using Verilator.
- [Functional Requirements](./Functional-Requirements): Functional specifications (R1–R6) and how they are validated.
- [Doxygen Documentation](./Doxygen-Documentation): Generating structural and API documentation for the design.

---

## 🔧 Features

- Parameterized vector core for 3x16-bit cross and dot product operations.
- FIFO-based input buffering for HSI data.
- OBI-compliant memory-mapped slave interface (32-bit aligned).
- Control and status registers for configuration, error reporting and monitoring.
- Designed for integration into SoC designs with optional DMA/interrupt support.
- Verified through testbenches with assertions and waveform tracing.

---

## 🚀 Quickstart

To simulate using Verilator:

```bash
make hsi_obi
```

To view waveforms using GTKWave:

```bash
gtkwave build/dump.vcd
```

> See [Usage with Verilator](./Usage-with-Verilator) for more instructions on building, tracing, and debugging.

---

## 📂 Project Structure

```
HSI_ACCEL/
├── hw/rtl/                # RTL source files (SystemVerilog)
├── sw/                    # xheep sw files to core integration
├── tb/                    # Testbenches (unit/integration)
├── sim/                   # Verilator C++ simulation harness
├── vendor/                # GR-HEEP vendor metadata for X-HEEP integration
├── Makefile               # Build and simulation automation
├── hsi_accel.core         # Package core file for x-heep integration
```

---

## 📄 License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT), allowing permissive reuse in both open-source and commercial projects.

---

