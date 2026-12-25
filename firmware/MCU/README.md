<!-- Assisted-by: DeepSeek - 文档框架 -->

# MCU 固件构建说明

## 版本

- 当前 MCU 固件版本：`v0.1.0`，定义在 `Application/Middlewares/User/scpi/scpi_def.h` 的 `VERSION` 宏，可通过 SCPI `*IDN?` 查询（第三字段）。
- **v0.1.0 仓库只保存源码，不存放预编译二进制**；预编译二进制随 GitHub Release 附件发布，也可按本说明补齐依赖后自行编译。版本规则见 [`docs/版本约定.md`](../../docs/版本约定.md)。

## 构建与烧录环境

- STM32CubeMX：6.19.0（可选，用于补齐或重新生成 STM32 USB Device Library）。
- Keil MDK-ARM：5.41；目标 `ArbWave30`，器件 `STM32F411CEUx`（实际芯片 STM32F411CEU6），工程引用 `Keil.STM32F4xx_DFP.3.0.0`。
- 下载/调试：ST-Link V2（SWD）。控制板调试排针 J3：1=NRST、2=DEBUG_RX、3=DEBUG_TX、4=SWCLK、5=SWDIO、6=GND；控制板需独立 24V 供电。
- 构建输出：`Application/MDK-ARM/ArbWave30/ArbWave30.axf` 与 `ArbWave30.hex`（构建产物已忽略，不入库）。
- 完整烧录步骤（Keil 选择 ST-Link Debugger、SWD/Flash 设置、Download 与 `*IDN?` 验证）见 [用户操作手册 §7.1](../../docs/用户手册/用户操作手册.md)。

## 目录

| 工程 | 说明 |
|------|------|
| `Application/` | 主固件：SCPI 解析 + USB CDC + FreeRTOS |
| `SCPI_Test/` | SCPI 解析移植验证工程 |
| `MCU_Test_Hardware/min_system_test/` | 最小系统测试 |
| `MCU_Test_Hardware/analog_hardware_test/` | 模拟板硬件测试 |

> CDCI6214 时钟配置例程已移至 [`tools/clock_config/`](../../tools/clock_config/)，不属于 MCU 主固件；配置说明见 [`docs/时钟配置说明.md`](../../docs/时钟配置说明.md)。

## 构建前必须补齐：STM32 USB Device Library

本仓库**不包含** `Middlewares/ST/STM32_USB_Device_Library`。

原因：该库适用 ST 的 **SLA0044（Ultimate Liberty）**，其中

- 第 4 条：只能与 ST 制造的 MCU/MPU 配合使用；
- 第 5 条：不得以任何方式使其受任何开源许可（GPL、EPL、Apache、BSD、MIT 等）约束。

本项目固件以 **GPL-3.0-only** 发布，二者不兼容。若把该库随仓库分发，会同时违反 SLA0044 与 GPL-3.0。因此它由使用者自行获取，并已加入 `.gitignore`。

### 获取方式

需要补库的工程有两个：`Application/` 与 `SCPI_Test/`。请从 ST 官方获取 STM32CubeF4（在 STM32CubeMX 的 *Help → Manage Embedded Software Packages* 中安装），然后任选一种方式：

**方式 A：从 STM32CubeF4 包直接复制（推荐，不改动现有工程）**

STM32CubeF4 包中已包含 `Middlewares/ST/STM32_USB_Device_Library/`，将其整个目录复制到：

- `firmware/MCU/Application/Middlewares/ST/STM32_USB_Device_Library/`
- `firmware/MCU/SCPI_Test/Middlewares/ST/STM32_USB_Device_Library/`

该目录已在 `.gitignore` 中，请勿提交。

**方式 B：用 STM32CubeMX 重新生成**

用 STM32CubeMX 打开 `Application/ArbWave30.ioc` 与 `SCPI_Test/SCPI_Test.ioc`（两个工程都已启用 `USB_DEVICE` 中间件的 `USB_DEVICE_CDC_FS`），确认配置后执行 **Generate Code**，CubeMX 会在 `Middlewares/ST/` 下生成 `STM32_USB_Device_Library`。

> 注意：CubeMX 重新生成可能重写 `.uvprojx`、RTE 配置以及 HAL/FreeRTOS/USB 生成文件；手工修改在 USER CODE 区之外的部分、以及 Keil 工程中自定义的分组/文件需要自行恢复。建议先备份，或仅将 CubeMX 生成的 `Middlewares/ST/STM32_USB_Device_Library/` 复制回现有工程，再用 Keil 编译验证。

`ArbWave30.uvprojx` 与 `SCPI_Test.uvprojx` 的包含路径已按上述位置配置，补齐后可直接用 Keil 打开。

### 后续工作

计划迁移到 **TinyUSB**（MIT），以消除上述许可冲突，并摆脱对 Keil 的依赖（配合迁移到 GCC 工具链）。
