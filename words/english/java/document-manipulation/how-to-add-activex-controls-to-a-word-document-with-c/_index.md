---
category: general
date: 2026-11-28
description: Learn how to add ActiveX controls in C#—insert ActiveX control, add command
  button, and save document as DOCX. Step‑by‑step guide for interactive Word files.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: en
lastmod: 2026-11-28
og_description: How to add ActiveX controls in C#—insert ActiveX control, add command
  button, and save document as DOCX. Follow this complete guide for interactive Word
  files.
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: How to add ActiveX controls to a Word document with C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  headline: How to add ActiveX controls to a Word document with C#
  type: TechArticle
- description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  name: How to add ActiveX controls to a Word document with C#
  steps:
  - name: Why use Forms2OleControl?
    text: '* **Compatibility** – ActiveX controls are fully supported by Microsoft
      Word on Windows. * **Interactivity** – Users can click the button to run a macro,
      launch a URL, or execute a COM object. * **Portability** – The control is stored
      inside the `.docx` package, so the file remains a single, self‑co'
  - name: Expected output
    text: 'Running the program prints:'
  - name: Next steps
    text: '* Explore **add interactive button** events by linking a VBA macro. * Replace
      the command button with other ActiveX types such as **insert activex control**
      → `Forms2OleControlType.CheckBox`. * Combine ActiveX controls with **Aspose.Words**
      content controls for richer user experiences. * Review the '
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Document automation
title: How to add ActiveX controls to a Word document with C#
url: /java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to add ActiveX controls to a Word document with C#

If you need to **how to add activex** to a Microsoft Word file, this guide shows you the exact steps. You’ll see how to insert an ActiveX control, add a command button, and finally **save document as docx** without leaving the IDE.

Adding an interactive button to a Word document is a common requirement when you want users to trigger macros or external processes directly from the file. In the sections below we cover everything you need—including prerequisites, a full code listing, and tips for handling edge cases.

## Prerequisites

Before you start, make sure you have:

* .NET 6.0 or later (the example works with .NET Core and .NET Framework)
* A license for **Aspose.Words for .NET** (the free trial works for evaluation)
* Visual Studio 2022 or any C#‑compatible editor
* Basic familiarity with C# and the Word object model

> **Pro tip:** Install the Aspose.Words NuGet package with `dotnet add package Aspose.Words` to avoid manual DLL handling.

## Step 1: Set up the project and import namespaces

Create a new console application and add the required `using` directives. This step prepares the environment for working with Word documents.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

The `Aspose.Words` namespace provides the `Document`, `DocumentBuilder`, and `Forms2OleControl` classes that we’ll use to **insert activex control**.

## Step 2: Create an empty Word document

The first actionable line in the tutorial creates a new, empty document object. This object represents the whole `.docx` file in memory.

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

Creating a fresh `Document` ensures that no hidden formatting interferes with the ActiveX control we’ll add later.

## Step 3: Initialise a DocumentBuilder

`DocumentBuilder` is Aspose.Words’ fluent API for inserting content. Initialising it ties the builder to the document we just created.

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

Having a builder lets us position the cursor, add paragraphs, and most importantly **add interactive button** elements.

## Step 4: Insert an ActiveX command button

Now we actually **add command button**—the ActiveX control that appears as a clickable button inside Word. The `InsertForms2OleControl` method returns a `Forms2OleControl` object that we can configure.

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

The `Forms2OleControlType.CommandButton` enum value tells Aspose.Words to create a standard Windows command button. If you need a different control (e.g., a checkbox), replace the enum accordingly.

### Why use Forms2OleControl?

* **Compatibility** – ActiveX controls are fully supported by Microsoft Word on Windows.
* **Interactivity** – Users can click the button to run a macro, launch a URL, or execute a COM object.
* **Portability** – The control is stored inside the `.docx` package, so the file remains a single, self‑contained document.

## Step 5: Configure the button’s caption

