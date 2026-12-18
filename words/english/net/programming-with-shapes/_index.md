---
title: Master Creating and Manipulating Shapes in Word Documents with Aspose.Words for .NET
linktitle: Master Creating and Manipulating Shapes in Word Documents with Aspose.Words for .NET
second_title: Aspose.Words Document Processing API
description: Explore shape programming in Aspose.Words for .NET. Learn how to manipulate and customize shapes in your Word documents with step-by-step tutorials and sample code in C#.
weight: 1560
url: /net/programming-with-shapes/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/main-container >}}

{{< blocks/products/pf/tutorial-page-section >}}

# Word Processing with Shapes

The Aspose.Words for .NET tutorials on Word Processing with shapes offer a comprehensive guide to manipulating and managing shapes in Word documents. These tutorials explain step by step how to create, modify and delete shapes, as well as how to customize them in terms of color, size, position and other attributes. Tutorials include clear code examples and step-by-step explanations for easy understanding and implementation.

Through these tutorials, you will learn how to add shapes to your documents, such as rectangles, circles, lines, and arrows, to improve layout and information visualization. You'll also learn how to manipulate shape properties, such as rotation, transparency, and fill, to suit your specific needs.

By using Aspose.Words for .NET and following these tutorials, you will be able to master the manipulation of shapes in your Word documents, allowing you to create visually appealing and professional looking documents. Whether you're a beginner or an experienced developer, these tutorials will walk you through the process and help you unlock the full potential of shape manipulation in Aspose.Words for .NET.

## Sample Code

```csharp
// Add a rectangle shape to a Word document using Aspose.Words for .NET
var doc = new Aspose.Words.Document();
var shape = new Aspose.Words.Drawing.Shape(doc, Aspose.Words.Drawing.ShapeType.Rectangle);
shape.Width = 100;
shape.Height = 50;
shape.Left = 50;
shape.Top = 50;
shape.FillColor = System.Drawing.Color.LightBlue;
shape.StrokeColor = System.Drawing.Color.DarkBlue;
shape.StrokeWeight = 2;
shape.WrapType = Aspose.Words.Drawing.WrapType.Inline;
doc.FirstSection.Body.AppendChild(shape);
doc.Save("RectangleShape.docx");
```

