---
category: general
date: 2026-11-28
description: 学习如何使用 C# 在 Word 文档中插入 ActiveX 命令按钮。添加命令按钮、设置按钮标题，并使用 Aspose.Words 生成交互式按钮。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: zh
lastmod: 2026-11-28
og_description: 如何使用 C# 在 Word 文档中插入 ActiveX 命令按钮。请按照分步指南添加按钮、设置标题并生成交互式按钮。
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: 如何在 Word 文档中插入 ActiveX 按钮（C#）——完整指南
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  headline: How to insert ActiveX button in a Word document (C#)
  type: TechArticle
- description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  name: How to insert ActiveX button in a Word document (C#)
  steps:
  - name: 'Create a new console project:'
    text: 'Create a new console project:'
  - name: 'Add the Aspose.Words package:'
    text: 'Add the Aspose.Words package:'
  - name: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
    text: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
  - name: Open the saved file in Microsoft Word.
    text: Open the saved file in Microsoft Word.
  - name: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
    text: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
  - name: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
    text: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Word automation
title: 如何在 Word 文档中插入 ActiveX 按钮 (C#)
url: /zh/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Word 文档中插入 ActiveX 按钮 (C#)

如果您需要了解 **如何插入 ActiveX** 控件到 Word 文件中，本指南将展示使用 Aspose.Words for .NET 的完整步骤。您将 **添加命令按钮**、**设置按钮标题**，并 **生成可交互的按钮**，该按钮在文档打开时可工作。

在 Word 文档中创建交互式按钮对于表单、模板或任何需要最终用户触发宏或外部操作的场景都很有用。以下章节将带您逐步了解所有细节，从项目设置到测试最终的 *.docx* 文件。

## 前置条件

- 已安装 .NET 6.0 SDK 或更高版本  
- Visual Studio 2022（或任何支持 C# 的 IDE）  
- 有效的 Aspose.Words for .NET 许可证（免费试用可用于评估）  
- 对 C# 和 Word 文档概念有基本了解  

除 **Aspose.Words** 外，无需其他 NuGet 包。

## 第 1 步：在项目中设置 Aspose.Words

1. 创建一个新的控制台项目：  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. 添加 Aspose.Words 包：  

   ```bash
   dotnet add package Aspose.Words
   ```

3. 打开生成的 `Program.cs` 文件；为简化起见，您将在此编写所有代码。

> **专业提示：** 如果您拥有付费许可证，请在 `Main` 开头调用 `License license = new License(); license.SetLicense("Aspose.Words.lic");` 以避免评估水印。

## 第 2 步：创建一个新的空白文档

**如何插入 ActiveX** 的第一步是拥有一个可供操作的 `Document` 对象。

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;          // for RectangleF

// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder provides a convenient API for editing the document
DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` 用于定位光标、插入文本、图像，以及对我们而言重要的 ActiveX 控件。

## 第 3 步：添加命令按钮（“添加命令按钮”步骤）

ActiveX 控件通过 `InsertForms2OleControl` 方法插入。在此我们在页面的特定位置放置一个 **命令按钮**。

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

`OleControlType.CommandButton` 枚举值指示 Aspose.Words 创建一个按钮，该按钮在文档于 Word 中打开时能够触发点击事件。

## 第 4 步：设置按钮标题（“设置按钮标题”步骤）

一个没有标签的按钮会让人困惑。使用 `Caption` 属性来定义用户看到的文本。

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

您还可以调整其他视觉属性，如 `ForeColor`、`BackColor` 或 `Font`。这些属性属于 `Forms2OleControl` 类，行为类似于标准的 WinForms 控件。

## 第 5 步：保存包含按钮的文档

现在按钮已配置好，将文档保存到磁盘。

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

当您在 Microsoft Word 中打开 `CommandButton.docx` 时，会看到一个标有 **Click Me!** 的可点击按钮。如果宏安全设置允许，点击该按钮将触发默认操作（您随后可以将其绑定到 VBA 宏）。

## 第 6 步：生成交互式按钮 – 测试结果

1. 在 Microsoft Word 中打开已保存的文件。  
2. 如果 **Design Mode**（设计模式）关闭，您会看到一个可以点击的普通按钮。  
3. 切换到 **Design Mode**（开发工具 → 设计模式）以编辑其属性或分配宏。

> **为什么有效：** ActiveX 控件作为 OLE 对象存储在 *.docx* 包中。Word 解释 OLE 数据并在运行时渲染该控件，为您提供实时的交互式 UI 元素。

## 学习如何插入 ActiveX 时的常见陷阱

| 症状 | 原因 | 解决办法 |
|---------|-------|-----|
| 按钮在 Word 中未显示 | 矩形坐标超出页面边距 | 使用 `builder.PageSetup` 获取页面尺寸，并确保矩形位于其内部 |
| 标题为空 | `Caption` 属性在保存文档后设置 | 始终在调用 `doc.Save` **之前** 设置 `Caption` |
| 打开时出现安全警告 | Word 宏/ActiveX 安全设置 | 指示用户为文档所在位置启用 ActiveX 控件，或对文档进行数字签名 |
| 控件显示失真 | 宽高比例不正确 | 调整 `RectangleF` 值以保持适当的宽高比（例如 120 × 30 点） |

## 完整源代码 – 在单个文件中创建 Word 文档按钮

下面是完整的可运行程序，演示 **如何插入 ActiveX**、**添加命令按钮**、**设置按钮标题**，以及 **生成交互式按钮**。将其保存为 `Program.cs` 并运行 `dotnet run`。

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;   // Provides RectangleF

namespace WordActiveXDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // ---------------------------------------------------------
            // Step 1: Initialize the document and builder
            // ---------------------------------------------------------
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // Step 2: Define where the button will be placed
            // ---------------------------------------------------------
            RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

            // ---------------------------------------------------------
            // Step 3: Insert the ActiveX CommandButton control
            // ---------------------------------------------------------
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                OleControlType.CommandButton,
                buttonRect);

            // ---------------------------------------------------------
            // Step 4: Set the button's visible properties
            // ---------------------------------------------------------
            commandButton.Caption = "Click Me!";
            commandButton.Name = "myCmdBtn";

            // ---------------------------------------------------------
            // Step 5: Save the document to disk
            // ---------------------------------------------------------
            string outputPath = @"C:\Temp\CommandButton.docx";
            doc.Save(outputPath);

            System.Console.WriteLine($"Document saved to {outputPath}");
        }
    }
}
```

**预期输出：** 程序运行后，控制台会打印文件路径，打开生成的 `CommandButton.docx` 时，会看到一个标有 **Click Me!** 的按钮，位于页面左边和顶部各 100 pt 处。

## 扩展解决方案 – 后续步骤

现在您已经了解 **如何插入 ActiveX** 并拥有一个可运行的 **创建 Word 文档按钮** 示例，您可以进一步探索：

- **为按钮分配 VBA 宏**（通过 Word 的宏编辑器设置 `commandButton.OnClick = "MyMacro"`）  
- **添加其他 ActiveX 控件**，如 `CheckBox`、`ComboBox` 或 `TextBox`（更改 `OleControlType` 枚举）  
- **样式化按钮**  

## 接下来应该学习什么？

以下教程涵盖与本指南技术密切相关的主题。每个资源都包含完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能并在自己的项目中探索替代实现方法。

- [如何在 Word 文档中使用 Aspose.Words 添加 ActiveX 按钮](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [使用 ActiveX 按钮创建 Word 文档 – C# 指南](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}