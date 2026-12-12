# Rev A.6 整板阶段状态

## 本轮已完成
- ESP32-S3 两排 1×22 接口按 DevKitC-1 排针方向布置；BOOT/RST 为 ESP32 原有功能，不计入新增四键。
- ML307R 2×6 载板按 2.54 mm 间距、21.5 mm 排距布置；BAT 不接，两个 +5V 输入脚接 +5V_SYS，EN 由 R_EN1=10k 上拉到 +3V3_DEV。
- MAX98357A 标签面照片显示物理针脚从左到右为 LRC、BCLK、DIN、GAIN、SD、VIN、GND。模块相对标签面照片旋转 180° 安装；J_AMP pad1–7 映射为 GND、VIN(+3V3_DEV)、SD(+3V3_DEV)、GAIN(GND)、DIN、BCLK、LRC。
- INMP441 标签面照片显示两列三脚：左列自上而下为 L/R、WS、SCK；右列自上而下为 GND、VDD、SD。模块相对标签面照片逆时针旋转 90° 安装；J_MIC pad1–6 映射为 GND、VDD(+3V3_DEV)、SD、L/R(GND)、WS、SCK。
- 已重新布置 MIC_SCK 底层绕行，避开 MIC_SD/MIC_WS 转换过孔附近的铜箔拥挤区。
- MAX98357A VIN 与 SD 两个 +3V3 供电脚已通过铜箔连接；MIC VDD 支路接入 +3V3_DEV。最新 DRC 已确认这些电源焊盘没有未连接项。
- TFT 六条 SPI 信号、INMP441 三条 I2S、MAX98357A 三条 I2S、ML307R UART/4G_EN、四个新增按键均已布线。
- 四个新增按键映射：VOL_UP=GPIO13、VOL_DOWN=GPIO14、TEXT_UP=GPIO38、TEXT_DOWN=GPIO39。实体开关 pad1 接功能信号、pad3 接 GND，pad2/pad4 暂作 NC 重复脚；实际内部共脚关系及引脚直径仍须以实物确认。
- J_LX_OUT 两线接口：pad1=+5V_SYS、pad2=GND；LX-LBCE1 作为独立子模块。端子极性编号见 07 文件，孔位仍为 PRELIM。
- 4G_EN 已远离板边并与 ML307_RXD 拉开距离；MOSI、MIC、LCD 路由已完成局部净空调整。
- 关键过孔采用 0.50 mm 铜环直径、0.30 mm 钻孔；项目约束设置为最小过孔直径 0.50 mm、最小钻孔 0.30 mm、最小环宽 0.10 mm。
- 最新 KiCad 10.0.8 原生 DRC 在临时副本中填充 GND zone 后，结果为 0 个铜间距/几何 DRC 错误、0 个未连接焊盘、0 个 footprint errors；剩余 2 项 lib_footprint_mismatch 本地覆盖警告（J3、R_EN1）。

## 当前仍未完成
- 源 PCB 的 B.Cu GND zone 仍只有区域定义，尚未保存已填充铜多边形；最新 DRC 在临时副本中执行 refill，并确认无未连接焊盘。打开源 PCB 后需按 B 填充并检查回流和热焊盘。
- 仍有 2 项本地封装库覆盖警告：J3 / Header_1x22_P2.54_Horizontal、R_EN1 / R_0603_1608Metric_Pullup。它们不是铜间距、短路或未连接错误；应在不改变 pad/net 的前提下完成库同步。
- 当前工程没有原生 KiCad .kicad_sch，因此尚未运行 ERC。
- GMT020-02-8P TFT 整体约 61×37 mm 且有四角安装孔；精确孔中心距、孔径、孔边距与 1×8 排针相对位置未冻结，当前 PCB 不含已验证的四孔安装样式。
- LX-LBCE1 26×19 mm 子模块的端子孔中心、钻孔/铜环尺寸仍含图像估算；J_LX_OUT 实际焊线孔适配仍待验证。
- 轻触开关的 1.3 mm 暂定钻孔、引脚直径及 pad1/2 与 pad3/4 内部导通关系尚未用实物确认。
- ML307R 载板最终孔距与模块边缘机械配合仍需 1:1 核对。
- +5V 持续/瞬态供电能力、3.3V 稳压器负载、线路压降及温升尚未实测。
- Gerber/Excellon 预览检查包已生成；最终生产放行仍被机械、电气及文档验证项目阻止。

