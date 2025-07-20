# Integration with X-HEEP

This guide explains how to integrate the [`HSI_ACCEL`](https://github.com/afernandez13Uclm/HSI_ACCEL) hardware accelerator into the [GR-HEEP](https://github.com/davidmallasen/GR-HEEP) platform—an extension of X-HEEP that natively supports external accelerators via XAIF and the OpenTitan Vendor system.

> **Note:**  
> Integration has been tested with the `connect-bus` branch of GR-HEEP and the COREV toolchain.

---

## Prerequisites

- [GR-HEEP](https://github.com/davidmallasen/GR-HEEP) repository (`connect-bus` branch)
- COREV toolchain (`riscv32-corev-`)
- [`HSI_ACCEL`](https://github.com/afernandez13Uclm/HSI_ACCEL) repository

---

## 1. Download and Install the COREV Toolchain

```bash
wget https://buildbot.embecosm.com/job/corev-gcc-ubuntu2204/47/artifact/corev-openhw-gcc-ubuntu2204-20240530.tar.gz
tar -xvzf corev-openhw-gcc-ubuntu2204-20240530.tar.gz
cp -r corev-openhw-gcc-ubuntu2204-20240530/ /home/$USER/tools/corev

export RISCV=/home/$USER/tools/corev
source ~/.bashrc
```

---

## 2. Clone GR-HEEP and Checkout the `connect-bus` Branch

```bash
git clone https://github.com/davidmallasen/GR-HEEP.git
cd GR-HEEP
git checkout connect-bus
```

---

## 3. Add the Vendor File

Copy the `vendor/hsi_accel.vendor.hjson` file from this repository to the `GR-HEEP/hw/vendor/` directory.

---

## 4. Include HSI_ACCEL via Vendor System

From the GR-HEEP root directory, run:

```bash
make vendor-update MODULE_NAME=hsi_accel
```

---

## 5. Update the Memory Map

Edit `config/gr-heep-cfg.hjson` to add the accelerator to the memory map and peripheral section. Example:

```json
ext_xbar_slaves: {
    hsi_accel: {
        offset: "0x10000000"
        length: "0x00010000"
    }
},

ext_periph: {
    hsi_accel: {
        offset: "0x10000000"
        length: "0x00001000"
    }
},

external_interrupts: 1
```

---

## 6. Instantiate the Accelerator in `gr_heep_peripherals.sv.tpl`

Open `hw/peripherals/gr_heep_peripherals.sv.tpl` and add the following instance:

```systemverilog
    // ===============================
    // HSI_ACCEL Accelerator Instance
    // ===============================
    /* verilator lint_off UNUSED */
    logic [47:0] hsi_in1_data, hsi_in2_data;
    logic        hsi_in1_wr_en, hsi_in2_wr_en;
    logic [47:0] hsi_out_data;
    logic        hsi_out_rd_en, hsi_out_empty;
    logic unused_err;
    /* verilator lint_on UNUSED */

    hsi_accel_obi #(
        .COMPONENT_WIDTH(16),
        .FIFO_DEPTH(16),
        .COMPONENTS_MAX(3)
    ) u_hsi_accel_obi (
        .clk_i        (clk_i),
        .rst_ni       (rst_ni),

        // OBI slave interface
        .req_i        (gr_heep_slave_req_i[0].req),
        .we_i         (gr_heep_slave_req_i[0].we),
        .be_i         (gr_heep_slave_req_i[0].be),
        .addr_i       (gr_heep_slave_req_i[0].addr),
        .wdata_i      (gr_heep_slave_req_i[0].wdata),
        .gnt_o        (gr_heep_slave_resp_o[0].gnt),
        .rvalid_o     (gr_heep_slave_resp_o[0].rvalid),
        .rdata_o      (gr_heep_slave_resp_o[0].rdata),
        .err_o        (unused_err),

        // FIFO interface (not used in this integration)
        .in1_wr_en_i  (hsi_in1_wr_en),
        .in2_wr_en_i  (hsi_in2_wr_en),
        .in1_data_i   (hsi_in1_data),
        .in2_data_i   (hsi_in2_data),
        .out_rd_en_i  (hsi_out_rd_en),
        .out_empty_o  (hsi_out_empty),
        .out_data_o   (hsi_out_data)
    );

    // Dummy assignments for FIFO interface
    assign hsi_in1_data   = 48'd0;
    assign hsi_in2_data   = 48'd0;
    assign hsi_in1_wr_en  = 1'b0;
    assign hsi_in2_wr_en  = 1'b0;
    assign hsi_out_rd_en  = 1'b0;

    assign gr_heep_peripheral_int_o[0] = 1'b0;
    assign gr_heep_peripheral_rsp_o[0] = '0;
```

---

## 7. Add the Dependency to `peripherals.core`

In your `peripherals.core` file, add:

```bash
- uclm:hsi:hsi_accel:1.0.0
```

---

## 8. Re-generate the Hardware

From the GR-HEEP root directory:

```bash
make gr-heep-gen-force
```

---

## 9. Build and Simulate the Example Project

To verify the integration, build the example app and run the simulation (adjust the `COMPILER_PREFIX` and `ARCH` as needed):

```bash
make app PROJECT=example COMPILER_PREFIX=riscv32-corev- ARCH=rv32imfc_zicsr
make verilator-sim
```

---

## References

- [HSI_ACCEL GitHub Repository](https://github.com/afernandez13Uclm/HSI_ACCEL)
- [GR-HEEP GitHub Repository](https://github.com/davidmallasen/GR-HEEP)
- [X-HEEP Project](https://github.com/openhwgroup/x-heep)
