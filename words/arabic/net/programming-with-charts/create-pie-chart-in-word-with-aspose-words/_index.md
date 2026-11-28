---
category: general
date: 2026-11-28
description: تعلم كيفية إنشاء مخطط دائري في Word باستخدام Aspose.Words، وإضافة خطوط
  ربط إلى المخطط، وتخصيص المخطط بالكامل في مستند Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: ar
lastmod: 2026-11-28
og_description: إنشاء مخطط دائري في Word بسرعة باستخدام Aspose.Words. يوضح لك هذا
  الدليل كيفية إضافة خطوط ربط إلى المخطط وتخصيص النتيجة في مستند Word.
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: إنشاء مخطط دائري في Word باستخدام Aspose.Words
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
title: إنشاء مخطط دائري في Word باستخدام Aspose.Words
url: /ar/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# إنشاء مخطط دائري في Word باستخدام Aspose.Words

إذا كنت بحاجة إلى **إنشاء مخطط دائري في Word**، يوضح لك هذا الدليل الخطوات الدقيقة لتوليد مخطط بمظهر احترافي مباشرةً من C#. ستتعلم أيضًا كيفية **إضافة خطوط قادة إلى المخطط**، مما يحسن قابلية قراءة التسميات، وسترى كيفية تضمين المخطط داخل مستند Word.

إنشاء مخطط في ملف Word غالبًا ما يبدو كعملية متعددة الخطوات، لكن Aspose.Words يبسط التعقيد. بحلول نهاية هذا الدرس ستتمكن من **إنشاء مخطط في مستند Word** برمجيًا، تخصيص مظهره، وحفظ النتيجة كملف .docx جاهز للتوزيع.

## المتطلبات المسبقة

* .NET 6.0 (أو أحدث) مثبت – يدعم Aspose.Words .NET Standard 2.0 وما فوق.
* نسخة مرخصة من **Aspose.Words for .NET** (الإصدار التجريبي المجاني يعمل للتجربة).
* بيئة تطوير متكاملة (IDE) مثل Visual Studio 2022 أو Visual Studio Code.

لا توجد حزم NuGet إضافية مطلوبة بخلاف `Aspose.Words`.

## كيفية إنشاء مخطط دائري في Word

تتكون سير العمل الأساسية من أربع خطوات منطقية: إنشاء مستند، إدراج مخطط دائري، تنسيق السلسلة، وحفظ الملف. يتم شرح كل خطوة أدناه.

### الخطوة 1 – إنشاء مستند فارغ جديد

أولاً، أنشئ كائن `Document` و `DocumentBuilder`. يوفر لك الـ builder واجهة برمجة تطبيقات سلسة لإدراج المحتوى.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*لماذا هذا مهم*: يمثل الـ `Document` الحاوية التي ستحمل المخطط، بينما يتتبع الـ `DocumentBuilder` نقطة الإدراج. بدءًا بمستند نظيف يضمن ظهور المخطط في الصفحة الأولى.

### الخطوة 2 – إدراج المخطط الدائري في مستند Word

يوفر Aspose.Words الدالة `InsertChart` التي تنشئ مخططًا من النوع والحجم المطلوبين. هنا نطلب مخطط **Pie** بحجم 400 × 300 نقطة.

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*لماذا هذا مهم*: تقوم `InsertChart` تلقائيًا بإضافة فقرة جديدة، وتضع المخطط داخلها، وتعيد كائن `Chart` يمكنك تخصيصه لاحقًا. أصبح المخطط الآن جزءًا من طبقة الرسم في مستند Word.

### الخطوة 3 – الوصول إلى سلسلة بيانات المخطط

يحتوي المخطط الدائري على سلسلة بيانات واحدة افتراضيًا. يمكنك استرجاعها عبر مجموعة `Series`، التي تسمح لك بتعديل سلوك القطاعات وخيارات التسميات.

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*لماذا هذا مهم*: يكشف كائن `ChartSeries` عن خصائص تتحكم في الجوانب البصرية مثل انفجار القطاعات، حجم فتحة الدونات، وخطوط القادة. تعديل هذه الخصائص يخصص المخطط لأسلوب تقاريرك.