## 当前生产状态
NOT FOR FABRICATION。最新原生 DRC 已排除铜间距和未连接错误，但机械安装、电源与温升验证、原理图/ERC、两项库同步警告及最终制造数据检查仍未完成。

## 最新 KiCad 10.0.8 原生 DRC（Run #94，2026-12-13）

- Workflow: https://github.com/fanjiahui76-lang/esp32d/actions/runs/49008211550
- Source PCB blob: `b05447d357a42db2d0b3e6811a94140e9ba7ac30`（与 Gerber 导出所用 PCB blob 相同）
- KiCad version: 10.0.8；GND zone 在临时检查副本中 refill。
- 结果：0 个铜间距/几何错误、0 个未连接焊盘、0 个 footprint errors；剩余 2 个 warning-level `lib_footprint_mismatch`（J3、R_EN1）。
- 两项均为 KiCad 的 `Local override; warning`，不是短路、铜箔净空或未连接问题；CI 因启用 `--exit-code-violations` 而以非零退出码结束。
- DRC 报告 artifact: https://github.com/fanjiahui76-lang/esp32d/actions/runs/49008211550/artifacts/16631615181
- 相关过孔规则：三处修正过孔为 0.50 mm 铜环 / 0.30 mm 钻孔；工程最小规则为 0.50 / 0.30 mm，最小环宽 0.10 mm。

## Gerber / Excellon 预览导出（2026-12-13）

- KiCad 10.0.8 export workflow: https://github.com/fanjiahui76-lang/esp32d/actions/runs/49008342304
- Export artifact: https://github.com/fanjiahui76-lang/esp32d/actions/runs/49008342304/artifacts/16631246120
- 已生成 9 个 Gerber 图层文件（F.Cu、B.Cu、F/B.Paste、F/B.Mask、F/B.Silkscreen、Edge.Cuts）、Gerber Job、PTH/NPTH Excellon 文件及钻孔映射/报告，共 16 个文件。
- 钻孔报告：113 个电镀孔、0 个非电镀孔。
- 导出使用临时工程副本，并通过 `--check-zones` 填充导出用地铜；源 PCB 未被导出流程改写或保存填充多边形。
- 这是预览/检查包，不是制造放行包。压缩包清单明确标记 `PREVIEW ONLY - NOT APPROVED FOR FABRICATION`。

## 仍未关闭的生产放行门槛

- J3、R_EN1 两项本地封装覆盖警告仍在；不要屏蔽警告或改动 pad/net 来掩盖。
- 源 PCB 的 GND zone 尚未保存填充多边形；CI DRC 和 Gerber 导出均在临时副本中填充。需要在本地 KiCad 打开源 PCB，填充并检查地回流和热焊盘后保存。
- 当前没有原生 `.kicad_sch`，ERC 尚未运行。
- TFT 四角安装孔、ML307R 载板配合、按键引脚/共脚关系、LX-LBCE1 端子孔和 J_LX_OUT 焊线孔仍有机械尺寸需 1:1 核验。
- +5V 持续/瞬态供电能力、3.3V 稳压器负载、压降和温升尚未实测。
- Gerber/Excellon 已生成预览，但只有以上验证通过后才可生成/签发正式生产包。

**当前状态：NOT FOR FABRICATION。** 原生 DRC 的铜箔几何与连通检查已清零，但它不能证明整机实际运行、电源可靠性或机械适配。
