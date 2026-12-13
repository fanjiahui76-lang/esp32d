# Rev A.6 下一阶段检查清单

## 原型 PCB 制造数据 — 已完成

- [x] 提案板保存 GND zone 填充多边形。
- [x] 使用已验证源板提交 `1b0932789bd81e82f7a0696ea17799030b105693` 作为本次 Gerber/Excellon 导出基准。
- [x] KiCad 10.0.8 原生 DRC：0 个未连接焊盘、0 个 footprint errors。
- [x] 接受并记录两条 warning-level `lib_footprint_mismatch`：J3 与 R_EN1，均为 `Local override; warning`；未关闭或屏蔽 DRC 规则。
- [x] Gerber 层和 Excellon 钻孔数据从固定源板提交生成；最终 artifact 链接见状态文件。

## 装配前实物核验

1. 对照 GMT020-02-8P TFT 实物核对四角安装孔中心距、孔径及与 1×8 排针的相对位置。
2. 对照 ML307R 载板核对最终孔距和模块边缘机械配合。
3. 对照轻触开关实物核对 1.3 mm 暂定钻孔是否合适，并确认 pad1/2、pad3/4 的内部共脚关系。
4. 对照 LX-LBCE1 实物复核四个端子孔中心、钻孔/铜环尺寸和 J_LX_OUT 焊线孔适配。
5. 对照 INMP441 / MAX98357A 标签面照片复核模块旋转方向和 pad1 标记。

## 上电与系统验收

1. 核算 LX-LBCE1 在 ESP32 与 ML307R 同时工作时的持续/瞬态电流能力。
2. 测量 5V/3V3 线路压降、稳压器负载和温升。
3. 补齐原生 KiCad 原理图，并在网络表一致后运行 ERC。
4. 在实物上验证 4G、音频、麦克风、TFT 和按键功能。

## DRC 例外记录

- J3 / Header_1x22_P2.54_Horizontal_J3：`lib_footprint_mismatch`，`Local override; warning`，接受。
- R_EN1 / R_0603_1608Metric_Pullup_R_EN1：`lib_footprint_mismatch`，`Local override; warning`，接受。
- KiCad DRC 同时报告 0 个未连接焊盘和 0 个 footprint errors。
- 不屏蔽两条警告，不把 warning-level library mismatch 描述成 0 violations。

## 最终制造包

- Gerber/Excellon run: <https://github.com/fanjiahui76-lang/esp32d/actions/runs/49056403653>
- Artifact: <https://github.com/fanjiahui76-lang/esp32d/actions/runs/49056403653/artifacts/16652051011>
- 源板提交固定为 `1b0932789bd81e82f7a0696ea17799030b105693`；9 个 Gerber 图层、Gerber Job、PTH/NPTH Excellon、两份 drill map、drill report、源 PCB 与 SHA-256 清单均已上传。
- Drill report：113 plated holes，0 NPTH holes。
- DRC run: <https://github.com/fanjiahui76-lang/esp32d/actions/runs/49056424706>；结果为两条已接受 warning-level library mismatch（J3、R_EN1）、0 unconnected pads、0 footprint errors。
