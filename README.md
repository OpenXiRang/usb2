# usb2

基于 BH（`Usb2Proto.bs`）与 BSV（`Usb2.bsv`）的可配置 USB 2.0 控制器。

## 特性与参数

- `mode`: `device` / `host` / `otg`
- `phy`: `fs`（全速 D+/D-/OE/pullup）/ `ulpi`（8 位 60 MHz ULPI）
- `endpoints`: 1–16
- `fifoDepth`: 4–64
- `sof`: 可选 1 ms SOF 帧计数器与中断
- 控制面：`RegIf#(8, 32)`（默认可包装为 APB4）

## ICS55 PLL 时钟配方

配合 `pdk/ics55/pll.yaml` 中的 `PLL_TOP` 宏：

- 全速 48 MHz：`usb2_fs_48m`（24 MHz 参考 × N=32，VCO 768 MHz，OD=/8 得 96 MHz 后二分频）
- ULPI 60 MHz：`usb2_ulpi_60m`（20 MHz 参考 × N=48，VCO 960 MHz，OD=/8 得 120 MHz 后二分频）
