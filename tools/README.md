<!-- Assisted-by: DeepSeek - 文档框架 -->

# tools

本目录存放调试与辅助工具，**不属于主固件**，不随 MCU 固件一起发布（v0.1.0 不发布预编译二进制）。工具自有源码采用 GPL-3.0-only，第三方组件见 [`NOTICE.md`](../NOTICE.md)。

| 目录 | 说明 |
|------|------|
| [`clock_config/`](clock_config/README.md) | CDCI6214 时钟配置例程（STM32F411CEU6 + I2C 独立写入工具） |

配置说明见 [`docs/时钟配置说明.md`](../docs/时钟配置说明.md)。
