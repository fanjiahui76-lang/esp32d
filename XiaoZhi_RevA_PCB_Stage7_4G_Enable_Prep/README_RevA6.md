# XiaoZhi Rev A.6 — 部分布线工程稿

本轮基于Rev A.5.1更新：新增R_EN1=10k 0603上拉，将ML307R载板EN引脚从悬空改为+3V3_DEV上拉；4G载板两个+5V输入脚接+5V_SYS，BAT不接。ML307R模块封装整体下移1mm增加板边余量。

本轮部分布线：+5V_SYS、+3V3_DEV、ML307R UART RX/TX、4G_EN，以及MAX98357A的AMP_DIN/AMP_BCLK/AMP_LRC。当前PCB有12个footprint、58段铜箔线、6个过孔；B.Cu GND zone已定义但未在KiCad中填充。

## 文件包含
- `XiaoZhi_RevA5_1_AMP3V3.kicad_pcb`：主板KiCad PCB草案，部分布线。
- `XiaoZhi_RevA5_1_AMP3V3.kicad_pro`：KiCad项目配置。
- `XiaoZhi_RevA5_1_AMP3V3.net`：网络表草案。
- `XiaoZhi.pretty/`：自定义封装库，包含0603电阻、LX-LBCE1模块参考封装和J_LX_OUT两线接口封装。
- `07_LX-LBCE1_Preliminary_Footprint_Notes.md`：LX-LBCE1尺寸来源、估算项和未冻结说明。
- `04_Programmatic_Check_Report.txt`：当前结构与布线快照。
- CSV/MD：BOM、设计状态与下一阶段任务。

## 尚未完成
MIC_SD/MIC_SCK/MIC_WS，TFT六条SPI控制/数据线，四个按键网络仍未布线；TFT机械定位未冻结；LX-LBCE1四端子参考孔位和孔径仍为估算；没有原生KiCad原理图；KiCad ERC/DRC未运行；GND zone未填充；Gerber/Excellon未生成。

**重要：本工程不是生产发布版，禁止直接投板。** 文本级结构检查不等于KiCad DRC通过；实际填铜、净空、电气规则及机械装配仍需在KiCad中核验。
