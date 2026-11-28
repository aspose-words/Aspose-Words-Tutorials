---
category: general
date: 2026-11-28
description: إدراج شكل باستخدام DocumentBuilder في C# لإنشاء أشكال مجمعة في ملف DOCX.
  اتبع هذا الدليل خطوة بخطوة من Aspose.Words مع الكود الكامل.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: ar
lastmod: 2026-11-28
og_description: إدراج شكل باستخدام DocumentBuilder في C# لإنشاء أشكال مستطيلة مجمعة
  في ملف DOCX. تعلّم الكود الكامل، ولماذا كل خطوة مهمة، وكيفية توسيعه.
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: إدراج شكل باستخدام DocumentBuilder في C# – دليل كامل
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  headline: How to insert shape using DocumentBuilder in C#
  type: TechArticle
- description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  name: How to insert shape using DocumentBuilder in C#
  steps:
  - name: Expected output
    text: 'Running the program creates `GroupShape.docx`. Opening the file shows:'
  - name: Adding more shapes
    text: 'You can append additional shapes (e.g., `ShapeType.Ellipse`) to the same
      `GroupShape`:'
  - name: Changing group positioning
    text: 'After adding all child shapes, you might want to move the entire group:'
  - name: Using other shape types
    text: Aspose.Words supports many `ShapeType` values, such as `ShapeType.Line`,
      `ShapeType.Arrow`, `ShapeType.Picture`. Replace `ShapeType.Rectangle` with any
      other enum member to get different visuals.
  type: HowTo
tags:
- Aspose.Words
- C#
- DocumentBuilder
- Shapes
title: كيفية إدراج شكل باستخدام DocumentBuilder في C#
url: /ar/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إدراج شكل باستخدام DocumentBuilder في C#

إذا كنت بحاجة إلى **إدراج شكل باستخدام DocumentBuilder** في ملف .docx، فإن هذا الدرس يوضح لك بالضبط كيفية القيام بذلك باستخدام Aspose.Words for .NET. سواءً كنت تُنشئ عقودًا أو تقارير أو مخططات مخصصة، ستتعلم كيفية إنشاء شكل مجموعة، إضافة مستطيل، وحفظ النتيجة—كل ذلك في بضع أسطر مختصرة من C#.

يصبح العمل مع الأشكال بسيطًا بمجرد أن تفهم العلاقة بين **DocumentBuilder** و **GroupShape** و **Rectangle shape** الفردية. بنهاية هذا الدليل ستحصل على مقتطف كود قابل لإعادة الاستخدام، وتعرف لماذا كل استدعاء ضروري، وستكون جاهزًا لتكييف النمط مع أنواع أشكال أخرى.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من وجود ما يلي:

* .NET 6.0 (أو أحدث) مثبت.
* رخصة صالحة لـ Aspose.Words for .NET أو رخصة تقييم مؤقتة.
* إلمام أساسي بـ C# و Visual Studio (أو أي بيئة تطوير تفضلها).

لا توجد حزم NuGet إضافية مطلوبة بخلاف `Aspose.Words`.

## ما يغطيه الدرس

* إنشاء `Document` فارغ و `DocumentBuilder`.
* إدراج **group shape** يعمل كحاوية.
* إضافة **rectangle shape** إلى الحاوية.
* حفظ المستند على القرص.
* توسيع النمط إلى أنواع أشكال أخرى.

سترى البرنامج الكامل القابل للتنفيذ ومناقشة قصيرة حول هدف كل خطوة.

## الخطوة 1: إعداد المشروع واستيراد المساحات الاسمية

أنشئ مشروع وحدة تحكم جديد وأضف مرجع Aspose.Words:

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

في `Program.cs` استورد المساحات الاسمية المطلوبة:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

هذه المساحات الاسمية تمنحك الوصول إلى `Document` و `DocumentBuilder` والفئات المتعلقة بالأشكال اللازمة لـ **C# shape insertion**.

## الخطوة 2: تهيئة المستند و DocumentBuilder

أول شيء تقوم به عندما تريد **إدراج شكل باستخدام DocumentBuilder** هو إنشاء `Document` فارغ وإرفاق `DocumentBuilder` به. يوفر الـ builder طرقًا سلسة لإضافة المحتوى، بما في ذلك الأشكال.

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*لماذا هذا مهم*: `Document` يمثل ملف Word بالكامل في الذاكرة. `DocumentBuilder` هو الـ API الأساسي لملء هذا المستند. بدون الـ builder لا يمكنك استدعاء `InsertShape` أو `InsertGroupShape`.

## الخطوة 3: إدراج group shape لتعمل كحاوية

