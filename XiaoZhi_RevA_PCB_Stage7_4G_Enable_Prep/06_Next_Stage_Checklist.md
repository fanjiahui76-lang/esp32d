# Rev A.6 下一阶段检查清单

## 已完成
- ML307R 2×6 载板排针、+5V/GND、UART、4G_EN 与 10k 上拉。
- MAX98357A VIN/SD 供电、GAIN 接地及 I2S 三信号；模块相对标签面照片旋转 180° 安装，J_AMP pad1–7 = GND、VIN、SD、GAIN、DIN、BCLK、LRC。
- INMP441 VDD、GND/LR strap、SD、WS、SCK 映射；模块相对标签面照片逆时针旋转 90° 安装，J_MIC pad1–6 = GND、VDD、SD、L/R(GND)、WS、SCK。
- 麦克风 SCK 绕行避开 MIC_SD/MIC_WS 过孔拥挤区；VDD 已接入 3.3V 支路。
- TFT 六条 SPI 信号与四个新增按键网络布线。
- 四个新增按键功能和 GPIO 映射：音量+/−、文本上/下翻分别为 GPIO13/14/38/39；BOOT/RST 保留为 ESP32 原有功能。
- +5V_SYS、+3V3_DEV 电源分配及 J_LX_OUT 两线供电接口。
- KiCad 10.0.8 原生 DRC：0 个铜间距/几何错误、0 个未连接焊盘、0 个 footprint errors；余 2 个本地封装库覆盖警告（J3、R_EN1）。

## 下一阶段工程任务
1. 在 KiCad 中打开源提案 PCB，按 B 填充 B.Cu GND zone，并检查地平面分割、热焊盘和 GND 回流路径；CI 检查中的 zone refill 是在临时副本完成的。
2. 同步 J3 与 R_EN1 两项本地封装库覆盖警告；不能通过关闭 DRC 或隐藏警告来达成通过。
3. 对照 INMP441 / MAX98357A 标签面照片核对装配旋转方向，并在最终装配图中印出 pad1 标记；INMP441 为标签面逆时针 90°，MAX98357A 为标签面 180°。
4. 对照实际轻触开关核对 1.3 mm 暂定钻孔是否适合引脚，确认两组内部共脚关系；当前 PCB 只给 pad1 与 pad3 分配功能/GND，pad2/pad4 为 NC 重复脚。
5. 根据 GMT020-02-8P 实物和约 61×37 mm 外形，核对 TFT 四角安装孔中心距、孔径及与 1×8 排针的相对位置；数据未可靠时不要猜孔位。
6. 根据 LX-LBCE1 实物/尺寸图复核四个端子孔中心、钻孔/铜环尺寸以及 J_LX_OUT 焊线孔适配。
7. 核算 LX-LBCE1 在 ESP32 与 ML307R 同时工作时的持续/瞬态电流能力，测量 5V/3V3 压降与温升。
8. 补齐原生 KiCad 原理图，与 PCB 网络表一致后运行 ERC。
9. 确认 0.50/0.30 mm 过孔工艺已纳入实际板厂报价与工艺能力；JLCPCB 的两层板能力允许更小过孔，但 0.30 mm 钻孔且过孔直径为 0.50 mm 可能涉及额外工艺费用。
10. Gerber/Excellon 预览包已由 KiCad 10.0.8 生成并检查；完成机械、电气、ERC/DRC 与电源验证后，如有板图改动，再重新导出并复核正式生产包。

## 仍禁止投产的原因
- 源 PCB 的 GND zone 尚未保存填铜多边形。
- 2 项本地封装库覆盖警告尚未处理。
- 没有原生原理图，ERC 未运行。
- TFT 安装孔、LX-LBCE1 端子孔、按键引脚与模块装配仍需实物核对。
- 持续/瞬态电流、温升与线路压降尚未验证。
- Gerber/Excellon 预览包已生成；但机械、电气、ERC 和两项封装库警告未关闭，仍禁止投产。

## 最新导出结果（2026-12-13）
- KiCad 10.0.8 Gerber/Excellon workflow run #2： https://github.com/fanjiahui76-lang/esp32d/actions/runs/49008342304
- 预览 artifact： https://github.com/fanjiahui76-lang/esp32d/actions/runs/49008342304/artifacts/16631246120
- 9 个 Gerber 图层、Gerber Job、PTH/NPTH 钻孔文件、两份钻孔映射、drill report 和 manifest，共 16 个文件。
- 钻孔统计：113 plated holes，0 NPTH holes。
- 仅供工程检查，不可视为可投产批准。

## 最新 DRC（Run #94）
- 0 铜箔几何错误、0 未连接焊盘、0 footprint errors；2 项本地封装库覆盖警告（J3、R_EN1）。
- 报告：https://github.com/fanjiahui76-lang/esp32d/actions/runs/49008211550
- 原生 DRC 的非零退出码来自两个 warning-level mismatch；不是铜箔或连通性错误。
