---
category: general
date: 2026-11-28
description: Insert shape using DocumentBuilder in C# to create grouped shapes in
  a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: en
lastmod: 2026-11-28
og_description: Insert shape using DocumentBuilder in C# to build grouped rectangle
  shapes in a DOCX file. Learn the full code, why each step matters, and how to extend
  it.
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: Insert shape using DocumentBuilder in C# – complete guide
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
title: How to insert shape using DocumentBuilder in C#
url: /java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to insert shape using DocumentBuilder in C#

If you need to **insert shape using DocumentBuilder** in a .docx file, this tutorial shows you exactly how to do it with Aspose.Words for .NET. Whether you’re generating contracts, reports, or custom diagrams, you’ll learn to create a group shape, add a rectangle, and save the result—all in a few concise lines of C#.

Working with shapes becomes straightforward once you understand the relationship between **DocumentBuilder**, **GroupShape**, and individual **Rectangle shape** objects. By the end of this guide you’ll have a reusable code snippet, know why each call is required, and be ready to adapt the pattern for other shape types.

## Prerequisites

Before you start, make sure you have:

* .NET 6.0 (or later) installed.
* A valid Aspose.Words for .NET license or a temporary evaluation license.
* Basic familiarity with C# and Visual Studio (or any IDE you prefer).

No additional NuGet packages are required beyond `Aspose.Words`.

## What the tutorial covers

* Creating a blank `Document` and a `DocumentBuilder`.
* Inserting a **group shape** that acts as a container.
* Adding a **rectangle shape** to the container.
* Saving the document to disk.
* Extending the pattern to other shape types.

You’ll see the complete, runnable program and a short discussion of each step’s purpose.

## Step 1: Set up the project and import namespaces

Create a new console project and add the Aspose.Words reference:

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

In `Program.cs` import the required namespaces:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

These namespaces give you access to `Document`, `DocumentBuilder`, and the shape‑related classes needed for **C# shape insertion**.

## Step 2: Initialize the document and DocumentBuilder

The first thing you do when you want to **insert shape using DocumentBuilder** is create a blank `Document` and attach a `DocumentBuilder` to it. The builder provides fluent methods for adding content, including shapes.

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Why this matters*: `Document` represents the entire Word file in memory. `DocumentBuilder` is the primary API for populating that document. Without a builder you cannot call `InsertShape` or `InsertGroupShape`.

## Step 3: Insert a group shape to act as a container

A **group shape** groups multiple drawing objects so they move and scale together. This is useful for composite diagrams or when you want to treat several shapes as a single unit.

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` returns a `GroupShape` object positioned at the current cursor location. You can later adjust its size, position, or rotation.

## Step 4: Insert a rectangle shape and add it to the group

Now we add a **rectangle shape**—one of the most common shape types. You can replace `ShapeType.RECTANGLE` with any other `ShapeType` (e.g., `ELLIPSE`, `POLYLINE`) to create different graphics.

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*Why we use `AppendChild`*: The rectangle is created in the document’s main story, but we want it to belong to the group. `AppendChild` moves the rectangle into the group’s internal collection, ensuring it inherits the group’s transformations.

You can also set fill color, line style, or text inside the rectangle:

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

These optional settings illustrate how to customize the shape’s appearance.

## Step 5: Save the document

Finally, persist the document to disk. The `Save` method automatically writes the DOCX file, including all grouped shapes.

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

When you open the generated file in Microsoft Word, you’ll see a single grouped object containing a light‑blue rectangle labeled “Demo”.

## Full, runnable example

Below is the complete program you can copy, paste, and run. It includes all the steps above plus a few helpful comments.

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

### Expected output

Running the program creates `GroupShape.docx`. Opening the file shows:

* A single **group shape** containing one **rectangle shape**.
* The rectangle is 100 pt × 50 pt, filled light blue, with a dark‑blue border and the text “Demo”.
* The group can be selected as a whole and resized or rotated, affecting the rectangle uniformly.

## Extending the pattern

### Adding more shapes

You can append additional shapes (e.g., `ShapeType.Ellipse`) to the same `GroupShape`:

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### Changing group positioning

After adding all child shapes, you might want to move the entire group:

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### Using other shape types

Aspose.Words supports many `ShapeType` values, such as `ShapeType.Line`, `ShapeType.Arrow`, `ShapeType.Picture`. Replace `ShapeType.Rectangle` with any other enum member to get different visuals.

## Common pitfalls and pro tips

| Issue | Why it happens | Fix |
|-------|----------------|-----|
| Shapes appear on the wrong page | The builder’s cursor was moved before inserting the group | Call `builder.MoveToDocumentEnd()` or set `builder.CurrentParagraph` before `InsertGroupShape`. |
| Group does not contain the shape | You called `InsertShape` after the group but forgot `AppendChild` | Always use `groupShape.AppendChild(shape)` to attach the shape to the group. |
| Saved file is corrupted | Missing license leads to evaluation watermarks that truncate the file | Apply a valid license (`License license = new License(); license.SetLicense("Aspose.Words.lic");`). |

## Conclusion

You now know how to **insert shape using DocumentBuilder** to build grouped graphics in a Word document with C#. The complete solution creates a `GroupShape`, adds a `Rectangle shape`, customizes its appearance, and saves the file. From here you can experiment with other shape types, multiple groups, or dynamic positioning to suit your document‑generation needs.

---

*Next steps*: Explore **group shape** transformations (rotation, scaling), embed **pictures** inside groups, or generate flow‑chart‑style diagrams by combining several shapes. All of these build on the same **Aspose.Words DocumentBuilder** fundamentals demonstrated here.


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [Insert Content Using DocumentBuilder in Aspose.Words for .NET](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}