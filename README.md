# 30 mm 棱镜桌宠电路设计

[嘉立创EDA 工程](prism-pet-30mm-draft.epro2) · [PCB 顶面底图](previews/pcb-layout.png) · [microSD 摆位预览](previews/microsd-placement.png) · [首板采购清单](采购清单.md)

[EVT1 Gerber 与钻孔](release/EVT1/Gerber-EVT1.zip) · [工厂贴装 BOM](release/EVT1/BOM-EVT1.csv) · [工厂贴装坐标](release/EVT1/CPL-EVT1.csv)

状态：首板使用 Type-C 5 V / 2 A 电源和短线。52 × 52 mm 四层 PCB 已完成布线，J2 采用上接触座，位置以屏幕实物试装为准。严格 DRC 为 0 项，Gerber 连通检查通过。

## 系统配置

- 30 × 30 × 30 mm 分光棱镜。
- GMT154-06，1.54 英寸 ST7789 裸屏，240 × 240，10Pin 长排线。屏体 31.52 × 33.72 × 1.94 mm，有效区 27.72 × 27.72 mm。
- USB-C（Type-C）5 V 直供，底座单点触摸。
- 设备端复用现有小智 ESP32-S3 固件；服务端复用现有 xiaozhi-esp32-server。
- 基础语音采用独立采集和播放 I²S 接口，先实现轮流对话和手动打断。

## 原理图分工

| 页 | 内容 |
|---|---|
| [01 USB与电源](previews/power.png) | USB-C、CC下拉、原生USB数据、输入保护及5V与3.3V分配 |
| [02 ESP32-S3](previews/mcu.png) | 主控模组、去耦、EN、BOOT、复位、调试接口及 microSD |
| 03 音频 | INMP441、MAX98357A、扬声器连接及电源去耦 |
| 04 裸屏与触摸 | 屏幕FPC、背光、触摸电极和三轴加速度计 |

## 器件基线

- 工厂贴装 BOM 包含 38 个顶面贴装位、14 个基础库料号。
- 自购焊接器件为 J1、J2、J3、J6、D1、F1、L1、R9、R12、R13、U1、U2、U3、U4、U5、U7。J4 按需焊调试排针，J5 焊接触摸电极线。

| 功能 | 候选器件 | 设计条件 |
|---|---|---|
| 主控 | ESP32-S3-WROOM-1-N16R8 | 16 MB Flash、8 MB PSRAM；天线净空与屏幕背板一起评估 |
| USB-C | J1：讯普 TYPEC-304-BCP16，C720629 | 自购自焊。16Pin，CC1/CC2 各接 5.1 kΩ 下拉，外壳接地。原厂建议板厚 1.0–1.2 mm。首板按嘉立创四层 FR-4、1.2 mm 标称、JLC7628、外层 1 oz／内层 0.5 oz 核对，下单前确认成品厚度范围 |
| USB 数据串联电阻 | R3、R4：33 Ω、1%、0402（C25105） | 嘉立创基础库 |
| 输入保险丝 | MF-MSMF150-2，C89648 | 1812，23°C保持电流1.5A；仅用于5V输入 |
| 主电源稳压 | SY8089A1AAC，C479074 | 2.5–5.5 V 输入、额定 2 A，输出标称 3.186 V（网络名 `3V3`） |
| 麦克风 | 六脚圆形 INMP441 模块，自购 | 用两排短排针直焊主板。模块背面拾音孔对准主板和外壳的进音路径 |
| 功放 | MAX98357AETE+T，C910544 | 5V供电，3.3V I²S信号；默认关闭，初始化后使能 |
| 扬声器连接 | J3：首韩 2.0-2P WT，C668620 | PH、2Pin、2.0 mm、卧贴侧插，自购手焊。BTL 两端均不接地 |
| 触摸 | TTP223-TD，C42422128 | 3.3V，直接输出、高有效；电极位于底座前沿 |
| 加速度计 | SC7A20HTR（C19274408） | 3.3 V，I²C 地址 0x19，INT1 接主控 |
| 背光 | R9：47 Ω、1%、¼ W、1206（C17969），Q1：AO3400A（C20917） | 5 V 供电，GPIO42 PWM 调光 |
| 屏幕座 | AFC07-S10ECA-00，C262583 | 上接触，10Pin、0.5 mm 间距，适配 0.3 mm 厚排线 |
| 状态灯 | KT-0603W，C2290 | 白色0603，嘉立创基础库，GPIO18经R11=1kΩ驱动阳极，阴极接地 |

## 屏幕脚序

以下脚序来自用户提供的该屏10Pin引脚表；SCL、SDA属于四线SPI接口。

