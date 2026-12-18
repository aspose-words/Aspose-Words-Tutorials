---
title: How to insert, update, and delete OLE Objects and ActiveX Controls using Aspose.Words for .NET
linktitle: How to insert, update, and delete OLE Objects and ActiveX Controls using Aspose.Words for .NET
second_title: Aspose.Words Document Processing API
description: Learn how to insert, update, and delete OLE and ActiveX objects in Word documents using the Aspose.Words for .NET API. Detailed tutorials with code examples and best‑practice guidance.
weight: 1080
url: /net/working-with-oleobjects-and-activex/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/main-container >}}

{{< blocks/products/pf/tutorial-page-section >}}

# Words Processing with OleObjects and ActiveX

## Overview of OLE and ActiveX Manipulation

Below is a simple C# example that demonstrates how to insert an OLE object as an icon into a Word document using Aspose.Words for .NET:

```csharp
// Insert an OLE object as an icon
Document doc = new Document();
Shape oleObject = new Shape(doc, ShapeType.OleObject);
oleObject.OleFormat.IsLink = false;
oleObject.OleFormat.IconCaption = "Sample Excel Sheet";
oleObject.OleFormat.ProgId = "Excel.Sheet.12";
oleObject.Width = 100;
oleObject.Height = 50;
doc.FirstSection.Body.FirstParagraph.AppendChild(oleObject);
doc.Save("Output.docx");
```

The Aspose.Words for .NET tutorials on Words Processing with OLE and ActiveX objects walk you through the various features and techniques for effectively manipulating OLE and ActiveX objects in your Word documents. In these tutorials, you'll learn how to insert, check out, update, and delete OLE and ActiveX objects, such as charts, spreadsheets, and ActiveX controls, into your Word documents. You will also learn how to customize the appearance and behavior of these objects, as well as how to handle errors and exceptions related to OLE and ActiveX objects.

These tutorials give you a hands‑on, step‑by‑step approach to Words Processing with OLE and ActiveX objects in Aspose.Words for .NET. You will learn how to manipulate these objects using the different classes and methods provided by the Aspose.Words library. The clear and commented code examples will help you understand and practice the concepts presented. With this knowledge, you will be able to fully exploit the functionality of OLE and ActiveX objects in your Word documents, adding interactivity and visual richness to them.

