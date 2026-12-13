# Rev A.6 整板状态

**FAB-READY — 原型板制造数据**

## 制造数据状态

本状态针对 PCB 源文件、已保存铜区填充、Gerber 与 Excellon 制造数据；不代表整机已经完成机械装配、电源/热设计或系统级验证。

- 目标分支：`proposal/jlx-out-plus5mm`
- 制造数据基准提交：`1b0932789bd81e82f7a0696ea17799030b105693`
- PCB 文件：`XiaoZhi_RevA5_1_AMP3V3_JLX_OUT_plus5mm_PROPOSAL.kicad_pcb`
- PCB blob：`6ddd52301be5adc9381cd1a22b1b0adba8a4f045`
- GND zone 已保存填充多边形，不是只有 zone 边界定义的空区。
- 用户在 KiCad 10.0.8 本地验证填铜版本：0 个未连接焊盘；电气检查无短路、铜间距或线宽错误；从该版本导出的 Gerber/Excellon 完整。

## DRC 结果与已接受警告

KiCad 10.0.8 原生 DRC 报告有 **2 条 warning-level 违规**，均为本地封装库覆盖警告：

| 元件 | DRC 类型 | KiCad 分类 | 处理 |
|---|---|---|---|
| J3 | `lib_footprint_mismatch` | Local override; warning | 接受并记录 |
| R_EN1 | `lib_footprint_mismatch` | Local override; warning | 接受并记录 |

同一份报告显示：
- 0 个未连接焊盘（`Found 0 unconnected pads`）。
- 0 个 footprint errors。
- 两条警告不是短路、铜间距、线宽或未连接错误。
- 不屏蔽 DRC，也不通过关闭规则把报告变绿；这两条是明确记录的库一致性例外。

J3 与 R_EN1 的板内焊盘、走线与网络已核对。两条警告仅作为库维护事项保留，不阻止本次原型板 Gerber/Excellon 数据发布。

## Gerber / Excellon 交付

本次最终导出固定使用提交 `1b0932789bd81e82f7a0696ea17799030b105693` 的 PCB，不从后续诊断实验版本导出。

导出层包括 F.Cu、B.Cu、F/B.Paste、F/B.Mask、F/B.Silkscreen、Edge.Cuts，以及 Excellon 钻孔文件和钻孔报告。最终运行编号、artifact 链接和文件清单见下方最终导出记录。

## 装配/通电阶段仍需完成的检查

以下实物适配与系统验证事项保留为 PRELIM/开放记录，不作为本次原型 PCB 制造数据发布的阻断项：
- GMT020-02-8P TFT 四角安装孔中心距、孔径及与 1×8 排针的实物配合。
- ML307R 载板最终孔距和模块边缘机械配合。
- 四个轻触按键实际引脚直径、孔位适配及内部共脚关系。
- LX-LBCE1 端子孔位与 J_LX_OUT 焊线孔的实物适配。
- +5V 持续/瞬态电流能力、3.3V 稳压器负载、线路压降和温升实测。
- 当前工程没有原生 KiCad `.kicad_sch`；ERC 尚未执行。

这些事项需要在原型板装配、上电和系统验收前逐项关闭。当前 FAB-READY 状态只表示本次 PCB 制造数据包具备原型打样交付条件。

## 最终 Gerber / Excellon artifact（已验证）

- 固定源板提交：`1b0932789bd81e82f7a0696ea17799030b105693`
- 固定源板 blob：`6ddd52301be5adc9381cd1a22b1b0adba8a4f045`
- KiCad 10.0.8 导出 workflow：<https://github.com/fanjiahui76-lang/esp32d/actions/runs/49056403653>
- 最终 artifact（`XiaoZhi-RevA6-FAB-READY-1b09327`）：<https://github.com/fanjiahui76-lang/esp32d/actions/runs/49056403653/artifacts/16652051011>
- 下载包：10 个 Gerber 文件（9 个实际图层 + 1 个 Gerber Job）、5 个钻孔相关文件（PTH、NPTH、两份 drill map、drill report），另含源 PCB、manifest 和 SHA-256 清单。
- 图层：F.Cu、B.Cu、F/B.Paste、F/B.Mask、F/B.Silkscreen、Edge.Cuts。
- Drill report：113 plated holes，0 NPTH holes。
- SHA-256 清单随 artifact 一起提供；artifact 压缩包已从 GitHub 下载并检查文件清单与 manifest。

## 最终 DRC 验证（KiCad 10.0.8）

- DRC workflow：<https://github.com/fanjiahui76-lang/esp32d/actions/runs/49056424706>
- DRC artifact：<https://github.com/fanjiahui76-lang/esp32d/actions/runs/49056424706/artifacts/16651379067>
- 结果：2 条 warning-level `lib_footprint_mismatch`，分别为 J3 和 R_EN1，均为 `Local override; warning`；0 个未连接焊盘；0 个 footprint errors。
- CI 已将这两项明确记录的库覆盖警告作为接受项，不抑制 DRC 规则、不把它们冒充为 0 violations。