**group shape** يجمع عدة كائنات رسم بحيث تتحرك وتُقاس معًا. هذا مفيد للمخططات المركبة أو عندما تريد معالجة عدة أشكال كوحدة واحدة.

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` يُعيد كائن `GroupShape` موضعه عند موقع المؤشر الحالي. يمكنك لاحقًا تعديل حجمه أو موقعه أو دورانه.

## الخطوة 4: إدراج rectangle shape وإضافتها إلى المجموعة

الآن نضيف **rectangle shape**—واحد من أكثر أنواع الأشكال شيوعًا. يمكنك استبدال `ShapeType.RECTANGLE` بأي `ShapeType` آخر (مثل `ELLIPSE` أو `POLYLINE`) لإنشاء رسومات مختلفة.

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*لماذا نستخدم `AppendChild`*: يتم إنشاء المستطيل في القصة الرئيسية للمستند، لكننا نريد أن يكون جزءًا من المجموعة. `AppendChild` ينقل المستطيل إلى مجموعة المجموعة الداخلية، مما يضمن وراثته لتحولات المجموعة.

يمكنك أيضًا ضبط لون التعبئة، نمط الخط، أو النص داخل المستطيل:

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

هذه الإعدادات الاختيارية توضح كيفية تخصيص مظهر الشكل.

## الخطوة 5: حفظ المستند

أخيرًا، احفظ المستند على القرص. طريقة `Save` تكتب ملف DOCX تلقائيًا، بما في ذلك جميع الأشكال المجمعة.

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

عند فتح الملف المُولد في Microsoft Word، سترى كائنًا مجموعة واحدًا يحتوي على مستطيل أزرق فاتح مُسمى “Demo”.

## مثال كامل قابل للتنفيذ

فيما يلي البرنامج الكامل الذي يمكنك نسخه ولصقه وتشغيله. يتضمن جميع الخطوات السابقة بالإضافة إلى بعض التعليقات المفيدة.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ShapeDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Create a new blank document and a DocumentBuilder
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // 2️⃣ Insert a group shape that will serve as a container
            GroupShape groupShape = builder.InsertGroupShape();

            // 3️⃣ Insert a rectangle shape (100 pt wide, 50 pt tall)
            Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            // Optional styling
            rectangle.FillColor = System.Drawing.Color.LightBlue;
            rectangle.Line.Color = System.Drawing.Color.DarkBlue;
            rectangle.TextPath.Text = "Demo";
            rectangle.TextPath.FontFamily = "Arial";

            // 4️⃣ Add the rectangle to the group so it moves with the container
            groupShape.AppendChild(rectangle);

            // 5️⃣ Save the document to the output folder
            string outputPath = "GroupShape.docx";
            doc.Save(outputPath);
            Console.WriteLine($"Document saved as {outputPath}");
        }
    }
}
```

### النتيجة المتوقعة

تشغيل البرنامج ينشئ `GroupShape.docx`. فتح الملف يظهر:

* شكل **group shape** واحد يحتوي على **rectangle shape** واحد.
* المستطيل حجمه 100 pt × 50 pt، مملوء باللون الأزرق الفاتح، بحدود زرقاء داكنة والنص “Demo”.
* يمكن تحديد المجموعة ككل وتغيير حجمها أو تدويرها، مما يؤثر على المستطيل بشكل موحد.

## توسيع النمط

### إضافة أشكال أخرى

يمكنك إلحاق أشكال إضافية (مثل `ShapeType.Ellipse`) إلى نفس `GroupShape`:

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### تغيير موضع المجموعة

بعد إضافة جميع الأشكال الفرعية، قد ترغب في نقل المجموعة بأكملها:

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### استخدام أنواع أشكال أخرى

يدعم Aspose.Words العديد من قيم `ShapeType`، مثل `ShapeType.Line` و `ShapeType.Arrow` و `ShapeType.Picture`. استبدل `ShapeType.Rectangle` بأي عضو enum آخر للحصول على مظهر مختلف.

## المشكلات الشائعة ونصائح الخبراء

| المشكلة | لماذا يحدث | الحل |
|-------|----------------|-----|
| الأشكال تظهر في الصفحة الخاطئة | تم تحريك مؤشر الـ builder قبل إدراج المجموعة | استدعِ `builder.MoveToDocumentEnd()` أو اضبط `builder.CurrentParagraph` قبل `InsertGroupShape`. |
| المجموعة لا تحتوي على الشكل | قمت باستدعاء `InsertShape` بعد المجموعة لكن نسيت `AppendChild` | استخدم دائمًا `groupShape.AppendChild(shape)` لإرفاق الشكل بالمجموعة. |
| الملف المحفوظ تالف | غياب الرخصة يؤدي إلى علامات مائية تقييم تقطع الملف | طبق رخصة صالحة (`License license = new License(); license.SetLicense("Aspose.Words.lic");`). |

## الخلاصة

أنت الآن تعرف كيف **تدخل شكل باستخدام DocumentBuilder** لبناء رسومات مجمعة في مستند Word باستخدام C#. الحل الكامل ينشئ `GroupShape`، يضيف `Rectangle shape`، يخصص مظهره، ويحفظ الملف. من هنا يمكنك تجربة أنواع أشكال أخرى، مجموعات متعددة، أو تموضع ديناميكي لتلبية احتياجات توليد المستندات الخاصة بك.

---

*الخطوات التالية*: استكشف تحولات **group shape** (الدوران، التحجيم)، أدمج **صور** داخل المجموعات، أو أنشئ مخططات تدفق بدمج عدة أشكال. جميع هذه تعتمد على أساسيات **Aspose.Words DocumentBuilder** التي تم توضيحها هنا.

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات التي تم توضيحها في هذا الدليل. كل مورد يتضمن أمثلة كود كاملة تعمل مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [كيفية إدراج شكل وتجميع أشكال متعددة باستخدام Aspose.Words DocumentBuilder في C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [إنشاء Group Shape في مستند Word باستخدام Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [إدراج محتوى باستخدام DocumentBuilder في Aspose.Words for .NET](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}