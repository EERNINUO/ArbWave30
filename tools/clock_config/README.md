<!-- Assisted-by: DeepSeek - 文档框架 -->

# CDCI6214 时钟配置例程

本工程是用于通过 I2C 配置模拟板时钟发生器 CDCI6214 的独立调试工具，**不是 ArbWave30 主 MCU 固件的一部分**，也不烧录到控制板主 MCU；运行在独立的 STM32F411CEU6 配置板上。仓库只保存源码、不保存预编译二进制，需自行编译烧录（如 GitHub Release 提供二进制附件，以附件为准）。调试时推荐优先使用 TI **USB2ANY + TICS Pro** 直接读写；本工程是另一条独立写入路径（两者任选其一，见 [`docs/时钟配置说明.md`](../../docs/时钟配置说明.md)）。

## 工程信息

- **目标 MCU**：STM32F411CEU6（CubeMX 工程 `Clock_config.ioc`，Keil MDK 工程 `MDK-ARM/Clock_config.uvprojx`；测试环境 Keil MDK-ARM 5.41 + ST-Link V2）
- **接口**：I2C1（`PB6` = SCL、`PB7` = SDA，`i2c.c` 配置速率 10 kHz）；CDCI6214 I2C 7 位地址 `0x74`（HAL 传 `0x74 << 1 = 0xE8`）
- **复位线**：`C_RST` = `PA0`（拉低 10 ms 后释放，10 ms 后写入配置）
- **模拟板配置排针 J3（1×4 2.54mm，3.3V I2C）**：1=RESET_N、2=SCL、3=SDA、4=GND；板上 RESET_N/SCL/SDA 分别经 4.7kΩ 上拉到时钟 VDD，J3 没有电源引脚，模拟板必须正常上电，配置板与模拟板共地
- **配置入口**：`Core/Src/main.c` 中延时复位后调用 `CDCI6214_WriteConfig(&hi2c1, CDCI6214_I2C_ADDR << 1)`

## 核心文件

| 文件 | 说明 |
|------|------|
| `Core/Inc/Clock_Generator_Config.h` | 寄存器配置表 `cdci6214_regs[]`（R68~R0 共 69 条，已做 STM32 小端字节交换）与版本宏 `CDCI6214_CONFIG_VERSION`（当前 `v0.1.0`，与模拟板 `Rev A` 配套） |
| `Core/Src/Clock_Generator_Config.c` | `CDCI6214_WriteConfig()`：通过 `HAL_I2C_Mem_Write` 以 16 位寄存器地址 + 2 字节数据逐条写入 |
| `MDK-ARM/Clock_config.uvprojx` | Keil MDK 工程 |

## 使用步骤

1. 用 Keil MDK-ARM 5.41 打开 `MDK-ARM/Clock_config.uvprojx`，在 Options for Target 中选择 ST-Link Debugger（SWD），编译并烧录到独立的 STM32F411CEU6 配置板。
2. 断电接线：配置板 `PA0`（C_RST）→ 模拟板 J3-1（RESET_N）；`PB6`（I2C1_SCL）→ J3-2（SCL）；`PB7`（I2C1_SDA）→ J3-3（SDA）；`GND` → J3-4（GND）。模拟板需由控制板/板间连接器正常上电，配置板与模拟板共地；J3 没有 3.3V 电源脚。
3. 上电运行；例程先拉低 PA0 10 ms 复位 CDCI6214，再释放 10 ms，然后通过 I2C1（10 kHz）写入全部寄存器（R68→R0，R0 bit4 触发校准）。
4. 验证时钟输出：使用示波器测量输出时钟；PLL 锁定状态可通过 TICS Pro 配置 GPIO 输出确认，但该方式在实际调试中较难用，调试仍建议优先 USB2ANY + TICS Pro。如果未把配置写入芯片 EEPROM，重新上电后需重新运行例程，主固件不会自动配置时钟芯片。
5. 修改时钟配置或改用 USB2ANY + TICS Pro 调试时，请先查阅 [`docs/时钟配置说明.md`](../../docs/时钟配置说明.md) 的 TICS Pro 流程与**寄存器大小端**说明，并同步版本号；`ArbWave30.tcs` 与 `HexRegisterValues.txt` 位于 [`hardware/analog_board/clock/`](../../hardware/analog_board/clock/README.md)。

## 版本与许可

- 时钟配置独立 SemVer（当前 `v0.1.0`），规则见 [`docs/版本约定.md`](../../docs/版本约定.md)。
- 自有代码 GPL-3.0-only；`Drivers/` 下 ST HAL（BSD-3-Clause）与 CMSIS（Apache-2.0）按原许可分发，见 [`NOTICE.md`](../../NOTICE.md)。
- 已知问题：当前 10 MHz TCXO 压摆率不满足 CDCI6214 CMOS 输入要求，暂用交流差分模式替代，后续硬件版本需增加时钟缓冲器。
