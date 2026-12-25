<div align="center">

<!-- Assisted-by: DeepSeek - 文档框架 -->

# ArbWave30
30MHz 任意波形发生器 | FPGA + 高速DAC | SCPI 可控 

<p align="center">
  <a href="https://github.com/EERNINUO/ArbWave30" style="margin: 2px;">
    <img alt="仓库状态" src="https://img.shields.io/badge/status-v0.1.0%20preparing-blue">
  </a>
  <a href="https://github.com/EERNINUO/ArbWave30" style="margin: 2px;">
    <img alt="GitHub 仓库星标" src="https://img.shields.io/github/stars/EERNINUO/ArbWave30">
  </a>
  <a href="https://github.com/EERNINUO/ArbWave30" style="margin: 2px;">
    <img alt="GitHub 仓库分支" src="https://img.shields.io/github/forks/EERNINUO/ArbWave30">
  </a>
  <br/>
  <a href="https://raw.githubusercontent.com/EERNINUO/ArbWave30/main/LICENSE" style="margin: 2px;">
    <img src="https://img.shields.io/badge/License-GPL--3.0-red" alt="许可证">
  </a>
  <a href="https://raw.githubusercontent.com/EERNINUO/ArbWave30/main/LICENSE" style="margin: 2px;">
    <img src="https://img.shields.io/badge/License-CC--BY--SA--4.0-green" alt="许可证">
  </a>
    <a href="https://raw.githubusercontent.com/EERNINUO/ArbWave30/main/LICENSE" style="margin: 2px;">
    <img src="https://img.shields.io/badge/License-CERN--OHL--S--2.0-blue" alt="许可证">
  </a>
  <!-- <a href="https://github.com/EERNINUO/ArbWave30/releases" style="margin: 2px;">
    <img src="https://img.shields.io/github/v/release/EERNINUO/ArbWave30?color=blueviolet&include_prereleases" alt="发布版本">
  </a> -->
</p>
</div>

---

