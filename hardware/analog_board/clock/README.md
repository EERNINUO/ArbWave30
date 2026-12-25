<!-- Assisted-by: DeepSeek - 文档框架 -->

# 模拟板时钟配置（CDCI6214）

本目录存放模拟板时钟发生器 CDCI6214 的硬件配套配置文件：

| 文件 | 说明 |
|------|------|
| `ArbWave30.tcs` | TI TICS Pro 工程配置（寄存器/引脚设置的原始来源） |
| `HexRegisterValues.txt` | TICS Pro 导出的寄存器值（R70~R0） |

- **当前时钟配置版本**：`v0.1.0`（与模拟板 `Rev A` 配套）。版本宏位于 `tools/clock_config/Core/Inc/Clock_Generator_Config.h` 的 `CDCI6214_CONFIG_VERSION`。
- **写入方式**：主 MCU 固件不负责配置 CDCI6214；推荐通过模拟板引出的 IIC 配置排针（J3：1=RESET_N、2=SCL、3=SDA、4=GND，3.3V）使用 TI **USB2ANY + TICS Pro** 直接调试/写入；也可使用 `tools/clock_config/` 的 STM32F411 例程写入，或按说明把头文件中的寄存器表复制到自己的工程（注意 STM32 小端的字节交换）。
- **详细说明**：[`docs/时钟配置说明.md`](../../../docs/时钟配置说明.md)；版本规则见 [`docs/版本约定.md`](../../../docs/版本约定.md)。
- **已知问题**：当前使用的 10 MHz TCXO 输出压摆率不满足 CDCI6214 的 CMOS 输入要求，目前以交流差分模式作为临时替代；后续模拟板版本需要增加时钟缓冲器。
