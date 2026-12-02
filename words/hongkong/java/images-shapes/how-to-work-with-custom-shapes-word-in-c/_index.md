---
category: general
date: 2026-12-01
description: 學習如何在 C# 中使用 Word 的自訂形狀來插入矩形形狀、將多個形狀分組，以及在 Word 文件中隱藏形狀。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: zh-hant
lastmod: 2026-12-01
og_description: 在 C# 中的自訂形狀 Word 可讓您插入矩形形狀、將多個形狀分組，並僅用幾行程式碼隱藏 Word 形狀。
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: 在 C# 中的 Word 自訂形狀 – 插入、群組與隱藏形狀
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  headline: How to work with custom shapes word in C#
  type: TechArticle
- description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  name: How to work with custom shapes word in C#
  steps:
  - name: Adding more than two shapes
    text: You can append any number of shapes to a `GroupShape`. Just call `groupShape.AppendChild`
      for each new shape. Keep in mind that each child must be created with the same
      `DocumentBuilder` instance; otherwise, you’ll receive an `ArgumentException`.
  - name: Changing visibility after saving
    text: If you need to reveal a hidden shape later, load the document, locate the
      group, and set `Hidden = false`.
  - name: Positioning shapes relative to text
    text: By default, inserted shapes are anchored to the paragraph where the builder
      is positioned. To anchor them to a specific page or margin, adjust the `RelativeHorizontalPosition`
      and `RelativeVerticalPosition` properties.
  - name: Compatibility with older Word versions
    text: Aspose.Words writes the modern Open XML format, which Word 2007 and later
      can read. If you need to support Word 2003, save the document as `.doc` instead
      of `.docx`. The shape APIs remain the same.
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: 如何在 C# 中使用 Word 的自訂形狀
url: /zh-hant/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中使用 custom shapes word

如果您需要在 .docx 檔案中處理 custom shapes word，本指南將示範完整流程。您將學會如何插入矩形、將多個形狀群組，以及使用 Aspose.Words for .NET 隱藏 Word 形狀。

在 Word 文件中建立與管理形狀常常感覺像是獨立的 UI 工作，但程式化控制可讓結果可重複、可自動化。本教學涵蓋從專案設定到可完整執行的範例所需的一切。

## 前置條件

開始之前，請確保您已具備：

* 已安裝 .NET 6.0 SDK 或更新版本  
* Visual Studio 2022（或任何支援 .NET 的 IDE）  
* Aspose.Words for .NET 授權（免費試用版可用於測試）  

您還需要參考 `Aspose.Words` NuGet 套件：

```bash
dotnet add package Aspose.Words
```

## 使用 C# 在 Word 中建立自訂形狀

第一步是建立新的 `Document` 物件與 `DocumentBuilder`。Builder 提供在文件任意位置放置形狀的方法。

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // Step 1: Create a new document and a DocumentBuilder to edit it.
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`Document` 類別代表整個 .docx 檔案，而 `DocumentBuilder` 則像游標一樣，讓您新增段落、表格與形狀。

## 插入矩形形狀

為了示範 **insert rectangle shape**，呼叫 `InsertShape` 並傳入 `ShapeType.Rectangle`。此方法接受形狀類型以及寬度/高度（單位為點，1 pt = 1/72 英吋）。

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

矩形現在位於目前頁面上。若有需要，可稍後調整其 `Left` 與 `Top` 屬性以移動位置。

## 插入橢圓形（可選）

矩形的常見伴隨形狀是橢圓。插入橢圓的方式與前述相同。

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

兩個形狀都是獨立的物件，您可以分別操作。

## 群組多個形狀

當您想將多個形狀視為單一單元時，可 **how to group shapes**，方法是建立 `GroupShape`。群組充當容器，對群組套用的任何變換都會影響所有子形狀。

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

此時矩形與橢圓已 **group multiple shapes** 成為一個群組。您可以一次旋轉、調整大小或移動整個群組。

## 隱藏 Word 形狀

有時您需要形狀存在於文件結構中，但對讀者不可見。`Hidden` 屬性實作 **hide word shape**。

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

當 `Hidden` 為 `true` 時，形狀不會出現在渲染後的文件中，但仍保留於 XML 中。這對於儲存後續程式碼會顯示的中繼資料或佔位符非常有用。

## 儲存包含群組形狀的文件

最後，將文件寫入磁碟。檔案將包含隱藏的群組，您可在 Microsoft Word 中開啟並切換「顯示隱藏文字」(File → Options → Display) 以驗證。

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

