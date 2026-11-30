# FontNameInspector

**Windows 免安装字体信息扫描工具**

用于扫描字体文件并读取字体内部名称、字重及 Unicode 字符覆盖情况，适合整理 Windows 字体目录和 mpv 字幕字体库。

## 下载

**推荐下载：免安装压缩包**

[下载 FontNameInspector-Portable.zip](https://github.com/WuLinLee/just/releases/download/windows-portable-latest/FontNameInspector-Portable.zip)

下载后解压，双击 `FontNameInspector.exe` 即可运行。

**单文件版本**

[直接下载 FontNameInspector.exe](https://github.com/WuLinLee/just/releases/download/windows-portable-latest/FontNameInspector.exe)

## 使用方法

1. 下载 ZIP 压缩包并解压。
2. 双击运行 `FontNameInspector.exe`。
3. 点击“浏览…”选择需要扫描的字体文件夹。
4. 点击“开始扫描”。也可以将字体文件夹直接拖到 EXE 图标上启动。

本机无需安装 Python、pip 或 FontTools；扫描时不需要联网。

## 扫描内容

- 支持 TTF、OTF、TTC、OTC 字体文件，并逐个检查字体集合中的 face。
- 读取 Family、Subfamily、Full Name、PostScript Name 等字体内部名称，不只依赖文件名。
- 读取字重、宽度、Bold / Italic 标记及可变字体轴。
- 统计 Unicode 字符覆盖情况，包括拉丁字母、日文假名、中日韩统一表意文字、韩文和注音符号。
- 导出 CSV 和 JSON；出现解析诊断或读取问题时生成 TXT 日志。

## 扫描结果

默认保存在 Windows 桌面的：

`FontNameInspector_扫描结果`

CSV 可用 Excel 等表格软件打开；JSON 保存完整结构化数据；TXT 用于查看 cmap 恢复诊断或读取问题。日志中的恢复警告不等于字体文件损坏，应结合具体状态判断。

## 源码与构建来源

源码和构建配置保留在本仓库：

- [扫描器源码](tools/font_name_inspector.py)
- [Windows 构建工作流](.github/workflows/build-font-inspector.yml)
- [构建依赖及固定版本](tools/requirements-build.txt)
- [cmap 恢复测试](tools/tests/test_cmap_recovery.py)
- [免安装版使用说明](tools/README_免安装使用.md)

当前云端构建由 GitHub Actions 的 Windows runner 执行，使用 Python 3.14；构建依赖固定为 FontTools 4.68.0 和 PyInstaller 6.22.3。构建成功后会发布 ZIP 与 EXE 到上方的固定 Release 下载地址。


### 开源项目、依赖与实现参考

#### 直接使用的开源项目

- **[FontTools](https://github.com/fonttools/fonttools) 4.68.0**（MIT License）：核心字体解析依赖。程序通过 `TTFont`、`TTCollection` 读取 TTF / OTF / TTC / OTC 文件及其字体表，包括 `name`、`OS/2`、`head`、`fvar` 等。版本固定在 [tools/requirements-build.txt](tools/requirements-build.txt)。[对应版本许可证](https://github.com/fonttools/fonttools/blob/4.68.0/LICENSE)
- **[PyInstaller](https://github.com/pyinstaller/pyinstaller) 6.22.3**：仅用于构建阶段，将 Python 程序及运行依赖打包为 Windows 单文件 EXE；不是扫描逻辑的实现依赖。版本固定在 [tools/requirements-build.txt](tools/requirements-build.txt)。其许可证及 Bootloader Exception 见[对应版本的 COPYING.txt](https://github.com/pyinstaller/pyinstaller/blob/v6.22.3/COPYING.txt)。

#### 标准库与构建平台

- **Python 3.14 标准库**：界面使用 Tkinter / ttk，文件遍历、线程、CSV、JSON 等功能使用 Python 标准库；不额外依赖第三方 GUI 框架。
- **GitHub Actions**：只负责在 Windows runner 上运行测试、构建 EXE / ZIP 和更新 Release，不是程序运行时依赖。

#### 字体格式技术规范

- **[Microsoft OpenType 'cmap' 表规范](https://learn.microsoft.com/en-us/typography/opentype/spec/cmap)**：作为字符到字形映射表结构的技术依据。扫描器自行读取并容错解析部分 Unicode cmap 子表（包括格式 4、12、13 等），将成功恢复的字符覆盖与解析诊断分别记录。

#### 源码来源说明

扫描器的界面、目录扫描、字体元数据整理、CSV / JSON 报告，以及针对非标准 cmap 数据的容错处理，均由本仓库的 `tools/font_name_inspector.py` 维护。根据本仓库可查的初始提交与后续修改记录，没有发现它整合或复制了另一个独立字体扫描器项目的源码；因此这里列出实际使用的开源依赖和技术规范，不虚构额外的“参考项目”。


- **Python**：程序使用 Python 3 和标准库（包括 Tkinter）实现界面、目录遍历及 CSV/JSON 导出，运行时不需要单独安装 Python（已打包进 EXE）。[Python 官方网站](https://www.python.org/)
- **FontTools 4.68.0**：负责读取 TTF/OTF/TTC/OTC 的 OpenType 字体表及字体元数据；依赖版本固定在 [tools/requirements-build.txt](tools/requirements-build.txt)。[FontTools 官方源码仓库](https://github.com/fonttools/fonttools)
- **PyInstaller 6.22.3**：将扫描器与运行依赖打包为 Windows 单文件 EXE；依赖版本同样固定在 requirements 文件中。[PyInstaller 官方源码仓库](https://github.com/pyinstaller/pyinstaller)
- **GitHub Actions**：按 [构建工作流](.github/workflows/build-font-inspector.yml) 在 Windows runner 上运行测试、构建 EXE/ZIP，并更新固定 Release。

扫描器自身的可维护源码在本仓库的 `tools/font_name_inspector.py`；第三方依赖通过固定版本安装，不把 FontTools 或 PyInstaller 的源码复制进本仓库。

## 注意事项

- 程序只读取字体文件，不会安装、修改或删除字体。
- 扫描结果反映字体元数据和字符映射，不等同于 Windows 或 mpv/libass 的完整字体匹配结果。关键字幕字体仍建议使用真实 ASS 在目标播放器中验证。
