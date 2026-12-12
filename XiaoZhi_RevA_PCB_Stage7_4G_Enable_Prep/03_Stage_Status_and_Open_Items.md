# Rev A.6 整板阶段状态

## 本轮已完成
- 保留Rev A.5.1 MAX98357A配置：VIN/SD接+3V3_DEV，GAIN接GND。
- 修正ML307R载板EN：按商品引脚图“高电平使能”，新增R_EN1=10k上拉至+3V3_DEV。
- 4G载板按2×6、2.54mm、排距21.5mm；左排BAT/EN/RXD/TXD/GND/+5V；右排BOOT/NET/USB_DN/USB_DP/GND/+5V。
- BAT不接，两个+5V输入脚同接+5V_SYS。
- ML307R封装整体下移1mm，模块实体外形到板顶边预留约1.5mm。
- 新增LX-LBCE1_26x19_PRELIM初版四端子参考封装，尺寸依据和估算坐标记录在07文件；模块本体暂作为独立子模块。
- 主板新增J_LX_OUT两线接口，pin1=+5V_SYS、pin2=GND。
- 已完成+5V_SYS、+3V3_DEV部分分配，ML307R UART RX/TX、4G_EN及MAX98357A三根I2S信号的部分布线。

## 当前布线快照
- 板框：90×60mm。
- 元件：12个 footprint。
- 铜箔走线：58段。
- 过孔：6个。
- B.Cu：已定义GND zone（边缘内缩0.5mm），但尚未在KiCad中填充。
- 已布网络：+5V_SYS、+3V3_DEV、ML307_RXD、ML307_TXD、4G_EN、AMP_DIN、AMP_BCLK、AMP_LRC。

## 仍未完成
- MIC_SD、MIC_SCK、MIC_WS仍未布线。
- LCD_BL、LCD_CS、LCD_DC、LCD_RST、LCD_MOSI、LCD_SCLK仍未布线。
- KEY_TEXT_UP、KEY_TEXT_DOWN、KEY_VOL_UP、KEY_VOL_DOWN仍未布线。
- ESP_EN目前仅接到ESP32引脚，在当前网表中没有外部连接。
- TFT排针相对屏幕四角孔/边缘的位置仍未完成1:1核对。
- INMP441和按键焊孔直径仍属暂定值；开关内部两组脚的导通方向仍需确认。
- ESP32 3V3稳压器负载余量、电流与温升未验证。
- LX-LBCE1 5V输出在ESP32、4G同时工作时的持续和瞬态能力未验证。
- 无原生KiCad原理图；KiCad原生ERC/DRC尚未运行；GND zone未填充；Gerber/Excellon未生成。

## 生产状态
此版是部分布线工程稿，明确禁止投产。不能将文本级结构检查当成KiCad DRC通过，也不能将未填充的GND zone当成已完成铺铜。