A button without text is confusing. The `SetCaption` method defines the label that the end‑user sees.

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

You can also adjust other properties such as size, font, or macro name. For a quick demo, the caption “Click Me” is sufficient.

## Step 6: Save the document as a DOCX file

Finally, we **save document as docx**. The `Save` method writes the in‑memory representation to disk, embedding the ActiveX control within the file.

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

The file `ActiveXExample.docx` now contains an interactive button that works in Microsoft Word (Windows only). Opening the file in Word will display a clickable **add interactive button**.

> **Note:** If you open the generated file on macOS or in Office Online, the ActiveX control will appear disabled because those platforms do not support ActiveX.

## Full, runnable example

Putting all the pieces together, here is a complete program you can copy, paste, and run:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ActiveXDemo
{
    class Program
    {
        static void Main()
        {
            // 1. Create a new empty document
            Document document = new Document();

            // 2. Initialise a DocumentBuilder for the document
            DocumentBuilder builder = new DocumentBuilder(document);

            // 3. Insert a CommandButton ActiveX control
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                Forms2OleControlType.CommandButton);

            // 4. Set the button caption
            commandButton.SetCaption("Click Me");

            // 5. Save the document as DOCX
            document.Save("ActiveXExample.docx", SaveFormat.Docx);

            Console.WriteLine("Document created successfully: ActiveXExample.docx");
        }
    }
}
```

### Expected output

Running the program prints:

```
Document created successfully: ActiveXExample.docx
```

When you open `ActiveXExample.docx` in Microsoft Word (Windows), you’ll see a button labeled **Click Me**. Clicking it does nothing by default because no macro is attached, but the control is fully functional and can be wired to a VBA macro later.

## Common variations and edge cases

| Scenario | How to handle it |
|----------|------------------|
| **Add a macro to the button** | After inserting the control, use the Word object model (`Microsoft.Office.Interop.Word`) to assign a macro name via `commandButton.MacroName = "MyMacro"` (requires COM interop). |
| **Change button size** | Call `commandButton.SetSize(width, height)` where width and height are measured in points. |
| **Insert other ActiveX types** | Replace `Forms2OleControlType.CommandButton` with `Forms2OleControlType.CheckBox`, `ComboBox`, etc. |
| **Target non‑Windows platforms** | ActiveX is Windows‑only; consider using content controls (`InsertContentControl`) for cross‑platform interactivity. |
| **Multiple buttons in one document** | Repeat steps 3‑5 for each button, moving the builder’s cursor as needed (`builder.Writeln();`). |

## Pro tips for a robust implementation

* **Dispose objects** – Wrap `Document` and `DocumentBuilder` in `using` statements if you’re working inside a larger application to free unmanaged resources promptly.
* **Version compatibility** – Aspose.Words 24.10+ fully supports ActiveX insertion. Older versions may require a different API call.
* **Testing** – Always test the generated DOCX on the target Word version because security settings can block ActiveX controls by default.
* **Security** – If you distribute the document externally, sign the macro (if any) and inform users that the file contains ActiveX components.

## Conclusion

You now know **how to add activex** controls to a Word document using C#. The tutorial covered creating a document, **insert activex control**, **add command button**, customizing the button caption, and **save document as docx**. With the complete, runnable code you can start building interactive Word files for internal tools, reports, or data‑entry forms.

### Next steps

* Explore **add interactive button** events by linking a VBA macro.
* Replace the command button with other ActiveX types such as **insert activex control** → `Forms2OleControlType.CheckBox`.
* Combine ActiveX controls with **Aspose.Words** content controls for richer user experiences.
* Review the Aspose.Words documentation on [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) for deeper customization.

Feel free to experiment with the code, adapt it to your own workflow, and share your results in the comments!


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to add an ActiveX control word in Word with C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [How to add a command button programmatically in a Word document](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [Create word document programmatically and add ActiveX button](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}