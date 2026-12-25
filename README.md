<div align="center">
  <img src="docs/banner.svg" alt="DCM Clocking & FIFO Lab" width="100%" />
  <br/><br/>
  [![License](https://img.shields.io/badge/License-MIT-6366F1?style=for-the-badge)](LICENSE)
  <p><strong>English</strong> | <a href="README.fa.md">نسخه فارسی</a></p>
</div>

---

## Overview

This laboratory project demonstrates configuring a Xilinx **Clocking Wizard (`my_DCM`)** IP core and integrating it into a clean top-level Verilog module (`top.v`) with generated timing constraints (`my_DCM.xdc`, `my_DCM_board.xdc`).

## Key Files

| File | Description |
| --- | --- |
| `dcm-fifo/DCMFIFO.srcs/sources_1/new/top.v` | Top-level Verilog integration module |
| `dcm-fifo/DCMFIFO.srcs/sources_1/ip/my_DCM/my_DCM.xdc` | Clocking Wizard timing constraints |
| `dcm-fifo/DCMFIFO.srcs/sources_1/ip/my_DCM/my_DCM_board.xdc` | Board-specific pin/clock constraints |


---

<div align="center">
  <strong>MohammadSadegh Ghasemi</strong> — Isfahan University of Technology (IUT)<br/>
  GitHub: <a href="https://github.com/mohammas3983">@mohammas3983</a>
</div>