### الخطوة 4 – تخصيص السلسلة – انفجار القطاعات وإضافة خطوط القادة

الآن نطبق ثلاث تخصيصات شائعة:

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*لماذا هذا مهم*:  

* **Exploding slices** يجذب الانتباه إلى كل قطاع، وهو مفيد في العروض التقديمية.  
* **DoughnutHoleSize** يهم فقط مخططات الدونات، لكن تم الاحتفاظ بالخاصية للاكتمال.  
* **ShowLeaderLines** (خطوة **إضافة خطوط قادة إلى المخطط**) تجعل خطوط التسميات مرئية، مما يمنع التداخل عندما تكون تسميات القطاعات طويلة.

### الخطوة 5 – حفظ المستند الذي يحتوي على المخطط

أخيرًا، احفظ المستند إلى القرص. يمكن فتح الملف في Microsoft Word أو Google Docs أو أي عارض متوافق.

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

عند فتح `PieChart.docx`، سترى مخططًا دائريًا مع قطاعات منفجرة وخطوط قادة واضحة تربط كل تسمية بقطاعها.

## إنشاء مخطط في مستند Word – سيناريوهات بديلة

فيما يلي بعض الاختلافات التي قد تواجهها عند **إنشاء مخطط في مستند Word** لاحتياجات تجارية مختلفة.

### إضافة بيانات إلى سلسلة المخطط الدائري

افتراضيًا يحتوي المخطط على بيانات placeholder. استبدلها بالقيم الحقيقية:

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### تغيير حجم المخطط ديناميكيًا

إذا تطلب تخطيط المستند حجمًا مختلفًا، عدل الأبعاد عند استدعاء `InsertChart`:

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### استخدام مخطط دونات بدلاً من الدائري

غيّر نوع المخطط واحتفظ بنفس تخصيصات السلسلة:

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

على الرغم من أن التركيز الأساسي لهذا الدرس هو **إنشاء مخطط دائري في Word**، فإن النمط نفسه يعمل مع أنواع المخططات الأخرى المدعومة من Aspose.Words.

## النتيجة المتوقعة

تشغيل البرنامج الكامل ينتج ملف `PieChart.docx`. فتح الملف يظهر:

* صفحة واحدة تحتوي على مخطط دائري مركزي.
* كل قطاع منفجر إلى الخارج بنسبة 15 %.
* خطوط قادة مرسومة من كل تسمية بيانات إلى قطاعها.
* لا توجد فتحة دونات (لأن نوع المخطط هو Pie).

النتيجة البصرية تتطابق مع معايير تقارير الأعمال النموذجية ويمكن نسخها أو تعديل حجمها أو تنسيقها أكثر داخل Word.

## الكود المصدر الكامل

فيما يلي المثال الكامل الجاهز للتنفيذ والذي يدمج كل خطوة موصوفة أعلاه.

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

> **نصيحة:** إذا واجهت استثناء ترخيص، تأكد من تطبيق ترخيص Aspose.Words قبل إنشاء كائن `Document`:

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## الخلاصة

أنت الآن تعرف كيف **إنشاء مخطط دائري في Word** برمجيًا باستخدام Aspose.Words، وكيف **إضافة خطوط قادة إلى المخطط**، وكيف تضمين النتيجة في مستند Word. نفس النهج يتيح لك **إنشاء مخطط في مستند Word** لأنواع مخططات أخرى، تعديل البيانات، وضبط الخصائص البصرية بدقة.

من هنا قد تستكشف:

* إضافة عناوين و

## ماذا ينبغي أن تتعلم بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة كود كاملة تعمل مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [كيفية إنشاء مخطط دائري في مستند Word باستخدام Aspose.Words](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [إنشاء مخطط دائري في مستند Word باستخدام Aspose.Words](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [كيفية إضافة مخطط دائري إلى مستند Word باستخدام Java](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}