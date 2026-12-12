# Rev A.6 下一阶段检查清单

## 已完成本轮
- ML307R 载板明确为2×6双排排针，间距2.54mm、排距21.5mm。
- 左排pin1..6：BAT、EN、RXD、TXD、GND、+5V；右排pin1..6：BOOT、NET、USB_DN、USB_DP、GND、+5V。
- BAT不接；两个+5V引脚接+5V_SYS；GND共地；UART为载板对外3.3V TTL。
- 新增R_EN1=10k上拉，将EN拉至+3V3_DEV；用户商品资料标注EN高电平使能。
- MAX98357A VIN/SD=3V3，GAIN=GND。
- LX-LBCE1 26×19mm模块参考封装已建立；主板J_LX_OUT两线接口已加入，pin1=+5V_SYS、pin2=GND。
- 已有58段布线、6个过孔；完成+5V_SYS、+3V3_DEV、ML307R UART、4G_EN和MAX98357A I2S网络的布线。
- 已定义B.Cu GND zone，但尚未进行KiCad填充。

## 下一阶段工程任务
1. 完成MIC_SD、MIC_SCK、MIC_WS三条I2S麦克风信号布线。
2. 完成LCD_BL、LCD_CS、LCD_DC、LCD_RST、LCD_MOSI、LCD_SCLK六条TFT SPI信号布线。
3. 完成四个按键网络KEY_TEXT_UP、KEY_TEXT_DOWN、KEY_VOL_UP、KEY_VOL_DOWN布线。
4. 检查ESP_EN是否需要外接复位/使能电路，按最终原理图决定。
5. 复核所有电源与信号走线的间距、过孔、板边和器件机械净空。
6. 确认TFT排针相对四角安装孔和模块边缘的偏移。
7. 按实物针脚厚度核定INMP441与四脚按键孔径，并确认按键内部导通关系。
8. 完成完整KiCad原理图并从原理图同步PCB网表。
9. 核算LX-LBCE1 5V输出同时给ESP32与ML307R供电时的持续/瞬态能力。
10. 评估ESP32板载3V3稳压器驱动TFT、INMP441和MAX98357A的总负载与温升。
11. 在KiCad环境填充GND zone并运行ERC/DRC，处理错误后再生成Gerber/Excellon。

## 仍禁止投产的原因
- 当前仍有麦克风、TFT和按键等信号网络未布线。
- 当前有58段铜箔线、6个过孔和1个尚未填充的B.Cu GND zone。
- 没有原生KiCad .kicad_sch。
- LX-LBCE1端子孔位/钻孔仍含估算，模块本体未放置在主板上。
- TFT机械定位未冻结。
- KiCad原生ERC/DRC尚未运行，Gerber/Excellon尚未生成。
