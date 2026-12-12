# XiaoZhi Rev A.6 — ML307R EN使能上拉准备版

本轮基于Rev A.5.1更新：新增R_EN1=10k 0603上拉，将ML307R载板EN引脚从悬空改为+3V3_DEV上拉；4G载板仍使用商品详情确认的两个+5V输入脚，BAT不接。ML307R模块封装整体下移1mm增加板边余量。

文件包含：
- `XiaoZhi_RevA5_1_AMP3V3.kicad_pcb`：已加入R_EN1和新的4G位置的KiCad PCB草案（仍未布线）
- `XiaoZhi_RevA5_1_AMP3V3.kicad_pro`：KiCad项目配置
- `XiaoZhi_RevA5_1_AMP3V3.net`：已加入R_EN1节点的XML网表草案
- `XiaoZhi.pretty/`：自定义封装库，新增0603电阻及`LX-LBCE1_26x19_PRELIM.kicad_mod`初版封装
- `07_LX-LBCE1_Preliminary_Footprint_Notes.md`：LX-LBCE1封装坐标来源、估算项与未冻结说明
- CSV/MD：逐针网表、电源树、设计状态及未决项
- 预览图：Rev A.6布局示意

重要：此版没有原生`.kicad_sch`，没有铜箔走线/铺铜，也没有运行KiCad ERC/DRC。LX-LBCE1现有的是初版预备封装，端子孔中心/孔径仍含估算且尚未放入主PCB；不能用于PCB厂家投产。
