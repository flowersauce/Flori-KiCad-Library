# 官方封装与补充模型导入说明

2026-11-04 导入了 4 个必要的封装定义和 5 份内容不同的补充模型，未修改 KiCad 官方安装目录。
导入封装所需的资源由本库携带，新设备无需再向官方模型目录手工复制这些文件。

## 使用哪些封装

导入封装均位于 `PCM_Flori_Package`，保留原封装名称：

| 封装 | 原库 | `Flori_Package.3dshapes` 中的模型 |
| --- | --- | --- |
| `QFN-20-1EP_3x3mm_P0.4mm_EP1.65x1.65mm_ThermalVias` | `Package_DFN_QFN` | 同主文件名，扩展名为 `.step` |
| `WSON-8-1EP_6x5mm_P1.27mm_EP3.4x4mm` | `Package_SON` | 同主文件名，扩展名为 `.step` |
| `WSON-8-1EP_8x6mm_P1.27mm_EP3.4x4.3mm` | `Package_SON` | 同主文件名，扩展名为 `.step` |
| QFN-48-1EP_7x7mm_P0.5mm_EP5.6x5.6mm | Package_DFN_QFN | 同名 STEP 自建模型 |
| VQFN-24-1EP_4x4mm_P0.5mm_EP2.45x2.45mm | Package_DFN_QFN | 同名 STEP 自建模型 |
| HVSON-8-1EP_3x3mm_P0.65mm_EP1.6x2.4mm | Package_SON | 同名 STEP 自建模型 |
| ESP32-P4 | PCM_Espressif | 复用 VQFN-104 模型 |
| `SOT-723` | `Package_TO_SOT_SMD_AKL`（2026-11-15更正） | 同主文件名，扩展名为 `.step` |

例如，选择 `PCM_Flori_Package:WSON-8-1EP_6x5mm_P1.27mm_EP3.4x4mm`，其模型引用为：

```text
${FLORI_KICAD_DIR}/3dmodels/Flori_Package.3dshapes/WSON-8-1EP_6x5mm_P1.27mm_EP3.4x4mm.step
```

`TMI7003C` 默认引用导入的 QFN-20 ThermalVias 封装。
其他已有工程若仍使用官方库 ID，需要显式选择对应的 `PCM_Flori_Package` 封装，才能使用随库模型。
导入本地定义不会重定向原来的官方库 ID。

STM32G071CBU6、DRV8300DRGE、TJA1044GTK-3 默认分别使用 QFN-48、VQFN-24、HVSON-8 副本。
三款 STEP 由 Open CASCADE 7.7.2 定制生成，按封装节距与裸露焊盘布置，底面 Z=0。塑封高度分别取 0.55、0.90、0.85 mm，参考 ST DS12232 第 129 页、TI RGE0024B 和 [NXP SOT782-1](https://www.nxp.com/docs/en/package-information/SOT782-1.pdf)。引脚细节、圆角与方向点为装配预览近似，不代表最大尺寸。

## 已有封装与模型变体

- 本库原已有普通 QFN-20 及其独立模型，两者继续保留，没有重复复制普通版本的封装。
- 导入的 ThermalVias 封装使用单独命名的模型文件，两个模型变体互不覆盖。
- 原官方目录中的两个 VQFN-104 路径内容相同，现仅保留一份
  `VQFN-104-1EP_10x10mm_P0.35mm_EP7.5x7.5mm.step`，存放于 `Flori_Package.3dshapes`。
  现由 ESP32-P4 封装复用，使用乐鑫符号时需手动选择 Flori 的封装。
- 导入封装仅修改模型 URI，焊盘、图形、模型可见性、缩放、旋转和偏移均保留安装目录中的源状态。
  安装目录中的 QFN-20 ThermalVias 本身就与上游 10.0.7 标签存在丝印和 1 脚标记差异，
  这些已有差异也一并保留。

下载模型的原始 STEP 字节保持不变。
6×5 mm WSON 模型的 STEP 文件头仍写着旧的 8×6 mm 文件名，读取到的坐标范围约为 6×5 mm。
使用导入模型前，应在 KiCad 3D 查看器中确认外形尺寸和方向。本轮未运行自动构建、测试或打包命令。

## 来源与维护记录

- [导入记录](audits/imported-stock-assets-2026-11-04.json)：源文件和目标文件映射、SHA-256、
  模型共用关系、符号引用变更及来源信息。
- [原始检查快照](audits/stock-model-candidates-2026-11-04.json)：导入前，相比官方标签多出的 6 个模型路径。
- [Flori 迁移记录](audits/flori-migration-2026-11-04.json)：当前路径和 ID；更早的导入记录保留重新分类前的名称。
- [上游授权说明](../LICENSES/README.md)：保留的 KiCad 署名和许可证。
- [开发维护流程](development-workflow.md)：源码配置与日常更新。

最初的检查依据文件名比较，不能发现所有“以官方同名文件覆盖原模型”的情况。
以后发现此类资源时，可逐项收录模型，并仅复制需要修改资源引用的必要封装。

## 2026-11-15：SOT-723来源修正

原导入的SOT-723为官方几何，未保留目标工程原有的AKL版本；现改为从已安装的
`Package_TO_SOT_SMD_AKL:SOT-723`导入，保持现有`PCM_Flori_Package:SOT-723` ID。
焊盘1/2为0.45×0.40mm，焊盘3为0.45×0.50mm，与目标PCB中多数DTC114EM一致；本次读取时10颗与AKL一致，Q19的3脚仍为0.45×0.40mm。
转换为KiCad 10格式并删除上游一条零长度Courtyard线段；其余几何保留AKL版本。
继续引用本库原有`SOT-723.step`，模型字节和变换不变。上述“仅修改模型URI”的历史描述不适用于本次修正。

来源及文件哈希见[修正记录](audits/sot-723-akl-repair-2026-11-15.json)，
授权见[AKL来源说明](../LICENSES/Alternate-KiCad-Library-NOTICE.md)。
本次只改库源码，未安装PCM、未同步其他工程。
