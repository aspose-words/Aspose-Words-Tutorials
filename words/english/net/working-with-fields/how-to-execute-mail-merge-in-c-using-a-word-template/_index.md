---
category: general
date: 2026-12-20
description: Execute mail merge in C# quickly – learn to load a Word template, fill
  it with data, and automate the merge in minutes.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- execute mail merge
- mail merge word document
- load word template
- fill word template
- automate word merge
language: en
lastmod: 2026-12-20
og_description: Execute mail merge in C# to load a Word template, fill it with data,
  and automate the merge. Follow the step‑by‑step guide for a complete, runnable solution.
og_image_alt: Screenshot of a C# console app performing a Word mail merge
og_title: Execute mail merge in C# – load, fill, and automate a Word template
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  headline: How to execute mail merge in C# using a Word template
  type: TechArticle
- description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  name: How to execute mail merge in C# using a Word template
  steps:
  - name: Prerequisites
    text: '| Requirement | Reason | |-------------|--------| | .NET 6.0 or later |
      Provides modern language features and long‑term support. | | Aspose.Words for
      .NET (NuGet `Aspose.Words`) | Supplies the `Document` class and mail‑merge functionality.
      | | A Word template (`template.docx`) containing merge field'
  - name: – Load the Word template
    text: '```csharp using Aspose.Words; using System.IO;'
  - name: – Create and populate a `DataTable`
    text: '```csharp using System.Data;'
  - name: – Execute the mail‑merge
    text: '```csharp // Step 3: Perform the mail merge using the prepared DataTable
      doc.MailMerge.Execute(dataTable); ```'
  - name: – Save the merged result
    text: '```csharp // Step 4: Save the merged document to a new file string outputPath
      = Path.Combine(AppContext.BaseDirectory, "merged.docx"); doc.Save(outputPath);
      ```'
  - name: – Verify the operation
    text: '```csharp Console.WriteLine($"Merged document saved to: {outputPath}");
      ```'
  type: HowTo
tags:
- C#
- Aspose.Words
- Document Automation
title: How to execute mail merge in C# using a Word template with Aspose.Words
url: /net/working-with-fields/how-to-execute-mail-merge-in-c-using-a-word-template/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to execute mail merge in C# using a Word template

If you need to **execute mail merge** in a .NET application, this guide shows you how to **load a Word template**, fill it with a `DataTable`, and **automate word merge** with just a few lines of code. Whether you are generating personalized letters, invoices, or certificates, the pattern demonstrated here works for any **mail merge word document**.

You’ll finish the tutorial with a complete, ready‑to‑run program that creates a merged `.docx` file from a template. The only prerequisites are a recent .NET SDK and the Aspose.Words for .NET library.

## What you’ll learn

* How to **load word template** files safely.  
* How to **fill word template** fields using a `DataTable`.  
* How to **execute mail merge** with the built‑in `Document.MailMerge` API.  
* How to **automate word merge** for batch processing or scheduled jobs.  
* Tips for handling edge cases such as missing fields or large data sets.

### Prerequisites

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 or later | Provides modern language features and long‑term support. |
| Aspose.Words for .NET (NuGet `Aspose.Words`) | Supplies the `Document` class and mail‑merge functionality. |
| A Word template (`template.docx`) containing merge fields like `«FirstName»` and `«LastName»` | The source of the **mail merge word document**. |
| Basic C# knowledge | Needed to understand the code flow. |

> **Pro tip:** Keep your template in a folder that is part of the project and set its *Copy to Output Directory* property to *Copy always*; this guarantees the path works both in Visual Studio and after publishing.

## Execute mail merge with Aspose.Words

The core of the solution is a five‑step flow that mirrors the code snippet below. Each step is explained, followed by a complete, runnable program.

### Step 1 – Load the Word template

```csharp
using Aspose.Words;
using System.IO;

// Step 1: Load the template document that contains merge fields
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

*Why this matters*: Loading the template creates an in‑memory `Document` object that represents the **mail merge word document**. If the file cannot be found, Aspose.Words throws a `FileNotFoundException`, so using `Path.Combine` with `AppContext.BaseDirectory` ensures a reliable path.

### Step 2 – Create and populate a `DataTable`

```csharp
using System.Data;

// Step 2: Build a DataTable that matches the merge fields
DataTable dataTable = new DataTable();
dataTable.Columns.Add("FirstName");
dataTable.Columns.Add("LastName");

// Add rows – each row becomes one merged document instance
dataTable.Rows.Add("John", "Doe");
dataTable.Rows.Add("Jane", "Smith");
```

*Why this matters*: The `DataTable` acts as the data source for the **fill word template** operation. Column names must exactly match the merge field names in the template; otherwise, the field remains unchanged in the output.

### Step 3 – Execute the mail‑merge

```csharp
// Step 3: Perform the mail merge using the prepared DataTable
doc.MailMerge.Execute(dataTable);
```

When you **execute mail merge**, Aspose.Words iterates over each `DataRow`, replaces the corresponding merge fields, and writes the result back into `doc`. The method throws an `ArgumentException` if any column name does not exist in the template, helping you catch mismatches early.

### Step 4 – Save the merged result

```csharp
// Step 4: Save the merged document to a new file
string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
doc.Save(outputPath);
```

Saving the document writes the **automate word merge** output to disk. The resulting file contains one continuous document with all rows merged sequentially. If you need separate files per row, you can loop over the rows and clone the template for each iteration (see the “Advanced scenario” section below).

### Step 5 – Verify the operation

