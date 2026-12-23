# 三相 FOC 驱动板 · Rev B

2026-12-22 · 首板工程定版 · Ø42 mm · 六层 · 3S～6S。已完成布线与原生 DRC。**下单前需核对板厂工艺和 CAM 预览。连续 10 A、32 V 输入及回生工况尚未实测。**

[嘉立创 EDA 专业版工程](FOC-RevB/FOC-RevB.eprj3) · [七页原理图](docs/FOC-RevB.pdf) · [采购 BOM](docs/FOC-RevB-BOM.csv) · [逐脚网表](docs/FOC-RevB-Pins.csv) · [器件坐标](docs/FOC-RevB-Placement.csv) · [检查记录](docs/FOC-RevB-checks.json)

![双面布局示意，底面按装配方向镜像](docs/FOC-RevB-layout.png)

[顶层原图](docs/FOC-RevB-top.png) · [底层原图](docs/FOC-RevB-bottom.png) · [L2 地平面回读图](docs/FOC-RevB-L2.png) · [辅助矢量图](docs/FOC-RevB.svg)。图像和坐标表仅用于复核。工程目录未包含 Gerber、钻孔文件或贴片机专用坐标。

## 下单复核

1. 从 `FOC-RevB/pcb/PCB1.epcb2` 生成生产文件。确认板框为 Ø42 mm，四个 Ø2.70 mm 安装孔按非金属化开孔加工，孔心为 (±12.3744, ±12.3744) mm 的四种组合，中心距板心 17.50 mm。检查孔是否贯穿，以及螺钉、垫片和安装柱是否避开铜线。孔周正反面丝印环外径 4.20 mm、内径 3.80 mm，线宽 0.20 mm。丝印环不承担绝缘功能。
2. 全板 368 个过孔，钻孔 12 mil、外径 20 mil（0.3048 / 0.5080 mm）。TP1～3、MOS 和部分小焊盘使用盘中孔。按[板厂盘中孔工艺说明](https://jlcpcb.com/help/article/via-in-pad-pofv-guide)确认树脂塞孔、磨平并盖铜（POFV），复核 12 mil 钻径和 4 mil 单边孔环。若只提供普通盖油，先暂停下单。检查焊盘阻焊、钢网、XT30 插接方向和三相线焊盘开窗。
3. 按顶层、Inner1、Inner2、Inner3、Inner4、底层顺序检查生产预览。L2 是连续 GND 平面，只有焊盘、孔及必要避空，无走线。L3 以 VDRV 为主，L4 以 3V3 为主并有 VBUS 实铜，L5 含 GND 和信号。核实铜厚和最小线距，不能直接切换到厚铜工艺。自动贴片时与板厂确认拼板工艺边和基准点。
4. 七页原理图严格 DRC 与桥接检查通过。PCB 保存重载后原生 DRC 0 项，独立铜图检查覆盖 367 脚和 64 个有名网络，未发现断网、跨网短路或焊盘重叠。辅助 DFM 报告 0 错误、308 条警告，其中 138 条涉及盘中孔。需关注支路线宽、去耦距离、并行耦合、R31 和 R54 的丝印裁切。WL 浮岛提示已按两端过孔核实连通。六个 MOS 异形焊盘另按实际多边形核验。原生 DRC 不包含板厂 CAM 与装配放行。

## 功率与采样

- U4 使用 [FD6288T](https://datasheet.lcsc.com/lcsc/2411011654_Fortior-Tech-FD6288T_C97683.pdf)（立创 `C97683`），驱动通道 1/2/3 对应 W/V/U，TP1/2/3 对应 U/V/W。Q1/Q3/Q5 在顶面，Q2/Q4/Q6 在底面。U/V/W 的功率铜各有 22/23/24 个过孔，各含 9 个出线盘中孔。U4 的 VS 引脚走相节点参考支路。Q3.4 的 GVH 经一个过孔接到底面 R45.2、R51.1。
- R46/R52 已移出 SV 大电流通道，Q4 源极经底面实铜接 R42。两路 [INA181A1](https://www.ti.com/lit/ds/symlink/ina181.pdf) 的负端单独引到分流电阻地端铜，底层局部禁铺。R41/R42 使用[毫欧 C841787](https://item.szlcsc.com/899651.html)，2512、3 mΩ、±1%、2 W。标称增益 20 V/V，对应 60 mV/A。按 3.3 V 参考分压，硬件窗口约 0.275～3.025 V，理想动作点约 ±22.9 A，不能靠此保护限制 10 A。固件另设限流、故障锁停和热保护。
- [MGC031N06L](https://datasheet.lcsc.com/datasheet/pdf/003e56adc212b4079d6633f1b0eb6043.pdf?productCode=C49242752) 耐压 60 V。[SMBJ33AHR5G](https://www.lcsc.com/zh-TW/product-detail/ESD-and-Surge-Protection-TVS-ESD_Taiwan-Semiconductor-SMBJ33AHR5G_C2444951.html) 规定脉冲下钳位值为 53.3 V。应实测热插拔、制动回馈和换相尖峰，核实母线储能、电源吸收能力和 MOS 裕量。
- [LM5017](https://www.ti.com/lit/ds/symlink/lm5017.pdf) 配 68 µH 输出约 7 V。[TPS62172](https://www.ti.com/lit/ds/symlink/tps62172.pdf) 配 2.2 µH 产生 3.3 V。主控距两颗降压芯片中心约 10.55 / 19.60 mm。Y1 为 3225 四脚 25 MHz、CL 12 pF，C7/C8 各 18 pF。固件须匹配时钟及三相通道。
- 首次上电用限流电源，先断开电机、禁止 PWM，验证 VDRV、3.3 V、纹波、采样中点和 BRK。再核对自举电压、死区、VGS 与 VDS 波形，逐步加负载检查过孔、MOS、分流电阻、母线和连接器温升。