執行程式後會在輸出資料夾產生 `GroupedShapes.docx`。開啟檔案時不會看到可見的形狀，因為群組已隱藏，但 XML 仍參考矩形與橢圓。

![Custom shapes word example](https://example.com/images/custom-shapes-word.png "Custom shapes word example")

*此螢幕截圖說明了隱藏的群組（僅在啟用隱藏文字時可見）。*

## 常見變化與邊緣案例

### 加入超過兩個形狀

您可以將任意數量的形狀加入 `GroupShape`。只需對每個新形狀呼叫 `groupShape.AppendChild`。請記得每個子形狀必須使用相同的 `DocumentBuilder` 實例建立，否則會拋出 `ArgumentException`。

### 儲存後變更可見性

若日後需要顯示隱藏的形狀，可載入文件、定位群組，然後將 `Hidden = false`。

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### 形狀相對於文字的定位

預設情況下，插入的形狀會錨定在 Builder 所在的段落。若要將其錨定至特定頁面或邊距，請調整 `RelativeHorizontalPosition` 與 `RelativeVerticalPosition` 屬性。

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### 與較舊 Word 版本的相容性

Aspose.Words 會寫入現代 Open XML 格式，Word 2007 及之後的版本皆可讀取。若需支援 Word 2003，請將文件儲存為 `.doc` 而非 `.docx`。形狀 API 保持不變。

## 實用小技巧

* **專業提示：** 當您希望形狀浮於文字之上且不影響版面配置時，將 `Shape.WrapType = WrapType.None`。  
* **注意事項：** 將已在群組中的同一形狀實例再次加入群組會拋出 `InvalidOperationException`。請在加入前建立全新的形狀實例。  
* **效能說明：** 群組大量形狀會增加檔案大小，因為每個形狀的幾何資訊會分別儲存。若只需要視覺上的合成，考慮使用單一複雜路徑的形狀取代群組。

## 完整原始碼清單

以下是可直接執行的完整程式碼。將其複製到新的 Console 專案、還原 NuGet 套件，然後執行。

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace CustomShapesWordDemo
{
    class Program
    {
        static void Main()
        {
            // Create a new document and a DocumentBuilder.
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // Insert a rectangle shape (100 pt × 50 pt).
            Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            rectangleShape.FillColor = System.Drawing.Color.LightBlue;
            rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;

            // Insert an ellipse shape (80 pt × 80 pt).
            Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
            ellipseShape.FillColor = System.Drawing.Color.LightCoral;
            ellipseShape.StrokeColor = System.Drawing.Color.Maroon;

            // Create a group shape and add both shapes to it.
            GroupShape groupShape = builder.InsertGroupShape();
            groupShape.AppendChild(rectangleShape);
            groupShape.AppendChild(ellipseShape);
            groupShape.Left = 100;
            groupShape.Top = 150;

            // Hide the entire group.
            groupShape.Hidden = true;

            // Save the document.
            doc.Save("GroupedShapes.docx");

            Console.WriteLine("Document created successfully.");
        }
    }
}
```

執行程式會產生 `GroupedShapes.docx`。在 Word 中開啟檔案時，除非顯示隱藏文字，否則不會看到任何可見形狀，證明 **hide word shape** 已如預期運作。

## 結論

您現在已掌握如何在 C# 中使用 **custom shapes word** 來插入矩形、**group multiple shapes**，以及在需要時 **hide word shape**。完整範例展示了一個實務工作流程，您可以將其套用到更複雜的文件產生情境，例如動態圖表、稍後填入資料的佔位符，或互動式範本。

**下一步**

* 探索其他形狀類型，如 `ShapeType.Polygon` 或 `ShapeType.Line`。  
* 結合群組形狀與內容控制項，建立可重複使用的範本。  
* 了解如何在保留形狀屬性的同時將文件匯出為 PDF。

歡迎自行實驗程式碼、調整尺寸，或在形狀內加入文字。精通 custom shapes word 將為您開啟超越純文字的高階 Word 自動化之門。祝開發順利！

## 您接下來應該學習什麼？

以下教學涵蓋與本指南技術緊密相關的主題，並提供完整可執行的程式碼範例與逐步說明，協助您掌握更多 API 功能或在專案中探索其他實作方式。

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create rectangle shape and group multiple shapes in C#](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [How to group shapes in Word using C# and Aspose.Words](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}