```csharp
Console.WriteLine($"Merged document saved to: {outputPath}");
```

The console message confirms that the merge succeeded and tells you where to find the file.

## Load a Word template – best practices

* **Absolute vs. relative paths** – Use `Path.Combine(AppContext.BaseDirectory, "template.docx")` for reliable deployment.  
* **Encoding** – The template must be a valid Open XML `.docx`. Binary `.doc` files are also supported but may require conversion.  
* **Read‑only protection** – If the template is read‑only, Aspose.Words still loads it, but ensure the output path points to a writable location.

```csharp
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

## Fill the Word template with dynamic data

Beyond a simple `DataTable`, you can supply a collection of plain‑old‑CLR objects. Aspose.Words maps property names to merge fields automatically.

```csharp
public class Person
{
    public string FirstName { get; set; }
    public string LastName  { get; set; }
}

// Example usage
var people = new List<Person>
{
    new Person { FirstName = "Alice", LastName = "Brown" },
    new Person { FirstName = "Bob",   LastName = "White" }
};

Document doc = new Document(templatePath);
doc.MailMerge.Execute(people);
doc.Save(Path.Combine(AppContext.BaseDirectory, "merged_people.docx"));
```

This approach feels more natural when your data originates from an ORM such as Entity Framework.

## Automate word merge for batch jobs

When you need to generate thousands of personalized letters nightly, wrap the merge logic in a background service or a scheduled Azure Function. Key points:

* **Reuse the template** – Load it once, then clone it for each iteration to avoid repeated I/O.  
* **Stream the output** – Use `MemoryStream` to avoid disk I/O when the result is sent directly to email or cloud storage.  
* **Handle missing fields** – Set `doc.MailMerge.UseNonMergeFields = true` to keep unknown fields untouched, or log them for later correction.

```csharp
foreach (var person in people)
{
    // Clone the original template to keep it pristine
    Document clone = (Document)doc.Clone();

    // Execute the merge for a single record
    clone.MailMerge.Execute(new[] { person });

    // Write to a memory stream instead of a file
    using var stream = new MemoryStream();
    clone.Save(stream, SaveFormat.Docx);
    // Send `stream` to an email service or upload to Azure Blob Storage
}
```

## Complete runnable example

Copy the code below into a new `.NET 6` console project, add the `Aspose.Words` NuGet package, and place a `template.docx` file in the project root.

```csharp
using System;
using System.Data;
using System.IO;
using Aspose.Words;

namespace MailMergeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // Step 1: Load the Word template that contains merge fields
            // -----------------------------------------------------------------
            string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
            Document doc = new Document(templatePath);

            // -----------------------------------------------------------------
            // Step 2: Build the data source (DataTable) for the merge fields
            // -----------------------------------------------------------------
            DataTable dataTable = new DataTable();
            dataTable.Columns.Add("FirstName");
            dataTable.Columns.Add("LastName");
            dataTable.Rows.Add("John", "Doe");
            dataTable.Rows.Add("Jane", "Smith");

            // -----------------------------------------------------------------
            // Step 3: Execute the mail‑merge – this is where we *execute mail merge*
            // -----------------------------------------------------------------
            doc.MailMerge.Execute(dataTable);

            // -----------------------------------------------------------------
            // Step 4: Save the merged document – the result of the *automate word merge* step
            // -----------------------------------------------------------------
            string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
            doc.Save(outputPath);

            // -----------------------------------------------------------------
            // Step 5: Verify the operation
            // -----------------------------------------------------------------
            Console.WriteLine($"Merged document saved to: {outputPath}");
        }
    }
}
```

**Expected output**

```
Merged document saved to: C:\YourProject\bin\Debug\net6.0\merged.docx
```

Open `merged.docx` – you’ll see two letters, one for **John Doe** and another for **Jane Smith**, each with the merge fields replaced accordingly.

## Common questions and edge‑case handling

| Question | Answer |
|----------|--------|
| *What if a merge field is missing in the template?* | `doc.MailMerge.Execute` throws an `ArgumentException`. Validate column names first, or set `doc.MailMerge.UseNonMergeFields = true` to ignore missing fields. |
| *Can I merge images or rich content?* | Yes. Implement `doc.MailMerge.FieldMergingCallback` and call `DocumentBuilder.InsertImage` inside the callback. |
| *How do I generate separate files per row?* | Loop through `DataTable.Rows`, clone the original `Document` for each row, execute the merge for that single row, and call `Save` with a unique filename. |
| *Is the merge thread‑safe?* | The `Document` class is **not** thread‑safe. Create a separate `Document` instance per thread or protect the merge with a lock. |

## Conclusion

You now know how to **execute mail merge** in C# by loading a Word template, filling it with data, and **automating word merge** for both single‑document and batch scenarios. From here you can experiment with custom callbacks for images, stream the output to cloud services, or integrate the logic into background workers for large‑scale document generation. Happy coding!

## What should you learn next?

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step‑by‑step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to Mail Merge and Convert DOCX to PDF in C# – Complete Aspose Guide]([How to Mail Merge and Convert DOCX to PDF in C# – Complete Aspose Guide]({{< relref "../../basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/_index.md" >}}))
- [Move To Merge Field In Word Document]([Move To Merge Field In Word Document]({{< relref "../../add-content-using-documentbuilder/move-to-merge-field/_index.md" >}}))
- [Insert Document At Mail Merge]([Insert Document At Mail Merge]({{< relref "../../clone-and-combine-documents/insert-document-at-mail-merge/_index.md" >}}))

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}