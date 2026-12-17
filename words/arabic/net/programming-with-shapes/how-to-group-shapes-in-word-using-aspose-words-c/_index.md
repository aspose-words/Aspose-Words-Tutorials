---
category: general
date: 2026-12-01
description: تعلم كيفية تجميع الأشكال في Word باستخدام Aspose.Words C#. يغطي هذا الدليل
  خطوة بخطوة إنشاء الأشكال، التجميع، وحفظ المستند.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: ar
lastmod: 2026-12-01
og_description: كيفية تجميع الأشكال في Word باستخدام Aspose.Words C#. اتبع هذا الدليل
  لإنشاء مستطيلات ودوائر وتجميعها برمجيًا.
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: كيفية تجميع الأشكال في Word باستخدام Aspose.Words – دليل كامل بلغة C#
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  headline: How to group shapes in Word using Aspose.Words C#
  type: TechArticle
- description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  name: How to group shapes in Word using Aspose.Words C#
  steps:
  - name: 3.1 Rectangle shape
    text: '```csharp // Create a rectangle with explicit size Shape rectangle = new
      Shape(doc, ShapeType.Rectangle) { Width = 200, // points; 1 point = 1/72 inch
      Height = 100, // Optional: give it a visible border and fill color StrokeColor
      = System.Drawing.Color.Black, FillColor = System.Drawing.Color.LightGr'
  - name: 3.2 Circle (ellipse) shape
    text: '```csharp // Create an ellipse that will look like a perfect circle because
      width == height Shape circle = new Shape(doc, ShapeType.Ellipse) { Width = 100,
      Height = 100, Left = 50, // Horizontal offset relative to the rectangle StrokeColor
      = System.Drawing.Color.DarkBlue, FillColor = System.Drawing.'
  - name: What the group does
    text: '* All child shapes move together when you drag the group in Word. * Resizing
      the group proportionally scales each child. * You can still access individual
      members via `group.GetChildNodes(NodeType.Shape, true)` if you need fine‑grained
      control later.'
  - name: Expected output
    text: 'Running the program prints a confirmation line such as:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: كيفية تجميع الأشكال في Word باستخدام Aspose.Words C#
url: /ar/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية تجميع الأشكال في Word باستخدام Aspose.Words C#

إذا كنت بحاجة إلى **كيفية تجميع الأشكال في Word** لتقرير أو منشور أو مستند مؤتمت، فإن هذا الدليل يقدم لك حلاً جاهزًا للتنفيذ. باستخدام Aspose.Words C# API يمكنك إنشاء أي تركيبة من المستطيلات أو القطوع أو الرسومات المخصصة ثم تجميعها في شكل مجموعة واحد يتصرف كوحدة.

تجميع الأشكال يبسط عملية تحديد الموضع، وتغيير الحجم، وتطبيق تنسيق جماعي—تمامًا ما تتوقعه عندما تقوم يدويًا باختيار عدة كائنات في واجهة Word. في الأقسام التالية سنستعرض كل خطوة، نشرح لماذا كل استدعاء مهم، ونظهر الشيفرة الكاملة القابلة للتنفيذ.

سترى أيضًا كيف يتكامل **Aspose.Words shape grouping** مع **C# Word shape API**، وكيفية استخدام **InsertGroupShape method**، وما يجب مراعاته في الحالات الخاصة مثل المجموعات المتداخلة أو صيغ المستندات المختلفة.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من وجود ما يلي:

* .NET 6.0 (أو أحدث) مثبت – يدعم Aspose.Words .NET Standard 2.0+.
* ترخيص Aspose.Words صالح (أو مفتاح تقييم مجاني) لتجنب العلامات المائية.
* Visual Studio 2022 (أو أي بيئة تطوير C#) لبناء وتشغيل العينة.
* إلمام أساسي بصياغة C# ونموذج كائنات Word.

لا توجد حزم NuGet إضافية مطلوبة بخلاف `Aspose.Words`.

## الخطوة 1: إعداد المشروع واستيراد المساحات الاسمية

أنشئ مشروع وحدة تحكم جديد وأضف حزمة Aspose.Words:

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

ثم افتح `Program.cs` وأضف توجيهات `using` المطلوبة:

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

هذه المساحات الاسمية تُظهر **C# Word shape API** التي تتيح لك بناء، وتحديد موضع، وتجميع الأشكال.

## الخطوة 2: إنشاء مستند فارغ وDocumentBuilder

`Document` يمثل ملف Word، بينما `DocumentBuilder` يوفر واجهة سلسة لإدراج المحتوى.

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*لماذا هذا مهم*: المتعامل يتتبع نقطة الإدراج، لذا أي شكل تضيفه سيظهر حيث يوجد المؤشر حاليًا.

## الخطوة 3: تعريف الأشكال الفردية

### 3.1 شكل مستطيل

```csharp
// Create a rectangle with explicit size
Shape rectangle = new Shape(doc, ShapeType.Rectangle)
{
    Width = 200,   // points; 1 point = 1/72 inch
    Height = 100,
    // Optional: give it a visible border and fill color
    StrokeColor = System.Drawing.Color.Black,
    FillColor = System.Drawing.Color.LightGray
};
```

### 3.2 شكل دائرة (بيضاوي)

```csharp
// Create an ellipse that will look like a perfect circle because width == height
Shape circle = new Shape(doc, ShapeType.Ellipse)
{
    Width = 100,
    Height = 100,
    Left = 50,                 // Horizontal offset relative to the rectangle
    StrokeColor = System.Drawing.Color.DarkBlue,
    FillColor = System.Drawing.Color.LightBlue
};
```

*لماذا هذا مهم*: ضبط `Left` يضع الدائرة بالنسبة لأصل المستطيل، مما يحدد كيفية تداخل الشكلين بمجرد تجميعهما.

## الخطوة 4: تجميع الأشكال معًا

توفر Aspose.Words طريقة `InsertGroupShape`، التي تقبل مصفوفة من كائنات `Shape` وتعيد شكلًا أبًا جديدًا يحتويها.

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### ما يفعله التجميع

* جميع الأشكال الفرعية تتحرك معًا عندما تقوم بسحب المجموعة في Word.  
* تغيير حجم المجموعة يضبط كل عنصر فرعي بشكل متناسب.  
* لا يزال بإمكانك الوصول إلى الأعضاء الفرديين عبر `group.GetChildNodes(NodeType.Shape, true)` إذا احتجت إلى تحكم دقيق لاحقًا.

## الخطوة 5: حفظ المستند

أخيرًا، اكتب المستند إلى القرص. يمكنك اختيار أي صيغة مدعومة (`.docx`, `.pdf`, `.html`, إلخ). هنا نحفظه كمستند Word:

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

عند فتح `GroupShapeExample.docx` في Microsoft Word، سترى مستطيلًا مع دائرة تتقاطع جزئيًا معه، كلاهما محصور داخل مجموعة واحدة.

## مثال كامل قابل للتنفيذ

فيما يلي البرنامج الكامل الذي يمكنك نسخه، لصقه، وتشغيله دون تعديل (باستثناء الترخيص إذا كان لديك).

```csharp
using System;
using System.IO;
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize document and builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Create rectangle
        Shape rectangle = new Shape(doc, ShapeType.Rectangle)
        {
            Width = 200,
            Height = 100,
            StrokeColor = System.Drawing.Color.Black,
            FillColor = System.Drawing.Color.LightGray
        };

        // 3️⃣ Create circle (ellipse)
        Shape circle = new Shape(doc, ShapeType.Ellipse)
        {
            Width = 100,
            Height = 100,
            Left = 50,
            StrokeColor = System.Drawing.Color.DarkBlue,
            FillColor = System.Drawing.Color.LightBlue
        };

        // 4️⃣ Group them together
        Shape group = builder.InsertGroupShape(new[] { rectangle, circle });
        group.Title = "MyGroup";
        group.StrokeColor = System.Drawing.Color.DarkRed; // optional styling

        // 5️⃣ Save the file
        string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
        doc.Save(outputPath);
        Console.WriteLine($"Document saved to {outputPath}");
    }
}
```

### النتيجة المتوقعة

تشغيل البرنامج يطبع سطر تأكيد مثل:

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

فتح الملف `.docx` المُنشأ يظهر الأشكال المجمعة بالضبط كما هو موضح.

## الأسئلة الشائعة ومعالجة الحالات الخاصة

| السؤال | الجواب |
|----------|--------|
| **هل يمكنني تجميع أكثر من شكلين؟** | نعم. مرّر أي عدد من كائنات `Shape` إلى `InsertGroupShape`. |
| **ماذا لو احتجت إلى مجموعات متداخلة؟** | أنشئ مجموعة، ثم اعتبر تلك المجموعة كـ `Shape` ومرّرها إلى استدعاء `InsertGroupShape` آخر. |
| **هل ستعمل المجموعة في إصدارات Word القديمة (مثل Word 2003)؟** | يحفظ Aspose.Words المجموعة باستخدام مخطط Office Open XML، المدعوم من Word 2007 فما فوق. بالنسبة للملفات `.doc` القديمة يجب أولًا تحويل المستند إلى الصيغة الأحدث. |
| **كيف أفك تجميع المجموعة برمجيًا؟** | قم بالتكرار على `group.GetChildNodes(NodeType.Shape, true)` وأدرج كل عنصر فرعي مرة أخرى في المستند، ثم احذف شكل المجموعة. |
| **هل هناك تأثير على الأداء مع وجود العديد من المجموعات؟** | التجميع نفسه غير مكلف؛ تظهر مخاوف الأداء فقط عند التعامل مع آلاف الأشكال، وفي هذه الحالة يجب التفكير في تبسيط التخطيط. |

## نصائح احترافية لتجميع الأشكال بشكل قوي

* **حدد `WrapType`** لكل شكل فرعي إذا كنت تحتاج سلوك تغليف نص معين بعد التجميع.  
* **استخدم `RelativeHorizontalPosition`** و`RelativeVerticalPosition` لجعل المجموعة تستجيب لهوامش الصفحة أو الأعمدة.  
* **طبق تعبئة شفافة** (`FillColor = System.Drawing.Color.Transparent`) على المجموعة إذا كنت لا تريد أي لون خلفية يتداخل مع المحتوى الأساسي.  
* **رخصة مبكرة**: استدعِ `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");` قبل إنشاء أي مستند لتجنب العلامات المائية في النسخة التجريبية.

## الخلاصة

في هذا الدليل تعلمت **كيفية تجميع الأشكال في Word** باستخدام مكتبة Aspose.Words C#. غطينا إنشاء الأشكال الفردية، تحديد موضعها، استخدام **InsertGroupShape method**، وحفظ النتيجة. مع الشيفرة المقدمة يمكنك الآن أتمتة إنشاء المخططات المعقدة، توليد قوالب ذات علامة تجارية، أو بناء تقارير ديناميكية تحافظ على الرسومات المرتبطة معًا.

بعد ذلك، استكشف المواضيع ذات الصلة مثل **إضافة نص إلى شكل مجموعة**، **تطبيق تأثيرات الرسوم المتحركة**، أو **تصدير المستند المجمع إلى PDF**—كلها ممكنة باستخدام نفس **Aspose.Words shape grouping** API.

برمجة سعيدة، ولا تتردد في تجربة أشكال، ألوان، وهياكل مجموعة مختلفة لتناسب احتياجات أتمتة المستندات لديك!

## ما الذي ينبغي أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات التي تم توضيحها في هذا الدليل. كل مورد يتضمن أمثلة شيفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف نهج تنفيذ بديلة في مشاريعك.

- [إنشاء شكل مجموعة في مستند Word باستخدام Aspose.Words لـ .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [كيفية إدراج شكل وتجميع أشكال متعددة باستخدام Aspose.Words DocumentBuilder في C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [تجميع الأشكال في Word باستخدام Aspose.Words – دليل C# كامل](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}