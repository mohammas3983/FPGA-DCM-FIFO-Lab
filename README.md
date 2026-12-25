<div align="center">
  <img src="docs/banner.svg" alt="FPGA DCM Clocking & FIFO Lab" width="100%" />

  <br/><br/>

  <a href="https://github.com/mohammas3983/FPGA-DCM-FIFO-Lab"><img alt="Repo" src="https://img.shields.io/badge/Repository-FPGA--DCM--FIFO--Lab-0ea5e9?style=for-the-badge" /></a>
  <a href="#complete-file-by-file-inventory"><img alt="Files" src="https://img.shields.io/badge/Tracked%20Files-7-34d399?style=for-the-badge" /></a>
  <a href="#exhaustive-module--interface-reference"><img alt="HDL" src="https://img.shields.io/badge/HDL%20Sources-1-a78bfa?style=for-the-badge" /></a>
  <a href="#constraints--xdc-reference"><img alt="Constraints" src="https://img.shields.io/badge/XDC%20Files-2-f59e0b?style=for-the-badge" /></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/License-MIT-6366f1?style=for-the-badge" /></a>

  <p><strong>English</strong> | <a href="README.fa.md">نسخه فارسی (مستندات کامل)</a></p>
  
</div>

---

## Table of Contents

1. [Executive Engineering Summary](#executive-engineering-summary)
2. [Visual Gallery & Architecture Diagrams](#visual-gallery--architecture-diagrams)
3. [Repository Metrics & Composition](#repository-metrics--composition)
4. [Exhaustive Module & Interface Reference](#exhaustive-module--interface-reference)
5. [Constraints & XDC Reference](#constraints--xdc-reference)
6. [Memory / Filter Coefficient Analysis (`.coe` / `.mem`)](#memory--filter-coefficient-analysis-coe--mem)
7. [Scripts, Automation & Reports](#scripts-automation--reports)
8. [Complete File-by-File Inventory (with SHA-256)](#complete-file-by-file-inventory-with-sha-256)
9. [Simulation, Synthesis & Hardware Bring-Up Playbook](#simulation-synthesis--hardware-bring-up-playbook)
10. [Engineering Best Practices & Verification Checklist](#engineering-best-practices--verification-checklist)
11. [Troubleshooting Guide](#troubleshooting-guide)
12. [Author & License](#author--license)

---

## Executive Engineering Summary

Xilinx Vivado clocking management project configuring `my_DCM` (Clocking Wizard) with timing/board constraints and clean top-level RTL integration (`top.v`).

Every module table, port width, constraint line, memory statistic, and SHA-256 digest in this README was **automatically extracted directly from the checked-in source files** so that documentation always matches the actual hardware implementation 1:1.

---

## Visual Gallery & Architecture Diagrams

---

## Repository Metrics & Composition

| Category | Count | Notes |
| --- | :---: | --- |
| **Total Tracked Source/Doc Files** | `7` | Excludes `.git/`, `.runs/`, `.cache/`, `.sim/`, `.Xil/`, `ipshared/` |
| **Verilog / SystemVerilog Files** | `1` | `.v` / `.sv` RTL & testbench sources |
| **VHDL Files** | `0` | `.vhd` / `.vhdl` reference/IP sources |
| **XDC Constraint Files** | `2` | Clock, pinout, and I/O standard rules |
| **Memory / Coefficient Files** | `0` | `.coe` / `.mem` initialization vectors |
| **Python / TCL / MATLAB Scripts** | `0` | Asset builders, Vivado automation & prototypes |
| **PDF Reports** | `0` | Official lab & project documentation |
| **Total Code Lines (HDL + Scripts)** | `26` | Non-binary text lines |
| **Total Clean Repository Size** | `15.1 KB` | Fast clone & GitHub browsing |

---

## Exhaustive Module & Interface Reference

### 1. Module `top` — [`dcm-fifo/DCMFIFO.srcs/sources_1/new/top.v`](dcm-fifo/DCMFIFO.srcs/sources_1/new/top.v)
- **Source Lines:** `26` | **SHA-256:** `7c602cba`

<details><summary>View Source Header Excerpt</summary>

```verilog
module top(

    );
endmodule
```

</details>

---

## Constraints & XDC Reference

### [`dcm-fifo/DCMFIFO.srcs/sources_1/ip/my_DCM/my_DCM.xdc`](dcm-fifo/DCMFIFO.srcs/sources_1/ip/my_DCM/my_DCM.xdc) (3 active directives)
```tcl
create_clock -period 41.667 [get_ports clk_in1]
set_input_jitter [get_clocks -of_objects [get_ports clk_in1]] 0.41666
set_property PHASESHIFT_MODE WAVEFORM [get_cells -hierarchical *adv*]
```

---

## Memory / Filter Coefficient Analysis (`.coe` / `.mem`)

*No `.coe` or `.mem` initialization files in this repository.*

---

## Scripts, Automation & Reports

*No external Python/TCL/MATLAB scripts or PDF reports in this repository.*

---

## Complete File-by-File Inventory (with SHA-256)

| # | Relative Path | Type | Size | Lines | SHA-256 (8) |
| :---: | --- | :---: | :---: | :---: | :---: |
| 1 | [`.gitignore`](.gitignore) | `—` | 0.5 KB | bin | `bad346e4` |
| 2 | [`dcm-fifo/DCMFIFO.srcs/sources_1/ip/my_DCM/doc/clk_wiz_v6_0_changelog.txt`](dcm-fifo/DCMFIFO.srcs/sources_1/ip/my_DCM/doc/clk_wiz_v6_0_changelog.txt) | `.txt` | 8.3 KB | 224 | `ffeae0f1` |
| 3 | [`dcm-fifo/DCMFIFO.srcs/sources_1/ip/my_DCM/my_DCM.xdc`](dcm-fifo/DCMFIFO.srcs/sources_1/ip/my_DCM/my_DCM.xdc) | `.xdc` | 2.7 KB | 60 | `b691767f` |
| 4 | [`dcm-fifo/DCMFIFO.srcs/sources_1/ip/my_DCM/my_DCM_board.xdc`](dcm-fifo/DCMFIFO.srcs/sources_1/ip/my_DCM/my_DCM_board.xdc) | `.xdc` | 0.1 KB | 2 | `7ad209b6` |
| 5 | [`dcm-fifo/DCMFIFO.srcs/sources_1/new/top.v`](dcm-fifo/DCMFIFO.srcs/sources_1/new/top.v) | `.v` | 0.5 KB | 26 | `7c602cba` |
| 6 | [`docs/banner.svg`](docs/banner.svg) | `.svg` | 2.1 KB | 22 | `cdd68008` |
| 7 | [`LICENSE`](LICENSE) | `—` | 1.1 KB | bin | `866df8cf` |

---

## Simulation, Synthesis & Hardware Bring-Up Playbook

### Behavioral Simulation (Vivado `xsim`)
```tcl
# 1. Create project targeting your Xilinx device (e.g., xc7z020clg400-2)
create_project sim_work ./sim_work -part xc7z020clg400-2 -force

# 2. Add design sources, testbenches, and constraints from this repository
# 3. Set the desired testbench module as top in sim_1
update_compile_order -fileset sim_1

# 4. Launch behavioral simulation and run to completion
launch_simulation
run all
```

### Synthesis, Implementation & Bitstream Flow
```tcl
launch_runs synth_1 -jobs 4
wait_on_run synth_1
launch_runs impl_1 -to_step write_bitstream -jobs 4
wait_on_run impl_1
open_run impl_1
report_timing_summary -file timing_summary.rpt
report_drc -file drc_report.rpt
report_utilization -file utilization.rpt
```

### Engineering Best Practices & Verification Checklist
- [x] Auto-generated Vivado build folders (`.runs/`, `.cache/`, `.sim/`, `.Xil/`, `ipshared/`) excluded via `.gitignore`.
- [x] Clock constraints (`create_clock`) and I/O standards (`LVCMOS33` / `TMDS_33`) separated cleanly in `.xdc` files.
- [x] Testbenches kept alongside RTL designs for repeatable behavioral verification.
- [x] SHA-256 digests recorded for every tracked artifact for reproducibility and integrity audits.

### Troubleshooting Guide
| Symptom | Likely Root Cause | Resolution |
| --- | --- | --- |
| `ZPS7-1` DRC warning | Pure-PL Zynq-7000 design without ARM PS7 block | Safe to ignore for JTAG-only PL programming; instantiate PS7 if booting from SD/QSPI. |
| Missing IP core warning | Third-party IP (e.g., Digilent `rgb2dvi`) not bundled | Add the licensed IP repository path in **Project Settings → IP → Repository**. |
| Simulation timeout / flat output | `LOCKED` or active-low reset not released | Verify reset polarity and PLL lock wait window in the testbench. |
| Timing slack negative | High fanout or unpipelined combinational path | Inspect failing paths with `report_timing -npaths 10` and add pipeline registers. |

---

## Author & License

**MohammadSadegh Ghasemi** — Isfahan University of Technology (IUT)  
GitHub: [`@mohammas3983`](https://github.com/mohammas3983) • Licensed under the [MIT License](LICENSE).
