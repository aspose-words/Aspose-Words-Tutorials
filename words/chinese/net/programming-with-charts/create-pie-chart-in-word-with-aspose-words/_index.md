---
category: general
date: 2026-11-28
description: 学习如何使用 Aspose.Words 在 Word 中创建饼图，向图表添加引线，并在 Word 文档中对图表进行完整自定义。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: zh
lastmod: 2026-11-28
og_description: 使用 Aspose.Words 快速在 Word 中创建饼图。本指南展示如何向图表添加引导线并在 Word 文档中自定义结果。
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: 使用 Aspose.Words 在 Word 中创建饼图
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
title: 使用 Aspose.Words 在 Word 中创建饼图
url: /zh/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 使用 Aspose.Words 在 Word 中创建饼图

如果您需要 **create pie chart in Word**，本指南将向您展示从 C# 直接生成专业外观图表的确切步骤。您还将学习如何 **add leader lines to chart**，以提升标签可读性，并了解如何将图表嵌入 Word 文档中。

在 Word 文件中生成图表通常感觉是一个多步骤的过程，但 Aspose.Words 抽象了这些复杂性。通过本教程，您将能够以编程方式 **create chart in Word document**，自定义其外观，并将结果保存为可分发的 .docx 文件。

## 前提条件

* 已安装 .NET 6.0（或更高版本）– Aspose.Words 支持 .NET Standard 2.0 及以上。
* 获得 **Aspose.Words for .NET** 的授权副本（免费试用可用于实验）。
* 使用 Visual Studio 2022 或 Visual Studio Code 等 IDE。

除了 `Aspose.Words` 之外，不需要其他 NuGet 包。

## 如何在 Word 中创建饼图

核心工作流包括四个逻辑步骤：创建文档、插入饼图、格式化系列以及保存文件。下面将逐步说明每个步骤。

### 步骤 1 – 创建一个新的空白文档

首先，实例化一个 `Document` 对象和一个 `DocumentBuilder`。Builder 为您提供了用于插入内容的流畅 API。

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Why this matters*：`Document` 代表将容纳图表的容器，而 `DocumentBuilder` 跟踪插入点。使用干净的文档开始可确保图表出现在首页。

### 步骤 2 – 将饼图插入 Word 文档

Aspose.Words 提供 `InsertChart`，可创建指定类型和尺寸的图表。这里我们请求一个 **Pie** 图表，尺寸为 400 × 300 点。

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Why this matters*：`InsertChart` 会自动添加一个新段落，将图表放入其中，并返回一个可进一步自定义的 `Chart` 对象。该图表现在是 Word 文档绘图层的一部分。

### 步骤 3 – 访问图表的数据系列

饼图默认包含单个数据系列。您可以通过 `Series` 集合检索它，从而修改切片行为和标签选项。

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Why this matters*：`ChartSeries` 对象公开了控制视觉方面的属性，如切片爆炸、环形孔大小和 leader lines。调整这些属性可使图表符合您的报告风格。

### 步骤 4 – 自定义系列 – 爆炸切片并添加 leader lines

现在我们应用三种常见的自定义：

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Why this matters*：  

* **Exploding slices** 突出显示每个分段，在演示中很有用。  
* **DoughnutHoleSize** 仅在环形图中有效，但为完整性保留此属性。  
* **ShowLeaderLines**（即 **add leader lines to chart** 步骤）使标签线可见，防止切片标签过长时重叠。

### 步骤 5 – 保存包含图表的文档

最后，将文档写入磁盘。该文件可在 Microsoft Word、Google Docs 或任何兼容的查看器中打开。

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

打开 `PieChart.docx` 时，您将看到一个带有爆炸切片和清晰 leader lines 的饼图，标签与对应切片相连。

## 在 Word 文档中创建图表 – 替代场景

以下是您在为不同业务需求 **create chart in Word document** 时可能遇到的几种变体。

### 向饼图系列添加数据

默认情况下，图表包含占位数据。请将其替换为真实数值：

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### 动态更改图表尺寸

如果文档布局需要不同的尺寸，请在调用 `InsertChart` 时调整尺寸：

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### 使用环形图而非饼图

切换图表类型并保持相同的系列自定义：

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

尽管本教程的主要重点是 **create pie chart in Word**，相同的模式同样适用于 Aspose.Words 支持的其他图表类型。

## 预期输出

运行完整程序会生成文件 `PieChart.docx`。打开该文件会看到：

* 包含居中饼图的单页。
* 每个切片向外爆炸 15 %。
* 从每个数据标签到其切片的 leader lines 已绘制。
* 没有环形孔（因为图表类型为 Pie）。

视觉效果符合典型的业务报告标准，并且可以在 Word 中进一步复制、调整大小或样式化。

## 完整源代码

下面是完整的、可直接运行的示例，包含上述所有步骤。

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

> **提示：** 如果遇到许可异常，请确保在创建 `Document` 对象之前应用您的 Aspose.Words 许可证：

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## 结论

您现在已经了解如何使用 Aspose.Words 以编程方式 **create pie chart in Word**，如何 **add leader lines to chart**，以及如何将结果嵌入 Word 文档。相同的方法还可以让您 **create chart in Word document** 其他图表类型，调整数据并微调视觉属性。

接下来您可以探索：

* 添加标题和

## 接下来您应该学习什么？

以下教程涵盖与本指南演示的技术密切相关的主题。每个资源都包含完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能，并在自己的项目中探索替代实现方案。

- [如何使用 Aspose.Words 在 Word 文档中创建饼图](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [使用 Aspose.Words 创建饼图 Word 文档](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [如何使用 Java 向 Word 文档添加饼图](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}