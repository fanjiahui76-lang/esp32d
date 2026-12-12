# Rev A.6 下一阶段检查清单

## 已完成本轮
- ML307R 载板明确为2×6双排排针，间距2.54mm、排距21.5mm。
- 左排pin1..6：BAT、EN、RXD、TXD、GND、+5V；右排pin1..6：BOOT、NET、USB_DN、USB_DP、GND、+5V。
- BAT不接；两个+5V引脚接+5V_SYS；GND共地；UART为载板对外3.3V TTL。
- 新增R_EN1=10k上拉，将EN拉至+3V3_DEV；用户商品资料标注EN高电平使能。
- MAX98357A VIN/SD=3V3，GAIN=GND。

## 下一步工程任务
1. 为J_LX_OUT从+5V_SYS/GND接口完成电源路径规划和布线；确认1.2mm钻孔能容纳实际导线。LX-LBCE1四端子参考封装保留在库中，模块本体暂用独立两线接口，不把未验证的模块外形强行放入主板。
2. 确认TFT排针相对于四角安装孔和模块边缘的偏移。
3. 按实物针脚厚度核定INMP441与四脚按键孔径。
4. 完成完整KiCad原理图并从原理图同步PCB网表。
5. 核算LX-LBCE1 5V输出同时给ESP32与ML307R供电时的持续/瞬态能力。
6. 评估ESP32板载3V3稳压器驱动TFT、INMP441和MAX98357A的总负载与温升。
7. 加入必要的电源入口/旁路/储能设计后，进行双层布线、地铺铜与天线净空检查。
8. 在安装KiCad的环境运行ERC/DRC，处理全部错误后再生成Gerber/Excellon。

## 仍禁止投产的原因
- PCB目前0条铜箔线、0个过孔、0个铺铜区域。
- 没有原生KiCad `.kicad_sch`。
- LX-LBCE1已有PRELIM孔位，但四孔中心/钻孔仍含估算，尚未按真实板完成校准。
- TFT机械定位未冻结。
- KiCad原生ERC/DRC尚未运行。
