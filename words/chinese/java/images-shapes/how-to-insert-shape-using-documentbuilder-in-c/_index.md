---
category: general
date: 2026-11-28
description: 使用 C# 中的 DocumentBuilder 插入形状，以在 DOCX 文件中创建分组形状。请按照此分步 Aspose.Words 指南进行操作，附带完整代码。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: zh
lastmod: 2026-11-28
og_description: 使用 C# 中的 DocumentBuilder 插入形状，在 DOCX 文件中构建分组矩形形状。了解完整代码、每一步的重要性以及如何扩展它。
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: 使用 DocumentBuilder 在 C# 中插入形状 – 完整指南
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  headline: How to insert shape using DocumentBuilder in C#
  type: TechArticle
- description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  name: How to insert shape using DocumentBuilder in C#
  steps:
  - name: Expected output
    text: 'Running the program creates `GroupShape.docx`. Opening the file shows:'
  - name: Adding more shapes
    text: 'You can append additional shapes (e.g., `ShapeType.Ellipse`) to the same
      `GroupShape`:'
  - name: Changing group positioning
    text: 'After adding all child shapes, you might want to move the entire group:'
  - name: Using other shape types
    text: Aspose.Words supports many `ShapeType` values, such as `ShapeType.Line`,
      `ShapeType.Arrow`, `ShapeType.Picture`. Replace `ShapeType.Rectangle` with any
      other enum member to get different visuals.
  type: HowTo
tags:
- Aspose.Words
- C#
- DocumentBuilder
- Shapes
title: 如何在 C# 中使用 DocumentBuilder 插入形状
url: /zh/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 使用 DocumentBuilder 在 C# 中插入形状

如果您需要在 .docx 文件中 **使用 DocumentBuilder 插入形状**，本教程将向您展示如何使用 Aspose.Words for .NET 完成此操作。无论是生成合同、报告还是自定义图表，您都将学习创建组形状、添加矩形并保存结果——只需几行简洁的 C# 代码。

一旦了解 **DocumentBuilder**、**GroupShape** 与各个 **Rectangle shape** 对象之间的关系，处理形状就变得直截了当。阅读完本指南后，您将拥有可复用的代码片段，了解每个调用的原因，并能够将此模式应用于其他形状类型。

## 前提条件

* .NET 6.0（或更高版本）已安装。
* 有效的 Aspose.Words for .NET 许可证或临时评估许可证。
* 熟悉 C# 和 Visual Studio（或您喜欢的任何 IDE）。

除 `Aspose.Words` 外，无需其他 NuGet 包。

## 本教程涵盖内容

* 创建一个空的 `Document` 和 `DocumentBuilder`。
* 插入一个充当容器的 **group shape**。
* 向容器中添加 **rectangle shape**。
* 将文档保存到磁盘。
* 将此模式扩展到其他形状类型。

您将看到完整的可运行程序以及每一步目的的简要说明。

## 步骤 1：设置项目并导入命名空间

创建一个新的控制台项目并添加 Aspose.Words 引用：

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

在 `Program.cs` 中导入所需的命名空间：

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

这些命名空间让您能够访问 `Document`、`DocumentBuilder` 以及进行 **C# shape insertion** 所需的形状相关类。

## 步骤 2：初始化文档和 DocumentBuilder

当您想要 **使用 DocumentBuilder 插入形状** 时，首先要创建一个空的 `Document` 并将 `DocumentBuilder` 附加到它。Builder 提供了用于添加内容（包括形状）的流畅方法。

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*为什么这很重要*：`Document` 在内存中表示整个 Word 文件。`DocumentBuilder` 是填充该文档的主要 API。没有 Builder，您无法调用 `InsertShape` 或 `InsertGroupShape`。

## 步骤 3：插入组形状作为容器

