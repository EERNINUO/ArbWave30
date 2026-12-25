<!-- Assisted-by: DeepSeek - 文档框架 -->

# CDCI6214 时钟配置例程

本工程是用于通过 I2C 配置模拟板时钟发生器 CDCI6214 的独立调试工具，**不是 ArbWave30 主 MCU 固件的一部分**；仓库不提供预编译二进制，需自行编译烧录。

## 工程信息

- **目标 MCU**：STM32F411CEU6（CubeMX 工程 `Clock_config.ioc`，Keil MDK 工程 `MDK-ARM/Clock_config.uvprojx`）
- **接口**：I2C1（`PB6` = SCL、`PB7` = SDA，`i2c.c` 配置速率 10 kHz）；CDCI6214 I2C 7 位地址 `0x74`（HAL 传 `0x74 << 1 = 0xE8`）
- **复位线**：`C_RST` = `PA0`（拉低 10 ms 后释放，10 ms 后写入配置）
- **配置入口**：`Core/Src/main.c` 中延时复位后调用 `CDCI6214_WriteConfig(&hi2c1, CDCI6214_I2C_ADDR << 1)`

## 核心文件

| 文件 | 说明 |
|------|------|
| `Core/Inc/Clock_Generator_Config.h` | 寄存器配置表 `cdci6214_regs[]`（R68~R0 共 69 条，已做 STM32 小端字节交换）与版本宏 `CDCI6214_CONFIG_VERSION`（当前 `v0.1.0`，与模拟板 `Rev A` 配套） |
| `Core/Src/Clock_Generator_Config.c` | `CDCI6214_WriteConfig()`：通过 `HAL_I2C_Mem_Write` 以 16 位寄存器地址 + 2 字节数据逐条写入 |
| `MDK-ARM/Clock_config.uvprojx` | Keil MDK 工程 |

## 使用步骤

1. 用 Keil MDK 打开 `MDK-ARM/Clock_config.uvprojx`，编译并烧录到配置用的 STM32F411 板。
2. 按模拟板引出的 IIC 配置排针接线（共地、3.3V 电平，具体引脚以原理图/丝印为准），上电运行；例程复位 CDCI6214 后写入全部寄存器。
3. 上电验证时钟输出（`TODO(补充实测步骤)`）。
4. 修改时钟配置时，请先查阅 [`docs/时钟配置说明.md`](../../docs/时钟配置说明.md) 的 TICS Pro 流程与**寄存器大小端**说明，并同步版本号；`ArbWave30.tcs` 与 `HexRegisterValues.txt` 位于 [`hardware/analog_board/clock/`](../../hardware/analog_board/clock/README.md)。

## 版本与许可

- 时钟配置独立 SemVer（当前 `v0.1.0`），规则见 [`docs/版本约定.md`](../../docs/版本约定.md)。
- 自有代码 GPL-3.0-only；`Drivers/` 下 ST HAL（BSD-3-Clause）与 CMSIS（Apache-2.0）按原许可分发，见 [`NOTICE.md`](../../NOTICE.md)。
- 已知问题：当前 10 MHz TCXO 压摆率不满足 CDCI6214 CMOS 输入要求，暂用交流差分模式替代，后续硬件版本需增加时钟缓冲器。
