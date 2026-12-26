# PDF Seal Master

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB.svg)](https://www.python.org/)
[![Desktop](https://img.shields.io/badge/Desktop-PySide6-41CD52.svg)](https://doc.qt.io/qtforpython-6/)
[![iOS](https://img.shields.io/badge/iOS-SwiftUI-FA7343.svg)](https://developer.apple.com/xcode/swiftui/)

PDF Seal Master 是一个本地运行的 PDF / 图片盖章与签名处理工具。项目包含桌面端原型和 iOS 端工程骨架，重点面向常见办公场景中的文档导入、印章/签名素材管理、可视化排版和导出处理。

> 请只在你有权处理的文档和素材上使用本项目。印章、签名和合同类文件通常具有法律和隐私风险，使用前请确认授权和合规边界。

## 功能概览

- 导入 PDF、PNG、JPG、BMP、TIFF 等常见文件格式。
- 在画布中预览页面并拖拽放置印章或签名素材。
- 支持印章/签名素材的本地分类管理。
- 支持缩放、旋转、移动等基础编辑操作。
- 支持撤销/重做和多页文档浏览。
- 支持骑缝章相关排版与导出渲染。
- 支持去色、二值化、纸面噪声、印迹磨损等扫描风格处理。
- 支持导出 PDF 或图片结果。

## 技术栈

桌面端：

- Python 3
- PySide6
- PyMuPDF
- Pillow
- OpenCV
- NumPy

iOS 端：

- Swift
- SwiftUI
- XcodeGen 工程配置
- StoreKit 2 基础接入

## 快速开始

### 1. 克隆项目

```bash
git clone https://github.com/johnseal918/PDF--.git
cd PDF--
```

### 2. 创建虚拟环境

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

### 3. 安装依赖

```bash
pip install -r requirements.txt
```

### 4. 启动桌面端

```bash
python main.py
```

## 目录结构

```text
.
├── main.py                 # 桌面端入口
├── requirements.txt        # Python 依赖
├── src/
│   ├── core/               # PDF、图像、渲染、素材、模板等核心逻辑
│   ├── ui/                 # PySide6 界面组件
│   └── utils/              # 图像格式转换和配置读写工具
├── iOS/
│   ├── app/                # iOS 工程代码与 XcodeGen 配置
│   └── resources/          # iOS 资源占位目录
└── codemagic.yaml          # 云端构建配置
```

## 桌面端模块说明

- `src/core/pdf_engine.py`：PDF / 图片加载、页面渲染、A4 归一化和导出封装。
- `src/core/render_engine.py`：印章合成、骑缝章切分、扫描风格渲染和图像混合。
- `src/core/cv_processor.py`：去色、二值化和纸面噪声处理。
- `src/core/assets_manager.py`：印章与签名素材的本地管理。
- `src/ui/main_window.py`：主窗口、菜单、拖拽导入和导出流程。
- `src/ui/canvas_view.py`：文档预览画布和盖章交互。
- `src/ui/stamp_item.py`：可移动、缩放、旋转的印章图元。

## iOS 工程状态

`iOS/app/` 中包含 PDFSealMaster 的 SwiftUI 工程骨架，已覆盖应用入口、路由、核心模型、文档服务、印章服务、编辑页、首页、设置页、付费页和部分单元测试。

iOS 端仍处于持续开发阶段，部分原生能力需要在 macOS / Xcode 环境中继续验证和完善。

## 仓库说明

为了避免上传私人素材和内部记录，仓库不会包含：

- 个人印章或签名图片。
- 本地素材配置和模板配置。
- 开发过程日志、内部计划和治理文档。
- 本地构建产物、虚拟环境和签名材料。

如果你需要测试印章或签名功能，请自行准备具备使用授权的 PNG 素材。

## 贡献

欢迎提交 bug report、feature request、测试补充和文档改进。请先阅读 [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md)，并确保不要上传私人文档、真实印章、真实签名、日志或本地配置。

公开路线图见 [docs/ROADMAP.md](docs/ROADMAP.md)。

## 许可证

本项目使用 [MIT License](LICENSE)。


## 首次配置、安全验收与退出

首次使用在项目根目录创建虚拟环境并安装 `requirements.txt` 后启动 `python main.py`。先用自制空白 PDF 或无敏感内容的测试图片验证导入、页面预览、拖放一个自有测试图形、导出到新文件并重新打开；预览与导出位置／方向一致且输出可正常打开，才算这条基本链路通过。项目不提供真实印章或签名；不得用他人印章、签名、合同或真实业务 PDF 做首次验收，也不要把测试图形描述为真实用印结果。

退出时先在应用内关闭当前文档并正常退出窗口；遇到导出失败或预览与导出不一致，保留错误信息和测试文件，停止继续处理，不覆盖原 PDF。需要迁移时先退出应用，再把本人有权保存的输入、导出结果及所需本地设置复制到项目目录之外的受控备份位置；不要把私有文档、印章图片、签名、设置或签名凭据加入仓库。

### 导出失败或盖章位置不一致

每次先把结果导出到一个新的、空闲的目标文件名，不把源 PDF 或上一次可用导出选作覆盖目标。若出现“导出错误”、取消或写入中断，记录界面中的实际错误和最后完成页，保留源文件、当前排版和任何部分输出；不要把文件存在或状态栏提示当成完整成功。关闭部分输出前先确认它是本次新建的候选，不删除源件或覆盖旧成品。

位置核对要逐页对照应用预览与新导出的 PDF：页数、页面方向/尺寸、印章或签名的页码、相对位置、大小与旋转应一致；只看第一页或导出完成提示不足以通过。遇任一页偏移、缺章、重复或方向变化，停止交付该候选并保留两边证据。先确认源文档页面方向和排版状态，必要时在应用中修正后另存一个新候选，再重新导出并逐页回读；不要在原文件上反复写入，也不要用旧输出掩盖本轮失败。无可核的源件、页面状态或重新打开结果时，标记未验证，不宣称恢复成功。