| 屏幕脚 | 信号 | 原理图网络 | ESP32 GPIO |
|---:|---|---|---:|
| 1 | GND | GND | — |
| 2 | D/C | LCD_DC | 40 |
| 3 | CS | LCD_CS_N | 41 |
| 4 | SCL | LCD_SCLK | 21 |
| 5 | SDA | LCD_MOSI | 47 |
| 6 | RESET | LCD_RESET_N | 39 |
| 7 | VCC | 3V3 | — |
| 8 | GND | GND | — |
| 9 | LEDA | LCD_LEDA | 经 R9 接 5V_SYS |
| 10 | LEDK | LCD_LEDK | 接 Q1 漏极 |

屏幕座的焊盘 11、12 用于机械固定。屏幕显示面朝上，主板位于下层，连接座安装于主板顶面，插入口朝左侧。排线金手指朝离开 PCB 的方向插入上接触座。脚 1 对位、回折路径和弯折空间按实物确认。

## 背光

5V_SYS 经 R9（47 Ω、¼ W）接 LEDA，LEDK 接 Q1（AO3400A）漏极，源极接地。GMT154-06 的背光典型工作点为 60 mA、3.2 V。按 5.0 V 电源和 3.2 V 正向压降估算，47 Ω 的导通电流约为 38 mA，实测值随背光压降和供电变化。

GPIO42 通过 LCD_BL_PWM 控制 Q1 栅极，R10（100 kΩ）下拉，上电和复位期间默认关闭。固件先将 GPIO42 拉低，完成屏幕初始化和清屏后，再开启 2 kHz PWM 渐亮。休眠时拉低。样机在满占空比时测量电流，并在安装棱镜后检查桌面环境下的亮度。PWM 回流避开麦克风和触摸电极。

## 其余GPIO

| 功能 | GPIO |
|---|---:|
| 麦克风 WS / SCK / SD | 4 / 5 / 6 |
| 功放 DIN / BCLK / LRCLK | 7 / 15 / 16 |
| 功放使能 | 2 |
| 触摸输出 | 1 |
| 加速度计 SDA / SCL / INT1 | 8 / 17 / 9 |
| microSD CS / MOSI / SCLK / MISO | 10 / 11 / 12 / 13 |
| 背光PWM控制预留 | 42 |
| 状态灯控制预留 | 18 |
| 原生USB D− / D+ | 19 / 20 |
| UART TX / RX测试点 | 43 / 44 |
| BOOT | 0 |

GPIO35、36、37按N16R8模组的PSRAM占用处理，不作外设分配。GPIO3、45、46不承担本版外设输出。

## microSD

