---
category: general
date: 2026-11-28
description: 学习如何在 C# 中添加 ActiveX 控件——插入 ActiveX 控件、添加命令按钮，并将文档保存为 DOCX。交互式 Word 文件的逐步指南。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: zh
lastmod: 2026-11-28
og_description: 如何在 C# 中添加 ActiveX 控件——插入 ActiveX 控件、添加命令按钮，并将文档保存为 DOCX。请遵循本完整指南，创建交互式
  Word 文件。
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: 如何使用 C# 向 Word 文档添加 ActiveX 控件
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  headline: How to add ActiveX controls to a Word document with C#
  type: TechArticle
- description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  name: How to add ActiveX controls to a Word document with C#
  steps:
  - name: Why use Forms2OleControl?
    text: '* **Compatibility** – ActiveX controls are fully supported by Microsoft
      Word on Windows. * **Interactivity** – Users can click the button to run a macro,
      launch a URL, or execute a COM object. * **Portability** – The control is stored
      inside the `.docx` package, so the file remains a single, self‑co'
  - name: Expected output
    text: 'Running the program prints:'
  - name: Next steps
    text: '* Explore **add interactive button** events by linking a VBA macro. * Replace
      the command button with other ActiveX types such as **insert activex control**
      → `Forms2OleControlType.CheckBox`. * Combine ActiveX controls with **Aspose.Words**
      content controls for richer user experiences. * Review the '
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Document automation
title: 如何使用 C# 向 Word 文档添加 ActiveX 控件
url: /zh/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 C# 向 Word 文档添加 ActiveX 控件

如果您需要 **how to add activex** 到 Microsoft Word 文件，本指南将向您展示具体步骤。您将看到如何插入 ActiveX 控件、添加命令按钮，最后在不离开 IDE 的情况下 **save document as docx**。

在 Word 文档中添加交互式按钮是常见需求，尤其是希望用户直接从文件触发宏或外部进程时。下面的章节涵盖您需要的全部内容——包括前置条件、完整代码清单以及处理边缘情况的技巧。

## 前置条件

在开始之前，请确保您拥有：

* .NET 6.0 或更高（示例适用于 .NET Core 和 .NET Framework）
* **Aspose.Words for .NET** 的许可证（免费试用可用于评估）
* Visual Studio 2022 或任何兼容 C# 的编辑器
* 对 C# 和 Word 对象模型有基本了解

> **Pro tip:** 使用 `dotnet add package Aspose.Words` 安装 Aspose.Words NuGet 包，以避免手动处理 DLL。

## 第 1 步：设置项目并导入命名空间

创建一个新的控制台应用程序并添加所需的 `using` 指令。此步骤为处理 Word 文档做好环境准备。

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

`Aspose.Words` 命名空间提供了 `Document`、`DocumentBuilder` 和 `Forms2OleControl` 类，我们将使用它们来 **insert activex control**。

## 第 2 步：创建空的 Word 文档

教程中的第一行可执行代码创建了一个新的空文档对象。该对象在内存中表示整个 `.docx` 文件。

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

创建全新的 `Document` 可确保没有隐藏的格式干扰我们稍后要添加的 ActiveX 控件。

## 第 3 步：初始化 DocumentBuilder

`DocumentBuilder` 是 Aspose.Words 的流式 API，用于插入内容。对其进行初始化后，它会绑定到我们刚创建的文档。

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

拥有 Builder 后，我们可以定位光标、添加段落，最重要的是 **add interactive button** 元素。

## 第 4 步：插入 ActiveX 命令按钮

现在我们实际 **add command button**——在 Word 中显示为可点击按钮的 ActiveX 控件。`InsertForms2OleControl` 方法返回一个 `Forms2OleControl` 对象，可对其进行配置。

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

`Forms2OleControlType.CommandButton` 枚举值指示 Aspose.Words 创建标准的 Windows 命令按钮。如果需要其他控件（例如复选框），请相应替换枚举。

### 为什么使用 Forms2OleControl？

* **兼容性** – ActiveX 控件在 Windows 上的 Microsoft Word 中得到完整支持。
* **交互性** – 用户可以点击按钮运行宏、打开 URL 或执行 COM 对象。
* **可移植性** – 控件存储在 `.docx` 包内部，使文件保持为单个自包含的文档。

## 第 5 步：配置按钮的标题

没有文字的按钮会让人困惑。`SetCaption` 方法定义了最终用户看到的标签。

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

您还可以调整其他属性，如大小、字体或宏名称。演示用的标题 “Click Me” 已足够。

