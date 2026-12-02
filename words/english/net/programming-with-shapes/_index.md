---
title: Create and Manipulate Shapes with Aspose.Words for .NET API
linktitle: Create and Manipulate Shapes with Aspose.Words for .NET API
second_title: Aspose.Words Document Processing API
description: Explore shape programming in Aspose.Words for .NET. Learn how to manipulate and customize shapes in your Word documents with step-by-step tutorials and sample code in C#.
weight: 1560
url: /net/programming-with-shapes/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/main-container >}}

{{< blocks/products/pf/tutorial-page-section >}}

# Words Processing with Shapes

The Aspose.Words for .NET tutorials on Words Processing with shapes offer a comprehensive guide to manipulating and managing shapes in Word documents. These tutorials explain step by step how to create, modify and delete shapes, as well as how to customize them in terms of color, size, position and other attributes. Tutorials include clear code examples and step-by-step explanations for easy understanding and implementation.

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
| [Add Group Shape](./add-group-shape/) | Learn how to add group shapes to Word documents using Aspose.Words for .NET with this comprehensive, step-by-step tutorial. |
| [How to group shapes in Word and add shapes to Word document](./how-to-group-shapes-in-word-and-add-shapes-to-word-document/) | Learn how to group shapes and add new shapes to Word documents using Aspose.Words for .NET. |
| [How to group shapes in a Word document with C#](./how-to-group-shapes-in-a-word-document-with-c/) | Learn how to group multiple shapes in a Word document using Aspose.Words for .NET with C# in this step‑by‑step guide. |
| [How to group shapes in Word with Aspose.Words for C#](./how-to-group-shapes-in-word-with-aspose-words-for-c/) | Learn how to group multiple shapes in a Word document using Aspose.Words for .NET with C# in this step‑by‑step guide. |
| [How to group shapes in Word using C# and Aspose.Words](./how-to-group-shapes-in-word-using-c-and-aspose-words/) | Learn how to group multiple shapes in a Word document using C# and Aspose.Words with this step‑by‑step guide. |
| [How to create blank Word document and group shapes in C#](./how-to-create-blank-word-document-and-group-shapes-in-c/) | Learn how to create a blank Word document and add group shapes using Aspose.Words for .NET in C#. |
| [Group shapes in Word using C# – complete programming guide](./group-shapes-in-word-using-c-complete-programming-guide/) | Learn how to work with group shapes in Word using C# with Aspose.Words in this complete programming guide. |
| [How to group shapes in C# with Aspose.Words](./how-to-group-shapes-in-c-with-aspose-words/) | Learn how to group shapes in Word documents using Aspose.Words for .NET with this step‑by‑step C# tutorial. |
| [Programmatically create a Word document with a group shape](./programmatically-create-a-word-document-with-a-group-shape/) | Learn how to programmatically create a Word document with a group shape using Aspose.Words for .NET in this step‑by‑step tutorial. |
| [Insert Shape](./insert-shape/) | Learn how to insert and manipulate shapes in Word documents using Aspose.Words for .NET with our step-by-step guide. |
| [Aspect Ratio Locked](./aspect-ratio-locked/) | Learn how to lock the aspect ratio of shapes in Word documents using Aspose.Words for .NET. Follow this step-by-step guide to keep your images and shapes proportionate. |
| [Layout In Cell](./layout-in-cell/) | Learn how to set the layout in cell using Aspose.Words for .NET with this comprehensive guide. Perfect for developers looking to customize Word documents. |
| [Save docx file with grouped shapes in Word using C#](./save-docx-file-with-grouped-shapes-in-word-using-c/) | Learn how to save a DOCX file containing grouped shapes in Word using Aspose.Words for .NET with C#. |
| [Add Corners Snipped](./add-corners-snipped/) | Learn how to add a corners snipped shape to your Word documents using Aspose.Words for .NET. This step-by-step guide ensures you can enhance your documents easily. |
| [Get Actual Shape Bounds Points](./get-actual-shape-bounds-points/) | Discover how to get the actual shape bounds points in Word documents using Aspose.Words for .NET. Learn precise shape manipulation with this detailed guide. |
| [Vertical Anchor](./vertical-anchor/) | Learn how to set vertical anchor positions for textboxes in Word documents using Aspose.Words for .NET. Easy step-by-step guide included. |
| [Detect Smart Art Shape](./detect-smart-art-shape/) | Learn how to detect SmartArt shapes in Word documents using Aspose.Words for .NET with this comprehensive guide. Perfect for automating your document workflow. |
| [Update Smart Art Drawing](./update-smart-art-drawing/) | Learn how to update Smart Art drawings in Word documents using Aspose.Words for .NET with this step-by-step guide. Ensure your visuals are always accurate. |
| [Create rectangle shape in Word with Aspose.Words – Step‑by‑step guide](./create-rectangle-shape-in-word-with-aspose-words-step-by-ste/) | Learn how to create rectangle shapes in Word documents using Aspose.Words for .NET with this step‑by‑step guide. |
| [Create rectangle shape and group multiple shapes in C#](./create-rectangle-shape-and-group-multiple-shapes-in-c/) | Learn how to create a rectangle shape and group multiple shapes in a Word document using Aspose.Words for .NET with C#. |
| [Add Shadow Effect to Word Shapes – Complete C# Guide](./add-shadow-effect-to-word-shapes-complete-c-guide/) | Learn how to add shadow effects to Word shapes using Aspose.Words for .NET with this comprehensive, step‑by‑step C# guide. |
| [Create Word Document with a Shadowed Rectangle – Step‑by‑Step Guide](./create-word-document-with-a-shadowed-rectangle-step-by-step/) | Learn how to create a Word document featuring a shadowed rectangle using Aspose.Words for .NET in this step‑by‑step guide. |
| [Create rectangle shape in Word using C# – Step‑by‑Step Guide](./create-rectangle-shape-in-word-using-c-step-by-step-guide/) | Learn how to create a rectangle shape in a Word document using C# with Aspose.Words for .NET in this step‑by‑step guide. |
| [Aspose.Words Shape Shadow Tutorial – Add a Shadow to Word Shape in C#](./aspose-words-shape-shadow-tutorial-add-a-shadow-to-word-shap/) | Learn how to add shadows to shapes in Word documents using Aspose.Words for .NET with this step‑by‑step C# guide. |
| [How to Add Shadow to Word Shapes in C# – Complete Guide](./how-to-add-shadow-to-word-shapes-in-c-complete-guide/) | Learn how to add shadows to Word shapes using Aspose.Words for .NET with this comprehensive C# guide. |
| [Add Shadow to Shape in Word Documents – Complete C# Guide](./add-shadow-to-shape-in-word-documents-complete-c-guide/) | Learn how to add shadows to shapes in Word documents using Aspose.Words for .NET with a complete C# guide. |
| [Insert rectangle shape in C# with Aspose.Words – step‑by‑step guide](./insert-rectangle-shape-in-c-with-aspose-words-step-by-step-g/) | Learn how to insert a rectangle shape in a Word document using C# and Aspose.Words with this step‑by‑step guide. |
| [Create Blank Word Document with Shadowed Rectangle Shape – Step‑by‑Step Guide](./create-blank-word-document-with-shadowed-rectangle-shape-ste/) | Learn how to create a blank Word document and add a shadowed rectangle shape using Aspose.Words for .NET in this step‑by‑step guide. |
| [Add shadow to shape in C# – Complete Guide to Apply Shadow Effect](./add-shadow-to-shape-in-c-complete-guide-to-apply-shadow-effe/) | Learn how to add shadow effects to shapes in Word documents using Aspose.Words for .NET with this comprehensive step‑by‑step guide. |
| [How to Edit Shape Shadow in C# with Aspose.Words – Step‑by‑Step Guide](./how-to-edit-shape-shadow-in-c-with-aspose-words-step-by-step/) | Learn how to edit shape shadow properties in Word documents using Aspose.Words for .NET with this step‑by‑step guide. |
| [Add Shadow to Shape – Step‑by‑Step Guide for C# Developers](./add-shadow-to-shape-step-by-step-guide-for-c-developers/) | Learn how to add shadow to shapes in Word documents using Aspose.Words for .NET with this step‑by‑step guide for C# developers. |
| [Create blank word document with Aspose.Words – Step‑by‑Step Guide](./create-blank-word-document-with-aspose-words-step-by-step-gu/) | Learn how to create a blank Word document using Aspose.Words for .NET with this step‑by‑step guide. |
| [Create Rectangle Shape in Word – Full Aspose.Words Guide](./create-rectangle-shape-in-word-full-aspose-words-guide/) | Learn how to create rectangle shapes in Word using Aspose.Words for .NET with a comprehensive full guide. |
| [Create Word Document with a Rectangle Shape and Shadow – Step‑by‑Step Guide](./create-word-document-with-a-rectangle-shape-and-shadow-step/) | Learn how to create a Word document with a rectangle shape and shadow using Aspose.Words for .NET in this step‑by‑step guide. |
| [Create rectangle shape with shadow in Word using Aspose.Words](./create-rectangle-shape-with-shadow-in-word-using-aspose-word/) | Learn how to create a rectangle shape with shadow in Word documents using Aspose.Words for .NET with this step‑by‑step guide. |
| [Add Shadow to Shape in Word with Aspose.Words – Step‑by‑Step](./add-shadow-to-shape-in-word-with-aspose-words-step-by-step/) | Learn how to add shadow to shapes in Word documents using Aspose.Words for .NET with this step‑by‑step guide. |
| [Add Shadow to Shape in C# – Complete Aspose.Words Guide](./add-shadow-to-shape-in-c-complete-aspose-words-guide/) | Learn how to add shadow to shapes in Word documents using Aspose.Words for .NET with this comprehensive step‑by‑step guide. |
| [Create Word Document with Shadowed Rectangle – Complete Guide](./create-word-document-with-shadowed-rectangle-complete-guide/) | Learn how to create a Word document with a shadowed rectangle using Aspose.Words for .NET in this step‑by‑step guide. |
| [Create Word Document – Insert Rectangle Shape & Shadow in C#](./create-word-document-insert-rectangle-shape-shadow-in-c/) | Learn how to create a Word document and insert a rectangle shape with shadow using Aspose.Words for .NET in C#. |
| [How to Add Shadow Word – Complete Guide for Shapes](./how-to-add-shadow-word-complete-guide-for-shapes/) | Learn how to add shadows to Word shapes using Aspose.Words for .NET with this comprehensive step‑by‑step guide. |
| [Add shadow to shape in Word with Aspose.Words – Complete Guide](./add-shadow-to-shape-in-word-with-aspose-words-complete-guide/) | Learn how to add a shadow to a shape in Word documents using Aspose.Words for .NET with this comprehensive step‑by‑step guide. |
| [Create Word Document C# – Add Shape with Shadow](./create-word-document-c-add-shape-with-shadow/) | Learn how to add a shape with shadow to a Word document using Aspose.Words for .NET in C# with this step‑by‑step guide. |
| [How to Set Shadow on a Shape in C# – Step‑by‑Step Guide](./how-to-set-shadow-on-a-shape-in-c-step-by-step-guide/) | Learn how to set shadow on a shape in Word documents using Aspose.Words for .NET with this step‑by‑step guide. |
| [How to Set Shadow on a Word Shape – C# Tutorial](./how-to-set-shadow-on-a-word-shape-c-tutorial/) | Learn how to set shadow effects on Word shapes using Aspose.Words for .NET with this step‑by‑step C# tutorial. |
| [How to Set Shadow on a Shape in Aspose.Words (C#)](./how-to-set-shadow-on-a-shape-in-aspose-words-c/) | Learn how to set shadow on a shape in Word documents using Aspose.Words for .NET with this step‑by‑step guide. |
| [Create rectangle shape and how to add shadow in C#](./create-rectangle-shape-and-how-to-add-shadow-in-c/) | Learn how to create rectangle shape and add shadow in Word documents using Aspose.Words for .NET with C# step‑by‑step guide. |
| [How to Move Shadow in Aspose.Words – Complete C# Guide](./how-to-move-shadow-in-aspose-words-complete-c-guide/) | Learn how to move shape shadows in Word documents using Aspose.Words for .NET with this comprehensive C# guide. |
| [Group Shapes in Word with Aspose.Words – Complete C# Guide](./group-shapes-in-word-with-aspose-words-complete-c-guide/) | Learn how to work with group shapes in Word documents using Aspose.Words for .NET with a complete C# guide. |
| [How to Hide Shape in Word with C# – Step‑by‑Step Guide](./how-to-hide-shape-in-word-with-c-step-by-step-guide/) | Learn how to hide shapes in Word documents using Aspose.Words for .NET with this step‑by‑step C# guide. |
| [draw rectangle word – Add Shapes in Word with Aspose](./draw-rectangle-word-add-shapes-in-word-with-aspose/) | Learn how to add rectangle shapes to Word documents using Aspose.Words for .NET in this step‑by‑step guide. |
| [Create a Blank Word Document with a Hidden Ellipse Shape – Full C# Guide](./create-a-blank-word-document-with-a-hidden-ellipse-shape-ful/) | Learn how to create a blank Word document and add a hidden ellipse shape using Aspose.Words for .NET in this step‑by‑step C# guide. |
| [how to hide shape in Word using C# – step-by-step guide](./how-to-hide-shape-in-word-using-c-step-by-step-guide/) | Learn how to hide shapes in Word documents using Aspose.Words for .NET with C# in this step‑by‑step guide. |
| [How to Add Shadow to Word Shapes – Complete C# Guide](./how-to-add-shadow-to-word-shapes-complete-c-guide/) | Learn how to add shadows to Word shapes using Aspose.Words for .NET with this complete C# guide. |
| [How to Set Shadow on Shapes in C# – Complete Aspose.Words Guide](./how-to-set-shadow-on-shapes-in-c-complete-aspose-words-guide/) | Learn how to set shadow on shapes in Word documents using Aspose.Words for .NET with this complete step‑by‑step C# guide. |
| [Insert rectangle shape in Word with C# – complete guide](./insert-rectangle-shape-in-word-with-c-complete-guide/) | Learn how to insert a rectangle shape into a Word document using C# and Aspose.Words with this complete step‑by‑step guide. |
| [Create word document programmatically and group shapes in C#](./create-word-document-programmatically-and-group-shapes-in-c/) | Learn how to programmatically create a Word document and group shapes using Aspose.Words for .NET with this step‑by‑step guide. |
| [Create a blank word document and add a rectangle shape](./create-a-blank-word-document-and-add-a-rectangle-shape/) | Learn how to create a blank Word document and add a rectangle shape using Aspose.Words for .NET in this step‑by‑step guide. |
| [How to create rectangle shape and group shapes in Word with Aspose.Words](./how-to-create-rectangle-shape-and-group-shapes-in-word-with/) | Learn how to create rectangle shapes and group them in Word documents using Aspose.Words for .NET with this step‑by‑step guide. |
| [Create rectangle shape, add shadow & save PDF](./create-rectangle-shape-add-shadow-save-pdf/) | Learn how to create a rectangle shape, add a shadow, and save the document as PDF using Aspose.Words for .NET. |
| [Create Word Document – How to Add Rectangle Shape and Shadow](./create-word-document-how-to-add-rectangle-shape-and-shadow/) | Learn how to add a rectangle shape with shadow to a Word document using Aspose.Words for .NET. |
| [Create rectangle shape with shadow in C# using Aspose.Words](./create-rectangle-shape-with-shadow-in-c-using-aspose-words/) | Learn how to create a rectangle shape with shadow in Word documents using Aspose.Words for .NET with C#. |
| [How to create hidden shape docx with Aspose.Words in C#](./how-to-create-hidden-shape-docx-with-aspose-words-in-c/) | Learn how to create a hidden shape in a DOCX file using Aspose.Words for .NET with C#. |
| [Create a blank Word document and add colored shapes with Aspose.Words](./create-a-blank-word-document-and-add-colored-shapes-with-asp/) | Learn how to create a blank Word document and add colored shapes using Aspose.Words for .NET. |
| [Programmatically create Word document with shapes in C#](./programmatically-create-word-document-with-shapes-in-c/) | Learn how to programmatically create a Word document with shapes using Aspose.Words for .NET in C#. |

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}