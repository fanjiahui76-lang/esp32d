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
- 本轮修正：AMP_LRC换层点移动到(85,12.5)，避开KEY_VOL_UP路径；TEXT_UP/TEXT_DOWN路径绕过ESP32排针孔位间隙，并精确接到J3 pad10/pad9中心。
- 本轮修正：4G_EN走线由板边x=0.35mm内移至x=0.50mm并加宽至0.25mm；ML307_RXD左侧路径从x=0.80mm内移至x=1.20mm。
- 本轮修正：MIC_SD/MIC_SCK及LCD_CS相关过孔缩小为0.40mm铜环/0.20mm钻孔；麦克风和LCD_DC局部短线收窄至0.15mm，以改善局部净空。
- 四个按键功能映射保持不变；轻触开关pad1=功能信号、pad3=GND，pad2/pad4作为同侧内部共脚的重复引脚保留为NC，避免在按键底下添加与音频线冲突的铜桥。
- 对提案板完成坐标静态扫描：220条走线、17个过孔、97个焊盘；异网同层走线、过孔-走线、走线-焊盘、过孔-焊盘、过孔-过孔均未发现低于0.20mm的几何间距；所有非GND网络静态连通图均为单一连通分量。此项不是KiCad原生DRC。

## 当前未完成
- B.Cu GND zone已定义但尚未在KiCad中填充；地回流路径和热焊盘未验证。
- 仍需在KiCad原生DRC中复核全部几何规则；本轮自定义坐标扫描的间距问题已处理，但不能替代原生DRC。
- KiCad原生ERC/DRC尚未运行；当前的文本和几何检查不能代替原生DRC。
- 当前工程没有原生KiCad .kicad_sch。
- LX-LBCE1四端子参考封装仍为PRELIM；极性编号已按商家标注图记录，但端子XY及钻孔/铜环尺寸含图像估算。
- J_LX_OUT焊线孔径/间距仍为暂定。
- TFT模块实物有四角安装孔；用户此前给出的整体尺寸约61×37mm。当前PCB仅有1×8电气排针，安装孔中心距、孔径及排针相对位置尚未冻结。
- INMP441封装的2×3孔位朝向/Pad编号与圆形模块实物标签尚需逐脚核对；MAX98357A模块虽为7针2.54mm排针，但照片中的实体顺序与当前Pad1→Pad7网名顺序存在差异：即使按180°翻转，VIN/GND两脚仍对调，必须核对模块针脚编号后才能冻结。轻触开关焊孔直径仍为暂定，pad1/2与pad3/4内部共脚关系需在最终装配前用实际开关核实。
- +5V持续/瞬态能力、3.3V稳压器负载与温升、走线载流能力均未验证。
- Gerber/Excellon尚未生成。
- 最近一轮原生DRC之后又提交了MOSI、MIC_SCK/MIC_WS/MIC_SD、LCD_CS候选重布线；这些最新修改必须等待下一轮KiCad 10原生DRC报告复核，尚不能标记为通过。

## 生产状态
NOT FOR FABRICATION。当前为已布主要电源和信号网络的工程草案，仍需GND填充、KiCad ERC/DRC、机械检查及电源/温升验证。


## KiCad 10.0.8 native DRC result (2026-12-12)
- GitHub Actions run #47 executed KiCad 10.0.8 native `kicad-cli pcb drc` with `--refill-zones --save-board --severity-all --exit-code-violations` on a temporary copy of the proposal PCB.
- Result: 0 errors, 2 warning-level `lib_footprint_mismatch` findings (J3 / Header_1x22_P2.54_Horizontal and R_EN1 / R_0603_1608Metric_Pullup), 0 unconnected pads, 0 footprint errors.
- The temporary copy had its zones refilled before DRC; the source PCB in the repository was not overwritten by this run.
- The two library-versus-instance warnings remain open and must be reconciled, not suppressed. See [11_KiCad_10_Native_DRC_Review.md](11_KiCad_10_Native_DRC_Review.md).
- This was PCB DRC only; there is no native schematic, so ERC has not been run. Electrical load/transient, thermal, and final mechanical validation remain open.
