# Rev A.6 电源树与关键接口

## 电源网络
- LX-LBCE1 5V输出：`+5V_SYS`（模块实际焊盘坐标仍未冻结）
- `+5V_SYS`：ESP32 DevKit 5V输入、ML307R载板两个+5V引脚（左排pin6、右排pin12）
- `+3V3_DEV`：由ESP32开发板3V3输出提供，连接TFT VCC、INMP441 VDD、MAX98357A VIN/SD及R_EN1上拉端
- `GND`：公共地
- ML307R载板BAT pin1：NC；载板按商品详情采用+5V输入

## ML307R EN
商品详情引脚图标注EN为高电平使能。本版加入R_EN1=10k，从+3V3_DEV上拉至J_4G pin2 EN。这样在ESP32 3V3上电后使能4G载板。首板上电时仍需核验EN电平和模块启动行为。

## MAX98357A
按用户最新提供的接线教程：VIN=+3V3_DEV、SD=+3V3_DEV、GAIN=GND、GND=GND、DIN/BCLK/LRC=GPIO7/15/16。

## 电流预算提醒
4G载板+5V输入与ESP32 5V输入都由LX-LBCE1的同一5V输出供电；分支走线不等于电源容量彼此独立。LX-LBCE1实际连续输出能力、4G峰值负载与3V3稳压器余量仍需核算。当前电池放电能力未标注，不能据电池容量推断瞬态能力。
