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
language: en
lastmod: 2026-12-20
og_description: How to create pie chart in Word using Java. This tutorial walks you
  through inserting and formatting a pie chart with Aspose.Words, including exploding
  a slice.
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: Create a pie chart in Word with Java – step‑by‑step guide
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
url: /java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to create pie chart in Word using Java

How to create pie chart in Word using Java is a common requirement when you generate reports or dashboards programmatically. In this tutorial you’ll learn how to insert a pie chart into a Word document with **Aspose.Words for Java**, format it, and emphasize a slice by setting its explosion distance.

You will end up with a `.docx` file that contains a fully styled pie chart, ready to be opened in Microsoft Word or any compatible viewer. No manual editing is needed after the code runs. The guide assumes you have basic Java knowledge and a recent version of Aspose.Words (24.10 or later) installed.

## What you’ll need

* Java 17 (or any supported JDK)
* Aspose.Words for Java 24.10+ – the `setExplosion` method was added in this release
* An IDE or build tool (Maven/Gradle) to manage the Aspose.Words JAR
* Write permission to the output directory where the Word file will be saved

## Step 1: Set up Aspose.Words for Java

Add the Aspose.Words dependency to your project. If you use Maven, include the following snippet in `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

For Gradle, add:

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

After the library is on the classpath, you can import the required classes:

```java
import com.aspose.words.*;
```

> **Pro tip:** Keep the Aspose.Words JAR on your classpath at runtime; otherwise the `DocumentBuilder` and `Chart` classes will not be found.

## Step 2: Create a blank Word document

A `Document` object represents the entire `.docx` package. Starting with an empty document gives you full control over the content you add.

```java
// Create a new blank document
Document document = new Document();
```

The `Document` constructor creates an in‑memory representation of a Word file. No file I/O occurs at this point, so the operation is fast and safe.

## Step 3: Obtain a DocumentBuilder to add content

`DocumentBuilder` is the primary API for inserting text, tables, and charts. It works like a cursor that walks through the document.

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

The builder is automatically positioned at the start of the first section, ready for the next insertion command.

## Step 4: Insert a pie chart with a specific size

Aspose.Words provides the `insertChart` method, which creates a chart of the requested `ChartType`. The method returns a `Chart` object that you can further customize.

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*Why this size?* A width of 400 pt (~5.5 in) and height of 300 pt (~4.2 in) produce a chart that fits comfortably on a standard A4 or Letter page without needing additional scaling.

## Step 5: Emphasize a slice by setting its explosion distance

The `Explosion` property pulls a slice away from the center of the pie, drawing the reader’s eye to that segment. This feature was introduced in Aspose.Words 24.10, so ensure you are using that version or newer.

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*How it works:* `getSeries()` returns a collection of data series; a pie chart usually has a single series. `setExplosion(15)` moves the slice 15 pt outward, creating a visual highlight.

### Additional formatting options (optional)

You can further customize the chart by accessing its `ChartData` and `ChartTitle` objects:

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

These calls are not required for the basic "how to create pie chart in word" scenario but demonstrate the flexibility of the **Word document chart API**.

## Step 6: Save the document containing the formatted pie chart

Finally, write the document to disk. Choose a location that your Java process can write to.

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

When you open `PieChart.docx` in Microsoft Word, you will see a pie chart with the first slice exploded by 15 pts, a title, and data labels if you added them.

## Verify the result

1. Open the generated file in Word.
2. Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
3. Check that the first slice is visibly separated from the rest (explosion effect).
4. If you added a title or data labels, verify they display correctly.

If the chart is missing or the slice is not exploded, double‑check that you are using Aspose.Words 24.10+ and that the `setExplosion` call is executed after the chart is created.

## Common pitfalls and how to avoid them

| Issue | Why it happens | Fix |
|-------|----------------|-----|
| `NoSuchMethodError` for `setExplosion` | Using an older Aspose.Words version | Upgrade to 24.10 or later |
| Chart appears blank | No data series added or series is empty | Populate the series with at least one data point before calling `setExplosion` |
| File not found on save | Output directory does not exist or lacks write permission | Create the directory (`new File("output").mkdirs()`) or choose a writable path |
| Chart size is too large for the page | Width/height exceed page margins | Reduce the dimensions (e.g., 350 × 250 pt) or adjust page margins |

## Complete, runnable example

```java
import com.aspose.words.*;

public class PieChartFormattingDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document
        Document document = new Document();

        // Step 2: Obtain a DocumentBuilder to add content
        DocumentBuilder builder = new DocumentBuilder(document);

        // Step 3: Insert a pie
```


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to explode pie slice in Java – Aspose.Words chart tutorial](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [How to create pie chart in Word and save docx as PDF](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [How to insert a pie chart into a Word document using Java](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}