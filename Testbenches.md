# 🧪 Testbenches – Functional Requirements Verification

This document describes the functional requirements validated through testbenches in the `HSI_ACCEL` project. Each testbench targets a specific RTL module and is executed using **Verilator** with waveform tracing and assertions enabled.

---

## ✅ `hsi_vector_core_tb.sv`

Testbench for the core vectorial computation unit.

### Functional Requirements Verified:
- **R1**: Correct computation of the **cross product** between signed 3-component vectors.
  - **R1.2**: `(1,0,0) × (0,1,0) → (0,0,1)`
  - **R1.3**: `(0,0,1) × (1,0,0) → (0,1,0)`
  - **R1.4**: `(1,2,3) × (4,5,6) → (−3,6,−3)`
  - **R1.5**: Handles negative values: `(−1,0,0) × (0,1,0) → (0,0,−1)`
- **R2**: Correct computation of the **dot product**.
  - **R2.1**: `(1,0,0) · (0,1,0) = 0`
  - **R2.2**: `(1,2,3) · (4,5,6) = 32`
  - **R2.3**: `(−1,0,0) · (0,1,0) = 0`
- **R3**: Error handling.
  - **R3.1**: `OP_CROSS` with `num_bands != 3` triggers `ERR_OP`.
  - **R3.2**: `num_bands > COMPONENTS_MAX` triggers `ERR_BANDS`.

### 🚀 Launch test
```bash
make hsi_core     # Build and simulate hsi_vector_core_tb

```
---

## ✅ `fifo_cache_tb.sv`

Testbench for the reusable FIFO cache module.

### Functional Requirements Verified:
- **R1**: FIFO is empty after reset (`empty == 1`).
- **R2**: Write enabled when not full (`wr_en == 1 && full == 0`).
- **R3**: `full` asserted after `DEPTH` writes.
- **R4**: Read enabled when not empty (`rd_en == 1 && empty == 0`).
- **R5**: `empty` asserted after reading all data.
- **R6**: Writes while `full == 1` do not alter state.
- **R7**: Reads while `empty == 1` do not alter state.
- **R8**: Data integrity: `data_out` matches write sequence.
- **R9**: Back-to-back write/read executes correctly.
- **R10**: Robustness under random operation sequences.

### 🚀 Launch test
```bash
make fifo_cache   # Build and simulate fifo_cache_tb
```

---

## ✅ `hsi_vector_core_wrapper_tb.sv`

Testbench for the OBI-based control wrapper of the HSI core.

### Functional Requirements Verified:
- **R1**: Registers reset correctly:
  - `OP_CODE = 0`, `NUM_BANDS = 0`, `STATUS = 0`
- **R2**: `OP_CODE` register can be written/read.
- **R3**: `NUM_BANDS` supports partial byte writes via `BE`.
- **R4**: Writing `START` triggers single-cycle `start_o` and sets `BUSY`.
- **R5**: Further writes to `START` while `BUSY` are ignored.
- **R6**: On `pixel_done_i`:
  - `DONE` is set.
  - `BUSY` is cleared.
- **R7**: Writing `CLEAR_DONE` clears `DONE`.
- **R8**: On `error_code_i` during `BUSY`:
  - `ERROR_CODE` is latched.
  - `BUSY` is cleared.
- **R9**: Writing `CLEAR_ERROR` clears `ERROR_CODE`.
- **R10**: Invalid address access:
  - Sets `err_o`.
  - Does not alter valid registers.
- **R11**: New operation can be started after clearing `DONE`.
- **R12**: `start_o` is a single-cycle pulse only.

### 🚀 Launch test
```bash
make hsi_wrapper  # Build and simulate hsi_vector_core_wrapper_tb
```

---

## ✅ `hsi_accel_obi_tb.sv`

Integration-level testbench for the top-level accelerator (`hsi_accel_obi.sv`).

### Functional Requirements Verified:
- **R1.1**: `OP_CODE` and `NUM_BANDS` are correctly written/read via OBI.
- **R1.2**: Valid CROSS operation with 3 bands yields correct cross product.
- **R2.1**: Valid DOT operation with 3 bands yields correct dot product.
- **R2.2**: DOT mode only writes to Z component; X and Y are zero.
- **R3.1**: Invalid `NUM_BANDS` with `OP_CODE=CROSS` triggers `ERR_OP`.
- **R3.2**: `NUM_BANDS > COMPONENTS_MAX` triggers `ERR_BANDS`.

### 🚀 Launch test
```bash
make hsi_obi      # Build and simulate hsi_accel_obi_tb
```

---

📘 For detailed waveform inspection and assertion traces, refer to the generated `.vcd` files and Verilator log output after running each testbench.

