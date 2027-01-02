# 来源与迁移审计

## PCBInterlock 与川土微 DFN-8

从本地库导入四款 1×10、间距 1.50 mm 的板间焊接封装，保留焊盘及板框。插舌长 2.2 mm 或 3.1 mm（背面焊接），板框接点为 (±8.5, 0) mm，正反面同号焊盘需在肩部以上连通。插槽为 18.6 × 1.8 mm 非金属化槽，适配 1.6 mm 板。默认朝向下正序 1 脚在左，反序在右，配对时按实际装配方向核对。

CA-IF4805FD、CA-IF4820FD、CA-IF4850FD 改用 Flori 的 DFN-8 副本。封装源自 KiCad Package_DFN_QFN，沿用 [KiCad 库许可](../../LICENSES/KiCad-Libraries-LICENSE.md)，模型为本地库提供的同名 STEP。仅转换模型路径，沿用原始变换。

## 立创采购字段

专用符号用隐藏字段 `LCSC` 保存默认订货编号。通用符号和未确定规格的系列不预填。派生符号单独核对，查不到对应编号时显式留空，避免沿用母符号的编号。

符号名省略部分订货后缀时，当前默认选用 `74LVC163PW,118`、`BQ76905RGRR`、`MAX13487EESA+T`、`TBD62083AFNG,EL`、`TJA1044GTK/3Z`、`TPA2012D2RTJR` 和 `TPS61023DRLR`。

## 本地符号合并核对

沿用原符号的引脚布局和 KiCad 官方封装。以下页码按核对时的 PDF 顺序记录。

