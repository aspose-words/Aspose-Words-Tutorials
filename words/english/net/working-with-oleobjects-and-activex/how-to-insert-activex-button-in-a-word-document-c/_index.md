---
category: general
date: 2026-11-28
description: Learn how to insert an ActiveX command button in a Word document using Aspose.Words for .NET and C#. Add command button, set button caption, and generate interactive button with Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: en
lastmod: 2026-11-28
og_description: Learn how to insert an ActiveX command button in a Word document using Aspose.Words for .NET and C#. Follow the step‑by‑step guide to add a button, set its caption, and generate an interactive button.
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: How to insert an ActiveX button in a Word document using Aspose.Words (C#) – complete guide
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to insert an ActiveX command button in a Word document using Aspose.Words for .NET and C#. Add command button, set button caption, and generate interactive button with Aspose.Words.
  headline: How to insert an ActiveX button in a Word document using Aspose.Words (C#)
  type: TechArticle
- description: Learn how to insert an ActiveX command button in a Word document using Aspose.Words for .NET and C#. Add command button, set button caption, and generate interactive button with Aspose.Words.
  name: How to insert an ActiveX button in a Word document using Aspose.Words (C#)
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
title: How to insert an ActiveX button in a Word document using Aspose.Words (C#)
url: /net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to insert ActiveX button in a Word document (C#)

If you need to know **how to insert ActiveX** controls into a Word file, this guide shows you the exact steps with Aspose.Words for .NET. You’ll **add command button**, **set button caption**, and **generate interactive button** that works when the document is opened.

Creating an interactive button in a Word document is useful for forms, templates, or any scenario where end‑users must trigger a macro or external action. The following sections walk you through every detail, from project setup to testing the final *.docx* file.

## Prerequisites

Before you start, make sure you have:

- .NET 6.0 SDK or later installed  
- Visual Studio 2022 (or any IDE that supports C#)  
- An active Aspose.Words for .NET license (the free trial works for evaluation)  
- Basic familiarity with C# and Word document concepts  

No additional NuGet packages are required beyond **Aspose.Words**.

## Step 1: Set up Aspose.Words in your project

1. Create a new console project:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. Add the Aspose.Words package:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. Open the generated `Program.cs` file; you’ll write all code there for simplicity.

> **Pro tip:** If you have a paid license, call `License license = new License(); license.SetLicense("Aspose.Words.lic");` at the start of `Main` to avoid evaluation watermarks.

## Step 2: Create a new blank document

The first part of **how to insert ActiveX** is to have a `Document` object to work with.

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

`DocumentBuilder` positions the cursor, inserts text, images, and, importantly for us, ActiveX controls.

## Step 3: Add command button (the “add command button” step)

ActiveX controls are inserted through the `InsertForms2OleControl` method. Here we place a **command button** at a specific location on the page.

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

The `OleControlType.CommandButton` enum value tells Aspose.Words to create a button that can raise click events when the document is opened in Word.

## Step 4: Set button caption (the “set button caption” step)

A button without a label is confusing. Use the `Caption` property to define the text that users see.

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

You can also adjust other visual properties such as `ForeColor`, `BackColor`, or `Font`. Those properties are part of the `Forms2OleControl` class and behave like standard WinForms controls.

## Step 5: Save the document containing the button

Now that the button is configured, persist the document to disk.

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

When you open `CommandButton.docx` in Microsoft Word, you’ll see a clickable button labeled **Click Me!**. If macro security permits, clicking the button will raise the default Action (which you can later bind to a VBA macro).

## Step 6: Generate interactive button – testing the result

To confirm that the button is truly interactive:

1. Open the saved file in Microsoft Word.  
2. If the **Design Mode** is off, you’ll see a normal button that can be clicked.  
3. Switch to **Design Mode** (Developer → Design Mode) to edit its properties or assign a macro.

> **Why this works:** The ActiveX control is stored as an OLE object inside the *.docx* package. Word interprets the OLE data and renders the control at runtime, giving you a live, interactive UI element.

## Common pitfalls when learning how to insert ActiveX

| Symptom | Cause | Fix |
|---------|-------|-----|
| Button does not appear in Word | Rectangle coordinates are outside page margins | Use `builder.PageSetup` to retrieve page dimensions and keep the rectangle inside them |
| Caption is empty | `Caption` property set after saving the document | Always set `Caption` **before** calling `doc.Save` |
| Security warning on open | Word macro/ActiveX security settings | Instruct users to enable ActiveX controls for the document’s location, or digitally sign the document |
| Control looks distorted | Incorrect width/height ratio | Adjust `RectangleF` values to maintain a proper aspect ratio (e.g., 120 × 30 points) |

## Complete source code – create word document button in one file

Below is the full, runnable program that demonstrates **how to insert ActiveX**, **add command button**, **set button caption**, and **generate interactive button**. Save it as `Program.cs` and run `dotnet run`.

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

**Expected output:** After running the program, the console prints the file path, and opening the generated `CommandButton.docx` shows a button labeled **Click Me!** positioned 100 pt from the left and top edges of the page.

## Extend the solution – next steps

Now that you know **how to insert ActiveX** and have a working **create word document button** example, you can explore:

- **Assigning a VBA macro** to the button (`commandButton.OnClick = "MyMacro"` via Word’s macro editor)  
- **Adding other ActiveX controls** like `CheckBox`, `ComboBox`, or `TextBox` (change `OleControlType` enum)  
- **Styling the button**  

## What should you learn next?

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step‑by‑step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to add ActiveX button in a Word document with Aspose.Words](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [Create Word Document with ActiveX Button – C# Guide](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}