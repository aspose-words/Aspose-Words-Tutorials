---
title: Learn to Manipulate Structured Content Controls (SDT) using Aspose.Words for .NET API
linktitle: Manipulate Structured Content Controls (SDT) using Aspose.Words for .NET API
second_title: Aspose.Words Document Processing API
description: Learn how to program and manipulate Structured Content Controls (SDT) using the Aspose.Words for .NET API. Follow step‑by‑step tutorials and sample C# code to customize and extract data from SDTs in your Word documents.
weight: 1400
url: /net/programming-with-sdt/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/main-container >}}

{{< blocks/products/pf/tutorial-page-section >}}

# Words Processing with Sdt

Aspose.Words for .NET tutorials let you explore the library's features in depth and learn how to program with structured content in Word using Structured Content Controls (SDTs). These step‑by‑step tutorials walk you through the steps necessary to create, manipulate, and extract data from SDT controls in your Word documents.

In these tutorials, you'll learn how to add and remove SDT controls, how to customize them with specific properties, and how to access and modify their data. You will also learn how to use events related to SDT controls to perform custom actions when modifying or validating data.

The code samples provided in the tutorials will help you understand the concepts and practice the functionality of SDT controls in your own projects. Whether you are a beginner or an experienced developer, these tutorials will help you master the use of SDT controls in Aspose.Words for .NET and improve your Word document development skills.

## Overview

```csharp
// Example: Adding a Check Box SDT to a Word document
using Aspose.Words;
using Aspose.Words.Markup;

Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Insert a check box content control
StructuredDocumentTag sdt = new StructuredDocumentTag(doc, SdtType.CheckBox, MarkupLevel.Block);
sdt.Title = "AcceptTerms";
builder.InsertNode(sdt);

// Save the document
doc.Save("CheckBoxExample.docx");
```

## Tutorials
| Title | Description |
| --- | --- |
| [Check Box Type Content Control]({{< relref "check-box-type-content-control/_index.md" >}}) | Learn how to add a Check Box Type Content Control in Word documents using Aspose.Words for .NET with this detailed, step‑by‑step tutorial. |
| [Current State Of Check Box]({{< relref "current-state-of-check-box/_index.md" >}}) | Learn how to manage checkboxes in Word documents with Aspose.Words for .NET. This guide covers setting up, updating, and saving checkboxes programmatically. |
| [Modify Content Controls]({{< relref "modify-content-controls/_index.md" >}}) | Learn how to modify structured document tags in Word using Aspose.Words for .NET. Update text, dropdowns, and images step‑by‑step. |
| [Combo Box Content Control]({{< relref "combo-box-content-control/_index.md" >}}) | Create a combo box content control in Word documents using Aspose.Words for .NET with our detailed tutorial. Perfect for enhancing your document's interactivity. |
| [Rich Text Box Content Control]({{< relref "rich-text-box-content-control/_index.md" >}}) | Learn how to add and customize a Rich Text Box Content Control in a Word document using Aspose.Words for .NET with this detailed, step‑by‑step guide. |
| [Set Content Control Color]({{< relref "set-content-control-color/_index.md" >}}) | Easily set the color of Structured Document Tags in Word using Aspose.Words for .NET. Customize your SDTs to enhance document appearance with this simple guide. |
| [Clear Contents Control]({{< relref "clear-contents-control/_index.md" >}}) | Learn how to clear contents control in a Word document using Aspose.Words for .NET with our step‑by‑step guide. |
| [Bind SDT to Custom Xml Part]({{< relref "bind-sdt-to-custom-xml-part/_index.md" >}}) | Learn how to bind Structured Document Tags (SDTs) to Custom XML Parts in Word documents using Aspose.Words for .NET with this step‑by‑step tutorial. |
| [Set Content Control Style]({{< relref "set-content-control-style/_index.md" >}}) | Learn how to set content control styles in Word documents using Aspose.Words for .NET with this detailed, step‑by‑step guide. Perfect for enhancing document aesthetics. |
| [Creating Table Repeating Section Mapped To Custom Xml Part]({{< relref "creating-table-repeating-section-mapped-to-custom-xml-part/_index.md" >}}) | Learn how to create a table with a repeating section mapped to a CustomXmlPart in a Word document using Aspose.Words for .NET. |
| [Multi Section]({{< relref "multi-section/_index.md" >}}) | Learn how to work with multi‑section structured document tags in Aspose.Words for .NET with this step‑by‑step tutorial. Ideal for dynamic document manipulation. |
| [Structured Document Tag Range Start Xml Mapping]({{< relref "structured-document-tag-range-start-xml-mapping/_index.md" >}}) | Learn how to dynamically bind XML data to structured document tags in Word using Aspose.Words for .NET. Follow our step‑by‑step guide. |
| [How to Add Content Control and Create Word Document with Aspose – Complete Guide]({{< relref "how-to-add-content-control-and-create-word-document-with-asp/_index.md" >}}) | Learn how to add a content control and create a Word document using Aspose.Words for .NET in this complete guide. |
| [How to create content control in C# with Aspose.Words]({{< relref "how-to-create-content-control-in-c-with-aspose-words/_index.md" >}}) | Learn how to create a content control in a Word document using C# and Aspose.Words with this step‑by‑step guide. |
| [How to save Word document with SDT using Aspose.Words in C#]({{< relref "how-to-save-word-document-with-sdt-using-aspose-words-in-c/_index.md" >}}) | Learn how to save a Word document containing Structured Document Tags using Aspose.Words for .NET in C# with this step‑by‑step tutorial. |
| [How to add content control word in a Word document using Aspose.Words]({{< relref "how-to-add-content-control-word-in-a-word-document-using-asp/_index.md" >}}) | Learn how to add a content control in a Word document using Aspose.Words for .NET with this step‑by‑step tutorial. |
| [Create new Word document and insert content control in C#]({{< relref "create-new-word-document-and-insert-content-control-in-c/_index.md" >}}) | Learn how to create a new Word document and insert a content control using Aspose.Words for .NET in C# with this step‑by‑step tutorial. |
| [How to create word document with content controls in C#]({{< relref "how-to-create-word-document-with-content-controls-in-c/_index.md" >}}) | Learn how to create a Word document with content controls using Aspose.Words for .NET in C# with this step‑by‑step tutorial. |
| [Create word document programmatically – add content control and placeholder]({{< relref "create-word-document-programmatically-add-content-control-an/_index.md" >}}) | Learn how to create a Word document programmatically, add a content control and placeholder using Aspose.Words for .NET. |
| [Create word document with a plain‑text control in C# using Aspose.Words]({{< relref "create-word-document-with-a-plain-text-control-in-c-using-as/_index.md" >}}) | Learn how to create a Word document with a plain‑text content control using Aspose.Words for .NET in C#. |

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}