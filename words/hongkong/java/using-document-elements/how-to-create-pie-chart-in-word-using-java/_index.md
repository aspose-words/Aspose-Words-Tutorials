---
category: general
date: 2026-12-20
description: 如何使用 Java 在 Word 中建立餅圖。請依照本分步指南，使用 Aspose.Words 插入並格式化餅圖，包括切片爆炸效果。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to create pie chart in word
- Aspose.Words pie chart
- Java insertChart example
- Word document chart API
- chart explosion distance
- format pie chart in Word
language: zh-hant
lastmod: 2026-12-20
og_description: 如何在 Word 中使用 Java 建立圓餅圖。本教學將指導您使用 Aspose.Words 插入與格式化圓餅圖，包括將切片突出顯示。
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: 使用 Java 在 Word 中建立圓餅圖 – 步驟教學
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  headline: How to create pie chart in Word using Java
  type: TechArticle
- description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  name: How to create pie chart in Word using Java
  steps:
  - name: Open the generated file in Word.
    text: Open the generated file in Word.
  - name: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
    text: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
  - name: Check that the first slice is visibly separated from the rest (explosion
      effect).
    text: Check that the first slice is visibly separated from the rest (explosion
      effect).
  - name: If you added a title or data labels, verify they display correctly.
    text: If you added a title or data labels, verify they display correctly.
  type: HowTo
tags:
- Aspose.Words
- Java
- Word automation
title: 如何使用 Java 在 Word 中建立圓餅圖
url: /zh-hant/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Java 在 Word 中建立圓餅圖

在程式化產生報告或儀表板時，如何使用 Java 在 Word 中建立圓餅圖是一項常見需求。在本教學中，您將學習如何使用 **Aspose.Words for Java** 在 Word 文件中插入圓餅圖、設定其格式，並透過設定爆炸距離來強調特定切片。

最終您會得到一個包含完整樣式圓餅圖的 `.docx` 檔案，可直接在 Microsoft Word 或任何相容的檢視器中開啟。程式執行後無需手動編輯。本指南假設您具備基本的 Java 知識，且已安裝近期版本的 Aspose.Words（24.10 或更新）。

## 您需要的環境

* Java 17（或任何受支援的 JDK）
* Aspose.Words for Java 24.10+ – `setExplosion` 方法於此版本加入
* 用於管理 Aspose.Words JAR 的 IDE 或建置工具（Maven/Gradle）
* 具有寫入權限的輸出目錄，以儲存 Word 檔案

## 步驟 1：設定 Aspose.Words for Java

將 Aspose.Words 相依性加入您的專案。若使用 Maven，請在 `pom.xml` 中加入以下片段：

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

對於 Gradle，加入：

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

將函式庫加入 classpath 後，您即可匯入所需的類別：

```java
import com.aspose.words.*;
```

> **專業提示：** 在執行時保持 Aspose.Words JAR 位於 classpath 中；否則將找不到 `DocumentBuilder` 與 `Chart` 類別。

## 步驟 2：建立空白 Word 文件

`Document` 物件代表整個 `.docx` 套件。從空白文件開始，可讓您完整掌控所加入的內容。

```java
// Create a new blank document
Document document = new Document();
```

`Document` 建構子會在記憶體中建立 Word 檔案的表示。此時不會有檔案 I/O，因此操作快速且安全。

## 步驟 3：取得 DocumentBuilder 以加入內容

`DocumentBuilder` 是插入文字、表格與圖表的主要 API。它的運作方式類似於在文件中移動的游標。

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

建構器會自動定位於第一節的開頭，準備好接受下一個插入指令。

## 步驟 4：插入指定尺寸的圓餅圖

Aspose.Words 提供 `insertChart` 方法，可建立指定 `ChartType` 的圖表。此方法會回傳一個 `Chart` 物件，您可進一步自訂。

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*為什麼選擇此尺寸？* 寬度 400 pt（約 5.5 吋）與高度 300 pt（約 4.2 吋）的圖表，可在標準 A4 或 Letter 頁面上舒適顯示，且不需額外縮放。

## 步驟 5：透過設定爆炸距離來強調切片

`Explosion` 屬性會將切片從圓心拉開，吸引讀者注意該區段。此功能於 Aspose.Words 24.10 版首次加入，請確保使用該版本或更新版本。

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*運作原理：* `getSeries()` 會回傳資料系列的集合；圓餅圖通常只有單一系列。`setExplosion(15)` 會將切片向外移動 15 pt，形成視覺上的突顯。

### 其他格式設定選項（可選）

您可以透過存取其 `ChartData` 與 `ChartTitle` 物件，進一步自訂圖表：

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

這些呼叫對於基本的「如何在 Word 中建立圓餅圖」情境並非必要，但可展示 **Word 文件圖表 API** 的彈性。

## 步驟 6：儲存包含已格式化圓餅圖的文件

最後，將文件寫入磁碟。請選擇 Java 程序可寫入的路徑。

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

當您在 Microsoft Word 中開啟 `PieChart.docx` 時，將看到第一個切片已爆炸 15 pt 的圓餅圖、標題，以及（若您加入）資料標籤。

## 驗證結果

1. 在 Word 中開啟產生的檔案。  
2. 確認圖表顯示為預期尺寸（≈5.5 × 4.2 英吋）。  
3. 檢查第一個切片是否與其他切片明顯分離（爆炸效果）。  
4. 若您加入了標題或資料標籤，請驗證其顯示正確。

若圖表遺失或切片未被爆炸，請再次確認您使用的是 Aspose.Words 24.10+，且 `setExplosion` 呼叫已在圖表建立之後執行。

## 常見陷阱與避免方法

| 問題 | 為什麼會發生 | 解決方式 |
|------|--------------|----------|
| `setExplosion` 的 `NoSuchMethodError` | 使用較舊的 Aspose.Words 版本 | 升級至 24.10 或更新版本 |
| 圖表顯示為空白 | 未加入資料系列或系列為空 | 在呼叫 `setExplosion` 前，先為系列填入至少一個資料點 |
| 儲存時找不到檔案 | 輸出目錄不存在或缺乏寫入權限 | 建立目錄（`new File("output").mkdirs()`）或選擇可寫入的路徑 |
| 圖表尺寸過大，超出頁面 | 寬度/高度超過頁面邊距 | 縮小尺寸（例如 350 × 250 pt）或調整頁面邊距 |

## 完整、可執行範例



## 接下來您應該學習什麼？

以下教學涵蓋與本指南緊密相關的主題，並在此基礎上進一步說明。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通更多 API 功能，並在自己的專案中探索其他實作方式。

- [如何在 Java 中爆炸圓餅圖切片 – Aspose.Words 圖表教學](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [如何在 Word 中建立圓餅圖並將 docx 儲存為 PDF](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [如何使用 Java 在 Word 文件中插入圓餅圖](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}