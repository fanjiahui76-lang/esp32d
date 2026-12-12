# Rev A.6 整板阶段状态

## 本轮已完成
- ML307R载板按2×6、2.54mm间距、21.5mm排距布置；BAT不接，两个+5V输入脚接+5V_SYS。
- ML307R EN按高电平使能处理，增加R_EN1=10k上拉至+3V3_DEV。
- 保留MAX98357A：VIN/SD接+3V3_DEV，GAIN接GND。
- 新增LX-LBCE1_26x19_PRELIM四端子参考封装；seller标注图已确认pad1=5V+、pad2=5V-、pad3=B+、pad4=B-，尺寸来源与估算项记录于07文件。
- 主板新增J_LX_OUT两线接口：pin1=+5V_SYS，pin2=GND；LX-LBCE1模块本体作为独立子模块。
- 已加入+5V_SYS和+3V3_DEV电源分配铜箔。
- 已布ML307R UART RX/TX、4G_EN、MAX98357A三条I2S、INMP441三条I2S、TFT六条SPI，以及四个按键网络。
- 补齐MAX98357A两个+3V3供电脚之间的底层连接。
- 导航按键走线已改至B.Cu周边通道，避开TFT 3.3V供电主干及先前F.Cu交叉候选。

## 当前未完成
- B.Cu GND zone已定义但尚未在KiCad中填充；地回流路径和热焊盘未验证。
- KiCad原生ERC/DRC尚未运行；当前的文本和几何检查不能代替原生DRC。
- 当前工程没有原生KiCad .kicad_sch。
- LX-LBCE1四端子参考封装仍为PRELIM；极性编号已按商家标注图记录，但端子XY及钻孔/铜环尺寸含图像估算。
- J_LX_OUT焊线孔径/间距仍为暂定。
- TFT模块实物有四角安装孔；用户此前给出的整体尺寸约61×37mm。当前PCB仅有1×8电气排针，安装孔中心距、孔径及排针相对位置尚未冻结。
- INMP441、按键焊孔直径仍为暂定；按键内部导通关系仍需以实物确认。
- +5V持续/瞬态能力、3.3V稳压器负载与温升、走线载流能力均未验证。
- Gerber/Excellon尚未生成。

## 生产状态
NOT FOR FABRICATION。当前为已布主要电源和信号网络的工程草案，仍需GND填充、KiCad ERC/DRC、机械检查及电源/温升验证。
