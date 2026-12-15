---
category: general
date: 2026-11-28
description: เรียนรู้วิธีสร้างแผนภูมิวงกลมใน Word ด้วย Aspose.Words, เพิ่มเส้นนำไปยังแผนภูมิ,
  และปรับแต่งแผนภูมิอย่างเต็มที่ในเอกสาร Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: th
lastmod: 2026-11-28
og_description: สร้างแผนภูมิวงกลมใน Word อย่างรวดเร็วด้วย Aspose.Words คู่มือนี้จะแสดงวิธีเพิ่มเส้นนำไปยังแผนภูมิและปรับแต่งผลลัพธ์ในเอกสาร
  Word
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: สร้างแผนภูมิวงกลมใน Word ด้วย Aspose.Words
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
title: สร้างแผนภูมิวงกลมใน Word ด้วย Aspose.Words
url: /th/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# สร้างแผนภูมิวงกลมใน Word ด้วย Aspose.Words

หากคุณต้องการ **สร้างแผนภูมิวงกลมใน Word** คู่มือนี้จะแสดงขั้นตอนที่แน่นอนเพื่อสร้างแผนภูมิที่ดูเป็นมืออาชีพโดยตรงจาก C#. คุณยังจะได้เรียนรู้วิธี **เพิ่มเส้นนำไปยังแผนภูมิ** ซึ่งช่วยปรับปรุงความอ่านง่ายของป้ายชื่อ และดูวิธีฝังแผนภูมิลงในเอกสาร Word

การสร้างแผนภูมิในไฟล์ Word มักรู้สึกเหมือนกระบวนการหลายขั้นตอน แต่ Aspose.Words จะทำให้ความซับซ้อนนั้นหายไป เมื่อจบบทเรียนนี้คุณจะสามารถ **สร้างแผนภูมิในเอกสาร Word** ด้วยโปรแกรม, ปรับแต่งลักษณะของมัน, และบันทึกผลลัพธ์เป็นไฟล์ .docx พร้อมแจกจ่ายได้

## ข้อกำหนดเบื้องต้น

ก่อนเริ่มทำงาน ให้ตรวจสอบว่าคุณมี:

* .NET 6.0 (หรือใหม่กว่า) ติดตั้งแล้ว – Aspose.Words รองรับ .NET Standard 2.0 ขึ้นไป
* สำเนา **Aspose.Words for .NET** ที่มีลิขสิทธิ์ (รุ่นทดลองฟรีก็ใช้ได้สำหรับการทดลอง)
* IDE เช่น Visual Studio 2022 หรือ Visual Studio Code

ไม่ต้องติดตั้งแพคเกจ NuGet เพิ่มเติมนอกจาก `Aspose.Words`

## วิธีสร้างแผนภูมิวงกลมใน Word

กระบวนการหลักประกอบด้วยสี่ขั้นตอนเชิงตรรกะ: สร้างเอกสาร, แทรกแผนภูมิวงกลม, ปรับรูปแบบซีรีส์, และบันทึกไฟล์ แต่ละขั้นตอนจะอธิบายด้านล่าง

### ขั้นตอน 1 – สร้างเอกสารเปล่าใหม่

ก่อนอื่น ให้สร้างอ็อบเจกต์ `Document` และ `DocumentBuilder` ตัวสร้างนี้ให้ API แบบ fluent สำหรับแทรกเนื้อหา

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*ทำไมเรื่องนี้ถึงสำคัญ*: `Document` คือคอนเทนเนอร์ที่จะเก็บแผนภูมิ, ส่วน `DocumentBuilder` จะติดตามตำแหน่งการแทรก การเริ่มต้นด้วยเอกสารเปล่าช่วยให้แผนภูมิเกิดบนหน้าแรกอย่างแน่นอน

### ขั้นตอน 2 – แทรกแผนภูมิวงกลมลงในเอกสาร Word

Aspose.Words มีเมธอด `InsertChart` ที่สร้างแผนภูมิประเภทและขนาดที่ต้องการ ที่นี่เราขอแผนภูมิ **Pie** ขนาด 400 × 300 จุด

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*ทำไมเรื่องนี้ถึงสำคัญ*: `InsertChart` จะเพิ่มย่อหน้ามาใหม่โดยอัตโนมัติ, วางแผนภูมิไว้ในย่อหน้านั้น, และคืนค่าอ็อบเจกต์ `Chart` ที่คุณสามารถปรับแต่งต่อได้ แผนภูมิจึงกลายเป็นส่วนหนึ่งของเลเยอร์การวาดในเอกสาร Word

### ขั้นตอน 3 – เข้าถึงซีรีส์ข้อมูลของแผนภูมิ

แผนภูมิวงกลมโดยปกติมีซีรีส์ข้อมูลเดียว คุณสามารถดึงมันจากคอลเลกชัน `Series` เพื่อแก้ไขพฤติกรรมของชิ้นและตัวเลือกป้ายชื่อ

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*ทำไมเรื่องนี้ถึงสำคัญ*: อ็อบเจกต์ `ChartSeries` เปิดเผยคุณสมบัติที่ควบคุมด้านภาพ เช่น การระเบิดชิ้น, ขนาดรูโดนัท, และเส้นนำ (leader lines) การปรับคุณสมบัติเหล่านี้ช่วยให้แผนภูมิตรงกับสไตล์การรายงานของคุณ

