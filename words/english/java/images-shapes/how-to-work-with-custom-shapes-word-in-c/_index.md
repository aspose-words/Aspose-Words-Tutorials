---
category: general
date: 2026-12-01
description: Learn how to use custom shapes word in C# to insert rectangle shape,
  group multiple shapes, and hide word shape in a Word document.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: en
lastmod: 2026-12-01
og_description: Custom shapes word in C# lets you insert rectangle shape, group multiple
  shapes, and hide word shape with a few lines of code.
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: Custom shapes word in C# – insert, group, and hide shapes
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
title: How to work with custom shapes word in C#
url: /java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to work with custom shapes word in C#

If you need to work with custom shapes word in a .docx file, this guide shows you the complete process. You’ll learn how to insert rectangle shape, group multiple shapes, and hide word shape using Aspose.Words for .NET.

Creating and managing shapes in Word documents often feels like a separate UI task, but programmatic control gives you repeatable, automated results. This tutorial covers everything you need, from project setup to a fully runnable example.

## Prerequisites

Before you start, make sure you have:

* .NET 6.0 SDK or later installed  
* Visual Studio 2022 (or any IDE that supports .NET)  
* An Aspose.Words for .NET license (the free trial works for testing)  

You also need a reference to the `Aspose.Words` NuGet package:

```bash
dotnet add package Aspose.Words
```

## Create custom shapes in Word with C#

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

The `Document` class represents the entire .docx file, while `DocumentBuilder` works like a cursor that lets you add paragraphs, tables, and shapes.

## Insert a rectangle shape

To demonstrate **insert rectangle shape**, call `InsertShape` with `ShapeType.Rectangle`. The method takes the shape type and its width/height in points (1 pt = 1/72 inch).

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

The rectangle now lives on the current page. You can move it later by adjusting its `Left` and `Top` properties if needed.

## Insert an ellipse shape (optional)

A common companion to a rectangle is an ellipse. Adding an ellipse follows the same pattern.

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

Both shapes are independent objects that you can manipulate individually.

## Group multiple shapes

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

## Hide a Word shape

Sometimes you need a shape to exist in the document structure but stay invisible to the reader. The `Hidden` property implements **hide word shape**.

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

When `Hidden` is `true`, the shape does not appear in the rendered document, yet it remains in the XML. This is useful for storing metadata or placeholders that you later reveal programmatically.

## Save the document containing the grouped shapes

Finally, write the document to disk. The file will contain the hidden group, which you can verify by opening the document in Microsoft Word and toggling “Show hidden text” (File → Options → Display).

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

Running the program creates `GroupedShapes.docx` in the output folder. Opening the file shows no visible shapes because the group is hidden, but the XML still references the rectangle and ellipse.

![Custom shapes word example](https://example.com/images/custom-shapes-word.png "Custom shapes word example")

*The screenshot illustrates the hidden group (visible only when hidden text is enabled).*

## Common variations and edge cases

### Adding more than two shapes

You can append any number of shapes to a `GroupShape`. Just call `groupShape.AppendChild` for each new shape. Keep in mind that each child must be created with the same `DocumentBuilder` instance; otherwise, you’ll receive an `ArgumentException`.

### Changing visibility after saving

If you need to reveal a hidden shape later, load the document, locate the group, and set `Hidden = false`.

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### Positioning shapes relative to text

By default, inserted shapes are anchored to the paragraph where the builder is positioned. To anchor them to a specific page or margin, adjust the `RelativeHorizontalPosition` and `RelativeVerticalPosition` properties.

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### Compatibility with older Word versions

Aspose.Words writes the modern Open XML format, which Word 2007 and later can read. If you need to support Word 2003, save the document as `.doc` instead of `.docx`. The shape APIs remain the same.

## Practical tips

* **Pro tip:** Set `Shape.WrapType = WrapType.None` when you want the shape to float above text without affecting layout.  
* **Watch out for:** Adding a shape to a group that already contains the same shape instance will throw an `InvalidOperationException`. Always create a fresh shape before appending.  
* **Performance note:** Grouping many shapes can increase file size because each shape’s geometry is stored separately. If you only need a visual composite, consider drawing a single shape with a complex path instead of a group.

## Full source listing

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

## Conclusion

You now know how to use **custom shapes word** in C# to insert a rectangle shape, **group multiple shapes**, and **hide word shape** when needed. The complete example demonstrates a practical workflow that you can adapt to more complex document‑generation scenarios, such as dynamic diagrams, placeholders for later data, or interactive templates.

**Next steps**

* Explore other shape types like `ShapeType.Polygon` or `ShapeType.Line`.  
* Combine grouped shapes with content controls to create reusable templates.  
* Learn how to export the document to PDF while preserving shape properties.

Feel free to experiment with the code, adjust dimensions, or add text inside the shapes. Mastering custom shapes word opens the door to sophisticated Word automation that goes beyond plain text. Happy coding!


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create rectangle shape and group multiple shapes in C#](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [How to group shapes in Word using C# and Aspose.Words](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}