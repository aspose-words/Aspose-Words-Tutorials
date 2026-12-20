---
category: general
date: 2026-12-20
description: 快速在 C# 中執行郵件合併——學習載入 Word 範本、填入資料，並在數分鐘內自動完成合併。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- execute mail merge
- mail merge word document
- load word template
- fill word template
- automate word merge
language: zh-hant
lastmod: 2026-12-20
og_description: 在 C# 中執行合併列印，載入 Word 範本，填入資料，並自動化合併過程。請跟隨逐步指南，獲得完整可執行的解決方案。
og_image_alt: Screenshot of a C# console app performing a Word mail merge
og_title: 在 C# 中執行合併列印 – 載入、填寫並自動化 Word 範本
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
title: How to execute mail merge in C# using a Word template
url: /zh-hant/net/working-with-fields/how-to-execute-mail-merge-in-c-using-a-word-template/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中使用 Word 範本執行合併列印

如果您需要在 .NET 應用程式中**執行合併列印**，本指南將示範如何**載入 Word 範本**、使用 `DataTable` 填入資料，並僅用幾行程式碼**自動化 word 合併**。無論是產生個人化信件、發票或證書，這裡示範的模式皆適用於任何**mail merge word document**。

您將完成本教學，得到一個完整、可直接執行的程式，從範本產生合併後的 `.docx` 檔案。唯一的前置條件是最近的 .NET SDK 與 Aspose.Words for .NET 函式庫。

## 您將學到

* 如何安全地**載入 word 範本**檔案。  
* 如何使用 `DataTable` **填入 word 範本**欄位。  
* 如何使用內建的 `Document.MailMerge` API **執行合併列印**。  
* 如何為批次處理或排程工作**自動化 word 合併**。  
* 處理邊緣情況的技巧，例如缺少欄位或大型資料集。

### 前置條件

| 需求 | 原因 |
|-------------|--------|
| .NET 6.0 或更新版本 | 提供現代語言功能與長期支援。 |
| Aspose.Words for .NET (NuGet `Aspose.Words`) | 提供 `Document` 類別與合併列印功能。 |
| Word 範本 (`template.docx`)，內含如 `«FirstName»` 與 `«LastName»` 的合併欄位 | 作為**mail merge word document**的來源。 |
| 基本的 C# 知識 | 需要了解程式流程。 |

> **專業提示：**將您的範本放在專案內的資料夾中，並將其 *Copy to Output Directory* 屬性設定為 *Copy always*；這可確保路徑在 Visual Studio 以及發佈後皆能正常運作。

## 使用 Aspose.Words 執行合併列印

此解決方案的核心是一個五步流程，對應下方的程式碼片段。每一步皆有說明，並附上完整、可執行的程式。

### 步驟 1 – 載入 Word 範本

```csharp
using Aspose.Words;
using System.IO;

// Step 1: Load the template document that contains merge fields
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

*為什麼重要*：載入範本會建立一個記憶體中的 `Document` 物件，代表 **mail merge word document**。若找不到檔案，Aspose.Words 會拋出 `FileNotFoundException`，因此使用 `Path.Combine` 搭配 `AppContext.BaseDirectory` 可確保路徑可靠。

### 步驟 2 – 建立並填充 `DataTable`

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

*為什麼重要*：`DataTable` 作為**fill word template**操作的資料來源。欄位名稱必須與範本中的合併欄位名稱完全相同；否則，該欄位在輸出時不會被更改。

### 步驟 3 – 執行合併列印

```csharp
// Step 3: Perform the mail merge using the prepared DataTable
doc.MailMerge.Execute(dataTable);
```

當您**執行合併列印**時，Aspose.Words 會遍歷每個 `DataRow`，替換相應的合併欄位，並將結果寫回 `doc`。若任何欄位名稱在範本中不存在，該方法會拋出 `ArgumentException`，協助您提前發現不匹配。

### 步驟 4 – 儲存合併結果

```csharp
// Step 4: Save the merged document to a new file
string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
doc.Save(outputPath);
```

儲存文件會將**automate word merge**的輸出寫入磁碟。產生的檔案是一個連續的文件，所有列依序合併。如果需要每列產生獨立檔案，您可以遍歷列並在每次迭代時複製範本（請參閱下方「進階情境」）。

### 步驟 5 – 驗證操作

```csharp
Console.WriteLine($"Merged document saved to: {outputPath}");
```

主控台訊息會確認合併成功，並告訴您檔案所在位置。

## 載入 Word 範本 – 最佳實踐

* **絕對路徑 vs. 相對路徑** – 使用 `Path.Combine(AppContext.BaseDirectory, "template.docx")` 以確保部署可靠。  
* **編碼** – 範本必須是有效的 Open XML `.docx`。亦支援二進位 `.doc` 檔案，但可能需要轉換。  
* **唯讀保護** – 若範本為唯讀，Aspose.Words 仍能載入，但請確保輸出路徑指向可寫入的位置。

```csharp
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

