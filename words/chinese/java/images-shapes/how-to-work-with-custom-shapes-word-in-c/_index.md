---
category: general
date: 2026-12-01
description: 学习如何在 C# 中使用 Word 的自定义形状来插入矩形、对多个形状进行分组以及在 Word 文档中隐藏形状。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: zh
lastmod: 2026-12-01
og_description: C# 中的自定义形状 Word 让您只需几行代码即可插入矩形形状、对多个形状进行分组，并隐藏 Word 形状。
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: 在 C# 中的 Word 自定义形状 – 插入、分组和隐藏形状
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  headline: How to work with custom shapes word in C#
  type: TechArticle
- description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  name: How to work with custom shapes word in C#
  steps:
  - name: Adding more than two shapes
    text: You can append any number of shapes to a `GroupShape`. Just call `groupShape.AppendChild`
      for each new shape. Keep in mind that each child must be created with the same
      `DocumentBuilder` instance; otherwise, you’ll receive an `ArgumentException`.
  - name: Changing visibility after saving
    text: If you need to reveal a hidden shape later, load the document, locate the
      group, and set `Hidden = false`.
  - name: Positioning shapes relative to text
    text: By default, inserted shapes are anchored to the paragraph where the builder
      is positioned. To anchor them to a specific page or margin, adjust the `RelativeHorizontalPosition`
      and `RelativeVerticalPosition` properties.
  - name: Compatibility with older Word versions
    text: Aspose.Words writes the modern Open XML format, which Word 2007 and later
      can read. If you need to support Word 2003, save the document as `.doc` instead
      of `.docx`. The shape APIs remain the same.
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: 如何在 C# 中使用 Word 的自定义形状
url: /zh/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 C# 中使用自定义形状 Word 的方法

如果您需要在 .docx 文件中处理自定义形状 Word，本指南将展示完整的流程。您将学习如何插入矩形形状、对多个形状进行分组，以及使用 Aspose.Words for .NET 隐藏 Word 形状。

创建和管理 Word 文档中的形状通常感觉像是一个独立的 UI 任务，但通过编程控制可以获得可重复、自动化的结果。本教程涵盖您所需的一切，从项目设置到完整可运行的示例。

## Prerequisites

Before you start, make sure you have:

* .NET 6.0 SDK 或更高版本已安装  
* Visual Studio 2022（或任何支持 .NET 的 IDE）  
* Aspose.Words for .NET 许可证（免费试用版可用于测试）  

您还需要引用 `Aspose.Words` NuGet 包：

```bash
dotnet add package Aspose.Words
```

## 使用 C# 在 Word 中创建自定义形状

The first step is to create a new `Document` object and a `DocumentBuilder`. The builder gives you methods to place shapes anywhere in the document.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // Step 1: Create a new document and a DocumentBuilder to edit it.
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`Document` 类表示整个 .docx 文件，而 `DocumentBuilder` 则像一个光标，允许您添加段落、表格和形状。

## 插入矩形形状

To demonstrate **insert rectangle shape**, call `InsertShape` with `ShapeType.Rectangle`. The method takes the shape type and its width/height in points (1 pt = 1/72 inch).

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

矩形现在位于当前页面上。若有需要，您可以通过调整其 `Left` 和 `Top` 属性来移动它。

## 插入椭圆形（可选）

A common companion to a rectangle is an ellipse. Adding an ellipse follows the same pattern.

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

Both shapes are independent objects that you can manipulate individually.

## 对多个形状进行分组

When you want to treat several shapes as a single unit, you **how to group shapes** by creating a `GroupShape`. The group acts like a container; any transformation applied to the group affects all child shapes.

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

At this point the rectangle and ellipse are **group multiple shapes** together. You can rotate, resize, or move the group as a whole.

## 隐藏 Word 形状

Sometimes you need a shape to exist in the document structure but stay invisible to the reader. The `Hidden` property implements **hide word shape**.

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

When `Hidden` is `true`, the shape does not appear in the rendered document, yet it remains in the XML. This is useful for storing metadata or placeholders that you later reveal programmatically.

## 保存包含分组形状的文档