## Tutorials
| Title | Description |
| --- | --- |
| [Add Group Shape]({{< relref "add-group-shape" >}}) | Learn how to add group shapes to Word documents using Aspose.Words for .NET with this comprehensive, step-by-step tutorial. |
| [How to group shapes in Word and add shapes to Word document]({{< relref "how-to-group-shapes-in-word-and-add-shapes-to-word-document" >}}) | Learn how to group shapes and add new shapes to Word documents using Aspose.Words for .NET. |
| [How to group shapes in Word using C# and Aspose.Words]({{< relref "how-to-group-shapes-in-word-using-c-and-aspose-words" >}}) | Learn how to group multiple shapes in a Word document using C# and Aspose.Words with this step‑by‑step guide. |
| [How to create blank Word document and group shapes in C#]({{< relref "how-to-create-blank-word-document-and-group-shapes-in-c" >}}) | Learn how to create a blank Word document and add group shapes using Aspose.Words for .NET in C#. |
| [Group shapes in Word using C# – complete programming guide]({{< relref "group-shapes-in-word-using-c-complete-programming-guide" >}}) | Learn how to work with group shapes in Word using C# with Aspose.Words in this complete programming guide. |
| [Insert Shape]({{< relref "insert-shape" >}}) | Learn how to insert and manipulate shapes in Word documents using Aspose.Words for .NET with our step-by-step guide. |
| [Aspect Ratio Locked]({{< relref "aspect-ratio-locked" >}}) | Learn how to lock the aspect ratio of shapes in Word documents using Aspose.Words for .NET. Follow this step-by-step guide to keep your images and shapes proportionate. |
| [Layout In Cell]({{< relref "layout-in-cell" >}}) | Learn how to set the layout in cell using Aspose.Words for .NET with this comprehensive guide. Perfect for developers looking to customize Word documents. |
| [Add Corners Snipped]({{< relref "add-corners-snipped" >}}) | Learn how to add a corners snipped shape to your Word documents using Aspose.Words for .NET. This step-by-step guide ensures you can enhance your documents easily. |
| [Get Actual Shape Bounds Points]({{< relref "get-actual-shape-bounds-points" >}}) | Discover how to get the actual shape bounds points in Word documents using Aspose.Words for .NET. Learn precise shape manipulation with this detailed guide. |
| [Vertical Anchor]({{< relref "vertical-anchor" >}}) | Learn how to set vertical anchor positions for textboxes in Word documents using Aspose.Words for .NET. Easy step-by-step guide included. |
| [Detect Smart Art Shape]({{< relref "detect-smart-art-shape" >}}) | Learn how to detect SmartArt shapes in Word documents using Aspose.Words for .NET with this comprehensive guide. Perfect for automating your document workflow. |
| [Update Smart Art Drawing]({{< relref "update-smart-art-drawing" >}}) | Learn how to update Smart Art drawings in Word documents using Aspose.Words for .NET with this step-by-step guide. Ensure your visuals are always accurate. |
| [Create rectangle shape in Word with Aspose.Words – Step‑by‑step guide]({{< relref "create-rectangle-shape-in-word-with-aspose-words-step-by-ste" >}}) | Learn how to create rectangle shapes in Word documents using Aspose.Words for .NET with this step‑by‑step guide. |
| [Create rectangle shape and group multiple shapes in C#]({{< relref "create-rectangle-shape-and-group-multiple-shapes-in-c" >}}) | Learn how to create a rectangle shape and group multiple shapes in a Word document using Aspose.Words for .NET with C#. |
| [Create Word Document with a Shadowed Rectangle – Step‑by‑Step Guide]({{< relref "create-word-document-with-a-shadowed-rectangle-step-by-step" >}}) | Learn how to create a Word document featuring a shadowed rectangle using Aspose.Words for .NET in this step‑by‑step guide. |
| [Insert rectangle shape in C# with Aspose.Words – step‑by‑step guide]({{< relref "insert-rectangle-shape-in-c-with-aspose-words-step-by-step-g" >}}) | Learn how to insert a rectangle shape in a Word document using C# and Aspose.Words with this step‑by‑step guide. |
| [Create blank word document with Aspose.Words – Step‑by‑Step Guide]({{< relref "create-blank-word-document-with-aspose-words-step-by-step-gu" >}}) | Learn how to create a blank Word document using Aspose.Words for .NET with this step‑by‑step guide. |
| [Create Word Document with Shadowed Rectangle – Complete Guide]({{< relref "create-word-document-with-shadowed-rectangle-complete-guide" >}}) | Learn how to create a Word document with a shadowed rectangle using Aspose.Words for .NET in this step‑by‑step guide. |
| [Create rectangle shape and how to add shadow in C#]({{< relref "create-rectangle-shape-and-how-to-add-shadow-in-c" >}}) | Learn how to create rectangle shape and add shadow in Word documents using Aspose.Words for .NET with C# step‑by‑step guide. |
| [Group Shapes in Word with Aspose.Words – Complete C# Guide]({{< relref "group-shapes-in-word-with-aspose-words-complete-c-guide" >}}) | Learn how to work with group shapes in Word documents using Aspose.Words for .NET with a complete C# guide. |
| [How to Hide Shape in Word with C# – Step‑by‑Step Guide]({{< relref "how-to-hide-shape-in-word-with-c-step-by-step-guide" >}}) | Learn how to hide shapes in Word documents using Aspose.Words for .NET with this step‑by‑step C# guide. |
| [draw rectangle word – Add Shapes in Word with Aspose]({{< relref "draw-rectangle-word-add-shapes-in-word-with-aspose" >}}) | Learn how to add rectangle shapes to Word documents using Aspose.Words for .NET in this step‑by‑step guide. |
| [Create a Blank Word Document with a Hidden Ellipse Shape – Full C# Guide]({{< relref "create-a-blank-word-document-with-a-hidden-ellipse-shape-ful" >}}) | Learn how to create a blank Word document and add a hidden ellipse shape using Aspose.Words for .NET in this step‑by‑step C# guide. |
| [how to hide shape in Word using C# – step-by-step guide]({{< relref "how-to-hide-shape-in-word-using-c-step-by-step-guide" >}}) | Learn how to hide shapes in Word documents using Aspose.Words for .NET with C# in this step‑by‑step guide. |
| [Insert rectangle shape in Word with C# – complete guide]({{< relref "insert-rectangle-shape-in-word-with-c-complete-guide" >}}) | Learn how to insert a rectangle shape into a Word document using C# and Aspose.Words with this complete step‑by‑step guide. |
| [Create word document programmatically and group shapes in C#]({{< relref "create-word-document-programmatically-and-group-shapes-in-c" >}}) | Learn how to programmatically create a Word document and group shapes using Aspose.Words for .NET with this step‑by‑step guide. |
| [Create a blank word document and add a rectangle shape]({{< relref "create-a-blank-word-document-and-add-a-rectangle-shape" >}}) | Learn how to create a blank Word document and add a rectangle shape using Aspose.Words for .NET in this step‑by‑step guide. |
| [Create Word Document – How to Add Rectangle Shape and Shadow]({{< relref "create-word-document-how-to-add-rectangle-shape-and-shadow" >}}) | Learn how to add a rectangle shape with shadow to a Word document using Aspose.Words for .NET. |
| [Create rectangle shape with shadow in C# using Aspose.Words]({{< relref "create-rectangle-shape-with-shadow-in-c-using-aspose-words" >}}) | Learn how to create a rectangle shape with shadow in Word documents using Aspose.Words for .NET with C#. |
| [How to create hidden shape docx with Aspose.Words in C#]({{< relref "how-to-create-hidden-shape-docx-with-aspose-words-in-c" >}}) | Learn how to create a hidden shape in a DOCX file using Aspose.Words for .NET with C#. |
| [Create a blank Word document and add colored shapes with Aspose.Words]({{< relref "create-a-blank-word-document-and-add-colored-shapes-with-asp" >}}) | Learn how to create a blank Word document and add colored shapes using Aspose.Words for .NET. |
| [Programmatically create Word document with shapes in C#]({{< relref "programmatically-create-word-document-with-shapes-in-c" >}}) | Learn how to programmatically create a Word document with shapes using Aspose.Words for .NET in C#. |
| [Add Group Shape]({{< relref "add-group-shape/_index.md" >}}) | Learn how to add group shapes to Word documents using Aspose.Words for .NET with this comprehensive, step-by-step tutorial. |
| [How to group shapes in Word and add shapes to Word document]({{< relref "how-to-group-shapes-in-word-and-add-shapes-to-word-document/_index.md" >}}) | Learn how to group shapes and add new shapes to Word documents using Aspose.Words for .NET. |
| [How to group shapes in Word using C# and Aspose.Words]({{< relref "how-to-group-shapes-in-word-using-c-and-aspose-words/_index.md" >}}) | Learn how to group multiple shapes in a Word document using C# and Aspose.Words with this step‑by‑step guide. |
| [How to create blank Word document and group shapes in C#]({{< relref "how-to-create-blank-word-document-and-group-shapes-in-c/_index.md" >}}) | Learn how to create a blank Word document and add group shapes using Aspose.Words for .NET in C#. |
| [Group shapes in Word using C# – complete programming guide]({{< relref "group-shapes-in-word-using-c-complete-programming-guide/_index.md" >}}) | Learn how to work with group shapes in Word using C# with Aspose.Words in this complete programming guide. |
| [How to group shapes in Word using Aspose.Words C#]({{< relref "how-to-group-shapes-in-word-using-aspose-words-c/_index.md" >}}) | Learn how to group shapes in Word using Aspose.Words for .NET with C# in this step‑by‑step guide. |
| [Insert Shape]({{< relref "insert-shape/_index.md" >}}) | Learn how to insert and manipulate shapes in Word documents using Aspose.Words for .NET with our step-by-step guide. |
| [Aspect Ratio Locked]({{< relref "aspect-ratio-locked/_index.md" >}}) | Learn how to lock the aspect ratio of shapes in Word documents using Aspose.Words for .NET. Follow this step-by-step guide to keep your images and shapes proportionate. |
| [Layout In Cell]({{< relref "layout-in-cell/_index.md" >}}) | Learn how to set the layout in cell using Aspose.Words for .NET with this comprehensive guide. Perfect for developers looking to customize Word documents. |
| [Add Corners Snipped]({{< relref "add-corners-snipped/_index.md" >}}) | Learn how to add a corners snipped shape to your Word documents using Aspose.Words for .NET. This step-by-step guide ensures you can enhance your documents easily. |
| [Get Actual Shape Bounds Points]({{< relref "get-actual-shape-bounds-points/_index.md" >}}) | Discover how to get the actual shape bounds points in Word documents using Aspose.Words for .NET. Learn precise shape manipulation with this detailed guide. |
| [Vertical Anchor]({{< relref "vertical-anchor/_index.md" >}}) | Learn how to set vertical anchor positions for textboxes in Word documents using Aspose.Words for .NET. Easy step-by-step guide included. |
| [Detect Smart Art Shape]({{< relref "detect-smart-art-shape/_index.md" >}}) | Learn how to detect SmartArt shapes in Word documents using Aspose.Words for .NET with this comprehensive guide. Perfect for automating your document workflow. |
| [Update Smart Art Drawing]({{< relref "update-smart-art-drawing/_index.md" >}}) | Learn how to update Smart Art drawings in Word documents using Aspose.Words for .NET with this step-by-step guide. Ensure your visuals are always accurate. |
| [Create rectangle shape in Word with Aspose.Words – Step‑by‑step guide]({{< relref "create-rectangle-shape-in-word-with-aspose-words-step-by-ste/_index.md" >}}) | Learn how to create rectangle shapes in Word documents using Aspose.Words for .NET with this step‑by‑step guide. |
| [Create rectangle shape and group multiple shapes in C#]({{< relref "create-rectangle-shape-and-group-multiple-shapes-in-c/_index.md" >}}) | Learn how to create a rectangle shape and group multiple shapes in a Word document using Aspose.Words for .NET with C#. |
| [Create Word Document with a Shadowed Rectangle – Step‑by‑Step Guide]({{< relref "create-word-document-with-a-shadowed-rectangle-step-by-step/_index.md" >}}) | Learn how to create a Word document featuring a shadowed rectangle using Aspose.Words for .NET in this step‑by‑step guide. |
| [Insert rectangle shape in C# with Aspose.Words – step‑by‑step guide]({{< relref "insert-rectangle-shape-in-c-with-aspose-words-step-by-step-g/_index.md" >}}) | Learn how to insert a rectangle shape in a Word document using C# and Aspose.Words with this step‑by‑step guide. |
| [Create blank word document with Aspose.Words – Step‑by‑Step Guide]({{< relref "create-blank-word-document-with-aspose-words-step-by-step-gu/_index.md" >}}) | Learn how to create a blank Word document using Aspose.Words for .NET with this step‑by‑step guide. |
| [Create Word Document with Shadowed Rectangle – Complete Guide]({{< relref "create-word-document-with-shadowed-rectangle-complete-guide/_index.md" >}}) | Learn how to create a Word document with a shadowed rectangle using Aspose.Words for .NET in this step‑by‑step guide. |
| [Create rectangle shape and how to add shadow in C#]({{< relref "create-rectangle-shape-and-how-to-add-shadow-in-c/_index.md" >}}) | Learn how to create rectangle shape and add shadow in Word documents using Aspose.Words for .NET with C# step‑by‑step guide. |
| [Group Shapes in Word with Aspose.Words – Complete C# Guide]({{< relref "group-shapes-in-word-with-aspose-words-complete-c-guide/_index.md" >}}) | Learn how to work with group shapes in Word documents using Aspose.Words for .NET with a complete C# guide. |
| [How to Hide Shape in Word with C# – Step‑by‑Step Guide]({{< relref "how-to-hide-shape-in-word-with-c-step-by-step-guide/_index.md" >}}) | Learn how to hide shapes in Word documents using Aspose.Words for .NET with this step‑by‑step C# guide. |
| [draw rectangle word – Add Shapes in Word with Aspose]({{< relref "draw-rectangle-word-add-shapes-in-word-with-aspose/_index.md" >}}) | Learn how to add rectangle shapes to Word documents using Aspose.Words for .NET in this step‑by‑step guide. |
| [Create a Blank Word Document with a Hidden Ellipse Shape – Full C# Guide]({{< relref "create-a-blank-word-document-with-a-hidden-ellipse-shape-ful/_index.md" >}}) | Learn how to create a blank Word document and add a hidden ellipse shape using Aspose.Words for .NET in this step‑by‑step C# guide. |
| [how to hide shape in Word using C# – step-by-step guide]({{< relref "how-to-hide-shape-in-word-using-c-step-by-step-guide/_index.md" >}}) | Learn how to hide shapes in Word documents using Aspose.Words for .NET with C# in this step‑by‑step guide. |
| [Insert rectangle shape in Word with C# – complete guide]({{< relref "insert-rectangle-shape-in-word-with-c-complete-guide/_index.md" >}}) | Learn how to insert a rectangle shape into a Word document using C# and Aspose.Words with this complete step‑by‑step guide. |
| [Create word document programmatically and group shapes in C#]({{< relref "create-word-document-programmatically-and-group-shapes-in-c/_index.md" >}}) | Learn how to programmatically create a Word document and group shapes using Aspose.Words for .NET with this step‑by‑step guide. |
| [Create a blank word document and add a rectangle shape]({{< relref "create-a-blank-word-document-and-add-a-rectangle-shape/_index.md" >}}) | Learn how to create a blank Word document and add a rectangle shape using Aspose.Words for .NET in this step‑by‑step guide. |
| [Create Word Document – How to Add Rectangle Shape and Shadow]({{< relref "create-word-document-how-to-add-rectangle-shape-and-shadow/_index.md" >}}) | Learn how to add a rectangle shape with shadow to a Word document using Aspose.Words for .NET. |
| [Create rectangle shape with shadow in C# using Aspose.Words]({{< relref "create-rectangle-shape-with-shadow-in-c-using-aspose-words/_index.md" >}}) | Learn how to create a rectangle shape with shadow in Word documents using Aspose.Words for .NET with C#. |
| [How to create hidden shape docx with Aspose.Words in C#]({{< relref "how-to-create-hidden-shape-docx-with-aspose-words-in-c/_index.md" >}}) | Learn how to create a hidden shape in a DOCX file using Aspose.Words for .NET with C#. |
| [Create a blank Word document and add colored shapes with Aspose.Words]({{< relref "create-a-blank-word-document-and-add-colored-shapes-with-asp/_index.md" >}}) | Learn how to create a blank Word document and add colored shapes using Aspose.Words for .NET. |

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}