## 使用動態資料填充 Word 範本

除了簡單的 `DataTable`，您也可以提供一組普通的 CLR 物件集合。Aspose.Words 會自動將屬性名稱對映到合併欄位。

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

當您的資料來源於 ORM（例如 Entity Framework）時，此方式感覺更自然。

## 為批次工作自動化 word 合併

當您需要每晚產生數千封個人化信件時，可將合併邏輯封裝於背景服務或排程的 Azure Function 中。重點如下：

* **重複使用範本** – 只載入一次，然後在每次迭代時複製，以避免重複 I/O。  
* **串流輸出** – 使用 `MemoryStream`，在結果直接發送至電子郵件或雲端儲存時避免磁碟 I/O。  
* **處理缺少欄位** – 設定 `doc.MailMerge.UseNonMergeFields = true` 以保留未知欄位不變，或將其記錄下來以便稍後修正。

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

## 完整可執行範例

將以下程式碼複製到新的 `.NET 6` 主控台專案中，加入 `Aspose.Words` NuGet 套件，並將 `template.docx` 檔案放置於專案根目錄。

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

**預期輸出**

```
Merged document saved to: C:\YourProject\bin\Debug\net6.0\merged.docx
```

開啟 `merged.docx` – 您會看到兩封信件，分別給 **John Doe** 與 **Jane Smith**，每個合併欄位皆已相應取代。

## 常見問題與邊緣案例處理

| 問題 | 答案 |
|----------|--------|
| *如果範本中缺少合併欄位會怎樣？* | `doc.MailMerge.Execute` 會拋出 `ArgumentException`。先驗證欄位名稱，或設定 `doc.MailMerge.UseNonMergeFields = true` 以忽略缺少的欄位。 |
| *我可以合併圖片或富內容嗎？* | 可以。實作 `doc.MailMerge.FieldMergingCallback`，並在回呼中呼叫 `DocumentBuilder.InsertImage`。 |
| *如何為每列產生獨立檔案？* | 遍歷 `DataTable.Rows`，為每列複製原始 `Document`，對該單一列執行合併，並以唯一檔名呼叫 `Save`。 |
| *合併列印是執行緒安全的嗎？* | `Document` 類別**不是**執行緒安全的。每個執行緒建立獨立的 `Document` 實例，或使用鎖定保護合併。 |

## 結論

您現在已了解如何在 C# 中**執行合併列印**，透過載入 Word 範本、填入資料，並**自動化 word 合併**以支援單一文件與批次情境。接下來您可以嘗試使用自訂回呼處理圖片、將輸出串流至雲端服務，或將此邏輯整合至背景工作者，以進行大規模文件產生。祝開發順利！

## 接下來該學什麼？

以下教學涵蓋與本指南緊密相關的主題，建立在此處示範的技巧之上。每個資源皆提供完整可運作的程式碼範例與逐步說明，協助您掌握更多 API 功能，並在自己的專案中探索替代實作方式。

- [如何在 C# 中合併列印並將 DOCX 轉換為 PDF – 完整 Aspose 指南](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [在 Word 文件中移動至合併欄位](/words/english/net/add-content-using-documentbuilder/move-to-merge-field/)
- [在合併列印時插入文件](/words/english/net/clone-and-combine-documents/insert-document-at-mail-merge/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}