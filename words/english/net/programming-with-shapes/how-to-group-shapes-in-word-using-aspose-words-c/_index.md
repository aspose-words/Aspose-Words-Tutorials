---
category: general
date: 2026-12-01
description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
  guide covers shape creation, grouping, and saving the document.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: en
lastmod: 2026-12-01
og_description: How to group shapes in Word using Aspose.Words C#. Follow this tutorial
  to create rectangles, circles, and group them programmatically.
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: How to group shapes in Word with Aspose.Words – complete C# guide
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
title: How to programmatically group shapes in Word documents using Aspose.Words for .NET (C#)
url: /net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to programmatically group shapes in Word documents using Aspose.Words for .NET (C#)

If you need to **how to group shapes in Word** for a report, flyer, or automated document, this guide gives you a ready‑to‑run solution. Using the Aspose.Words C# API you can create any combination of rectangles, ellipses, or custom drawings and then bundle them into a single group shape that behaves like a unit.

Grouping shapes simplifies positioning, resizing, and applying collective formatting—exactly what you’d expect when you manually select multiple objects in the Word UI. In the following sections we’ll walk through every step, explain why each call matters, and show the complete, runnable code.

You’ll also see how the **Aspose.Words shape grouping** feature integrates with the **C# Word shape API**, how to use the **InsertGroupShape method**, and what to consider for edge cases such as nested groups or different document formats.

## Prerequisites

Before you start, make sure you have:

* .NET 6.0 (or later) installed – Aspose.Words supports .NET Standard 2.0+.
* A valid Aspose.Words license (or a free evaluation key) to avoid watermarks.
* Visual Studio 2022 (or any C# IDE) for building and running the sample.
* Basic familiarity with C# syntax and the Word object model.

No additional NuGet packages are required beyond `Aspose.Words`.

## Step 1: Set up the project and import namespaces

Create a new console project and add the Aspose.Words package:

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

Then open `Program.cs` and add the required `using` directives:

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

These namespaces expose the **C# Word shape API** that lets you build, position, and group shapes.

## Step 2: Create a blank document and a DocumentBuilder

A `Document` represents the Word file, while a `DocumentBuilder` provides a fluent interface for inserting content.

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Why this matters*: The builder tracks the insertion point, so any shape you add will appear where the cursor currently sits.

## Step 3: Define the individual shapes

### 3.1 Rectangle shape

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

### 3.2 Circle (ellipse) shape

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

*Why this matters*: Setting `Left` positions the circle relative to the rectangle’s origin, which determines how the two shapes overlap once they are grouped.

## Step 4: Group the shapes together

Aspose.Words provides the `InsertGroupShape` method, which accepts an array of `Shape` objects and returns a new parent `Shape` that contains them.

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### What the group does

* All child shapes move together when you drag the group in Word.
* Resizing the group proportionally scales each child.
* You can still access individual members via `group.GetChildNodes(NodeType.Shape, true)` if you need fine‑grained control later.

## Step 5: Save the document

Finally, write the document to disk. You can choose any supported format (`.docx`, `.pdf`, `.html`, etc.). Here we save as a Word document:

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

When you open `GroupShapeExample.docx` in Microsoft Word, you’ll see a rectangle with a circle partially overlapping it, both locked inside a single group.

## Full, runnable example

Below is the complete program that you can copy, paste, and run without modification (apart from the license if you have one).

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

### Expected output

Running the program prints a confirmation line such as:

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

Opening the generated `.docx` shows the grouped shapes exactly as described.

## Common questions and edge‑case handling

| Question | Answer |
|----------|--------|
| **Can I group more than two shapes?** | Yes. Pass any number of `Shape` objects to `InsertGroupShape`. |
| **What if I need nested groups?** | Create a group, then treat that group as a shape and pass it to another `InsertGroupShape` call. |
| **Will the group work in older Word versions (e.g., Word 2003)?** | Aspose.Words saves the group using the Office Open XML schema, which is supported by Word 2007+. For legacy `.doc` files you must first convert the document to the newer format. |
| **How do I ungroup programmatically?** | Iterate over `group.GetChildNodes(NodeType.Shape, true)` and insert each child back into the document, then remove the group shape. |
| **Is there a performance impact with many groups?** | Grouping itself is cheap; performance concerns arise only when dealing with thousands of shapes, at which point you should consider simplifying the layout. |

## Pro tips for robust shape grouping

* **Set `WrapType`** on each child shape if you need specific text-wrapping behavior after grouping.
* **Use `RelativeHorizontalPosition`** and `RelativeVerticalPosition` to make the group responsive to page margins or columns.
* **Apply a transparent fill** (`FillColor = System.Drawing.Color.Transparent`) to the group if you don’t want any background color to interfere with underlying content.
* **License early**: Call `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");` before creating any document to avoid evaluation watermarks.

## Conclusion

In this tutorial you learned **how to group shapes in Word** using the Aspose.Words C# library. We covered creating individual shapes, positioning them, using the **InsertGroupShape method**, and saving the result. With the provided code you can now automate complex diagram creation, generate branded templates, or build dynamic reports that keep related graphics together.

Next, explore related topics such as **adding text to a grouped shape**, **applying animation effects**, or **exporting the grouped document to PDF**—all achievable with the same **Aspose.Words shape grouping** API.

Happy coding, and feel free to experiment with different shapes, colors, and group hierarchies to fit your document automation needs!


## What should you learn next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Group Shapes in Word with Aspose.Words – Complete C# Guide](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}