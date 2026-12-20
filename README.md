# MSPM0G3507 电赛开发板（45×70 mm，双层）

基于 TI **MSPM0G3507SPMR** 的 45×70 mm 双层开发板。Type-C 5 V 输入，TMI3411 降压得到 3.45 V 主电源，REF3033 提供独立 3.3 V 基准；板载 CH340E 串口 BSL 下载、SWD、W25Q128JVSIQ Flash、40 MHz/32.768 kHz 双晶振、复位/BSL/用户三键、电源/用户双灯、两侧 2×20 排针和 1×8 硬件 SPI 显示接口。

> 本工程由嘉立创EDA专业版 V4.1.128 绘制，最终 ERC/DRC 均为 0 错误、0 飞线；已完成实际 Gerber/钻孔/钢网/丝印审计。**尚未下单和做实物测试**，详见 [检查记录](资料/检查记录.md)。

![3D 看板](看板.png)

## 快速导航

| 内容 | 位置 |
|---|---|
| 可编辑工程 | [工程/MSPM0G3507-DEVBOARD-45x70.eprj3](工程/MSPM0G3507-DEVBOARD-45x70.eprj3)（保留同目录 `sch/`、`pcb/`） |
| 三页原理图 | [原理图.pdf](原理图.pdf) |
| 详细说明 | [说明文档.md](说明文档.md) |
| 引脚接口表 | [资料/接口表.md](资料/接口表.md) / [资料/接口表.csv](资料/接口表.csv) |
| 检查记录 | [资料/检查记录.md](资料/检查记录.md) |
| Gerber+钻孔 | [资料/MSPM0G3507-DEVBOARD-45x70_Gerber含钻孔.zip](资料/MSPM0G3507-DEVBOARD-45x70_Gerber含钻孔.zip) |
| STEP | [资料/MSPM0G3507-DEVBOARD-45x70.step](资料/MSPM0G3507-DEVBOARD-45x70.step) |
| BOM | [资料/BOM_完整.csv](资料/BOM_完整.csv)（另有 EDA 原样导出） |
| 贴片坐标 | [资料/贴片坐标_EDA导出.csv](资料/贴片坐标_EDA导出.csv) |
| PCB 双面图 | [资料/PCB双面图.png](资料/PCB双面图.png) |
| Gerber 审计原始结果 | [资料/Gerber审计结果.json](资料/Gerber审计结果.json) |

## 关键指标

- 板框：45×70 mm，圆角 R≈1.14 mm，2 层 1 oz，四角 M3 安装孔
- 器件：64 个；网络：77 个；走线 2551 段（顶 1520 / 底 1031）；过孔 278 个
- 主控：MSPM0G3507SPMR，LQFP-64
- 供电：USB-C 5 V → 1.5 A PTC + SMBJ5.0A TVS；TMI3411 降压 3.45 V（2 A 级）；REF3033 3.3 V 基准
- 存储：W25Q128JVSIQ（硬件 SPI0，独立 FLASH_CS）
- 显示：J3 1×8，硬件 SPI1（PB23 SCK / PB22 PICO），独立 LCD_CS，LCD_BL 经 R12 0Ω 常接 3V45
- 时钟：40 MHz + 32.768 kHz，晶振信号全部顶层布线、零过孔
- 约束核对：VCORE 顶层走线约 2.63 mm（≤ 3 mm），零过孔；VREF+ 最坏估算 3.3277 V < VDD 最小 3.374 V

## 仓库结构

```
mspm0g3507-devboard-45x70/
├── README.md
├── 说明文档.md
├── 看板.png
├── 原理图.pdf
├── 工程/            # 嘉立创EDA专业版工程（.eprj3 + sch/ + pcb/）
└── 资料/            # Gerber、STEP、BOM、贴片坐标、接口表、检查记录、PCB 图
```

## 打开工程

1. 安装嘉立创EDA专业版（本次使用 V4.1.128，建议同版本或更新）。
2. 打开 `工程/MSPM0G3507-DEVBOARD-45x70.eprj3`，保持 `sch/`、`pcb/` 在同一目录。
3. 工程含三页原理图：`主控 MSPM0G3507`、`扩展通信接口`、`电源、USB 与基准`，以及 PCB `PCB1`。

## 未做/注意

- 未下单、未做实物功能和性能测试；生产前请自行在嘉立创下单页做 DFM 复核。
- **J4.27 为 GND**；LCD_CS 仅引到 J3.5 和 U3.19，未引到左侧排针（原因与改动见检查记录）。
- LCD_BL 常亮，无 MCU 调光；丝印与盖油过孔有少量重叠（非裸焊盘/裸孔）。
