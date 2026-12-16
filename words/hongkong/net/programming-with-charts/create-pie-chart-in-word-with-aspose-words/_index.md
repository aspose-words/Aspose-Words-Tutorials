---
category: general
date: 2026-11-28
description: 學習如何在 Word 中使用 Aspose.Words 建立圓餅圖、為圖表加入引線，並在 Word 文件中完整自訂圖表。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: zh-hant
lastmod: 2026-11-28
og_description: 使用 Aspose.Words 快速在 Word 中建立圓餅圖。本指南示範如何為圖表加入指示線，並在 Word 文件中自訂結果。
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: 使用 Aspose.Words 在 Word 中建立圓餅圖
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  headline: Create pie chart in Word with Aspose.Words
  type: TechArticle
- description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  name: Create pie chart in Word with Aspose.Words
  steps:
  - name: – Create a new blank document
    text: First, instantiate a `Document` object and a `DocumentBuilder`. The builder
      gives you a fluent API for inserting content.
  - name: – Insert the pie chart into the Word document
    text: Aspose.Words provides `InsertChart` which creates a chart of the requested
      type and size. Here we ask for a **Pie** chart that is 400 × 300 points.
  - name: – Access the chart’s data series
    text: A pie chart contains a single data series by default. You retrieve it through
      the `Series` collection, which allows you to modify slice behavior and label
      options.
  - name: – Customize the series – explode slices and add leader lines
    text: 'Now we apply three common customizations:'
  - name: – Save the document containing the chart
    text: Finally, write the document to disk. The file can be opened in Microsoft
      Word, Google Docs, or any compatible viewer.
  - name: Add data to the pie series
    text: 'By default the chart contains placeholder data. Replace it with real values:'
  - name: Change chart size dynamically
    text: 'If the document layout requires a different size, adjust the dimensions
      when you call `InsertChart`:'
  - name: Use a doughnut chart instead of a pie
    text: 'Switch the chart type and keep the same series customizations:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Chart
- Word automation
title: 使用 Aspose.Words 在 Word 中建立圓餅圖
url: /zh-hant/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 Word 中使用 Aspose.Words 建立圓餅圖

如果您需要 **create pie chart in Word**，本指南將向您展示如何直接從 C# 產生外觀專業的圖表。您還會學習如何 **add leader lines to chart**，以提升標籤可讀性，並了解如何將圖表嵌入 Word 文件中。

在 Word 檔案中產生圖表通常感覺是多步驟的過程，但 Aspose.Words 抽象化了這些複雜性。完成本教學後，您將能夠以程式方式 **create chart in Word document**，自訂其外觀，並將結果儲存為可供發佈的 .docx 檔案。

## 前置條件

* 已安裝 .NET 6.0（或更新版本）– Aspose.Words 支援 .NET Standard 2.0 及以上。
* 取得 **Aspose.Words for .NET** 的授權版（免費試用版可用於實驗）。
* 使用如 Visual Studio 2022 或 Visual Studio Code 等 IDE。

除了 `Aspose.Words` 之外，無需其他 NuGet 套件。

## 如何在 Word 中建立圓餅圖

核心工作流程包含四個邏輯步驟：建立文件、插入圓餅圖、格式化資料系列，並儲存檔案。以下說明每個步驟。

### 步驟 1 – 建立新的空白文件

首先，實例化 `Document` 物件與 `DocumentBuilder`。Builder 為您提供流暢的 API 以插入內容。

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Why this matters*: `Document` 代表將容納圖表的容器，而 `DocumentBuilder` 追蹤插入點。從乾淨的文件開始可確保圖表出現在第一頁。

### 步驟 2 – 在 Word 文件中插入圓餅圖

Aspose.Words 提供 `InsertChart`，可建立指定類型與尺寸的圖表。此處我們要求一個 **Pie** 圖表，尺寸為 400 × 300 點。

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Why this matters*: `InsertChart` 會自動新增段落，將圖表放入其中，並回傳可進一步自訂的 `Chart` 物件。圖表現在成為 Word 文件繪圖層的一部份。

### 步驟 3 – 取得圖表的資料系列

