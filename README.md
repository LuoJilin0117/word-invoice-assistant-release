# Word 发票整理助手

一款适用于 Windows 桌面版 Microsoft Word 的中文插件。将发票图片和多页 PDF 批量排成 A4，可保存 DOCX、导出 PDF 或打印。报销汇总可在本机识别发票金额，核对后生成可编辑的 Word 报销单。

## 下载安装

当前版本为 **1.5.0**。下载并运行单文件 EXE，或下载 ZIP 后全部解压，再运行 `Install.cmd`。安装后请重启 Word。发布页提供两个安装文件的 SHA-256 校验值。 [下载 EXE](https://github.com/LuoJilin0117/word-invoice-assistant-release/releases/latest/download/WordInvoiceAssistantSetup.exe) · [下载 ZIP](https://github.com/LuoJilin0117/word-invoice-assistant-release/releases/latest/download/WordInvoiceAssistant.zip) · [发布页](https://github.com/LuoJilin0117/word-invoice-assistant-release/releases/latest)

需要 Windows 10 或 11、桌面版 Word 2016 或更新版本、.NET Framework 4.8 或更新的 4.x 版本，以及 Microsoft Visual Studio 2010 Tools for Office Runtime。本版已在 **64 位 Microsoft 365 Word** 验证，Word 2016 和 32 位 Word 仍待实机验证。 [Microsoft VSTO 运行时安装说明](https://learn.microsoft.com/zh-cn/visualstudio/vsto/how-to-install-the-visual-studio-tools-for-office-runtime-redistributable)

## 基本用法

1. 安装后重新启动 Word，打开现有文档或创建空白文档，选择顶部的「发票整理」。
2. 点击「导入与排序」，添加图片或 PDF，并调整顺序。
3. 在「排版设置」中选每页 1、2、4、6、8 或 10 张。1、2 张用单列，其余用双列，按从左到右、从上到下排列。
4. 在「排版预览」中缩放、滚动或适合窗口，再点击「生成到当前文档」。再次排版会更新原来的发票组。重新打开保存过的 DOCX 后，也能重排其中嵌入的发票。
5. 按需保存 DOCX、导出 PDF 或打开打印预览。
6. 如需报销汇总，点击「报销汇总」并核对识别金额。可以点击文件名定位到 Word 中的发票，核对后生成带单据张数、金额分格及人民币大写的报销单。自动识别使用 Windows 中文 OCR，金额也可手动填写。

卸载时，从解压后的 ZIP 文件夹运行 `Uninstall.cmd`，或在终端运行 `WordInvoiceAssistantSetup.exe /uninstall`。

本程序可免费下载并安装使用。公开发行内容包含安装包、使用说明和版本记录。 [更新日志](CHANGELOG.md) · [第三方组件说明](THIRD-PARTY-NOTICES.md)
