# Font Name Inspector

**Windows 免安装字体信息扫描工具**，用于读取字体文件的内部名称、字重和 Unicode 字符覆盖情况，适合整理 mpv 字幕字体目录。

## 下载

- **[FontNameInspector-Portable.zip](https://github.com/WuLinLee/just/releases/download/windows-portable-latest/FontNameInspector-Portable.zip)**：推荐下载。解压后双击 `FontNameInspector.exe`。
- [直接下载 FontNameInspector.exe](https://github.com/WuLinLee/just/releases/download/windows-portable-latest/FontNameInspector.exe)
- [查看所有 Releases](https://github.com/WuLinLee/just/releases)
- [查看 GitHub Actions 构建记录](https://github.com/WuLinLee/just/actions/workflows/build-font-inspector.yml)

本机无需安装 Python、pip 或 FontTools。程序只读取字体文件，不会安装、修改或删除字体。

## 功能

- 支持 `TTF`、`OTF`、`TTC`、`OTC`。
- 按字体内部的 Family、Subfamily、Full Name、PostScript Name、Typographic 和 WWS 名称识别字体，不依赖文件名猜测。
- 逐个读取 TTC/OTC 集合内的 face，并记录 face index。
- 读取 OS/2 字重、宽度、Bold/Italic 标记及可变字体轴。
- 统计 Unicode cmap 字符覆盖，包括拉丁字母、平假名、片假名、中日韩统一表意文字、韩文和注音符号。
- 对部分非标准 cmap 子表进行容错解析，并在结果中区分正常、恢复、无法解析和没有 Unicode cmap 的情况。
- 同时导出适合表格查看的 CSV 和便于程序处理的 JSON。

## 使用方法

1. 从上方下载 `FontNameInspector-Portable.zip` 并解压。
2. 双击 `FontNameInspector.exe`。
3. 点击“浏览…”选择字体目录，例如 `E:\mpv-lazy\font for mpv`。
4. 点击“开始扫描”。也可以把字体文件夹直接拖到 EXE 图标上启动。

## 扫描结果

结果默认保存在 Windows 桌面上的：

`FontNameInspector_扫描结果`

每次扫描会生成带时间戳的文件：

- `font_inventory_时间戳.csv)：可用 Excel 等表格软件打开。
- `font_inventory_时间戳.json)：完整结构化扫描数据。
- `font_scan_errors_时间戳.txt)：存在 cmap 恢复诊断或读取问题时生成。

### cmap 状态说明

| 状态 | 含义 |
|---|---|
| `ok` | Unicode cmap 正常解析 |
| `recovered` | 跳过或修复非标准子表后，成功恢复字符映射；不等于字体文件无法读取 |
| `parse_error` | 仍无法解析可用的 Unicode cmap |
| `no_unicode_cmap` | 没有发现 Unicode cmap 子表；字体内部名称仍可能正常读取 |

TXT 中的诊断条数不应直接理解为损坏字体数量。应结合 JSON 中的 `cmap_status` 和 `table_errors` 判断。

## 构建与测试

项目使用 GitHub Actions 在 Windows runner 上构建单文件 EXE 和便携 ZIP。构建依赖版本固定在 [`tools/requirements-build.txt`](tools/requirements-build.txt)，扫描器源码、使用说明和测试位于 [`tools/`](tools/)。

## 使用边界

扫描器读取字体元数据和 cmap 映射，不会模拟 Windows DirectWrite 或 mpv/libass 的完整字体匹配与回退行为。元数据匹配或字符覆盖统计不能代替实际播放验证；对关键字幕字体，仍建议使用真实 ASS 在目标 mpv 环境中检查显示效果。