**group shape** 将多个绘图对象组合在一起，使它们能够一起移动和缩放。这对于复合图表或希望将多个形状视为单一单元的情况非常有用。

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` 返回一个位于当前光标位置的 `GroupShape` 对象。您随后可以调整其大小、位置或旋转。

## 步骤 4：插入矩形形状并将其添加到组中

现在我们添加一个 **rectangle shape**——最常见的形状类型之一。您可以将 `ShapeType.RECTANGLE` 替换为其他 `ShapeType`（例如 `ELLIPSE`、`POLYLINE`），以创建不同的图形。

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*为什么使用 `AppendChild`*：矩形是在文档的主故事中创建的，但我们希望它属于该组。`AppendChild` 将矩形移动到组的内部集合中，确保它继承组的变换。

您还可以设置填充颜色、线条样式或矩形内部的文本：

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

这些可选设置演示了如何自定义形状的外观。

## 步骤 5：保存文档

最后，将文档持久化到磁盘。`Save` 方法会自动写入 DOCX 文件，包含所有分组的形状。

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

当您在 Microsoft Word 中打开生成的文件时，您会看到一个包含标有 “Demo” 的浅蓝色矩形的单一分组对象。

## 完整、可运行的示例

下面是完整的程序，您可以复制、粘贴并运行。它包含上述所有步骤以及一些有用的注释。

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ShapeDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Create a new blank document and a DocumentBuilder
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // 2️⃣ Insert a group shape that will serve as a container
            GroupShape groupShape = builder.InsertGroupShape();

            // 3️⃣ Insert a rectangle shape (100 pt wide, 50 pt tall)
            Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            // Optional styling
            rectangle.FillColor = System.Drawing.Color.LightBlue;
            rectangle.Line.Color = System.Drawing.Color.DarkBlue;
            rectangle.TextPath.Text = "Demo";
            rectangle.TextPath.FontFamily = "Arial";

            // 4️⃣ Add the rectangle to the group so it moves with the container
            groupShape.AppendChild(rectangle);

            // 5️⃣ Save the document to the output folder
            string outputPath = "GroupShape.docx";
            doc.Save(outputPath);
            Console.WriteLine($"Document saved as {outputPath}");
        }
    }
}
```

### 预期输出

运行程序会生成 `GroupShape.docx`。打开文件后显示：

* 一个包含单个 **rectangle shape** 的 **group shape**。
* 该矩形尺寸为 100 pt × 50 pt，填充浅蓝色，边框深蓝色，且内部文字为 “Demo”。
* 可以整体选中该组并进行缩放或旋转，矩形会统一受到影响。

## 扩展此模式

### 添加更多形状

您可以向同一个 `GroupShape` 追加其他形状（例如 `ShapeType.Ellipse`）：

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### 更改组位置

在添加完所有子形状后，您可能想移动整个组：

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### 使用其他形状类型

Aspose.Words 支持多种 `ShapeType` 值，例如 `ShapeType.Line`、`ShapeType.Arrow`、`ShapeType.Picture`。将 `ShapeType.Rectangle` 替换为其他枚举成员即可获得不同的视觉效果。

## 常见陷阱与专业提示

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| 形状出现在错误的页面上 | 在插入组之前，builder 的光标已被移动 | 在 `InsertGroupShape` 之前调用 `builder.MoveToDocumentEnd()` 或设置 `builder.CurrentParagraph`。 |
| 组未包含该形状 | 您在组之后调用了 `InsertShape`，但忘记使用 `AppendChild` | 始终使用 `groupShape.AppendChild(shape)` 将形状附加到组中。 |
| 保存的文件损坏 | 缺少许可证会导致评估水印截断文件 | 使用有效许可证 (`License license = new License(); license.SetLicense("Aspose.Words.lic");`)。 |

## 结论

现在您已经了解如何 **使用 DocumentBuilder 插入形状**，在 Word 文档中使用 C# 构建分组图形。完整的解决方案创建了一个 `GroupShape`，添加了一个 `Rectangle shape`，自定义其外观并保存文件。从此您可以尝试其他形状类型、多个组或动态定位，以满足文档生成的需求。

---

*下一步*：探索 **group shape** 的变换（旋转、缩放），在组内嵌入 **pictures**，或通过组合多个形状生成流程图式图表。所有这些都基于此处演示的 **Aspose.Words DocumentBuilder** 基础。

## 接下来您应该学习什么？

以下教程涵盖与本指南紧密相关的主题，基于所演示的技术。每个资源都包含完整的可运行代码示例和逐步说明，帮助您掌握更多 API 功能并在项目中探索替代实现方法。

- [如何使用 Aspose.Words DocumentBuilder 在 C# 中插入形状并分组多个形状](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [在 Word 文档中使用 Aspose.Words for .NET 创建组形状](/words/english/net/working-with-shapes/add-group-shape/)
- [在 Aspose.Words for .NET 中使用 DocumentBuilder 插入内容](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}