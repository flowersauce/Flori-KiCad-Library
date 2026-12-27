# Flori 包内资源的授权与来源

本包包含采用不同许可证的资源，不将第三方资源统一改为 MIT 授权。

- ESP32-P4 封装取自 [Espressif KiCad 库](https://github.com/espressif/kicad-libraries)，授权见 licenses/Espressif-KiCad-LICENSE.md。QFN-48、VQFN-24、HVSON-8 封装取自 KiCad 官方库，三款配套模型由 Flori 自建。
- `licenses/LICENSE`：仓库原有的 MIT 授权原文。
- `licenses/KiCad-Libraries-LICENSE.md`：KiCad 元件库授权原文及其例外条款。
- `provenance/imported-stock-assets.json`：导入封装与模型的来源、原库 ID、SHA-256 和文件头授权记录。
- `provenance/flori-migration.json`：当前库 ID 和路径与历史记录的对应关系。

以上路径均相对于本包的 `resources/<包标识>/` 安装目录。
未经后续处理的导入 STEP 文件保留原始字节和文件头声明。原始下载来源未记录的资源，仍按来源记录中的状态保留，
包元数据中的混合授权说明不代表为这些资源新增或变更授权。

导入封装仅调整资源引用，原有几何和模型变换参数保持。

SOT-723封装自2026-11-15改为AKL几何，并删除一条零长度外框线段。
来源与改动见`provenance/sot-723-akl-repair.json`，AKL署名及授权见`licenses/Alternate-KiCad-Library-NOTICE.md`。
该封装保留AKL的CC-BY-SA 4.0及电子设计例外，不适用仓库MIT授权。

2026-11-15，XUNPU TYPEC-304A-ACP16L的STEP模型移除外壳顶面文字/Logo实体，
保留连接器结构实体及原始文件头来源元数据；这份模型不再与原始导入字节相同。
修改与验证记录见`provenance/typec-logo-removal.json`，不改变原资源的授权状态。

[HANBO WAFER-XH254Z 立式直插封装](https://github.com/flowersauce/Flori-KiCad-Library/blob/main/docs/audits/README.md#hanbo-wafer-xh254z-立式直插)基于 KiCad 库的 JST XH 封装修改，沿用 KiCad 元件库授权和例外条款。
[XUNPU XH2.54 贴片](https://github.com/flowersauce/Flori-KiCad-Library/blob/main/docs/audits/README.md#xunpu-xh254-贴片封装)和 HANBO WAFER-XH254Z 的第三方 STEP 保留嘉立创 EDA PCB 导出来源，不适用仓库 MIT 授权。
