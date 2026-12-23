# ZQ库 · Altium Designer 元器件库

在原理图中放置器件，先从 [20.集成库文件，使用时在AD里面一键添加](./20.集成库文件，使用时在AD里面一键添加/) 选择需要的 `.IntLib`。要修改符号或封装，请按下表进入对应的源文件目录。

## 快速上手

以 **STM32F103C8T6** 为例。

1. **下载库文件**。打开 [STM32系列.IntLib](./20.集成库文件，使用时在AD里面一键添加/STM32系列.IntLib)，点击 **Download raw file**，保存到固定的本地目录。需要整套库时，下载 [ZQ库 ZIP](https://github.com/RM-VERTEX/Altium-Designer-Lib/archive/refs/heads/ZQ%E5%BA%93.zip)，解压后进入 20 号目录。
2. **安装**。打开 Altium Designer 的 **Components** 面板，点击右上角菜单，选择 **File-based Libraries Preferences**。在 **Installed** 页点击 **Install**，选择刚保存的 `STM32系列.IntLib`。可按需多选其他集成库。
3. **搜索与放置**。打开原理图，在 **Components** 面板选择已安装的 `STM32系列.IntLib`，搜索 `STM32F103C8T6`。查看符号和封装预览后，将器件拖到原理图中。
4. **核对封装**。对照所选具体型号的数据手册，确认引脚号与焊盘号对应、封装尺寸和 1 脚方向正确。更新到 PCB 后再检查一次实际焊盘布局。

不同版本的菜单位置可能有差异，详见 [Altium 官方文件库设置说明](https://www.altium.com/documentation/altium-designer/preferences/data-management)。

## 器件速查

下表列出部分可搜索的器件名称。点击左侧分类可查看源文件。表中推荐的 `.IntLib` 文件均位于 [20 号集成库目录](./20.集成库文件，使用时在AD里面一键添加/)，该目录共有 59 个集成库。

| 分类 | 器件或搜索词示例 | 推荐安装的集成库 |
|---|---|---|
| [01.电阻](./01.电阻/) | 固定电阻 `RES`、可变电阻 `RESVR`、光敏电阻 `Photoresistor` | `电阻.IntLib` |
| [02.电容](./02.电容/) | `CAP`、直插电解 `DIP_ECAP`、贴片电解 `SMD_ECAP` | `电容.IntLib` |
| [03.电感](./03.电感/) | `INDUCTOR`、共模电感 | `电感.IntLib` |
| [04.磁珠](./04.磁珠/) | `磁珠_1`、`磁珠_2`、`磁珠_3` | `磁珠.IntLib` |
| [05.常用芯片](./05.常用芯片/) | `STM32F103C8T6`、`STC15F101W_SOP8_DIP8`、`74HC138` | `STM32系列.IntLib`、`STC系列芯片.IntLib`、`74系列芯片.IntLib` |
| 05 · 电源、通信与其他 IC | `AMS1117`、`LM2576-12`、`CH340G`、`DM9000A`、`A4950` | `电源芯片.IntLib`、`通讯系列IC.IntLib`、`未分类IC.IntLib` |
| [06.晶体管](./06.晶体管/) | `DIODE`、`NPN`、`P-MOS`、`Bridge`、`BTA12_600` | `二极管.IntLib`、`三极管.IntLib`、`MOS管.IntLib`、`整流桥.IntLib`、`可控硅.IntLib` |
| [07.声亮元件](./07.声亮元件/) | `LCD1602`、`OLED-12864`、`LED-5050`、`BEEP`、数码管 | `LCD.IntLib`、`LED.IntLib`、`蜂鸣器.IntLib`、`数码管.IntLib` |
| [08.晶振](./08.晶振/) | `XTAL-2P`、`XTAL-4P` | `晶振.IntLib` |
| [09.接插件](./09.接插件/) | `Pin HDR1X10`、`Female HDR1X10`、`FPC0.5-10P`、`KF301-10P` | `排针.IntLib`、`排母.IntLib`、`FPC.IntLib`、`KF301.IntLib` |
| [10.继电器](./10.继电器/) | `ATQ203`、`G6K-2F-Y`、`HF46F_12-HS1` | `继电器.IntLib` |
| [11.保险丝](./11.保险丝/) | `FUSE` | `保险丝.IntLib` |
| [12.插座](./12.插座/) | `MicroSD`、`SIM-011-SOFNG`、`CR2032`、`HR911105` | `SD Card.IntLib`、`SIM Card.IntLib`、`纽扣电池座.IntLib`、`网络插座.IntLib` |
| [13.传感器与模块](./13.传感器+模块/) | `MPU-6050`、`MAX30102EFDT`、`LD3321` | `MPU-6050.IntLib`、`MAX30102EFDT.IntLib`、`传感器.IntLib` |
| [14.光电隔离器](./14.光电隔离器/) | `6N137`、`EL357N` | `光电隔离器.IntLib` |
| [15.各类开关](./15.各类开关/) | `SW1-DIP2`、`KCD1-104`、`KEY` | `拨码开关.IntLib`、`电源开关.IntLib`、`轻触开关.IntLib` |
| [16.PCB 各式 LOGO](./16.PCB各式LOGO/) | PCB 标识图案 | 直接选用 `PCB各式LOGO.PcbLib` |
| [17.ESP8266 模块](./17.ESP8266%20Modules%20Libraries/) | ESP-01、ESP-07、ESP-12E/F、ESP-12S | 按模块版本选择同目录下的 `.SchLib` 和 `.PcbLib` |
| [18.USB 3.0](./18.USB%203.0%20Library/) | `Type C-6P`、`Type C-16P`、`Type C-24P` | `USB.IntLib` |
| [19.常用芯片封装](./19.☆常用芯片的封装☆/) | DIP、SOP、LQFP、TQFP、QFN、SOT、VDFN | 直接选用对应的 `.PcbLib` |

## 编辑与排查

- **修改库文件**：用 `.SchLib` 编辑原理图符号，用 `.PcbLib` 编辑 PCB 封装。有 `.LibPkg` 的分类可打开该工程，检查模型链接后重新编译集成库。建议先保存副本。
- **找不到器件**：确认已解压并安装相应库，在 Components 面板切换到该库，先清空筛选条件，再输入型号的一部分。仅安装 `.PcbLib` 时，请在 PCB 编辑器中查找封装。
- **出现重复器件**：检查是否同时安装了同一套源库、集成库或旧版本。保留需要的安装项即可，无需删除源文件。
- **更新后库失效**：如果从旧版编号目录升级，请在 Installed 中重新指定新路径。`History` 下的 ZIP 是历史备份，无需安装。
