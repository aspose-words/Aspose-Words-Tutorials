---
category: general
date: 2026-11-28
description: 使用 C# 中的 DocumentBuilder 插入圖形，以在 DOCX 檔案中建立群組圖形。請參考此一步一步的 Aspose.Words
  教學，內含完整程式碼。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: zh-hant
lastmod: 2026-11-28
og_description: 使用 C# 中的 DocumentBuilder 插入形狀，以在 DOCX 檔案中建立群組矩形形狀。了解完整程式碼、每個步驟的重要性，以及如何擴充它。
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: 使用 DocumentBuilder 在 C# 中插入形狀 – 完整指南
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
title: 如何在 C# 中使用 DocumentBuilder 插入形狀
url: /zh-hant/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 DocumentBuilder 在 C# 中插入形狀

如果您需要在 .docx 檔案中 **使用 DocumentBuilder 插入形狀**，本教學將向您展示如何使用 Aspose.Words for .NET 完成此操作。無論您是產生合約、報告，或是自訂圖表，您都會學會建立群組形狀、加入矩形，並儲存結果──只需幾行簡潔的 C# 程式碼。

只要了解 **DocumentBuilder**、**GroupShape** 與個別 **Rectangle shape** 之間的關係，操作形狀就會變得相當直接。閱讀完本指南後，您將擁有可重複使用的程式碼片段，了解每一次呼叫的原因，並能將此模式套用到其他形狀類型。

## 前置條件

在開始之前，請確保您已具備：

* 已安裝 .NET 6.0（或更新版本）。
* 有效的 Aspose.Words for .NET 授權或暫時的評估授權。
* 基本的 C# 與 Visual Studio（或您慣用的 IDE）使用經驗。

不需要除 `Aspose.Words` 之外的其他 NuGet 套件。

## 本教學涵蓋內容

* 建立空白 `Document` 與 `DocumentBuilder`。
* 插入作為容器的 **群組形狀**。
* 向容器中加入 **矩形形狀**。
* 將文件儲存至磁碟。
* 將此模式延伸至其他形狀類型。

您將看到完整、可執行的程式範例，並簡要說明每一步的目的。

## 步驟 1：設定專案並匯入命名空間

建立一個新的主控台專案，並加入 Aspose.Words 參考：

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

在 `Program.cs` 中匯入必要的命名空間：

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

這些命名空間讓您可以存取 `Document`、`DocumentBuilder` 以及與形狀相關的類別，以便在 **C# 中插入形狀**。

## 步驟 2：初始化文件與 DocumentBuilder

當您想 **使用 DocumentBuilder 插入形狀** 時，第一件事就是建立一個空白的 `Document`，並將 `DocumentBuilder` 附加於其上。Builder 提供流暢的 API 來加入內容，包括形狀。

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*為什麼這很重要*：`Document` 代表整個 Word 檔案的記憶體模型。`DocumentBuilder` 是填充該文件的主要 API。若沒有 Builder，您就無法呼叫 `InsertShape` 或 `InsertGroupShape`。

## 步驟 3：插入群組形狀作為容器

**群組形狀**可將多個繪圖物件聚合，使它們一起移動與縮放。這在組合圖表或需要將多個形狀視為單一單位時非常有用。

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` 會在目前游標位置回傳一個 `GroupShape` 物件，之後您可以調整其大小、位置或旋轉角度。

## 步驟 4：插入矩形形狀並加入群組

現在加入一個 **矩形形狀**──最常見的形狀類型之一。您可以將 `ShapeType.RECTANGLE` 替換為其他 `ShapeType`（例如 `ELLIPSE`、`POLYLINE`）以產生不同圖形。

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*為什麼使用 `AppendChild`*：矩形最初是建立在文件的主故事中，但我們希望它屬於群組。`AppendChild` 會將矩形移入群組的內部集合，確保它繼承群組的變換屬性。

您也可以設定填色、線條樣式或在矩形內加入文字：

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

這些可選設定示範了如何自訂形狀外觀。

## 步驟 5：儲存文件

最後，將文件寫入磁碟。`Save` 方法會自動產生 DOCX 檔案，包含所有群組形狀。

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

當您在 Microsoft Word 中開啟產生的檔案時，會看到一個包含淡藍色矩形且標示為「Demo」的單一群組物件。

## 完整、可執行的範例

以下是您可以直接複製、貼上並執行的完整程式碼，內含上述所有步驟與幾個說明性註解。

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

### 預期結果

執行程式後會產生 `GroupShape.docx`。開啟檔案會看到：

* 一個 **群組形狀**，內含一個 **矩形形狀**。
* 矩形尺寸為 100 pt × 50 pt，填色淡藍，邊框深藍，文字為「Demo」。
* 整個群組可一次選取，並可統一調整大小或旋轉，矩形會同步變化。

## 延伸此模式

### 新增更多形狀

您可以將其他形狀（例如 `ShapeType.Ellipse`）加入同一個 `GroupShape`：

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### 調整群組位置

在加入所有子形狀後，您可能想移動整個群組：

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### 使用其他形狀類型

Aspose.Words 支援多種 `ShapeType`，如 `ShapeType.Line`、`ShapeType.Arrow`、`ShapeType.Picture`。只要將 `ShapeType.Rectangle` 換成其他列舉成員，即可得到不同的視覺效果。

## 常見問題與專業提示

| 問題 | 為什麼會發生 | 解決方式 |
|------|--------------|----------|
| 形狀出現在錯誤的頁面 | 在插入群組前 Builder 的游標已被移動 | 呼叫 `builder.MoveToDocumentEnd()` 或在 `InsertGroupShape` 前設定 `builder.CurrentParagraph`。 |
| 群組中不包含形狀 | 在群組之後呼叫 `InsertShape`，卻忘記使用 `AppendChild` | 必須使用 `groupShape.AppendChild(shape)` 來將形狀附加至群組。 |
| 儲存的檔案損毀 | 缺少授權導致評估水印截斷檔案 | 套用有效授權 (`License license = new License(); license.SetLicense("Aspose.Words.lic");`)。 |

## 結論

您現在已掌握如何 **使用 DocumentBuilder 插入形狀**，在 Word 文件中建立群組圖形的完整流程。完整解決方案會建立 `GroupShape`、加入 `Rectangle shape`、自訂外觀，最後儲存檔案。接下來，您可以嘗試其他形狀類型、建立多個群組，或動態調整位置，以滿足各種文件產生需求。

---

*下一步*：探索 **群組形狀** 的變換（旋轉、縮放）、在群組內嵌入 **圖片**，或透過組合多個形狀產生流程圖式圖表。所有這些皆建立在本教學示範的 **Aspose.Words DocumentBuilder** 基礎上。

## 接下來該學什麼？

以下教學與本指南緊密相關，能進一步深化您對 API 的運用，並提供其他實作方式的完整範例與步驟說明。

- [如何使用 Aspose.Words DocumentBuilder 在 C# 中插入形狀並群組多個形狀](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [在 Word 文件中使用 Aspose.Words for .NET 建立群組形狀](/words/english/net/working-with-shapes/add-group-shape/)
- [在 Aspose.Words for .NET 中使用 DocumentBuilder 插入內容](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}