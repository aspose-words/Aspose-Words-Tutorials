---
category: general
date: 2026-12-01
description: 學習如何在 Word 中使用 Aspose.Words C# 進行形狀分組。本分步指南涵蓋形狀的建立、分組以及文件的儲存。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: zh-hant
lastmod: 2026-12-01
og_description: 如何使用 Aspose.Words C# 在 Word 中對形狀進行分組。請參考本教學，程式化地建立矩形、圓形，並將它們分組。
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: 如何在 Word 中使用 Aspose.Words 對圖形進行分組 – 完整 C# 指南
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  headline: How to group shapes in Word using Aspose.Words C#
  type: TechArticle
- description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  name: How to group shapes in Word using Aspose.Words C#
  steps:
  - name: 3.1 Rectangle shape
    text: '```csharp // Create a rectangle with explicit size Shape rectangle = new
      Shape(doc, ShapeType.Rectangle) { Width = 200, // points; 1 point = 1/72 inch
      Height = 100, // Optional: give it a visible border and fill color StrokeColor
      = System.Drawing.Color.Black, FillColor = System.Drawing.Color.LightGr'
  - name: 3.2 Circle (ellipse) shape
    text: '```csharp // Create an ellipse that will look like a perfect circle because
      width == height Shape circle = new Shape(doc, ShapeType.Ellipse) { Width = 100,
      Height = 100, Left = 50, // Horizontal offset relative to the rectangle StrokeColor
      = System.Drawing.Color.DarkBlue, FillColor = System.Drawing.'
  - name: What the group does
    text: '* All child shapes move together when you drag the group in Word. * Resizing
      the group proportionally scales each child. * You can still access individual
      members via `group.GetChildNodes(NodeType.Shape, true)` if you need fine‑grained
      control later.'
  - name: Expected output
    text: 'Running the program prints a confirmation line such as:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: 如何在 Word 中使用 Aspose.Words C# 進行圖形分組
url: /zh-hant/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Word 中使用 Aspose.Words C# 進行圖形分組

如果您需要在報告、傳單或自動化文件中 **how to group shapes in Word**，本指南提供即時可執行的解決方案。使用 Aspose.Words C# API，您可以建立任意組合的矩形、橢圓或自訂圖形，然後將它們合併為單一的群組圖形，像一個整體般運作。

將圖形分組可簡化定位、調整大小以及套用整體格式化——正如您在 Word 介面手動選取多個物件時的預期。接下來的章節，我們將逐步說明每個步驟、解釋每個呼叫的意義，並展示完整、可執行的程式碼。

您還將看到 **Aspose.Words shape grouping** 功能如何與 **C# Word shape API** 結合、如何使用 **InsertGroupShape method**，以及在處理巢狀群組或不同文件格式等邊緣案例時需要注意的事項。

## 前置條件

* .NET 6.0（或更新版本）已安裝 – Aspose.Words 支援 .NET Standard 2.0+。
* 有效的 Aspose.Words 授權（或免費評估金鑰），以避免浮水印。
* Visual Studio 2022（或任何 C# IDE），用於建置與執行範例。
* 具備 C# 語法與 Word 物件模型的基本認識。

除了 `Aspose.Words` 之外，無需其他 NuGet 套件。

## 步驟 1：設定專案並匯入命名空間

Create a new console project and add the Aspose.Words package:

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

Then open `Program.cs` and add the required `using` directives:

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

這些命名空間提供 **C# Word shape API**，讓您能建立、定位與分組圖形。

## 步驟 2：建立空白文件與 DocumentBuilder

`Document` 代表 Word 檔案，而 `DocumentBuilder` 提供一個流暢的介面，用於插入內容。

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*此處重要性*: Builder 會追蹤插入點，因此您加入的任何圖形都會出現在游標目前所在的位置。

## 步驟 3：定義各個圖形

### 3.1 矩形圖形

```csharp
// Create a rectangle with explicit size
Shape rectangle = new Shape(doc, ShapeType.Rectangle)
{
    Width = 200,   // points; 1 point = 1/72 inch
    Height = 100,
    // Optional: give it a visible border and fill color
    StrokeColor = System.Drawing.Color.Black,
    FillColor = System.Drawing.Color.LightGray
};
```

### 3.2 圓形（橢圓）圖形

```csharp
// Create an ellipse that will look like a perfect circle because width == height
Shape circle = new Shape(doc, ShapeType.Ellipse)
{
    Width = 100,
    Height = 100,
    Left = 50,                 // Horizontal offset relative to the rectangle
    StrokeColor = System.Drawing.Color.DarkBlue,
    FillColor = System.Drawing.Color.LightBlue
};
```

*此處重要性*: 設定 `Left` 會將圓形相對於矩形的原點定位，這決定了兩個圖形在分組後的重疊方式。

## 步驟 4：將圖形分組

Aspose.Words 提供 `InsertGroupShape` 方法，該方法接受 `Shape` 物件陣列，並回傳包含這些物件的新父層 `Shape`。

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### 群組的功能

* 在 Word 中拖曳群組時，所有子圖形會一起移動。
* 調整群組大小會比例性地縮放每個子圖形。
* 若日後需要細部控制，仍可透過 `group.GetChildNodes(NodeType.Shape, true)` 取得各個成員。

## 步驟 5：儲存文件

最後，將文件寫入磁碟。您可以選擇任何支援的格式（`.docx`、`.pdf`、`.html` 等），此處我們儲存為 Word 文件：

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

當您在 Microsoft Word 中開啟 `GroupShapeExample.docx` 時，會看到一個矩形與部分重疊的圓形，兩者皆被鎖定在同一個群組中。

## 完整、可執行範例

以下是完整的程式碼，您可以直接複製、貼上並執行，無需任何修改（授權若已有則另行設定）。

```csharp
using System;
using System.IO;
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize document and builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Create rectangle
        Shape rectangle = new Shape(doc, ShapeType.Rectangle)
        {
            Width = 200,
            Height = 100,
            StrokeColor = System.Drawing.Color.Black,
            FillColor = System.Drawing.Color.LightGray
        };

        // 3️⃣ Create circle (ellipse)
        Shape circle = new Shape(doc, ShapeType.Ellipse)
        {
            Width = 100,
            Height = 100,
            Left = 50,
            StrokeColor = System.Drawing.Color.DarkBlue,
            FillColor = System.Drawing.Color.LightBlue
        };

        // 4️⃣ Group them together
        Shape group = builder.InsertGroupShape(new[] { rectangle, circle });
        group.Title = "MyGroup";
        group.StrokeColor = System.Drawing.Color.DarkRed; // optional styling

        // 5️⃣ Save the file
        string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
        doc.Save(outputPath);
        Console.WriteLine($"Document saved to {outputPath}");
    }
}
```

### 預期輸出

執行程式後會印出類似以下的確認訊息：

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

開啟產生的 `.docx` 後，可看到如前述的圖形已正確分組。

## 常見問題與邊緣案例處理

| 問題 | 答案 |
|----------|--------|
| **我可以分組超過兩個圖形嗎？** | 可以。將任意數量的 `Shape` 物件傳入 `InsertGroupShape` 即可。 |
| **如果需要巢狀群組該怎麼做？** | 先建立一個群組，然後將該群組視為圖形，再傳入另一個 `InsertGroupShape` 呼叫中。 |
| **群組在較舊的 Word 版本（例如 Word 2003）中會正常運作嗎？** | Aspose.Words 以 Office Open XML 架構儲存群組，該格式受 Word 2007 以上版本支援。若是舊版 `.doc` 檔，必須先將文件轉換為較新的格式。 |
| **如何以程式方式取消群組？** | 遍歷 `group.GetChildNodes(NodeType.Shape, true)`，將每個子圖形重新插入文件，最後移除群組圖形。 |
| **大量群組會影響效能嗎？** | 分組本身開銷不大；效能問題僅在處理數千個圖形時才會顯現，此時建議簡化版面配置。 |

## 專業技巧：打造穩健的圖形分組

* **設定 `WrapType`** 給每個子圖形，若在分組後需要特定的文字環繞行為。
* **使用 `RelativeHorizontalPosition`** 與 **`RelativeVerticalPosition`**，使群組能根據頁面邊距或欄位自動調整。
* **套用透明填色**（`FillColor = System.Drawing.Color.Transparent`）給群組，若不希望背景色影響底層內容。
* **提前授權**：在建立任何文件之前呼叫 `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");`，以避免評估浮水印。

## 結論

在本教學中，您學會了使用 Aspose.Words C# 函式庫 **how to group shapes in Word**。我們說明了如何建立單一圖形、定位它們、使用 **InsertGroupShape method**，以及儲存結果。透過提供的程式碼，您現在可以自動化複雜的圖表製作、產生品牌化範本，或建立能將相關圖形保持在一起的動態報告。

接下來，您可以探索相關主題，例如 **在群組圖形中加入文字**、**套用動畫效果**，或 **將群組文件匯出為 PDF**——這些皆可透過相同的 **Aspose.Words shape grouping** API 完成。

祝程式開發順利，歡迎盡情嘗試不同的圖形、顏色與群組層級，以符合您的文件自動化需求！

## 接下來該學什麼？

以下教學涵蓋與本指南緊密相關的主題，進一步延伸所示技巧。每篇資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通更多 API 功能，並在自己的專案中探索其他實作方式。

- [使用 Aspose.Words for .NET 在 Word 文件中建立群組圖形](/words/english/net/working-with-shapes/add-group-shape/)
- [如何使用 Aspose.Words DocumentBuilder 在 C# 中插入圖形並分組多個圖形](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [使用 Aspose.Words 在 Word 中分組圖形 – 完整 C# 指南](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}