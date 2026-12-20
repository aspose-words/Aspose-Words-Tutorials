---
category: general
date: 2026-12-20
description: 快速在 C# 中执行邮件合并——学习加载 Word 模板、填充数据，并在几分钟内实现合并自动化。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- execute mail merge
- mail merge word document
- load word template
- fill word template
- automate word merge
language: zh
lastmod: 2026-12-20
og_description: 在 C# 中执行邮件合并，加载 Word 模板，填充数据并自动化合并。按照分步指南获取完整可运行的解决方案。
og_image_alt: Screenshot of a C# console app performing a Word mail merge
og_title: 在 C# 中执行邮件合并——加载、填充并自动化 Word 模板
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
title: 如何在 C# 中使用 Word 模板执行邮件合并
url: /zh/net/working-with-fields/how-to-execute-mail-merge-in-c-using-a-word-template/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中使用 Word 模板执行邮件合并

如果您需要在 .NET 应用程序中**执行邮件合并**，本指南将向您展示如何**加载 Word 模板**、使用 `DataTable` 填充它，并仅用几行代码**自动化 word 合并**。无论您是生成个性化信函、发票还是证书，此示例适用于任何**邮件合并 Word 文档**。

您将在本教程结束时获得一个完整、可直接运行的程序，它可以从模板创建合并后的 `.docx` 文件。唯一的前提条件是最近的 .NET SDK 和 Aspose.Words for .NET 库。

## 您将学到的内容

* 如何安全地**加载 word 模板**文件。  
* 如何使用 `DataTable` **填充 word 模板**字段。  
* 如何使用内置的 `Document.MailMerge` API **执行邮件合并**。  
* 如何为批处理或计划任务**自动化 word 合并**。  
* 处理边缘情况的技巧，例如缺少字段或大数据集。

### 前提条件

| 需求 | 原因 |
|------|------|
| .NET 6.0 or later | 提供现代语言特性和长期支持。 |
| Aspose.Words for .NET (NuGet `Aspose.Words`) | 提供 `Document` 类和邮件合并功能。 |
| A Word template (`template.docx`) containing merge fields like `«FirstName»` and `«LastName»` | 作为 **mail merge word document** 的来源。 |
| Basic C# knowledge | 需要了解代码流程。 |

> **专业提示：** 将模板放在项目的文件夹中，并将其 *Copy to Output Directory* 属性设置为 *Copy always*；这可确保路径在 Visual Studio 中以及发布后均能正常工作。

## 使用 Aspose.Words 执行邮件合并

解决方案的核心是一个五步流程，下面的代码片段即为其映射。每一步都有解释，随后提供完整的可运行程序。

### 步骤 1 – 加载 Word 模板

```csharp
using Aspose.Words;
using System.IO;

// Step 1: Load the template document that contains merge fields
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

*为什么重要*：加载模板会创建一个内存中的 `Document` 对象，代表 **mail merge word document**。如果找不到文件，Aspose.Words 会抛出 `FileNotFoundException`，因此使用 `Path.Combine` 与 `AppContext.BaseDirectory` 可以确保路径可靠。

### 步骤 2 – 创建并填充 `DataTable`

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

*为什么重要*：`DataTable` 充当 **fill word template** 操作的数据源。列名必须与模板中的合并字段名称完全匹配；否则，输出中该字段保持不变。

### 步骤 3 – 执行邮件合并

```csharp
// Step 3: Perform the mail merge using the prepared DataTable
doc.MailMerge.Execute(dataTable);
```

当您**执行邮件合并**时，Aspose.Words 会遍历每个 `DataRow`，替换相应的合并字段，并将结果写回 `doc`。如果模板中不存在某列名，该方法会抛出 `ArgumentException`，帮助您提前捕获不匹配。

### 步骤 4 – 保存合并结果

```csharp
// Step 4: Save the merged document to a new file
string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
doc.Save(outputPath);
```

保存文档会将 **automate word merge** 的输出写入磁盘。生成的文件包含一个连续的文档，所有行依次合并。如果需要为每行生成单独的文件，可以遍历行并在每次迭代时克隆模板（请参见下文的“高级场景”部分）。

### 步骤 5 – 验证操作

```csharp
Console.WriteLine($"Merged document saved to: {outputPath}");
```

控制台信息确认合并成功，并告知文件所在位置。

## 加载 Word 模板 – 最佳实践

* **绝对路径 vs. 相对路径** – 使用 `Path.Combine(AppContext.BaseDirectory, "template.docx")` 以实现可靠部署。  
* **编码** – 模板必须是有效的 Open XML `.docx`。也支持二进制 `.doc` 文件，但可能需要转换。  
* **只读保护** – 即使模板为只读，Aspose.Words 仍能加载，但请确保输出路径指向可写位置。

```csharp
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

