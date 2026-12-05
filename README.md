## Hi there, I'm Ly Tuan Nghi

Integrated Circuit Design undergraduate at **University of Science, VNU-HCM (HCMUS)** focusing on **Digital IC Design**, **RTL Design & Verification (SystemVerilog / Verilog-2005 / Cocotb)**, and **Open-Source SkyWater 130nm Physical Implementation**.

---

## SkyWater 130nm Full-Flow IC & SoC Portfolio (29 Repositories)

Every hardware repository below includes **Verilog-2005 RTL (`-Wall -g2005`, 0 warnings)**, **self-checking verification testbenches**, **auto-extracted RTL & CMOS SVG/Draw.io schematics**, **SPICE structural netlists**, **labeled SkyWater 130nm GDSII layouts (`0` geometric DRC violations)**, **LEF/DEF abstracts**, **schematic-vs-layout LVS audits**, and **automated GitHub Actions CI**.

### SoC Integration & RISC-V Processors
- [`fullchip-asic-soc`](https://github.com/lytuannghi/fullchip-asic-soc) — Full-Chip 17-Pad RISC-V RV32I Microcontroller SoC (ROM, 4KB SRAM, APB Peripherals, Padring)
- [`riscv-soc-ai-accelerator`](https://github.com/lytuannghi/riscv-soc-ai-accelerator) — RISC-V RV32I + Edge-AI Tensor NPU + APB UART SoC
- [`riscv-soc-apb-uart`](https://github.com/lytuannghi/riscv-soc-apb-uart) — RISC-V RV32I + Zero-Wait Interconnect + APB3 UART SoC
- [`edge-ai-acceleration-soc`](https://github.com/lytuannghi/edge-ai-acceleration-soc) — RISC-V + AXI4 Crossbar + Systolic NPU Acceleration SoC
- [`riscv-vector-processor-rvv`](https://github.com/lytuannghi/riscv-vector-processor-rvv) — RISC-V Vector (RVV) 3-Read-Port Coprocessor & LSU
- [`crypto-security-soc`](https://github.com/lytuannghi/crypto-security-soc) — Secure Enclave SoC (RV32I + PMP + AES-256 + SHA-256 + TRNG)
- [`vga-retro-gaming-soc`](https://github.com/lytuannghi/vga-retro-gaming-soc) — RISC-V VGA Tilemap & Programmable Sound Generator SoC

### High-Speed Interfaces, Storage & Interconnect
- [`pcie-gen3-controller`](https://github.com/lytuannghi/pcie-gen3-controller) — PCIe Gen3 PHY/PIPE/LTSSM/DLL/TLP & DMA Controller
- [`usb3-superspeed-controller`](https://github.com/lytuannghi/usb3-superspeed-controller) — USB 3.0 SuperSpeed PIPE, LTSSM, Packet & AXI4 DMA Core
- [`ethernet-10g-mac-phy`](https://github.com/lytuannghi/ethernet-10g-mac-phy) — 10GbE 64B/66B PCS, XGMII, IEEE 802.3x PAUSE MAC Subsystem
- [`lpddr4-memory-controller`](https://github.com/lytuannghi/lpddr4-memory-controller) — JEDEC LPDDR4 DFI 4.0 Memory Controller & Command Scheduler
- [`nvme-ssd-flash-controller`](https://github.com/lytuannghi/nvme-ssd-flash-controller) — NVMe Queue Manager, FTL, 64-bit BCH ECC & Toggle NAND Controller
- [`can-fd-automotive-controller`](https://github.com/lytuannghi/can-fd-automotive-controller) — Automotive CAN-FD Controller with Dual Bit-Timing, CRC-15/17/21 & TDC
- [`noc-multiagent-cocotb`](https://github.com/lytuannghi/noc-multiagent-cocotb) — 2x2 Wormhole 2D-Mesh NoC with Verilog, VCD Profiler & Cocotb 2.1 Co-Sim

### DSP, Vision, RF, Cryptography & Automotive Control
- [`dsp-floating-point-fft-accelerator`](https://github.com/lytuannghi/dsp-floating-point-fft-accelerator) — 2048-Point IEEE-754 Ping-Pong Radix-4/2 AXI4-Stream FFT/IFFT
- [`ecc-p256-crypto-accelerator`](https://github.com/lytuannghi/ecc-p256-crypto-accelerator) — Constant-Time NIST P-256 Montgomery Ladder & FIPS 186-4 ECDSA Core
- [`quantum-qkd-random-engine`](https://github.com/lytuannghi/quantum-qkd-random-engine) — BB84 QKD Sifting, 6-Stage Cascade Reconciler & Toeplitz Privacy Amp
- [`h264-video-encoder-asic`](https://github.com/lytuannghi/h264-video-encoder-asic) — H.264 4x4 Intra Prediction, Integer DCT, LUT Quantizer & CAVLC
- [`mipi-csi2-camera-receiver`](https://github.com/lytuannghi/mipi-csi2-camera-receiver) — MIPI CSI-2 D-PHY RX, RAW10 Depacker & 3x3 Gaussian/Sobel ISP
- [`optical-lidar-dsp-tof`](https://github.com/lytuannghi/optical-lidar-dsp-tof) — Direct Time-of-Flight LiDAR (CFD, TDC, Multi-Peak Histogram DSP)
- [`audio-anc-dsp-soc`](https://github.com/lytuannghi/audio-anc-dsp-soc) — Philips I2S FxLMS Adaptive Active Noise Cancellation DSP Core
- [`foc-bldc-motor-controller`](https://github.com/lytuannghi/foc-bldc-motor-controller) — Sensorless Field-Oriented Control (Clarke/Park/CORDIC/SMO/SVPWM)
- [`satellite-gnss-baseband-receiver`](https://github.com/lytuannghi/satellite-gnss-baseband-receiver) — 32-Channel GPS L1 C/A & Galileo E1 Correlation Baseband Receiver
- [`apb-uart-verification-suite`](https://github.com/lytuannghi/apb-uart-verification-suite) — AMBA 3 APB UART IP Core & Self-Checking Verification Suite

### Full-Custom & Physical Layout (SkyWater 130nm)
- [`layout-sram-array`](https://github.com/lytuannghi/layout-sram-array) — Full-Custom 6T SRAM Bitcell (`2.2 x 2.4 um`), Analytical Butterfly SNM & 1Kb Array
- [`layout-apb-uart`](https://github.com/lytuannghi/layout-apb-uart) — Standard-Cell Physical Design, Dual Power Ring & H-Tree CTS for APB UART
- [`layout-noc-router`](https://github.com/lytuannghi/layout-noc-router) — 5-Port 34-bit Wormhole Crossbar & VC Buffer Physical Layout
- [`layout-ai-accelerator`](https://github.com/lytuannghi/layout-ai-accelerator) — 4x4 INT8 Systolic MAC Processing Element Array Physical Layout
- [`layout-fullchip-soc`](https://github.com/lytuannghi/layout-fullchip-soc) — 1.2 mm x 1.2 mm 17-Pad ESD Ring & Full-Chip Tape-Out Layout

---

## Core Technical Stack
- **HDL & Verification:** Verilog-2005 (`iverilog -Wall -g2005`), SystemVerilog, Cocotb, Self-Checking Scoreboards
- **Circuit & Layout:** SkyWater 130nm (`sky130_fd_sc_hd` / `sky130_fd_pr`), GDSII, LEF/DEF 5.8, SPICE/CDL, DRC & Structural LVS
- **Scripting & CI:** Python (`gdstk`, `numpy`, `scipy`, `matplotlib`), GitHub Actions CI

## Contact
- **Email:** lytuannghi712@gmail.com
- **LinkedIn:** https://www.linkedin.com/in/tu%E1%BA%A5n-nghi-l%C3%BD-76095b425/