| [How to add ActiveX button in a Word document with Aspose.Words]({{< relref "how-to-add-activex-button-in-a-word-document-with-aspose-wor.md" >}}) | Learn how to add an ActiveX button to a Word document using Aspose.Words for .NET in a step-by-step guide. |
| [How to add an ActiveX control word in Word with C#]({{< relref "how-to-add-an-activex-control-word-in-word-with-c.md" >}}) | Learn how to add an ActiveX control to a Word document using C# and Aspose.Words for .NET in a step-by-step guide. |
| [Create word document programmatically and add ActiveX button]({{< relref "create-word-document-programmatically-and-add-activex-button.md" >}}) | Learn how to programmatically create a Word document and add an ActiveX button using Aspose.Words for .NET in a step-by-step guide. |
| [Insert Ole Object In Word Document]({{< relref "insert-ole-object.md" >}}) | Learn how to insert OLE objects in Word documents using Aspose.Words for .NET with this step-by-step guide. Enhance your documents with embedded content. |
| [Insert Ole Object In Word With Ole Package]({{< relref "insert-ole-object-with-ole-package.md" >}}) | Learn how to insert OLE objects in Word documents using Aspose.Words for .NET. Follow our detailed step-by-step guide to embed files seamlessly. |
| [Insert Ole Object In Word Document As Icon]({{< relref "insert-ole-object-as-icon.md" >}}) | Learn how to insert an OLE object as an icon in Word documents using Aspose.Words for .NET. Follow our step-by-step guide to enhance your documents. |
| [Insert Ole Object As Icon Using Stream]({{< relref "insert-ole-object-as-icon-using-stream.md" >}}) | Learn how to insert an OLE object as an icon using a stream with Aspose.Words for .NET in a detailed, step-by-step tutorial. |
| [Read ActiveXControl Properties From Word File]({{< relref "read-active-xcontrol-properties.md" >}}) | Learn how to read ActiveX control properties from Word files using Aspose.Words for .NET in a step-by-step guide. Enhance your document automation skills. |
| [Create Word Document with ActiveX Button – C# Guide]({{< relref "create-word-document-with-activex-button-c-guide.md" >}}) | Learn how to create a Word document with an ActiveX button using C# and Aspose.Words for .NET in this step-by-step tutorial. |
| [How to insert Forms2Ole control in Word using C# and Aspose.Words]({{< relref "how-to-insert-forms2ole-control-in-word-using-c-and-aspose-w.md" >}}) | Learn how to insert a Forms2Ole control in a Word document using C# and Aspose.Words for .NET in a step‑by‑step guide. |
| [How to create ActiveX command button in Word using C#]({{< relref "how-to-create-activex-command-button-in-word-using-c.md" >}}) | Learn how to create an ActiveX command button in a Word document using C# and Aspose.Words for .NET with a step-by-step guide. |
| [How to create Word document C# with an ActiveX command button]({{< relref "how-to-create-word-document-c-with-an-activex-command-button.md" >}}) | Learn how to create a Word document in C# with an ActiveX command button using Aspose.Words for .NET in a step‑by‑step guide. |
| [Create blank document, add ActiveX control with AI summary]({{< relref "create-blank-document-add-activex-control-with-ai-summary.md" >}}) | Learn how to create a blank Word document and insert an ActiveX control that generates an AI summary using Aspose.Words for .NET. |
| [Add Command Button to Word Document with Aspose.Words – Complete Guide]({{< relref "add-command-button-to-word-document-with-aspose-words-complete-guide.md" >}}) | Learn how to add a command button to Word documents using Aspose.Words for .NET in a comprehensive step‑by‑step guide. |
| [How to add ActiveX button in a Word document with Aspose.Words]({{< relref "how-to-add-activex-button-in-a-word-document-with-aspose-words.md" >}}) | Learn how to add an ActiveX button to a Word document using Aspose.Words for .NET in a step-by-step guide. |
| [How to add an ActiveX control word in Word with C#]({{< relref "how-to-add-an-activex-control-word-in-word-with-c.md" >}}) | Learn how to add an ActiveX control to a Word document using C# and Aspose.Words for .NET in a step-by-step guide. |
| [Create word document programmatically and add ActiveX button]({{< relref "create-word-document-programmatically-and-add-activex-button.md" >}}) | Learn how to programmatically create a Word document and add an ActiveX button using Aspose.Words for .NET in a step-by-step guide. |
| [Insert Ole Object In Word Document]({{< relref "insert-ole-object.md" >}}) | Learn how to insert OLE objects in Word documents using Aspose.Words for .NET with this step-by-step guide. Enhance your documents with embedded content. |
| [Insert Ole Object In Word With Ole Package]({{< relref "insert-ole-object-with-ole-package.md" >}}) | Learn how to insert OLE objects in Word documents using Aspose.Words for .NET. Follow our detailed step-by-step guide to embed files seamlessly. |
| [Insert Ole Object In Word Document As Icon]({{< relref "insert-ole-object-as-icon.md" >}}) | Learn how to insert an OLE object as an icon in Word documents using Aspose.Words for .NET. Follow the step-by-step guide to enhance your documents. |
| [Insert Ole Object As Icon Using Stream]({{< relref "insert-ole-object-as-icon-using-stream.md" >}}) | Learn how to insert an OLE object as an icon using a stream with Aspose.Words for .NET in a detailed, step-by-step tutorial. |
| [Insert OleControlType.CommandButton example in Word]({{< relref "insert-olecontroltype-commandbutton-example-in-word.md" >}}) | Learn how to insert an OleControlType.CommandButton in a Word document using Aspose.Words for .NET with a step-by-step guide. |
| [How to insert OLE command button in a Word document using C#]({{< relref "how-to-insert-ole-command-button-in-a-word-document-using-c.md" >}}) | Learn how to insert an OLE command button in a Word document using C# with Aspose.Words for .NET in a step-by-step guide. |
| [How to add a command button programmatically in a Word document]({{< relref "how-to-add-a-command-button-programmatically-in-a-word-document.md" >}}) | Learn how to programmatically add a command button to a Word document using Aspose.Words for .NET in a step-by-step guide. |
| [Read ActiveXControl Properties From Word File]({{< relref "read-active-xcontrol-properties.md" >}}) | Learn how to read ActiveX control properties from Word files using Aspose.Words for .NET in a step-by-step guide. Enhance your document automation skills. |
| [Create Word Document with ActiveX Button – C# Guide]({{< relref "create-word-document-with-activex-button-c-guide.md" >}}) | Learn how to create a Word document with an ActiveX button using C# and Aspose.Words for .NET in this step-by-step tutorial. |
| [Create word document button with Aspose.Words – Full Code Example]({{< relref "create-word-document-button-with-aspose-words-full-code-example.md" >}}) | Learn how to create a Word document button using Aspose.Words with a full code example. |
| [How to add ActiveX control in Word with Aspose.Words – step‑by‑step guide]({{< relref "how-to-add-activex-control-in-word-with-aspose-words-step-by-step-guide.md" >}}) | Learn how to add an ActiveX control in Word using Aspose.Words for .NET with this step-by-step guide. |
| [How to create ActiveX command button in Word using C#]({{< relref "how-to-create-activex-command-button-in-word-using-c.md" >}}) | Learn how to create an ActiveX command button in a Word document using C# and Aspose.Words for .NET with a step-by-step guide. |
| [How to create Word document with an ActiveX command button in C#]({{< relref "how-to-create-word-document-with-an-activex-command-button-in-c.md" >}}) | Learn how to create a Word document with an ActiveX command button in C# using Aspose.Words for .NET in a step-by-step guide. |
| [How to create Word document C# with an ActiveX command button]({{< relref "how-to-create-word-document-c-with-an-activex-command-button.md" >}}) | Learn how to create a Word document in C# with an ActiveX command button using Aspose.Words for .NET in a step‑by‑step guide. |
| [How to create submit button in C# Word automation]({{< relref "how-to-create-submit-button-in-c-word-automation.md" >}}) | Learn how to create a submit button in Word documents using C# automation with Aspose.Words for .NET. |
| [How to insert ActiveX button in a Word document (C#)]({{< relref "how-to-insert-activex-button-in-a-word-document-c.md" >}}) | Learn how to insert an ActiveX button in a Word document using C# and Aspose.Words for .NET in a step‑by‑step guide. |

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}