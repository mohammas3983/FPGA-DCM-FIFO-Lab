<div dir="rtl">

<div align="center">
  <img src="docs/banner.svg" alt="آزمایش مدیریت کلاک DCM و FIFO روی FPGA" width="100%" />
  <br/><br/>
  <a href="#فهرست-کامل-فایل‌ها"><img alt="Files" src="https://img.shields.io/badge/Files-7-34d399?style=for-the-badge" /></a>
  <a href="#مرجع-ماژول‌های-rtl"><img alt="HDL" src="https://img.shields.io/badge/HDL-1-a78bfa?style=for-the-badge" /></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/License-MIT-6366f1?style=for-the-badge" /></a>
  <p><strong>فارسی</strong> | <a href="README.md">English Documentation (مستندات کامل)</a></p>

</div>

---

## معرفی جامع پروژه

آزمایش مدیریت کلاک با هسته `my_DCM` (Clocking Wizard) و اتصال آن به ماژول سطح بالای `top.v` همراه با قیود زمانی.

تمام جداول ماژول‌ها، پورت‌ها، پارامترها، قیدهای `.xdc`، آمار فایل‌های `.coe/.mem` و هش‌های SHA-256 **مستقیماً از سورس واقعی داخل مخزن استخراج شده‌اند**.

---

## آمار و ساختار مخزن

| شاخص | مقدار |
| --- | :---: |
| **کل فایل‌های تمیز** | `7` |
| **فایل‌های Verilog / SystemVerilog** | `1` |
| **فایل‌های VHDL** | `0` |
| **فایل‌های قید XDC** | `2` |
| **فایل‌های حافظه/ضریب (`.coe/.mem`)** | `0` |
| **اسکریپت‌های Python / TCL / MATLAB** | `0` |
| **گزارش‌های PDF** | `0` |
| **مجموع خطوط کد (HDL + اسکریپت)** | `26` |
| **حجم کل مخزن** | `15.1 KB` |

---

## مرجع ماژول‌های RTL

### 1. ماژول `top` — [`dcm-fifo/DCMFIFO.srcs/sources_1/new/top.v`](dcm-fifo/DCMFIFO.srcs/sources_1/new/top.v) (`26` خط | SHA-256: `7c602cba`)

---

## فهرست کامل فایل‌ها

| # | مسیر فایل | نوع | حجم | SHA-256 |
| :---: | --- | :---: | :---: | :---: |
| 1 | [`.gitignore`](.gitignore) | `—` | `0.5 KB` | `bad346e4` |
| 2 | [`dcm-fifo/DCMFIFO.srcs/sources_1/ip/my_DCM/doc/clk_wiz_v6_0_changelog.txt`](dcm-fifo/DCMFIFO.srcs/sources_1/ip/my_DCM/doc/clk_wiz_v6_0_changelog.txt) | `.txt` | `8.3 KB` | `ffeae0f1` |
| 3 | [`dcm-fifo/DCMFIFO.srcs/sources_1/ip/my_DCM/my_DCM.xdc`](dcm-fifo/DCMFIFO.srcs/sources_1/ip/my_DCM/my_DCM.xdc) | `.xdc` | `2.7 KB` | `b691767f` |
| 4 | [`dcm-fifo/DCMFIFO.srcs/sources_1/ip/my_DCM/my_DCM_board.xdc`](dcm-fifo/DCMFIFO.srcs/sources_1/ip/my_DCM/my_DCM_board.xdc) | `.xdc` | `0.1 KB` | `7ad209b6` |
| 5 | [`dcm-fifo/DCMFIFO.srcs/sources_1/new/top.v`](dcm-fifo/DCMFIFO.srcs/sources_1/new/top.v) | `.v` | `0.5 KB` | `7c602cba` |
| 6 | [`docs/banner.svg`](docs/banner.svg) | `.svg` | `2.1 KB` | `cdd68008` |
| 7 | [`LICENSE`](LICENSE) | `—` | `1.1 KB` | `866df8cf` |

---

## راهنمای اجرا و عیب‌یابی

- فایل‌های RTL و تست‌بنچ‌ها را در یک پروژه Vivado هدف قرار داده و `Behavioral Simulation` یا `Synthesis → Implementation → Bitstream` را اجرا کنید.
- هشدار `ZPS7-1` در طراحی‌های تمام-PL روی Zynq-7000 طبیعی است و مانع پروگرم کردن از طریق JTAG نیست.
- تمام پوشه‌های بیلد سنگین Vivado و `ipshared/` توسط `.gitignore` حذف شده‌اند.

---

<div align="center"><strong>محمدصادق قاسمی</strong> — دانشگاه صنعتی اصفهان | گیت‌هاب: <a href="https://github.com/mohammas3983">@mohammas3983</a> | لایسنس MIT</div>
</div>