## 使用动态数据填充 Word 模板

除了简单的 `DataTable`，您还可以提供一组普通的 CLR 对象集合。Aspose.Words 会自动将属性名称映射到合并字段。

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

当数据来源于诸如 Entity Framework 的 ORM 时，这种方式更为自然。

## 为批处理作业自动化 word 合并

当您需要每晚生成数千封个性化信函时，可将合并逻辑封装在后台服务或计划的 Azure Function 中。关键点如下：

* **复用模板** – 只加载一次，然后在每次迭代时克隆，以避免重复 I/O。  
* **流式输出** – 使用 `MemoryStream`，当结果直接发送至电子邮件或云存储时可避免磁盘 I/O。  
* **处理缺失字段** – 设置 `doc.MailMerge.UseNonMergeFields = true` 可保持未知字段不变，或记录日志以便后续修正。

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

## 完整可运行示例

将以下代码复制到新的 `.NET 6` 控制台项目中，添加 `Aspose.Words` NuGet 包，并在项目根目录放置 `template.docx` 文件。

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

**预期输出**

```
Merged document saved to: C:\YourProject\bin\Debug\net6.0\merged.docx
```

打开 `merged.docx` – 您会看到两封信件，一封给 **John Doe**，另一封给 **Jane Smith**，其中的合并字段已相应替换。

## 常见问题与边缘情况处理

| 问题 | 答案 |
|------|------|
| *如果模板中缺少合并字段怎么办？* | `doc.MailMerge.Execute` 会抛出 `ArgumentException`。请先验证列名，或设置 `doc.MailMerge.UseNonMergeFields = true` 以忽略缺失的字段。 |
| *我可以合并图像或富内容吗？* | 可以。实现 `doc.MailMerge.FieldMergingCallback` 并在回调中调用 `DocumentBuilder.InsertImage`。 |
| *如何为每行生成单独的文件？* | 遍历 `DataTable.Rows`，为每行克隆原始 `Document`，对该单行执行合并，并使用唯一文件名调用 `Save`。 |
| *合并操作是线程安全的吗？* | `Document` 类**不是**线程安全的。为每个线程创建单独的 `Document` 实例，或使用锁来保护合并。 |

## 结论

您现在已经了解如何在 C# 中通过加载 Word 模板、填充数据来**执行邮件合并**，并为单文档和批处理场景**自动化 word 合并**。接下来，您可以尝试使用自定义回调处理图像、将输出流式传输到云服务，或将此逻辑集成到后台工作者中，以实现大规模文档生成。祝编码愉快！

## 接下来您应该学习什么？

以下教程涵盖与本指南技术密切相关的主题，构建在本指南演示的技巧之上。每个资源都包含完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能并在项目中探索替代实现方案。

- [如何在 C# 中进行邮件合并并将 DOCX 转换为 PDF – 完整 Aspose 指南](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [在 Word 文档中移动到合并字段](/words/english/net/add-content-using-documentbuilder/move-to-merge-field/)
- [在邮件合并时插入文档](/words/english/net/clone-and-combine-documents/insert-document-at-mail-merge/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}