Finally, write the document to disk. The file will contain the hidden group, which you can verify by opening the document in Microsoft Word and toggling “Show hidden text” (File → Options → Display).

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

Running the program creates `GroupedShapes.docx` in the output folder. Opening the file shows no visible shapes because the group is hidden, but the XML still references the rectangle and ellipse.

![Custom shapes word example](https://example.com/images/custom-shapes-word.png "Custom shapes word example")

*该截图展示了隐藏的组（仅在启用隐藏文本时可见）。*

## 常见变体和边缘情况

### 添加超过两个形状

You can append any number of shapes to a `GroupShape`. Just call `groupShape.AppendChild` for each new shape. Keep in mind that each child must be created with the same `DocumentBuilder` instance; otherwise, you’ll receive an `ArgumentException`.

### 保存后更改可见性

If you need to reveal a hidden shape later, load the document, locate the group, and set `Hidden = false`.

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### 将形状相对于文本定位

By default, inserted shapes are anchored to the paragraph where the builder is positioned. To anchor them to a specific page or margin, adjust the `RelativeHorizontalPosition` and `RelativeVerticalPosition` properties.

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### 与旧版 Word 的兼容性

Aspose.Words writes the modern Open XML format, which Word 2007 and later can read. If you need to support Word 2003, save the document as `.doc` instead of `.docx`. The shape APIs remain the same.

## 实用技巧

* **专业提示：** 当您希望形状漂浮在文本上方且不影响布局时，设置 `Shape.WrapType = WrapType.None`。  
* **注意：** 将形状添加到已经包含相同形状实例的组中会抛出 `InvalidOperationException`。在追加之前请始终创建新的形状。  
* **性能提示：** 对许多形状进行分组可能会增大文件大小，因为每个形状的几何信息会单独存储。如果只需要视觉合成，考虑绘制一个具有复杂路径的单一形状，而不是使用组。

## 完整源码列表

Below is the complete, ready‑to‑run program. Copy it into a new console project, restore the NuGet package, and execute.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace CustomShapesWordDemo
{
    class Program
    {
        static void Main()
        {
            // Create a new document and a DocumentBuilder.
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // Insert a rectangle shape (100 pt × 50 pt).
            Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            rectangleShape.FillColor = System.Drawing.Color.LightBlue;
            rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;

            // Insert an ellipse shape (80 pt × 80 pt).
            Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
            ellipseShape.FillColor = System.Drawing.Color.LightCoral;
            ellipseShape.StrokeColor = System.Drawing.Color.Maroon;

            // Create a group shape and add both shapes to it.
            GroupShape groupShape = builder.InsertGroupShape();
            groupShape.AppendChild(rectangleShape);
            groupShape.AppendChild(ellipseShape);
            groupShape.Left = 100;
            groupShape.Top = 150;

            // Hide the entire group.
            groupShape.Hidden = true;

            // Save the document.
            doc.Save("GroupedShapes.docx");

            Console.WriteLine("Document created successfully.");
        }
    }
}
```

Running the program produces `GroupedShapes.docx`. Opening the file in Word shows no visible shapes unless hidden text is displayed, confirming that **hide word shape** worked as expected.

## 结论

You now know how to use **custom shapes word** in C# to insert a rectangle shape, **group multiple shapes**, and **hide word shape** when needed. The complete example demonstrates a practical workflow that you can adapt to more complex document‑generation scenarios, such as dynamic diagrams, placeholders for later data, or interactive templates.

**下一步**

* 探索其他形状类型，如 `ShapeType.Polygon` 或 `ShapeType.Line`。  
* 将分组形状与内容控件结合，创建可重用的模板。  
* 学习如何在保留形状属性的同时将文档导出为 PDF。

Feel free to experiment with the code, adjust dimensions, or add text inside the shapes. Mastering custom shapes word opens the door to sophisticated Word automation that goes beyond plain text. Happy coding!

## 接下来应该学习什么？

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [如何使用 Aspose.Words DocumentBuilder 在 C# 中插入形状并对多个形状进行分组](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [在 C# 中创建矩形形状并对多个形状进行分组](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [如何使用 C# 和 Aspose.Words 在 Word 中对形状进行分组](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}