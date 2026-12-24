---
title: How to insert, update, and delete OLE Objects and ActiveX Controls using Aspose.Words for .NET
linktitle: How to insert, update, and delete OLE Objects and ActiveX Controls using Aspose.Words for .NET
second_title: Aspose.Words Document Processing API
description: Learn how to insert, update, and delete OLE and ActiveX objects in Word documents using the Aspose.Words for .NET API. Detailed tutorials with code examples and best‑practice guidance.
weight: 1080
url: /net/working-with-oleobjects-and-activex/
---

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

| [How to add ActiveX button in a Word document with Aspose.Words](how-to-add-activex-button-in-a-word-document-with-aspose-wor/) | Learn how to add an ActiveX button to a Word document using Aspose.Words for .NET in a step-by-step guide. |
| [How to add an ActiveX control word in Word with C#](how-to-add-an-activex-control-word-in-word-with-c/) | Learn how to add an ActiveX control to a Word document using C# and Aspose.Words for .NET in a step-by-step guide. |
| [Create word document programmatically and add ActiveX button](create-word-document-programmatically-and-add-activex-button/) | Learn how to programmatically create a Word document and add an ActiveX button using Aspose.Words for .NET in a step-by-step guide. |
| [Insert Ole Object In Word Document](insert-ole-object/) | Learn how to insert OLE objects in Word documents using Aspose.Words for .NET with this step-by-step guide. Enhance your documents with embedded content. |
| [Insert Ole Object In Word With Ole Package](insert-ole-object-with-ole-package/) | Learn how to insert OLE objects in Word documents using Aspose.Words for .NET. Follow our detailed step-by-step guide to embed files seamlessly. |
| [Insert Ole Object In Word Document As Icon](insert-ole-object-as-icon/) | Learn how to insert an OLE object as an icon in Word documents using Aspose.Words for .NET. Follow our step-by-step guide to enhance your documents. |
| [Insert Ole Object As Icon Using Stream](insert-ole-object-as-icon-using-stream/) | Learn how to insert an OLE object as an icon using a stream with Aspose.Words for .NET in a detailed, step-by-step tutorial. |
| [Read ActiveXControl Properties From Word File](read-active-xcontrol-properties/) | Learn how to read ActiveX control properties from Word files using Aspose.Words for .NET in a step-by-step guide. Enhance your document automation skills. |
| [Create Word Document with ActiveX Button – C# Guide](create-word-document-with-activex-button-c-guide/) | Learn how to create a Word document with an ActiveX button using C# and Aspose.Words for .NET in this step-by-step tutorial. |
| [How to insert Forms2Ole control in Word using C# and Aspose.Words](how-to-insert-forms2ole-control-in-word-using-c-and-aspose-w/) | Learn how to insert a Forms2Ole control in a Word document using C# and Aspose.Words for .NET in a step‑by‑step guide. |
| [How to create ActiveX command button in Word using C#](how-to-create-activex-command-button-in-word-using-c/) | Learn how to create an ActiveX command button in a Word document using C# and Aspose.Words for .NET with a step-by-step guide. |
| [How to create Word document C# with an ActiveX command button](how-to-create-word-document-c-with-an-activex-command-button/) | Learn how to create a Word document in C# with an ActiveX command button using Aspose.Words for .NET in a step‑by‑step guide. |
| [Create blank document, add ActiveX control with AI summary](create-blank-document-add-activex-control-with-ai-summary/) | Learn how to create a blank Word document and insert an ActiveX control that generates an AI summary using Aspose.Words for .NET. |
| [How to add an ActiveX control word in Word with C#](how-to-add-an-activex-control-word-in-word-with-c/) | Learn how to add an ActiveX control to a Word document using C# and Aspose.Words for .NET in a step-by-step guide. |
| [Create word document programmatically and add ActiveX button](create-word-document-programmatically-and-add-activex-button/) | Learn how to programmatically create a Word document and add an ActiveX button using Aspose.Words for .NET in a step-by-step guide. |
| [Insert Ole Object In Word Document](insert-ole-object/) | Learn how to insert OLE objects in Word documents using Aspose.Words for .NET with this step-by-step guide. Enhance your documents with embedded content. |
| [Insert Ole Object In Word With Ole Package](insert-ole-object-with-ole-package/) | Learn how to insert OLE objects in Word documents using Aspose.Words for .NET. Follow our detailed step-by-step guide to embed files seamlessly. |
| [Insert Ole Object In Word Document As Icon](insert-ole-object-as-icon/) | Learn how to insert an OLE object as an icon in Word documents using Aspose.Words for .NET. Follow the step-by-step guide to enhance your documents. |
| [Insert Ole Object As Icon Using Stream](insert-ole-object-as-icon-using-stream/) | Learn how to insert an OLE object as an icon using a stream with Aspose.Words for .NET in a detailed, step-by-step tutorial. |
| [Read ActiveXControl Properties From Word File](read-active-xcontrol-properties/) | Learn how to read ActiveX control properties from Word files using Aspose.Words for .NET in a step-by-step guide. Enhance your document automation skills. |
| [Create Word Document with ActiveX Button – C# Guide](create-word-document-with-activex-button-c-guide/) | Learn how to create a Word document with an ActiveX button using C# and Aspose.Words for .NET in this step-by-step tutorial. |
| [How to create ActiveX command button in Word using C#](how-to-create-activex-command-button-in-word-using-c/) | Learn how to create an ActiveX command button in a Word document using C# and Aspose.Words for .NET with a step-by-step guide. |
| [How to create Word document C# with an ActiveX command button](how-to-create-word-document-c-with-an-activex-command-button/) | Learn how to create a Word document in C# with an ActiveX command button using Aspose.Words for .NET in a step‑by‑step guide. |
| [How to insert ActiveX button in a Word document (C#)](how-to-insert-activex-button-in-a-word-document-c/) | Learn how to insert an ActiveX button in a Word document using C# and Aspose.Words for .NET in a step‑by‑step guide. |