> **⚠️ 注意**：你当前查看的是 **develop** 开发分支，内容可能不稳定。
> 推荐使用稳定发布版本：[查看 Releases](https://github.com/EERNINUO/ArbWave30/tree/releases)

## ⚠️ 更新状态
正在准备首个发布 **v0.1.0（MVP）**。发布内容、构建说明与已知问题以 Release 说明为准。

## 🏷️ 版本约定

| 对象 | 当前版本 | 说明 |
|------|----------|------|
| 交付包 | `v0.1.0` | SemVer；GitHub tag / Release 使用该版本 |
| MCU 固件 | `v0.1.0` | 源码 `scpi_def.h` 的 `VERSION`，可通过 `*IDN?` 查询；仓库只保存源码，二进制随 Release 附件发布 |
| FPGA 逻辑 | `v0.1.0` | 只读寄存器 `SYS_VERSION`（地址 `0x04`），`x.y.z` 按 3:4:4 编码（v0.1.0 = `0x0010`） |
| 硬件 | 模拟板 `Rev A` / 控制板 `Rev A` | 两块板卡各自独立编号（Rev） |
| 时钟配置（CDCI6214） | `v0.1.0` | 独立 SemVer，与模拟板 `Rev A` 配套；不属于主固件，经 IIC 配置排针由 USB2ANY + TICS Pro（推荐调试）或 `tools/clock_config/` 写入 |

完整约定见 [`docs/版本约定.md`](docs/版本约定.md)。

## ✨ 特性

### 硬件指标（v1.0.0 目标）
- 波形：正弦、方波、三角波、噪声波、直流
- 正弦波最高 **30MHz**，方波最高 **5MHz**
- 电压范围（高阻）：20Vpp（DC\~10MHz），14Vpp（10\~20MHz），10Vpp（20\~30MHz）
- 幅值分辨率：2mV（典型），偏移范围 ±10V
- 总谐波失真（THD）：< -50dBc @10MHz 满幅（目标值）
- 相位噪声：-100dBc/Hz @10kHz offset（30MHz 载波）（目标值，受限于测试条件，目前无法标定）
- 输出阻抗：50Ω
- 参考时钟：内部 TCXO（±1ppm）或外部 10MHz 输入

### 硬件指标（v0.1.0 / MVP）
- 波形：正弦、方波、三角波、噪声波、直流
- 正弦波最高 **30MHz**，方波最高 **5MHz**
- 电压范围（高阻）：4Vpp（DC\~10MHz），2.8Vpp（10\~20MHz），2Vpp（20\~30MHz）
- 幅值分辨率：2mV（典型），偏移范围 ±2V
- 总谐波失真（THD）：< -50dBc @10MHz 满幅（目标值）
- 相位噪声：-80dBc/Hz @10kHz offset（30MHz 载波）（目标值，受限于测试条件，目前无法标定）
- 输出阻抗：50Ω
- 参考时钟：内部 TCXO（±1ppm）

### 控制与接口
- USB 2.0（USB CDC 类），支持 SCPI-1999 命令集
- SMA 输出，SMA 触发 I/O，SMA 外部时钟输入
- 电源输入：24V DC，功耗 <24W

### 软件与扩展路线
- v1.0.0：单通道 + 基础波形 + 核心 SCPI
- v2.0.0：双通道 + 调制 + 扫频
- v3.0.0：Linux GUI + 任意波（16kpts）

---

## 🚦 项目状态

> **当前阶段：v0.1.0（MVP）发布准备中——硬件为模拟板 Rev A / 控制板 Rev A，MCU 固件 v0.1.0、FPGA 逻辑 v0.1.0 核心程序验证完成，已能通过 SCPI 控制输出，正在进行模拟前端进一步调优**

### ✅ 已完成
- [x] PCB 设计与打样（4层板，信号完整性设计）
- [x] 模拟前端调试通过 
- [x] DAC 上电参数配置正常（SPI 接口通信稳定）
- [x] 正弦 DDS 核（IP 核实现，48位相位累加器）
- [x] 方波/直流/三角波/噪声波生成
- [x] 幅度控制模块
- [x] 相位控制模块
- [x] SPI Slave 通信接口与寄存器组
- [x] 模拟板驱动库（MCU 端）
- [x] SCPI 协议栈移植
- [x] 7阶椭圆滤波器焊接调试
- [x] 输出性能粗略标定（THD、SFDR）
- [x] 软件幅度校准

### 🏗️ 开发中
- [ ] 谐波性能优化

### 📋 待办（v0.1.0 之后）
- [ ] 滤波器性能优化（重构滤波器，调整群延时，减少快速边沿的过冲/振铃）
- [ ] 分板思路调整（电源板、模拟板、控制板）
- [ ] 模拟板完整版设计（加入 硬件幅度控制、直流偏置、外部触发、外部时钟输入）
- [ ] 输出性能精确标定（需要专业频谱仪，目前无法进行）
- [ ] MCU firmware 迁移到 gcc 工具链
- [ ] 通过 GitHub Action 自动化检查错误/编译
- [ ] 上位机控制软件

### 📸 当前进展

**正弦波输出（SDS824X HD 示波器实测）：**

**正弦波满幅输出波形：**
![10MHz正弦波满幅输出波形](docs/pic/10MHz正弦波满幅输出波形.png)
![30MHz正弦波满幅输出波形](docs/pic/30MHz正弦波满幅输出波形.png)

**方波满幅输出波形：**
![5MHz方波满幅输出波形](docs/pic/5MHz方波满幅输出波形.png)
> 当前版本方波有约 13.5% 的过冲，为滤波器群延时特性所致，后续将通过优化通道设计解决，详见[重构滤波器调试笔记](docs/设计笔记/重构滤波器调试笔记.md)。

**10MHz正弦波FFT结果：**

![10MHz正弦波FFT结果](docs/pic/10MHz正弦波FFT结果.png)

经上图数据可计算出[^1]：
  THD ≈ -60.2 dBc @10MHz，
  SFDR[^2] ≈ 63.26 dBc @10MHz

[^1]: 由于示波器自身产生的谐波不可忽略，该值仅供参考，实际值需频谱分析仪复测。

[^2]:SFDR 分为两种定义：1、含谐波；2、不含谐波。由于表中没有非谐波分量，故采用第一种定义。

---

## ⚠️ 已知问题
- 当前版本方波有约 13.5% 的过冲，为滤波器群延时特性所致，后续将通过优化滤波器设计解决。
- 当前版本在运行一段时间后，在输出 25 MHz 以上正弦波时，有概率出现固定大小/方向的偏置抖动，怀疑是 FPGA 发热导致时序漂移，后续将通过优化 FPGA 时序约束和增加散热解决。
- 当前分板设计会导致成品过长过细（约 225mm x 90mm），后续将调整分板方案，分为电源板、模拟板、控制板。
- 当前使用的 10 MHz TCXO（8132S-10.000NQ33DTL）输出压摆率不满足 CDCI6214 的 CMOS 输入要求，目前将 TCXO 输出经交流耦合接入 CDCI6214 差分输入（交流差分模式）作为临时替代方案；后续模拟板版本需要增加时钟缓冲器/整形电路后再接 CMOS 输入。

## 🧱 仓库结构
```text
ArbWave30/
├── .github/workflows/           # README 自动生成
├── docs/                        # 设计文档（CC-BY-SA-4.0）
│   ├── adr/                     # 架构决策记录
│   ├── 硬件设计文档/             # 控制板 / 模拟板 / 板间接口
│   ├── 设计笔记/                 # 滤波器等设计迭代
│   ├── 调试笔记/                 # 实板调试记录
│   ├── 用户手册/                 # SCPI 参考手册、操作手册
│   ├── pic/                     # 文档图片
│   ├── 时钟配置说明.md           # CDCI6214 配置与寄存器大小端说明
│   ├── 硬件架构文档.md
│   ├── 软件设计文档.md
│   ├── 项目技术规格书.md
│   └── LICENSE                  # CC-BY-SA-4.0
├── hardware/                    # 原理图 / PCB / BOM（CERN-OHL-S-2.0）
│   ├── analog_board/            # 模拟板 KiCad 工程
│   │   ├── .gerber/             # Gerber/钻孔输出（不入库，随 Release 附件发布）
│   │   └── clock/               # CDCI6214 TICS Pro 工程与寄存器导出（配置 v0.1.0）
│   ├── control_board/           # 控制板 KiCad 工程
│   │   └── .gerber/             # Gerber/钻孔输出（不入库，随 Release 附件发布）
│   └── LICENSE                  # CERN-OHL-S-2.0
├── firmware/                    # 固件与 FPGA 逻辑（GPL-3.0-only）
│   ├── FPGA/                    # Verilog
│   │   ├── Application/         # DDS / SPI 从机 / 寄存器组 / DAC 接口
│   │   ├── FPGA_Test_Hardware/  # 时钟与硬件测试
│   │   └── README.md            # 构建说明（IP 需重新生成）
│   └── MCU/                     # C
│       ├── Application/         # 主固件（SCPI / USB CDC / FreeRTOS）
│       ├── MCU_Test_Hardware/   # 最小系统、模拟板测试
│       ├── SCPI_Test/           # SCPI 解析验证
│       └── README.md            # 构建说明（ST USB 库需自行获取）
├── tools/                       # 调试/辅助工具（GPL-3.0-only，非主固件）
│   └── clock_config/            # CDCI6214 配置例程（STM32F411 + I2C）
├── scripts/                     # 测试与辅助脚本（GPL-3.0-only）
│   ├── test_filter/             # 滤波器测试（PyVISA）
│   └── test_diff_to_single/     # 差分转单端测试
├── LICENSE                      # 固件 GPL-3.0（分层说明见 LICENSING.md）
├── LICENSING.md                 # 分目录许可证说明
├── NOTICE.md                    # 第三方组件与出处
├── README.md                    # 本文件（由模板生成）
└── README.template.md           # README 模板
```

---

## 🚀 快速开始

> 项目处于 **v0.1.0（最小可行产品，MVP）发布准备阶段，未来版本会出现破坏兼容性的变更**。v0.1.0 发布内容：
> - PCB 的 Gerber/钻孔文件与 BOM 随 GitHub Release 附件提供；Gerber 生成于各板卡目录的 `.gerber/`（不纳入 Git）
> - 固件/FPGA 的二进制构建产物不提交到仓库，随 GitHub Release 附件提供；也可按下方说明自行构建
> - 构建与烧录步骤见 `docs/用户手册/用户操作手册.md`、`firmware/MCU/README.md`、`firmware/FPGA/README.md`；构建前需补齐 ST USB Device Library（`firmware/MCU/README.md`），FPGA 需重新生成 IP（`firmware/FPGA/README.md`）
> - CDCI6214 时钟配置需单独进行（主固件不含此功能），见 `docs/时钟配置说明.md` 与 `tools/clock_config/`；调试推荐 USB2ANY + TICS Pro
> - BOM 采购提示：模拟板 U1（GW2AR-LV18EQ144C8/I7）立创商城无匹配，需通过其他渠道采购；HS2/HS4 散热片仅有立创编号 C4649，无厂商型号/MPN，请按规格确认

当前你可以浏览 `docs/` 中的设计文档，了解详细的技术规格和设计思路；
或查看 `hardware/` 中的原理图和 PCB 设计文件与 `firmware/` 中的代码框架，了解硬件与软件的构成，并提出您的宝贵意见。

---

## 📡 SCPI 命令示例 

```python
import pyvisa

# 1. 指定纯 Python 后端（无需安装 NI-VISA 驱动）
rm = pyvisa.ResourceManager('@py')

# 2. 列出所有资源，找到你的 COM 口（通常是 'ASRL3::INSTR' 类似格式）
# print(rm.list_resources())

# 3. 打开串口资源，并配置终止符
inst = rm.open_resource('ASRL3::INSTR')  # 请替换为实际的 ASRL 端口号
inst.baud_rate = 115200        # 串口波特率，对于 USB CDC 类设备并不重要
inst.read_termination = '\n'   # 非常重要：库默认是 '\n'，但最好显式声明
inst.write_termination = '\n'  # 发送时自动追加换行符

# 4. 现在你可以像用 USBTMC 仪器一样使用 query
print(inst.query('*IDN?'))
inst.write('SOUR:FREQ 1000')
inst.write('OUTP:STAT ON')

# 5. 查询
freq = inst.query('SOUR:FREQ?')
print(f"Freq: {freq}")

inst.close()
```

完整命令集参见 [SCPI 参考手册](</docs/用户手册/SCPI 参考手册.md>)。

## 🧪 自动化测试
测试脚本位于 `scripts/`（持续更新中），使用 PyVISA 与设备通信。你可以运行对应的脚本进行自动化测试，或者根据你的需求，参考这些脚本自行编写测试用例。

## 📄 文档
设计文档、测试报告和用户手册位于 `docs/`，持续更新中。

## 📅 版本路线图（交付包 SemVer）
| 交付包版本 | 功能 | 描述 |
|------|------|------|
| v1.0.0 | 单通道，基础波形（正弦、方波、三角、噪声、DC）| 支持频率、幅值、偏置、相位连续可调；支持SCPI命令（少量核心指令）|
| v2.0.0 | 双通道 | 增加第二路输出，支持频率/相位同步，相位差可调 |
|      | AM调制 |内/外部调制源，调制深度0\~100% |
| v3.0.0 | 嵌入式GUI | 基于Linux + LVGL，通过LCD触摸屏直接控制 |
|      | 任意波 | 支持用户自定义波形表，存储深度≥16kpts |

## 📜 许可证
Copyright © 2026 EERNINUO

本项目采用**多许可证策略**，不同部分适用不同许可证：

| 组成部分 | 许可证 |
|----------|--------|
| 固件 （MCU/FPGA 代码） | [GNU General Public License v3.0](LICENSE) |
| 硬件设计文件 （原理图、PCB、BOM） | [CERN Open Hardware Licence Version 2 - Strongly Reciprocal](hardware/LICENSE) |
| 文档、图片、README | [Creative Commons Attribution-ShareAlike 4.0 International](docs/LICENSE) |

这意味着：
- 你可以自由使用、修改、分享固件代码，但任何衍生代码也必须以 GPL-3.0 开源。
- 你可以基于硬件设计文件制作、分发物理设备，但必须同时开源你对设计文件的修改，并保留署名。
- 你可以复制和修改文档，但必须同样以 CC BY-SA 4.0 分享，并注明原作者。

**商标声明**：`ArbWave30` 名称及标志未经授权不得用于商业产品。

## 🤖 AI 辅助声明

本项目文档框架由 GitHub Copilot / DeepSeek 辅助生成。
作者已逐一审查并测试，但如有任何问题欢迎提交 Issue。

## ⚠️ 免责声明
注意：本项目为个人学习与开源作品，不保证商业级可靠性。使用前请仔细阅读免责声明。

## 📫 联系方式
项目主页: https://github.com/EERNINUO/ArbWave30

## ⭐ Star History
如果您觉得这个项目有帮助，请给一个 Star ⭐，谢谢！