圓餅圖預設僅包含單一資料系列。您可透過 `Series` 集合取得它，進而修改切片行為與標籤選項。

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Why this matters*: `ChartSeries` 物件提供控制視覺層面的屬性，例如切片爆炸、甜甜圈孔大小與 leader lines。調整這些屬性可讓圖表符合您的報告風格。

### 步驟 4 – 自訂系列 – 爆炸切片並加入 leader lines

現在我們套用三項常見的自訂：

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Why this matters*:  

* **Exploding slices** 使每個區段更突出，於簡報時相當有用。  
* **DoughnutHoleSize** 僅在 doughnut 圖表中有意義，但為完整性仍保留此屬性。  
* **ShowLeaderLines**（即 **add leader lines to chart** 步驟）會顯示標籤線，避免長標籤重疊。

### 步驟 5 – 儲存含有圖表的文件

最後，將文件寫入磁碟。此檔案可在 Microsoft Word、Google Docs 或任何相容的檢視器中開啟。

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

開啟 `PieChart.docx` 後，您會看到一個帶有爆炸切片與清晰 leader lines，將每個標籤連接至相應切片的圓餅圖。

## 在 Word 文件中建立圖表 – 替代情境

以下列出在不同商業需求下，您在 **create chart in Word document** 時可能會遇到的幾種變化。

### 為圓餅系列加入資料

預設情況下，圖表包含佔位資料。請以實際數值取代：

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### 動態變更圖表尺寸

若文件版面配置需要不同尺寸，請在呼叫 `InsertChart` 時調整尺寸：

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### 使用 doughnut 圖表取代圓餅圖

切換圖表類型，同時保留相同的系列自訂設定：

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

雖然本教學的主要焦點是 **create pie chart in Word**，但相同的模式同樣適用於 Aspose.Words 支援的其他圖表類型。

## 預期輸出

執行完整程式會產生 `PieChart.docx` 檔案。開啟該檔案會看到：

* 單一頁面，內含置中的圓餅圖。
* 每個切片向外爆炸 15 %。
* 從每個資料標籤到其切片的 leader lines 已繪製。
* 無 doughnut 孔（因為圖表類型為 Pie）。

視覺結果符合一般商業報告標準，且可在 Word 中進一步複製、調整大小或套用樣式。

## 完整原始碼

以下為完整、可直接執行的範例，涵蓋上述所有步驟。

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

class Program
{
    static void Main()
    {
        // 1️⃣ Create a new blank document and a DocumentBuilder
        Document document = new Document();
        DocumentBuilder builder = new DocumentBuilder(document);

        // 2️⃣ Insert a Pie chart with the desired size
        Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);

        // 3️⃣ Access the first series of the chart (the data series)
        ChartSeries pieSeries = pieChart.Series[0];

        // 4️⃣ Apply formatting to the series
        pieSeries.PieSliceExplosion = 15;   // explode each slice by 15 %
        pieSeries.DoughnutHoleSize = 30;    // ignored for Pie, kept for completeness
        pieSeries.ShowLeaderLines = true;   // **add leader lines to chart**

        // Optional: replace placeholder data with real values
        pieSeries.DataLabelCollection.ShowCategoryName = true;
        pieSeries.DataLabelCollection.ShowValue = true;
        pieSeries.Clear();
        pieSeries.Add(40, "Apples");
        pieSeries.Add(30, "Bananas");
        pieSeries.Add(30, "Cherries");

        // 5️⃣ Save the document containing the chart
        document.Save("PieChart.docx");
    }
}
```

> **提示：** 若遇到授權例外，請確保在建立 `Document` 物件前先套用 Aspose.Words 授權：

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## 結論

您現在已了解如何使用 Aspose.Words 以程式方式 **create pie chart in Word**、如何 **add leader lines to chart**，以及如何將結果嵌入 Word 文件。相同的方法亦可讓您 **create chart in Word document** 其他圖表類型、調整資料，並微調視覺屬性。

接下來您可以探索：

* 加入標題與

## 接下來該學什麼？

以下教學涵蓋與本指南技術密切相關的主題。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通其他 API 功能，並在專案中探索替代實作方式。

- [如何在 Word 文件中使用 Aspose.Words 建立圓餅圖](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [使用 Aspose.Words 建立圓餅圖 Word 文件](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [如何使用 Java 為 Word 文件加入圓餅圖](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}