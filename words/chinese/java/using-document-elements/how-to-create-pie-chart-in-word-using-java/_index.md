---
category: general
date: 2026-12-20
description: How to create pie chart in Word using Java. Follow this step‑by‑step
  guide to insert and format a pie chart with Aspose.Words, including slice explosion.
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
language: zh
lastmod: 2026-12-20
og_description: 如何在 Word 中使用 Java 创建饼图。本教程将指导您使用 Aspose.Words 插入和格式化饼图，包括将切片突出显示。
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: 使用 Java 在 Word 中创建饼图 – 步骤指南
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
title: How to create pie chart in Word using Java
url: /zh/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Java 在 Word 中创建饼图

如何使用 Java 在 Word 中创建饼图是一个在程序化生成报告或仪表板时的常见需求。在本教程中，您将学习如何使用 **Aspose.Words for Java** 将饼图插入 Word 文档、对其进行格式化，并通过设置爆炸距离来突出显示某个切片。

您最终会得到一个包含完整样式饼图的 `.docx` 文件，可直接在 Microsoft Word 或任何兼容的查看器中打开。代码运行后无需手动编辑。本文假设您具备基本的 Java 知识，并已安装 Aspose.Words（24.10 或更高版本）。

## 您需要的环境

* Java 17（或任何受支持的 JDK）
* Aspose.Words for Java 24.10+ – `setExplosion` 方法在此版本中加入
* 用于管理 Aspose.Words JAR 的 IDE 或构建工具（Maven/Gradle）
* 对将要保存 Word 文件的输出目录拥有写入权限

## 步骤 1：设置 Aspose.Words for Java

将 Aspose.Words 依赖添加到项目中。如果使用 Maven，请在 `pom.xml` 中加入以下片段：

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

对于 Gradle，请添加：

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

库加入类路径后，您可以导入所需的类：

```java
import com.aspose.words.*;
```

> **专业提示：** 在运行时保持 Aspose.Words JAR 在类路径上；否则将找不到 `DocumentBuilder` 和 `Chart` 类。

## 步骤 2：创建一个空白 Word 文档

`Document` 对象代表整个 `.docx` 包。从空文档开始可以让您完全控制后续添加的内容。

```java
// Create a new blank document
Document document = new Document();
```

`Document` 构造函数会在内存中创建 Word 文件的表示，此时并未进行文件 I/O，操作既快速又安全。

## 步骤 3：获取 DocumentBuilder 以添加内容

`DocumentBuilder` 是插入文本、表格和图表的主要 API。它类似于在文档中移动的光标。

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

构建器会自动定位在第一个章节的起始位置，准备好接受下一条插入指令。

## 步骤 4：插入指定尺寸的饼图

Aspose.Words 提供 `insertChart` 方法，可创建指定 `ChartType` 的图表。该方法返回一个 `Chart` 对象，您可以进一步自定义。

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*为什么选这个尺寸？* 宽度 400 pt（约 5.5 英寸）和高度 300 pt（约 4.2 英寸）的图表能够在标准 A4 或 Letter 页面上舒适显示，无需额外缩放。

## 步骤 5：通过设置爆炸距离来突出显示切片

`Explosion` 属性会将切片从饼图中心拉出，吸引读者注意该部分。此功能在 Aspose.Words 24.10 中引入，请确保使用该或更高版本。

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*工作原理：* `getSeries()` 返回数据系列集合；饼图通常只有一个系列。`setExplosion(15)` 将切片向外移动 15 pt，形成视觉突出效果。

### 其他格式化选项（可选）

您可以通过访问 `ChartData` 和 `ChartTitle` 对象进一步自定义图表：

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

这些调用并非 “如何在 Word 中创建饼图” 的必需步骤，但展示了 **Word 文档图表 API** 的灵活性。

## 步骤 6：保存包含已格式化饼图的文档

最后，将文档写入磁盘。请选择 Java 进程有写入权限的位置。

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

当您在 Microsoft Word 中打开 `PieChart.docx` 时，将看到第一个切片已被向外拉伸 15 pt，图表带有标题，若您添加了数据标签，它们也会显示。

## 验证结果

1. 在 Word 中打开生成的文件。  
2. 确认图表尺寸符合预期（≈5.5 × 4.2 英寸）。  
3. 检查第一个切片是否已明显与其他切片分离（爆炸效果）。  
4. 若您添加了标题或数据标签，请确认它们显示正确。

如果图表缺失或切片未爆炸，请再次确认您使用的是 Aspose.Words 24.10+，并且 `setExplosion` 调用在图表创建后执行。

## 常见问题及避免方法

| 问题 | 产生原因 | 解决方案 |
|------|----------|----------|
| `setExplosion` 的 `NoSuchMethodError` | 使用了旧版本的 Aspose.Words | 升级到 24.10 或更高版本 |
| 图表为空白 | 未添加数据系列或系列为空 | 在调用 `setExplosion` 之前为系列填充至少一个数据点 |
| 保存时文件未找到 | 输出目录不存在或没有写入权限 | 创建目录 (`new File("output").mkdirs()`) 或选择可写路径 |
| 图表尺寸对页面过大 | 宽度/高度超出页面边距 | 缩小尺寸（例如 350 × 250 pt）或调整页面边距 |

## 完整、可运行的示例



## 接下来您应该学习什么？

以下教程涵盖与本指南技术紧密相关的主题，帮助您在已有技巧的基础上进一步掌握 API 功能并探索替代实现方案，每篇资源均提供完整可运行的代码示例和逐步解释。

- [How to explode pie slice in Java – Aspose.Words chart tutorial](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [How to create pie chart in Word and save docx as PDF](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [How to insert a pie chart into a Word document using Java](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}