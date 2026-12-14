# Word 发票整理助手

一款适用于 Windows 版 Microsoft Word 的中文插件。可在本机导入图片和多页 PDF，把发票按 A4 纵向排列，默认每页上下各一张。排版结果可以保存为 DOCX、导出 PDF 或直接打印。

## 下载安装

当前版本为 **1.0.2**。打开发布页，在 **Assets** 中选择 `WordInvoiceAssistantSetup.exe` 下载并双击。也可以下载 `WordInvoiceAssistant.zip`，全部解压后运行 `Install.cmd`。发布页提供两个文件的 SHA-256 校验值。 [最新版本下载](https://github.com/LuoJilin0117/word-invoice-assistant-release/releases/latest)

需要 Windows 10 或 11、桌面版 Word 2016 或更新版本、.NET Framework 4.8 或更新的 4.x 版本，以及 Microsoft Visual Studio 2010 Tools for Office Runtime。本版已在 **64 位 Microsoft 365 Word** 验证，Word 2016 和 32 位 Word 仍待实机验证。 [Microsoft VSTO 运行时安装说明](https://learn.microsoft.com/zh-cn/visualstudio/vsto/how-to-install-the-visual-studio-tools-for-office-runtime-redistributable)

## 基本用法

1. 安装后重新启动 Word，打开现有文档或创建空白文档，选择顶部的「发票整理」。
2. 点击「导入与排序」，添加图片或 PDF，并调整顺序。
3. 点击「一键排版」或先预览，再选择「生成到当前文档」。再次排版会更新原来的发票组。重新打开保存过的 DOCX 后，也能重排其中嵌入的发票。
4. 按需保存 DOCX、导出 PDF 或打开打印预览。

卸载时，从解压后的 ZIP 文件夹运行 `Uninstall.cmd`，或在终端运行 `WordInvoiceAssistantSetup.exe /uninstall`。

本程序可免费下载并安装使用。公开发行内容包含安装包、使用说明和版本记录。 [更新日志](CHANGELOG.md) · [第三方组件说明](THIRD-PARTY-NOTICES.md)