| 器件 | 厂商资料 | 引脚及封装依据 |
| --- | --- | --- |
| STM32G071CBU6 | ST DS12232 Rev 5 | 第 40 页图 8、42～48 页，UFQFPN48 第 128～129 页 |
| CA-IF4805、4820、4850 全双工系列 | 川土微 [英文 V1.02](https://e.chipanalog.com/Public/Uploads/uploadfile/files/datasheet/CA-IF48xx_datasheet_Version1.02.pdf) | 第 5 页表 6-2，第 20～22 页 SOIC8、MSOP8、DFN8 |
| WS726052M-8 | Will Semiconductor WS726052 Rev.1.1 | 第 1 页引脚图及订货表，MSOP-8L，订货号 WS726052M-8/TR |
| SN74ACT244PWR | TI SCAS517G | 第 3 页，PW 第 35～36 页 |
| REF3425IDBVR | TI SBAS804G | 第 4 页，DBV 第 26～27 页 |

九款全双工符号共用[中文手册 V1.03](https://atta.szlcsc.com/search_file/pdf/46c0/5745/18dc/4435/78c5/5400/d73d/a041/46c0574518dc443578c55400d73da041.pdf)，第 5 页图 6-2 和表 6-2 与英文版引脚定义一致。

川土微 FD 型号的机械图标出了裸露焊盘，表 6-2 仅定义 1～8 脚。保留独立无源 EP 9，不预设接地。FM、FS 和 FD 的采购编号按完整型号区分，未核实的派生型号显式留空。

## TI DRV8300DRGE

按 [TI SLVSFG5D 第 4 页表 6-1](https://www.ti.com/lit/ds/symlink/drv8300.pdf#page=4) 划分 A、B、C 三相和 D 公共电源与配置单元。GH 与 GL 间距 10.16 mm，与 AON7934 栅极对齐。按第 22 页接地布局说明将裸露焊盘 25 与 GND 6 叠放，7、8 脚按 NC 处理。封装参照 PDF 第 32–33 页 RGE0024B，复用 KiCad 官方 VQFN-24 封装的 Flori 副本。默认订货号为 [DRV8300DRGER](https://item.szlcsc.com/4223598.html)。

## 杰盛微 JSM6288Q1

由单体改为四个固定单元，A、B、C 对应通道 1、2、3，D 集中 VCC、COM、裸露焊盘及 NC。旧工程从库更新时需重新放置各单元并核对连线。

依据维护者提供的 JSM6288Q1 V1.2 第 3 页引脚表和第 7 页框图按三相分组。按第 12 页建议，裸露焊盘 25 仅接 COM，与 6 脚叠放。[立创商品页 C52196409](https://item.szlcsc.com/55031111.html)与[手册页](https://item.szlcsc.com/datasheet/JSM6288Q1/55031111.html)均对应 JSM6288Q1。

第 14 页 TQFN4040-24L 推荐焊盘与 KiCad 官方 QFN-24-1EP 封装的引脚间距均为 0.5 mm，对边焊盘内缘间距均为 3.10 mm，中心焊盘均为 2.70 × 2.70 mm。沿用官方外围焊盘 0.825 × 0.25 mm，原厂推荐值为 0.70 × 0.24 mm。

## NXP TJA1044GTK/3Z

`Flori_IC:TJA1044GTK-3` 派生自 KiCad 10.0.7 的 `Interface_CAN_LIN:TJA1049TK-3`，沿用 [KiCad 库许可及例外条款](../../LICENSES/KiCad-Libraries-LICENSE.md)。按 [NXP TJA1044 Rev. 8.0 第 5 页](https://www.nxp.com/docs/en/data-sheet/TJA1044.pdf#page=5) 核对 GTK/3 版本引脚，5 脚为 VIO，HVSON8 裸露焊盘 9 与 2 脚 GND 叠放。保留官方图形和引脚布局，默认引用带模型的 Flori 封装副本。

## AOS AON7934

- STEP 由 SolidCraft 依据 PO-00136 Rev.C 标称尺寸自建。塑封体为 3 × 3 × 0.75 mm，金属端子底面位于 Z=0。定位凹点深度和边缘圆角为外观近似，侧壁按直壁简化。封装按原点直接挂载。

- `Flori_Device:AON7934` 派生自 KiCad 10.0.7 的 `Transistor_FET:IRFI4019H`，保留原图形及 [KiCad 库许可和例外条款](../../LICENSES/KiCad-Libraries-LICENSE.md)。按 [AOS 数据手册 Rev.1.1 第 1 页](https://www.aosmd.com/sites/default/files/res/datasheets/AON7934.pdf) 修改引脚。G1 为 1，D1 为 2、3、4、10，S2 为 5、6、7，G2 为 8，S1/D2 为 9。D1、S2 各保留一个可见引脚，其余同名脚隐藏叠放。
- `Flori_Package:AO_DFN3x3A-8-2EP_3x3mm_P0.65mm` 使用 KicadModTree 1.1.2 定制生成并经 KiCad 10 转存。铜层依据 [PO-00136 Rev.C 第 1 页推荐焊盘图](https://www.aosmd.com/sites/default/files/res/packaging_information/DFN3x3A_8L_EP2_S.pdf)。顶视图 1 脚在左上，左侧窄焊盘 10 接 D1，右侧宽焊盘 9 接开关节点，禁止短接。
- 锡膏分窗为本库设计。9 号采用两个 0.84 × 1.02 mm 开口，10 号采用两个 0.46 × 1.02 mm 开口，覆盖率分别约 64% 和 65%，投产前按钢网工艺复核。

## 2026-12-19 共模电感与拨动开关

以下封装复制自 KiCad 10.0.7 安装库，仅替换模型路径，沿用 [KiCad 库许可及例外条款](../../LICENSES/KiCad-Libraries-LICENSE.md)。

| 上游封装 | Flori 分类 | STEP 来源与处理 |
| --- | --- | --- |
| `Inductor_SMD:L_CommonMode_Wurth_WE-CNSW-1206` | Device | L1 为 3.2 × 1.6 × 1.8 mm 通用四端滤波器，未确认具体 Würth 料号。顶盖定位点调整至 1 脚侧，顶盖和端子倒圆。 |
| `Button_Switch_SMD:SW_SPDT_Shouhan_MSK12C02` | Electromechanical | SW1 标注 MSK12C02，按定位柱和三个信号脚对齐，信号脚倒圆，按实物照片采用白柄、黑底座和银色盖板，保留拨柄原有圆角。 |

模型由维护者提供的立创导出文件 `3D_PCB1_2026-12-19.step` 提取，去除浮雕标志并重新配色。未核实模型的再分发许可，不适用上述封装许可。

## 历史审计记录

本目录保存资源外置、在线链接整理、官方资源补充和 Flori 分类迁移的原始记录。
其中的旧名称和 `backup` 字段记录当时的状态；对应临时备份已经清理，不再作为可用路径。

新旧 ID、资源映射和 SHA-256 仍用于追溯，不因临时文件清理而删除。
PCM 构建器读取导入记录和 Flori 迁移记录，移除临时备份字段后随包保留授权来源。

## 川土微 SOIC16-WB 器件

CA-IS308x、CA-IS3115AW 和 CA-IS3642HW 的默认封装从 `PCM_Flori_Package:SOIC-16W_7.5x10.3mm_P1.27mm` 迁移至 [Package_SO:SOIC-16W_7.5x10.3mm_P1.27mm](https://gitlab.com/kicad/libraries/kicad-footprints/-/blob/10.0.0/Package_SO.pretty/SOIC-16W_7.5x10.3mm_P1.27mm.kicad_mod)。两者的 16 个焊盘编号、中心、尺寸和形状相同。旧工程中显式指定的封装需更新库 ID。

- [CA-IS3115AW 1.08](https://e.chipanalog.com/Public/Uploads/uploadfile/files/20250929/CAIS3115AWdatasheetVersion1.08en202509231.pdf) 第 4 页引脚定义。SEL 选择输出电压，不能悬空。
- 本组符号将同侧同名地脚放在同一连接点，显示 2、15 脚，隐藏其余同组地脚。此处偏离 KLC S4.3，以避免长编号列表挤出符号边框。WNX 的 7、10 脚独立保留为 NC。
- [CA-IS3642HW 1.08](https://e.chipanalog.com/Public/Uploads/uploadfile/files/20240611/CAIS36xxdatasheetVersion1.08en.pdf) 第 6 页图 7-2。HW 版本 7 脚为 NC。GNDA（2、8）和 GNDB（9、15）分别对齐 VDD 和 VISO。旧工程更新符号后需检查这两处地线连接。

### CA-IS308x 隔离收发器

`PCM_Flori_IC` 采用原厂订货型号。按引脚布局区分三组，组内派生型号共用图形和引脚，各自记录速率、供电范围及手册。原有 `CA-IS3082CWX` 的库 ID、引脚编号和接线位置沿用。

| 基础符号 | 派生型号 | 总线侧和地脚 |
| --- | --- | --- |
| CA-IS3080WX | CA-IS3086WX | 全双工，11–14 脚依次为 Y、Z、B、A |
| CA-IS3082WX | CA-IS3088WX、CA-IS3082CWX | 半双工，12/13 脚为 A/B，7/10 脚为 GNDA/GNDB |
| CA-IS3082WNX | CA-IS3082CWNX、CA-IS3088CWNX | 半双工，12/13 脚为 A/B，7/10/11/14 脚为 NC |

- [CA-IS308x 1.13](https://e.chipanalog.com/Public/Uploads/uploadfile/files/20250725/CAIS308xdatasheetVersion1.13en20250723.pdf) 第 2 页表 4-1、第 4–6 页图表 5-1 至 5-3。CA-IS3082WNX 的表 5-3 同时将 10 脚列为 GNDB 和 NC，符号按图 5-3 及 NC 行处理，设计时留空。
- [CA-IS3082C / 3088C 1.01](https://e.chipanalog.com/Public/Uploads/uploadfile/files/20260330/CAIS3082Cx3088CxdatasheetVersion1.01en202507041.pdf) 第 2 页选型表、第 4–5 页引脚定义。
- 1.13 版第 22 页推荐焊盘长 1.65 mm、排距 9.75 mm，KiCad 官方封装焊盘长 2.05 mm、排距 9.30 mm，均为 0.60 mm 宽、1.27 mm 节距。

## XUNPU XH2.54 贴片封装

2 位和 4 位变体使用 [KiCad Library Tools 的 KicadModTree](https://gitlab.com/kicad/libraries/kicad-library-tools/-/tree/090252c1f2429ceb8bd8ef2aa466b6c135f6273a) 及定制配方生成。各封装的 `Datasheet` 指向厂商图纸，图纸版本和页码见封装描述。

- 两款 PWT 图纸只标注两排焊盘的相对位置。对齐本体时，将固定焊盘沿插接方向对中到图示 3.00 mm 长的焊接片。固定焊盘的铜皮超出本体前缘 0.45 mm，定位板边时需另计铜到板边的间距。侧边丝印沿主壳体绘制，侧翼可能局部遮挡丝印。
- 图纸未标 1 脚。四款封装按从 PCB 正面看由左至右编号。两款侧插封装的插接面朝 KiCad 的 +Y 方向。
- 四款 STEP 从维护者提供的 `3D_PCB1_2026-11-23.step` 中提取，来源为嘉立创 EDA 专业版 PCB 导出。保留来源文件头，去除导出标识、统一颜色并将安装坐标对齐到对应 Flori 封装。原模型作者和具体许可未记录，仓库 MIT 授权不适用于这些第三方模型。

## HANBO WAFER-XH254Z 立式直插

- 共用封装位于 `PCM_Flori_Connector`。2P 为 `HANBO_WAFER-XH254Z_1x02_P2.50mm_Vertical`，4P 为 `HANBO_WAFER-XH254Z_1x04_P2.50mm_Vertical`。原点均为 1 脚中心。
- 以 KiCad Footprints `10.0.0` 的 [JST XH 2P](https://gitlab.com/kicad/libraries/kicad-footprints/-/blob/10.0.0/Connector_JST.pretty/JST_XH_B2B-XH-A_1x02_P2.50mm_Vertical.kicad_mod) 和 [JST XH 4P](https://gitlab.com/kicad/libraries/kicad-footprints/-/blob/10.0.0/Connector_JST.pretty/JST_XH_B4B-XH-A_1x04_P2.50mm_Vertical.kicad_mod) 为底稿。保留原焊盘、丝印与庭院，校正 `F.Fab` 轮廓并绑定汉博模型。封装沿用 [KiCad 元件库授权](../../LICENSES/KiCad-Libraries-LICENSE.md)。
- 按[汉博 WAFER-XH254Z-NAX 机械图 Rev A4 第 1 页](https://atta.szlcsc.com/upload/public/pdf/source/20240628/5F265ED5DCD1AB9F6070F992FAF53820.pdf)中的 PCB Layout 与尺寸表，孔距为 2.50 mm，2P、4P 外壳分别为 7.50 × 5.80 mm、12.50 × 5.80 mm。两款封装保留标准底稿的 Ø1.00 mm 和 Ø0.95 mm 成品孔径。图纸标注 Ø0.80 mm，公差 +0.10/0 mm，进一步收紧前需用实际样品验证。
- 六份 STEP 由维护者提供的 `3D_PCB1_2026-11-24.step` 中两个嘉立创 EDA 导出模型整理而成。去除外壳上的导出标识并恢复平面，塑壳按商品照片近似配色，保留针脚几何、原色及来源文件头。原模型作者和具体许可未记录，仓库 MIT 授权不适用于这些 STEP。
- 每个封装预置三色模型，安装坐标一致。默认只显示米色 `AM`，可在 PCB 的“封装属性 → 3D 模型”中切换“显示”勾选，每次只显示一种颜色。采购字段按实际选用的完整料号与立创编号填写。

| 颜色 | 2P 料号 | 立创编号 | 4P 料号 | 立创编号 |
| --- | --- | --- | --- | --- |
| 米色 | `WAFER-XH254Z-2AM` | [C22751822](https://item.szlcsc.com/24478757.html) | `WAFER-XH254Z-4AM` | [C22751824](https://item.szlcsc.com/24478759.html) |
| 红色 | `WAFER-XH254Z-2AH` | [C22751786](https://item.szlcsc.com/24478721.html) | `WAFER-XH254Z-4AH` | [C22751788](https://item.szlcsc.com/24478723.html) |
| 蓝色 | `WAFER-XH254Z-2AL` | [C22751795](https://item.szlcsc.com/24478730.html) | `WAFER-XH254Z-4AL` | [C22751797](https://item.szlcsc.com/24478732.html) |

## 双向 TVS D_SOD-323_TVS

封装和模型分别衍生自 KiCad 10 随附的 `Diode_SMD:D_SOD-323` 和 `Diode_SMD.3dshapes/D_SOD-323.step`，沿用 [KiCad 库许可及例外](../../LICENSES/KiCad-Libraries-LICENSE.md)。保留焊盘和模型几何，采用对称丝印、无极性装配图和原版矩形庭院，将模型色带改为本体色。仅用于双向器件，选型时核对具体料号的推荐焊盘。