### ขั้นตอน 4 – ปรับแต่งซีรีส์ – ระเบิดชิ้นและเพิ่มเส้นนำ

ต่อไปเราจะใช้การปรับแต่งสามอย่างที่พบบ่อย:

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*ทำไมเรื่องนี้ถึงสำคัญ*:  

* **การระเบิดชิ้น** ทำให้แต่ละส่วนโดดเด่นขึ้น ซึ่งเหมาะกับการนำเสนอ  
* **DoughnutHoleSize** มีผลเฉพาะกับแผนภูมิโดนัท, แต่เรายังคงใส่ไว้เพื่อความครบถ้วน  
* **ShowLeaderLines** (ขั้นตอน **เพิ่มเส้นนำไปยังแผนภูมิ**) ทำให้เส้นเชื่อมป้ายชื่อปรากฏ, ป้องกันการทับซ้อนเมื่อป้ายชื่อยาว

### ขั้นตอน 5 – บันทึกเอกสารที่มีแผนภูมิ

สุดท้ายให้เขียนเอกสารลงดิสก์ ไฟล์สามารถเปิดได้ใน Microsoft Word, Google Docs หรือโปรแกรมดูอื่นที่รองรับ

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

เมื่อคุณเปิด `PieChart.docx` จะเห็นแผนภูมิวงกลมที่มีชิ้นระเบิดออกและเส้นนำชัดเจนเชื่อมแต่ละป้ายชื่อกับชิ้นของมัน

## สร้างแผนภูมิในเอกสาร Word – สถานการณ์ทางเลือก

ต่อไปนี้เป็นตัวแปรบางอย่างที่คุณอาจเจอเมื่อ **สร้างแผนภูมิในเอกสาร Word** สำหรับความต้องการทางธุรกิจที่ต่างกัน

### เพิ่มข้อมูลลงในซีรีส์วงกลม

โดยค่าเริ่มต้นแผนภูมิมีข้อมูลตัวอย่าง ให้แทนที่ด้วยค่าจริงของคุณ:

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### ปรับขนาดแผนภูมิโดยไดนามิก

หากการจัดหน้าเอกสารต้องการขนาดที่ต่างออกไป ให้ปรับมิติเมื่อเรียก `InsertChart`:

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### ใช้แผนภูมิโดนัทแทนวงกลม

เปลี่ยนประเภทแผนภูมิและคงการปรับแต่งซีรีส์เดิมไว้:

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

แม้ว่าจุดโฟกัสหลักของบทเรียนนี้คือ **สร้างแผนภูมิวงกลมใน Word**, รูปแบบเดียวกันก็ใช้ได้กับประเภทแผนภูมิอื่น ๆ ที่ Aspose.Words รองรับ

## ผลลัพธ์ที่คาดหวัง

การรันโปรแกรมเต็มรูปแบบจะสร้างไฟล์ `PieChart.docx` เมื่อเปิดไฟล์จะเห็น:

* หน้าหนึ่งหน้าเดียวที่มีแผนภูมิวงกลมอยู่กึ่งกลาง
* แต่ละชิ้นระเบิดออกไป 15 %
* เส้นนำเชื่อมจากป้ายข้อมูลแต่ละอันไปยังชิ้นของมัน
* ไม่มีรูโดนัท (เพราะประเภทแผนภูมิเป็น Pie)

ผลลัพธ์ภาพตรงตามมาตรฐานรายงานธุรกิจทั่วไปและสามารถคัดลอก, ปรับขนาด, หรือปรับสไตล์ต่อใน Word ได้

## โค้ดต้นฉบับเต็ม

ด้านล่างเป็นตัวอย่างที่พร้อมรันครบทุกขั้นตอนที่อธิบายไว้ข้างต้น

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

> **เคล็ดลับ:** หากคุณเจอข้อยกเว้นเรื่องลิขสิทธิ์, อย่าลืมใช้ลิขสิทธิ์ Aspose.Words ก่อนสร้างอ็อบเจกต์ `Document`:

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## สรุป

คุณได้เรียนรู้วิธี **สร้างแผนภูมิวงกลมใน Word** ด้วยโปรแกรมโดยใช้ Aspose.Words, วิธี **เพิ่มเส้นนำไปยังแผนภูมิ**, และวิธีฝังผลลัพธ์ลงในเอกสาร Word วิธีเดียวกันยังช่วยให้คุณ **สร้างแผนภูมิในเอกสาร Word** สำหรับประเภทแผนภูมิอื่น ๆ, ปรับข้อมูล, และปรับคุณสมบัติด้านภาพให้เหมาะสม

ต่อจากนี้คุณอาจสำรวจ:

* การเพิ่มหัวเรื่องและ

## คุณควรเรียนรู้อะไรต่อไป?

บทเรียนต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งรวมโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายขั้นตอนเพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานทางเลือกในโปรเจกต์ของคุณเอง

- [How to create pie chart in a Word document with Aspose.Words](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [Create pie chart Word document with Aspose.Words](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [How to add a pie chart to a Word document using Java](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}