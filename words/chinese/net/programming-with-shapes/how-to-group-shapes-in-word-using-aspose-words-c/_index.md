---
category: general
date: 2026-12-01
description: 学习如何使用 Aspose.Words C# 在 Word 中对形状进行分组。本分步指南涵盖形状创建、分组以及文档保存。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: zh
lastmod: 2026-12-01
og_description: 如何使用 Aspose.Words C# 在 Word 中对形状进行分组。请按照本教程以编程方式创建矩形、圆形并对它们进行分组。
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: 使用 Aspose.Words 在 Word 中对形状进行分组 – 完整 C# 指南
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  headline: How to group shapes in Word using Aspose.Words C#
  type: TechArticle
- description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  name: How to group shapes in Word using Aspose.Words C#
  steps:
  - name: 3.1 Rectangle shape
    text: '```csharp // Create a rectangle with explicit size Shape rectangle = new
      Shape(doc, ShapeType.Rectangle) { Width = 200, // points; 1 point = 1/72 inch
      Height = 100, // Optional: give it a visible border and fill color StrokeColor
      = System.Drawing.Color.Black, FillColor = System.Drawing.Color.LightGr'
  - name: 3.2 Circle (ellipse) shape
    text: '```csharp // Create an ellipse that will look like a perfect circle because
      width == height Shape circle = new Shape(doc, ShapeType.Ellipse) { Width = 100,
      Height = 100, Left = 50, // Horizontal offset relative to the rectangle StrokeColor
      = System.Drawing.Color.DarkBlue, FillColor = System.Drawing.'
  - name: What the group does
    text: '* All child shapes move together when you drag the group in Word. * Resizing
      the group proportionally scales each child. * You can still access individual
      members via `group.GetChildNodes(NodeType.Shape, true)` if you need fine‑grained
      control later.'
  - name: Expected output
    text: 'Running the program prints a confirmation line such as:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: 如何使用 Aspose.Words C# 在 Word 中对形状进行分组
url: /zh/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Word 中使用 Aspose.Words C# 对形状进行分组

如果您需要在报告、传单或自动化文档中**对 Word 中的形状进行分组**，本指南提供了一个可直接运行的解决方案。使用 Aspose.Words C# API，您可以创建任意组合的矩形、椭圆或自定义绘图，然后将它们捆绑成一个单一的组形状，表现为一个整体。

对形状进行分组可以简化定位、缩放以及统一格式设置——这正是手动在 Word UI 中选中多个对象时的预期行为。接下来的章节我们将逐步演示每一步，解释每个调用的意义，并展示完整的可运行代码。

您还将看到 **Aspose.Words shape grouping** 功能如何与 **C# Word shape API** 集成，如何使用 **InsertGroupShape 方法**，以及在嵌套组或不同文档格式等边缘情况时需要注意的要点。

## 前置条件

在开始之前，请确保您具备以下条件：

* 已安装 .NET 6.0（或更高）——Aspose.Words 支持 .NET Standard 2.0+。
* 有效的 Aspose.Words 许可证（或免费评估密钥），以避免水印。
* Visual Studio 2022（或任意 C# IDE），用于构建和运行示例。
* 对 C# 语法和 Word 对象模型有基本了解。

除 `Aspose.Words` 之外，无需额外的 NuGet 包。

## 第一步：创建项目并导入命名空间

创建一个新的控制台项目并添加 Aspose.Words 包：

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

然后打开 `Program.cs`，添加所需的 `using` 指令：

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

这些命名空间公开了 **C# Word shape API**，让您能够构建、定位并分组形状。

## 第二步：创建空白文档并实例化 DocumentBuilder

`Document` 表示 Word 文件，而 `DocumentBuilder` 提供了一个流式接口用于插入内容。

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*为什么重要*：构建器会跟踪插入点，因此您添加的任何形状都会出现在光标当前所在的位置。

## 第三步：定义各个单独的形状

### 3.1 矩形形状

```csharp
// Create a rectangle with explicit size
Shape rectangle = new Shape(doc, ShapeType.Rectangle)
{
    Width = 200,   // points; 1 point = 1/72 inch
    Height = 100,
    // Optional: give it a visible border and fill color
    StrokeColor = System.Drawing.Color.Black,
    FillColor = System.Drawing.Color.LightGray
};
```

### 3.2 圆形（椭圆）形状

```csharp
// Create an ellipse that will look like a perfect circle because width == height
Shape circle = new Shape(doc, ShapeType.Ellipse)
{
    Width = 100,
    Height = 100,
    Left = 50,                 // Horizontal offset relative to the rectangle
    StrokeColor = System.Drawing.Color.DarkBlue,
    FillColor = System.Drawing.Color.LightBlue
};
```

*为什么重要*：设置 `Left` 可以相对于矩形的原点定位圆形，这决定了两者在分组后如何重叠。

## 第四步：将形状组合为一个组

Aspose.Words 提供了 `InsertGroupShape` 方法，该方法接受一个 `Shape` 对象数组并返回一个包含这些子形状的新父 `Shape`。

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### 组的作用

* 在 Word 中拖动组时，所有子形状会一起移动。
* 调整组的大小会按比例缩放每个子形状。
* 如需后续细粒度控制，仍可通过 `group.GetChildNodes(NodeType.Shape, true)` 访问各个成员。

## 第五步：保存文档

最后，将文档写入磁盘。您可以选择任意受支持的格式（`.docx`、`.pdf`、`.html` 等），这里我们保存为 Word 文档：

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

打开 `GroupShapeExample.docx` 时，您会看到一个矩形与一个部分重叠的圆形，它们被锁定在同一个组中。

## 完整、可运行的示例

下面是完整的程序代码，您可以直接复制、粘贴并运行（除非需要自行添加许可证）。

```csharp
using System;
using System.IO;
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize document and builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Create rectangle
        Shape rectangle = new Shape(doc, ShapeType.Rectangle)
        {
            Width = 200,
            Height = 100,
            StrokeColor = System.Drawing.Color.Black,
            FillColor = System.Drawing.Color.LightGray
        };

        // 3️⃣ Create circle (ellipse)
        Shape circle = new Shape(doc, ShapeType.Ellipse)
        {
            Width = 100,
            Height = 100,
            Left = 50,
            StrokeColor = System.Drawing.Color.DarkBlue,
            FillColor = System.Drawing.Color.LightBlue
        };

        // 4️⃣ Group them together
        Shape group = builder.InsertGroupShape(new[] { rectangle, circle });
        group.Title = "MyGroup";
        group.StrokeColor = System.Drawing.Color.DarkRed; // optional styling

        // 5️⃣ Save the file
        string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
        doc.Save(outputPath);
        Console.WriteLine($"Document saved to {outputPath}");
    }
}
```

### 预期输出

运行程序后会打印类似以下的确认行：

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

打开生成的 `.docx` 文件即可看到如前所述的分组形状。

## 常见问题与边缘情况处理

| 问题 | 答案 |
|----------|--------|
| **我可以分组超过两个形状吗？** | 可以。将任意数量的 `Shape` 对象传递给 `InsertGroupShape` 即可。 |
| **如果需要嵌套组怎么办？** | 先创建一个组，然后将该组视为形状，再传入另一个 `InsertGroupShape` 调用中。 |
| **该组在旧版 Word（如 Word 2003）中能工作吗？** | Aspose.Words 使用 Office Open XML 方案保存组，Word 2007+ 均受支持。对于旧版 `.doc` 文件，需要先将文档转换为新版格式。 |
| **如何通过代码取消分组？** | 遍历 `group.GetChildNodes(NodeType.Shape, true)`，将每个子形状重新插入文档，然后删除组形状。 |
| **大量组会影响性能吗？** | 分组本身开销很小；只有在处理成千上万的形状时才需考虑性能，此时建议简化布局。 |

## 稳健形状分组的专业技巧

* **为每个子形状设置 `WrapType`**，如果在分组后需要特定的文字环绕行为。
* **使用 `RelativeHorizontalPosition` 和 `RelativeVerticalPosition`**，使组相对于页面边距或列自适应。
* **对组应用透明填充**（`FillColor = System.Drawing.Color.Transparent`），以防背景颜色干扰底层内容。
* **尽早授权**：在创建任何文档之前调用 `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");`，以避免评估水印。

## 结论

本教程中，您学习了如何使用 Aspose.Words C# 库**在 Word 中对形状进行分组**。我们覆盖了创建单个形状、定位它们、使用 **InsertGroupShape 方法**以及保存结果的全过程。借助提供的代码，您现在可以自动化复杂图表的创建、生成品牌化模板，或构建在文档中保持关联图形的动态报告。

接下来，您可以进一步探索 **向分组形状添加文本**、**应用动画效果**或**将分组文档导出为 PDF**等相关主题——这些都可以通过相同的 **Aspose.Words shape grouping** API 实现。

祝编码愉快，欢迎尝试不同的形状、颜色和组层次结构，以满足您的文档自动化需求！

## 接下来您可以学习什么？

以下教程涵盖了与本指南技术紧密相关的主题，帮助您进一步掌握 API 功能并在项目中探索替代实现方式。每个资源都包含完整的可运行代码示例和逐步解释。

- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Group Shapes in Word with Aspose.Words – Complete C# Guide](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}