## 第 6 步：将文档保存为 DOCX 文件

最后，我们 **save document as docx**。`Save` 方法将内存中的表示写入磁盘，并将 ActiveX 控件嵌入文件中。

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

文件 `ActiveXExample.docx` 现在包含一个交互式按钮，可在 Microsoft Word（仅限 Windows）中使用。打开该文件时会显示可点击的 **add interactive button**。

> **注意：** 若在 macOS 或 Office Online 上打开生成的文件，ActiveX 控件将显示为禁用状态，因为这些平台不支持 ActiveX。

## 完整、可运行的示例

将所有代码片段组合在一起，下面是一个完整的程序，您可以复制、粘贴并运行：

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ActiveXDemo
{
    class Program
    {
        static void Main()
        {
            // 1. Create a new empty document
            Document document = new Document();

            // 2. Initialise a DocumentBuilder for the document
            DocumentBuilder builder = new DocumentBuilder(document);

            // 3. Insert a CommandButton ActiveX control
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                Forms2OleControlType.CommandButton);

            // 4. Set the button caption
            commandButton.SetCaption("Click Me");

            // 5. Save the document as DOCX
            document.Save("ActiveXExample.docx", SaveFormat.Docx);

            Console.WriteLine("Document created successfully: ActiveXExample.docx");
        }
    }
}
```

### 预期输出

运行程序后会打印：

```
Document created successfully: ActiveXExample.docx
```

在 Windows 上的 Microsoft Word 中打开 `ActiveXExample.docx` 时，您会看到标有 **Click Me** 的按钮。默认情况下点击它不会执行任何操作，因为未关联宏，但控件已完全可用，后续可连接到 VBA 宏。

## 常见变体和边缘情况

| 场景 | 处理方法 |
|----------|------------------|
| **向按钮添加宏** | 插入控件后，使用 Word 对象模型（`Microsoft.Office.Interop.Word`）通过 `commandButton.MacroName = "MyMacro"` 赋予宏名称（需要 COM 互操作）。 |
| **更改按钮大小** | 调用 `commandButton.SetSize(width, height)`，其中 width 和 height 以点为单位。 |
| **插入其他 ActiveX 类型** | 将 `Forms2OleControlType.CommandButton` 替换为 `Forms2OleControlType.CheckBox`、`ComboBox` 等。 |
| **面向非 Windows 平台** | ActiveX 仅限 Windows；考虑使用内容控件（`InsertContentControl`）实现跨平台交互。 |
| **在同一文档中使用多个按钮** | 对每个按钮重复步骤 3‑5，并根据需要移动 Builder 的光标（`builder.Writeln();`）。 |

## 实现稳健的实现的专业提示

* **释放对象** – 如果在更大的应用程序中使用，请将 `Document` 和 `DocumentBuilder` 包装在 `using` 语句中，以及时释放非托管资源。
* **版本兼容性** – Aspose.Words 24.10+ 完全支持 ActiveX 插入。旧版本可能需要不同的 API 调用。
* **测试** – 始终在目标 Word 版本上测试生成的 DOCX，因为安全设置默认可能会阻止 ActiveX 控件。
* **安全性** – 如果将文档外部分发，请对宏（如果有）进行签名，并告知用户文件包含 ActiveX 组件。

## 结论

您现在已经掌握了使用 C# **how to add activex** 控件向 Word 文档添加的方法。教程涵盖了创建文档、**insert activex control**、**add command button**、自定义按钮标题以及 **save document as docx**。有了完整的可运行代码，您可以开始为内部工具、报告或数据录入表单构建交互式 Word 文件。

### 接下来的步骤

* 通过链接 VBA 宏来探索 **add interactive button** 事件。
* 将命令按钮替换为其他 ActiveX 类型，例如 **insert activex control** → `Forms2OleControlType.CheckBox`。
* 将 ActiveX 控件与 **Aspose.Words** 内容控件结合，以获得更丰富的用户体验。
* 查阅 Aspose.Words 文档中的 [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) 以进行更深入的自定义。

随意尝试代码，依据自己的工作流进行改造，并在评论中分享您的成果！

## 您接下来应该学习什么？

以下教程涵盖与本指南技术紧密相关的主题，每个资源都提供完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能并在项目中探索替代实现方式。

- [如何在 Word 中使用 C# 添加 ActiveX 控件](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [如何在 Word 文档中以编程方式添加命令按钮](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [以编程方式创建 Word 文档并添加 ActiveX 按钮](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}