---
category: general
date: 2026-11-28
description: Learn how to create pie chart in Word using Aspose.Words, add leader
  lines to chart, and fully customize a chart in a Word document.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: en
lastmod: 2026-11-28
og_description: Create pie chart in Word quickly with Aspose.Words. This guide shows
  you how to add leader lines to chart and customize the result in a Word document.
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: Create pie chart in Word with Aspose.Words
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
title: Create pie chart in a Word document with Aspose.Words API
url: /net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Create pie chart in Word with Aspose.Words

## Overview

This tutorial walks you through creating a pie chart in a Word document using the Aspose.Words API, adding leader lines, and customizing the chart’s appearance before saving it as a .docx file.

If you need to **create pie chart in Word**, this guide shows you the exact steps to generate a professional‑looking chart directly from C#. You’ll also learn how to **add leader lines to chart**, which improves label readability, and see how to embed the chart inside a Word document.

Generating a chart in a Word file often feels like a multi‑step process, but Aspose.Words abstracts the complexity. By the end of this tutorial you will be able to **create chart in Word document** programmatically, customize its appearance, and save the result as a .docx file ready for distribution.

## Prerequisites

Before you start, make sure you have:

* .NET 6.0 (or later) installed – Aspose.Words supports .NET Standard 2.0 and above.
* A licensed copy of **Aspose.Words for .NET** (the free trial works for experimentation).
* An IDE such as Visual Studio 2022 or Visual Studio Code.

No additional NuGet packages are required beyond `Aspose.Words`.

## How to create pie chart in Word

The core workflow consists of four logical steps: create a document, insert a pie chart, format the series, and save the file. Each step is explained below.

### Step 1 – Create a new blank document

First, instantiate a `Document` object and a `DocumentBuilder`. The builder gives you a fluent API for inserting content.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Why this matters*: The `Document` represents the container that will hold the chart, while the `DocumentBuilder` tracks the insertion point. Starting with a clean document ensures that the chart appears on the first page.

### Step 2 – Insert the pie chart into the Word document

Aspose.Words provides `InsertChart` which creates a chart of the requested type and size. Here we ask for a **Pie** chart that is 400 × 300 points.

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Why this matters*: `InsertChart` automatically adds a new paragraph, places the chart inside it, and returns a `Chart` object that you can further customize. The chart is now part of the Word document’s drawing layer.

### Step 3 – Access the chart’s data series

A pie chart contains a single data series by default. You retrieve it through the `Series` collection, which allows you to modify slice behavior and label options.

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Why this matters*: The `ChartSeries` object exposes properties that control visual aspects such as slice explosion, doughnut hole size, and leader lines. Adjusting these properties tailors the chart to your reporting style.

### Step 4 – Customize the series – explode slices and add leader lines

Now we apply three common customizations:

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Why this matters*:  

* **Exploding slices** draws attention to each segment, which is useful in presentations.  
* **DoughnutHoleSize** only matters for doughnut charts, but the property is kept for completeness.  
* **ShowLeaderLines** (the **add leader lines to chart** step) makes label lines visible, preventing overlap when slice labels are long.

### Step 5 – Save the document containing the chart

Finally, write the document to disk. The file can be opened in Microsoft Word, Google Docs, or any compatible viewer.

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

When you open `PieChart.docx`, you’ll see a pie chart with exploded slices and clear leader lines connecting each label to its slice.

## Create chart in Word document – alternative scenarios

Below are a few variations you might encounter when **create chart in Word document** for different business needs.

### Add data to the pie series

By default the chart contains placeholder data. Replace it with real values:

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### Change chart size dynamically

If the document layout requires a different size, adjust the dimensions when you call `InsertChart`:

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### Use a doughnut chart instead of a pie

Switch the chart type and keep the same series customizations:

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

Even though the primary focus of this tutorial is **create pie chart in Word**, the same pattern works for other chart types supported by Aspose.Words.

## Expected output

Running the complete program produces a file `PieChart.docx`. Opening the file shows:

* A single page containing a centered pie chart.
* Each slice exploded outward by 15 %.
* Leader lines drawn from each data label to its slice.
* No doughnut hole (because the chart type is Pie).

The visual result matches typical business‑report standards and can be copied, resized, or styled further within Word.

## Complete source code

Below is the full, ready‑to‑run example that incorporates every step described above.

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

> **Tip:** If you encounter a licensing exception, make sure to apply your Aspose.Words license before creating the `Document` object:

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## Conclusion

You now know how to **create pie chart in Word** programmatically with Aspose.Words, how to **add leader lines to chart**, and how to embed the result in a Word document. The same approach lets you **create chart in Word document** for other chart types, adjust data, and fine‑tune visual properties.

From here you might explore:

* Adding titles and legends
* Applying custom color palettes
* Exporting the chart as an image

## What should you learn next?

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step‑by‑step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to create pie chart in a Word document with Aspose.Words]({{< relref "how-to-create-pie-chart-in-a-word-document-with-aspose-words.md" >}})
- [Create pie chart Word document with Aspose.Words]({{< relref "create-pie-chart-word-document-with-aspose-words.md" >}})
- [How to add a pie chart to a Word document using Java]({{< relref "how-to-add-a-pie-chart-to-a-word-document-using-java.md" >}})

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}