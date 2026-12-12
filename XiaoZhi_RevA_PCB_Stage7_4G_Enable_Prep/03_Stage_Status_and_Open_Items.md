# Rev A.6 整板阶段状态

## 本轮完成
- 保留Rev A.5.1 MAX98357A配置：VIN/SD接+3V3_DEV，GAIN接GND。
- 修正ML307R载板EN：按商品引脚图“高电平使能”，新增R_EN1=10k上拉至+3V3_DEV。
- 4G载板按2×6、2.54mm、排距21.5mm；左排BAT/EN/RXD/TXD/GND/+5V；右排BOOT/NET/USB_DN/USB_DP/GND/+5V。
- BAT不接，两个+5V输入脚同接+5V_SYS。
- ML307R封装整体下移1mm，模块实体外形到板顶边预留约1.5mm。
- 新增LX-LBCE1_26x19_PRELIM初版封装：使用26×19mm模块外形、B+与B−中心距17.00mm和商家图6.00mm定位参考；端子孔中心和孔径按现有照片/尺寸图作暂定估算，详见07_LX-LBCE1_Preliminary_Footprint_Notes.md。

## 仍未完成
- LX-LBCE1四端子模块参考封装已建立但尚未冻结，暂不直接放入主PCB；按原网表新增J_LX_OUT两孔输出焊线接口，pin1=+5V_SYS、pin2=GND，放置于(27.0,34.5)mm。接口2.54mm间距、2.0mm焊盘、1.2mm钻孔为暂定值；模块本体通过两线输出接口连接主板。
- TFT排针相对屏幕四角孔/边缘的位置仍未完成1:1核对。
- INMP441和按键焊孔直径仍属暂定值；开关内部两组脚的导通方向仍需确认。
- ESP32 3V3稳压器负载余量、电流与温升未验证。
- LX-LBCE1 5V输出在ESP32、4G同时工作时的持续和瞬态能力未验证。
- 无原生KiCad原理图；PCB依旧未布铜、无GND zone；ERC/DRC未运行；Gerber/Excellon未生成。

## 生产状态
此版是电气/封装准备稿，明确禁止投产。不能把网络表或布局预览当成生产文件。
