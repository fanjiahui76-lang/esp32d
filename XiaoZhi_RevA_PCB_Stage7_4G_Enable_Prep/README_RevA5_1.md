# XiaoZhi Rev A.5.1 — MAX98357A 3.3V 电源合并修订

## 本包是什么
本包把用户最新上传的 MAX98357A 接线教程合并进 Rev A.3 可编辑 KiCad PCB 落位文件：
- MAX98357A VIN/VCC -> +3V3_DEV
- MAX98357A SD -> +3V3_DEV
- MAX98357A GAIN -> GND
- MAX98357A GND -> GND
- DIN/BCLK/LRC -> GPIO7/GPIO15/GPIO16

## 文件
- `XiaoZhi_RevA5_1_AMP3V3.kicad_pcb`：修订后的 KiCad PCB 文件；保留原有连接器与布局，尚未布线。
- `XiaoZhi_RevA5_1_AMP3V3.kicad_pro`：KiCad 项目设置。
- `XiaoZhi_RevA5_1_AMP3V3.net`：更新后的 KiCad XML 网表（电气连网清单）。
- `01_Pinout_Netlist_RevA5_1.csv`：逐针连接表。
- `02_Power_Tree_and_MAX98357A_RevA5_1.md`：本次电源变更与注意事项。
- `03_Stage_Status_and_Open_Items.md`：本次进度、未决项目及生产放行门槛。
- `XiaoZhi.pretty/`、`fp-lib-table`：自定义封装库。
- `RevA5_1_Whole_Board_Review.png/.svg`：整板位置预览。

## 本次核对
程序化检查确认 J_AMP pad1 和 pad3 属于 `+3V3_DEV`，pad2 和 pad4 属于 `GND`，pad5/6/7 分别属于 AMP_DIN/BCLK/LRC。

## 非生产版限制
当前文件仍然是“未布线的连接器落位工程”。没有完整原生 `.kicad_sch`，没有铜箔走线/铺铜，没有 KiCad 原生 ERC/DRC 报告，没有 Gerber 或 Excellon。不能交 PCB 厂家投产。LX-LBCE1 的焊点相对板边坐标、TFT 排针偏移、模块实体净空和电源能力仍未冻结。
