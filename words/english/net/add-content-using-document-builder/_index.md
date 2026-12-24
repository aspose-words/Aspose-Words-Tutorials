---
title: Insert Content Using DocumentBuilder in Aspose.Words for .NET
weight: 10
limit:
description: Learn how to insert content using the DocumentBuilder API in Aspose.Words for .NET. Insert text, images, tables, and shapes into Word documents with step‑by‑step guidance.
keywords:
url: /net/add-content-using-document-builder/
---

## Introduction
 
Aspose.Words for .NET empowers developers to effortlessly create and manipulate Word documents programmatically. Using the powerful DocumentBuilder class, you can add various types of content, including text, images, tables, and shapes, with precision and flexibility. Whether you’re building reports, generating invoices, or crafting templates, DocumentBuilder provides an intuitive way to format and structure your documents dynamically.  

This guide delves into the versatility of the DocumentBuilder class, covering its key functionalities step by step. Learn how to add rich content to your documents, apply custom styles, and even manage complex layouts. With practical examples and clear explanations, you’ll master how to use DocumentBuilder to streamline your document generation tasks in no time.

```csharp
// Create a new document and insert text using DocumentBuilder
var doc = new Aspose.Words.Document();
var builder = new Aspose.Words.DocumentBuilder(doc);
builder.Writeln("Hello, Aspose.Words!");
doc.Save("Sample.docx");
```