J6 采用首韩 TF PUSH（C393941），由 `3V3` 供电，使用独立 SPI。R16–R20 将 DAT2、DAT3/CS、CMD/MOSI、DAT0/MISO 和 DAT1 分别通过 10 kΩ 上拉。DAT1、DAT2 只接各自上拉，机械检测脚 CD 标为不连接，四个外壳焊脚接地。C19（100 nF）和 C20（10 µF）布在卡座供电脚附近。试装时确认插拔行程并测量插卡和读卡时的电源电压。[卡座图纸](https://atta.szlcsc.com/upload/public/pdf/source/20191011/C393941_0DDD896EE907FEB750D8B7B8982E2A67.pdf) · [乐鑫 SD 上拉要求](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/peripherals/sd_pullup_requirements.html)

## 三轴加速度计

U7 的 VDD、VDDIO、CS 和 SDO 接 3.3 V，选择 I²C 模式和 7 位地址 `0x19`。SDA、SCL 各通过 4.7 kΩ 上拉至 3.3 V，C17、C18 各为 100 nF，PCB 布局时分别靠近 VDD 和 VDDIO。固件通过 I²C 读取三轴数据，并从 GPIO9 接收 INT1 事件。

## 音频、调试与触摸接口

- U3 模块背面按两排从左到右编号，1–3 为 GND、VDD、SD，4–6 为 L/R、WS、SCK。VDD 接 `3V3`，L/R 接地采集左声道。WS、SCK、SD 分别接 GPIO4、GPIO5、GPIO6。模块实测 SD 对 GND 约 100 kΩ。MAX98357A 的 SD_MODE 由 GPIO2 控制，高电平播放左声道，R8=100kΩ 下拉保持默认关闭。GAIN_SLOT 悬空，增益 9 dB。
- 扬声器按8Ω、额定1W的小型单元预留，具体型号及安装尺寸待结构匹配。软件输出功率上限须通过8Ω负载测量确定；1kHz正弦测试时负载有效值不超过2.83V。启动时先输出静音I²S，再使能功放；停止时先关闭功放，再停时钟。
- J4为1×6、2.54 mm调试焊盘，不默认焊排针。脚1～6依次为GND、3V3、UART_TX、UART_RX、MCU_EN、BOOT_N。串口工具采用3.3V逻辑；设备由USB供电时，J4的3V3用作测量点，不并接外部电源。
- J5为1×2、2.54 mm触摸片焊接孔，不默认焊排针。脚1接底座前沿内侧铜箔电极，脚2为GND。电极引线尽量短，避开背光PWM、降压开关节点和扬声器线；灵敏度在实际壳体厚度下验证。
- 现有小智固件的独立I²S引脚与本板一致。板级配置仍须适配触摸GPIO1、普通状态灯GPIO18、LCD复位GPIO39、功放使能GPIO2及背光时序；现有通用板配置不能直接作为本板最终固件。

## 电源预算

EVT供电测试使用确认能持续提供 5 V / 2 A 的电源与短线。当前没有 Type-C 电流档位检测，不将普通电脑 USB 口视为额定电源。以下为设计预留，尚非样机实测值：

| 项目 | 预算条件 | 折算输入电流 |
|---|---|---:|
| 3.3V支路 | 峰值600mA，输入4.5V，转换效率按85%估算 | 约518mA |
| 语音播放 | 输出限制为1W，效率按85%估算 | 约262mA |
| 背光 | 预留60mA | 60mA |
| 其他余量 | 驱动静态电流等 | 15mA |
| 主板合计 | 上述预算同时发生 | 约855mA |

F1在23°C的保持电流为1.5A，40°C为1.3A，最大恢复后电阻0.12Ω；按 855 mA 估算其压降约 0.10 V，线缆压降另计。保险丝不限制正常工作电流，也不替代USB取电能力识别。现版仅有CC下拉，没有Type-C电流档位检测、PD协商或专用浪涌限制，通用USB端口兼容性与插拔浪涌仍需验证。

SY8089A1 的 IN、EN 接 5V_SYS。L1 采用 MetalLions MCMB-0420-1R0MT（C54195912），1 µH，典型温升电流 6 A、饱和电流 7 A。输入 C1、C3 各 10 µF，输出 C2 为 22 µF。反馈分压采用 R12 = 100 kΩ（C122538）、R13 = 23.2 kΩ（C861244），两颗均为 ±0.1% 的 0603 电阻，C4 = 22 pF 并联于 R12。按 591–609 mV 的反馈基准及电阻初始公差估算，输出静态范围约 3.13–3.24 V。样机验证时，测量 Type-C 插拔的 IN 过冲及 LCD VCC 峰值，LCD VCC 不得超过 3.30 V。Wi-Fi 峰值负载时，ESP32-S3 供电脚最低电压不得低于 3.0 V。结合直流偏压核对电容的有效容量。

## PCB布局边界

- PCB文档：`30mm-EVT-布局草案`，与四页原理图关联；四层板，板框外包络 52 × 52 mm，外角2 mm倒角。
- J1 位于左侧直边靠前，USB-C 从左侧水平插入。J4 靠前板边中段，探针从上方接触。J5 靠前板边左侧，便于引接触摸铜箔。J3 朝右侧插拔。降压电路集中在右上。各器件封装外廓之间的布局间距至少为 0.85 mm。外壳开口按 J1 的插口端面定位，并用实物线缆试插，保证插头胶壳能完全插入且有拔插空间。
- 后侧中部开 25 × 8.5 mm 缺口，模组天线区域悬于缺口上方。缺口内不铺铜、不走线、不放置器件；周围器件及整机金属件的净空仍按乐鑫指南复核。
- J6 位于 PCB 底面前沿右侧，朝前方出卡，自购自焊。其余器件在顶面。两个定位孔已避开相邻功放走线和过孔，内层 GND 已为定位孔让空。用实物确认底壳高度、按压行程和取卡空间。
- U3 通过短排针直焊，I²S 信号脚朝向 ESP32。背面按实际板厚和焊后引脚长度给焊点留空间。J2 采用 10Pin 上接触封装，放在主控下方，插入口朝左。用实物按装机姿态回折排线，确认 Pin 1、弯折空间和锁扣操作空间后确定 J2 位置。
- U3 为 Ø13.8 mm 圆形模块，直焊封装为两排各 3 个 Ø1.3 mm 镀通孔，同排间距 2.3 mm，排距 7.4 mm。拾音面朝向主板，主板拾音孔暂设在模块圆心，孔径 Ø1.5 mm、非镀通孔。打样前用实物确认孔距、Pin 1、拾音孔对位及外壳进声通道。PCB 安装孔待结构定稿。PCB 到 LCD 金属背板的高度、扬声器磁体位置及天线周围空间须共同检查；天线整机环境以至少 15 mm 净空为设计目标，并进行实际通信测试。
- 下单选嘉立创四层 FR-4、标称 1.2 mm、JLC7628、外层 1 oz、内层 0.5 oz。外侧介质名义厚度各 0.20 mm，L2–L3 芯板名义厚度 0.70 mm。L2 为 GND 参考平面。L3 上两段 USB 差分主线均为 0.280 mm 线宽、0.160 mm 铜边间距，以 L2 为参考、L4 无整面参考铜的二维截面估算约 90 Ω。阻抗订单目标为 90 Ω 差分，按板厂确认的压合叠层及测试条验收，样机验证 USB 枚举。[嘉立创叠层参数](https://www.jlc.com/portal/t6i1339.html)

## 电源与结构条件

- 5V支路供数字功放及背光，3.3V支路供主控、屏幕逻辑、麦克风和触摸。
- USB可用电流、输入保险丝压降、浪涌和满负载电压须在电源预算及样机测试中校核；保险丝不替代USB电流协商。
- EN采用10kΩ上拉与1µF延时，保留BOOT和复位按键。
- USB口使用USBLC6-2SC6数据ESD保护，保护器件与连接器之间保持短泄放路径。
- 稳压输入/输出电容须核对直流偏压下的有效容量；电感核对电感量、饱和电流、温升和实际封装。
- 屏幕和棱镜分别固定，玻璃承重通过外壳周边支承传递，不压在LCD上。
- 底座外形须容纳 52 × 52 mm 板框、安装柱和侧向插头。外形和安装孔在屏幕排线、扬声器、天线与棱镜固定件联合排布后确定。
- PCB应保持连续参考地；降压开关节点、Class-D扬声器走线与触摸电极、麦克风、天线分开布置。

## 冻结PCB前需要补齐

1. 用 GMT154-06 样品测量满占空比的背光电流，并装上棱镜确认亮度。
2. 核对排线脚距为 0.5 mm、插入端厚度为 0.3 mm，并以实际回折姿态确认金手指朝向、脚 1 对位和弯折空间。
3. 扬声器的实际直径、厚度、阻抗、额定功率与安装方式。
4. 天线位置与屏幕金属背板的联合排布，以及棱镜框、底盖螺丝孔的位置。
5. 核对实际引脚与封装，重点检查 L1 焊盘、INMP441 声孔和连接器固定脚。

## 参考资料

- 用户提供：`/Users/kyh/Downloads/ESP32-S3开发板N16R8焊接/ESP32-S3-SCH-V1.4.pdf`。参考主控、USB、EN与BOOT；主板采用单USB口，不包含开发板的CH343P串口桥和通用排针。
- [乐鑫模组数据手册](https://documentation.espressif.com/esp32-s3-wroom-1_wroom-1u_datasheet_en.html)
- [乐鑫硬件设计指南](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/)
- [SY8089A1 数据手册](https://www.silergy.com/zh/download/downloadFile?ftype=note&id=3756&type=product)
- [INMP441数据手册](https://product.tdk.com/system/files/dam/doc/product/sw_piezo/mic/mems-mic/data_sheet/inmp441.pdf)
- [MAX98357A数据手册](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX98357A-MAX98357B.pdf)
- [SC7A20HTR 数据手册](https://datasheet.lcsc.com/datasheet/pdf/e1b1e152d7887428b14d4f559181a1af.pdf?productCode=C19274408)
- [AO3400A 数据手册](https://www.aosmd.com/sites/default/files/res/datasheets/AO3400A.pdf)
- [GMT154-06 规格书](https://robu-prod-media.s3.ap-south-1.amazonaws.com/uploads/2024/11/1-%E6%A8%A1%E7%BB%84%E8%A7%84%E6%A0%BC%E4%B9%A6-GMT154-06-V1.pdf)
- [讯普 TYPEC-304-BCP16 原厂图纸](https://datasheet.lcsc.com/datasheet/pdf/4b393401c1c18e26279885eb6b7bf134.pdf?productCode=C720629)
- [Bourns MF-MSMF保险丝规格](https://bourns.com/docs/product-datasheets/mf-msmf.pdf)
- [MetalLions MCMB-0420 电感规格](https://atta.szlcsc.com/upload/public/pdf/source/20231012/01C71B26B6B865DA7BFD9B83EFE4DD2B.pdf#page=2)
- [乐鑫PCB布局及模组天线净空指南](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/pcb-layout-design.html)
- [Hirose FH12-10S-0.5SH(55) 连接座规格](https://www.hirose.com/en/product/p/CL0586-0522-3-55)
