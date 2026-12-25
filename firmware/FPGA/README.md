<!-- Assisted-by: DeepSeek - 文档框架 -->

# FPGA 工程构建说明

## 版本

- 当前 FPGA 逻辑版本：`v0.1.0`，由只读寄存器 `SYS_VERSION`（地址 `0x04`）回读。`x.y.z` 按 3:4:4 编码：`{5'b0, x[2:0], y[3:0], z[3:0]}`，v0.1.0 对应 `0x0010`。常量在 `Application/src/register_block.v` 的 `FPGA_VER_MAJOR/MINOR/PATCH`。
- 版本规则见 [`docs/版本约定.md`](../../docs/版本约定.md)。

## 工具链

- Gowin EDA V1.9.12.01（或兼容版本）
- 器件：GW2AR-LV18EQ144C8/I7（GW2AR-18，Device Version C）
- 仿真：ModelSim（`sim/` 下为 testbench，仿真缓存不入库）

## 目录

| 工程 | 说明 |
|------|------|
| `Application/` | 主工程：DDS 波形生成 + SPI 从机 + DAC 接口 |
| `FPGA_Test_Hardware/FPGA_Clock_Test/` | 时钟 / PLL 测试 |
| `FPGA_Test_Hardware/FPGA_Hardware_Test/` | 硬件测试（内部 OSC） |

## 构建前必须重新生成 IP

本仓库**不包含**高云 IP 的生成物（`dds_ii.v`、`fifo_hs.v`、`gowin_rpll.v`、`gowin_osc.v` 及 `temp/`）。

原因：这些文件由 Gowin IP Generator 生成，版权归高云半导体（“All rights reserved”），未授予再分发权。仓库只保留 `.ipc` 配置文件，它是唯一的重新生成依据：

| IP | 配置文件 | 生成到 |
|----|----------|--------|
| DDS II | `Application/src/wave_generation/dds_ii/dds_ii.ipc` | 同目录 |
| FIFO HS | `Application/src/dac_interface/fifo_hs/fifo_hs.ipc` | 同目录 |
| rPLL | `Application/src/sys_ctrl/gowin_rpll/gowin_rpll.ipc` | 同目录 |
| rPLL（时钟测试） | `FPGA_Test_Hardware/FPGA_Clock_Test/src/gowin_rpll/gowin_rpll.ipc` | 同目录 |
| OSC（硬件测试） | `FPGA_Test_Hardware/FPGA_Hardware_Test/src/gowin_osc/gowin_osc.ipc` | 同目录 |

### 生成步骤

1. 打开 Gowin EDA，进入 **Tools → IP Core Generator**；
2. 选择 **Open**，打开上表对应的 `.ipc` 文件；
3. 确认配置后点击 **Generate**，输出目录保持为同目录（生成物会写入 `temp/`）；
4. 回到工程，`Application/ArbWave30.gprj` 中引用的 `src/.../xxx.v` 即可被解析。

`temp/`、IP 生成的 `*.v`、`*.mod` 均已加入 `.gitignore`，不要提交。

## 约束文件

- 物理约束：`Application/src/ArbWave30.cst`
- 时序约束：`Application/src/ArbWave30.sdc`

## 烧录

验证工具链：Gowin EDA 商业版 V1.9.12.01、Gowin USB Cable（JTAG）；器件 GW2AR-LV18EQ144C8/I7（工程中为 GW2AR-18C / gw2ar18c-004）。仓库不包含 IP 生成物和比特流（`impl/`、`*.fs` 被忽略）；预编译比特流随 GitHub Release 附件发布（如有），本地构建需先按上文重新生成 IP。

1. **生成比特流**：打开 `Application/ArbWave30.gprj`，依次执行 Process → Synthesize → Place & Route → Generate Bitstream，成功后在 `Application/impl/pnr/ArbWave30.fs` 生成比特流。
2. **连接下载器**：Gowin USB Cable 接 PC，JTAG 端接模拟板 J1（2×5 2.54mm）；目标板需正常上电并与下载器共地。J1 引脚（当前 PCB 网络）：1=TCK、2=TDI、3=TDO、4=NC、5=TMS、6=GND、7=NC、8=经 R12 上拉到 3.3V、9=NC、10=GND。
3. **烧录外部 SPI Flash**：打开 Tools → Programmer，选择电缆 Gowin USB Cable 和器件 GW2AR-18C；选中器件行 → Edit → Configure Device：Access Mode = `External Flash Mode`，Operation = `exFlash Erase, Program, Verify`，外部 Flash Device = `GD25Q32ESIG`（或兼容的 GD25Q32 / 32Mbit SPI Flash），Start Address = `0x000000`，Programming File 选择 `impl/pnr/ArbWave30.fs`，Save 后执行 Program/Configure 并等待校验成功。
4. **重启验证**：重新上电（或复位 FPGA 配置），让 FPGA 从外部 SPI Flash 加载；正常启动后按用户手册检查指示灯与 `*IDN?`。**SRAM Program 仅用于临时调试，掉电丢失；正常使用必须烧录到外部 Flash。**

完整接线和操作步骤见 [用户操作手册 §7.2](../../docs/用户手册/用户操作手册.md)。
