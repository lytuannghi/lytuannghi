# Lý Tuấn Nghi (`lytuannghi`)

Electronics & Telecommunications undergraduate (**HCMUS, VNU-HCM**) pursuing **Digital IC Design & Verification** internships.  
I design and verify hardware across the stack — from cycle-accurate **LPDDR4 memory scheduling** (`C++` / `DRAMsim3` / `gem5`) and **SkyWater 130nm full-custom GDSII** to **bare-metal STM32 firmware & 2-layer PCBs**.

---

## Featured Projects

| Repository | Domain | Key Verified Highlights |
| :--- | :--- | :--- |
| **[`lpddr4-dramsim3-scheduling`](https://github.com/lytuannghi/lpddr4-dramsim3-scheduling)** | Memory Controller Architecture & Simulation (`C++`, `DRAMsim3`, `gem5`, `RISC-V`) | Strict HoL FCFS scheduler (`458,849` Catch2 assertions PASS); LPDDR4-2133 x32 `8.5333 GB/s` (`100.00%` peak); Qwen2.5-0.5B `REC16` **`8.4693 ± 0.0064 GB/s`** vs `2.3996 GB/s` close-page; Shared MC CPU p99 **`−22.5%`**; 76-case RISC-V 4-core gem5 closed-loop (`O3+PF` `ρ = 0.8500`, `XOR1` `−8.9%`/`−12.2%` cycles, `T=400` `CPU-mix −5.71%`). |
| **[`stm32-smart-home-controller`](https://github.com/lytuannghi/stm32-smart-home-controller)** | Embedded Firmware & PCB (`Bare-Metal C`, `STM32F103C8T6`, `KiCad 9.0.6`, `Python`) | Register-level firmware @ HSI 8 MHz (SysTick 1 kHz, ADC1 8-sample avg, TIM2 DHT11, TIM4_CH1 50 Hz SG90 ramp, USART1/JDY-31 Bluetooth SPP); custom 2-layer PCB (**0 ERC / 0 DRC / 0 unconnected**); **`20/20`** host GCC logic checks PASS; zero-framework Python HTTP dashboard. |
| **[`sky130-8bit-comparator`](https://github.com/lytuannghi/sky130-8bit-comparator)** | Full-Custom Digital VLSI (`SkyWater 130nm`, `Xschem`, `Magic`, `Netgen`, `OpenSTA`, `Ngspice`) | 8-bit signed two's complement OR-tree comparator (**40** `_1` standard cells, zero-overhead sign swap); **`65,536/65,536`** exhaustive Icarus Verilog vectors PASS; Magic DRC **0 errors** (`173.30 µm²`, `93%` util, `met1`/`met2`); Netgen LVS **`Circuits match uniquely`**; OpenSTA **`1123.6 MHz`** pre / **`1020.4 MHz`** post-SPEF; Ngspice post-layout **`0.874 ns`** (`931.1 MHz`). |

---

## Other Public Repositories

- **[`lpddr4-memory-controller`](https://github.com/lytuannghi/lpddr4-memory-controller)** — SystemVerilog/Verilog LPDDR4 memory controller RTL repository.
- **[`nlyield-web`](https://github.com/lytuannghi/nlyield-web)** — Web application project.

---

## Contact

- GitHub: [@lytuannghi](https://github.com/lytuannghi)
