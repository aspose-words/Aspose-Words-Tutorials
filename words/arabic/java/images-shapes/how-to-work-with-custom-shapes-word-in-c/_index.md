---
category: general
date: 2026-12-01
description: تعلم كيفية استخدام الأشكال المخصصة في Word باستخدام C# لإدراج شكل مستطيل،
  وتجميع عدة أشكال، وإخفاء شكل Word في مستند Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: ar
lastmod: 2026-12-01
og_description: تتيح لك كلمة Custom shapes في C# إدراج شكل مستطيل، تجميع عدة أشكال،
  وإخفاء شكل الكلمة ببضع أسطر من الشيفرة.
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: كلمة الأشكال المخصصة في C# – إدراج، تجميع، وإخفاء الأشكال
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  headline: How to work with custom shapes word in C#
  type: TechArticle
- description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  name: How to work with custom shapes word in C#
  steps:
  - name: Adding more than two shapes
    text: You can append any number of shapes to a `GroupShape`. Just call `groupShape.AppendChild`
      for each new shape. Keep in mind that each child must be created with the same
      `DocumentBuilder` instance; otherwise, you’ll receive an `ArgumentException`.
  - name: Changing visibility after saving
    text: If you need to reveal a hidden shape later, load the document, locate the
      group, and set `Hidden = false`.
  - name: Positioning shapes relative to text
    text: By default, inserted shapes are anchored to the paragraph where the builder
      is positioned. To anchor them to a specific page or margin, adjust the `RelativeHorizontalPosition`
      and `RelativeVerticalPosition` properties.
  - name: Compatibility with older Word versions
    text: Aspose.Words writes the modern Open XML format, which Word 2007 and later
      can read. If you need to support Word 2003, save the document as `.doc` instead
      of `.docx`. The shape APIs remain the same.
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: كيفية العمل مع الأشكال المخصصة في Word باستخدام C#
url: /ar/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية العمل مع أشكال مخصصة في Word باستخدام C#

إذا كنت بحاجة إلى العمل مع أشكال مخصصة في ملف .docx، يوضح لك هذا الدليل العملية بالكامل. ستتعلم كيفية إدراج شكل مستطيل، تجميع عدة أشكال، وإخفاء شكل Word باستخدام Aspose.Words for .NET.

إن إنشاء وإدارة الأشكال في مستندات Word غالبًا ما يبدو كمهام واجهة مستخدم منفصلة، لكن التحكم البرمجي يمنحك نتائج قابلة للتكرار ومؤتمتة. يغطي هذا البرنامج التعليمي كل ما تحتاجه، من إعداد المشروع إلى مثال كامل قابل للتنفيذ.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من وجود ما يلي:

* .NET 6.0 SDK أو أحدث مثبت  
* Visual Studio 2022 (أو أي بيئة تطوير تدعم .NET)  
* ترخيص Aspose.Words for .NET (الإصدار التجريبي المجاني يكفي للاختبار)  

تحتاج أيضًا إلى إضافة مرجع إلى حزمة NuGet `Aspose.Words`:

```bash
dotnet add package Aspose.Words
```

## إنشاء أشكال مخصصة في Word باستخدام C#

الخطوة الأولى هي إنشاء كائن `Document` جديد و`DocumentBuilder`. يوفّر الـ builder طرقًا لإضافة الأشكال في أي مكان داخل المستند.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // Step 1: Create a new document and a DocumentBuilder to edit it.
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);
```

فئة `Document` تمثل ملف .docx بالكامل، بينما يعمل `DocumentBuilder` كالمؤشر الذي يتيح لك إضافة الفقرات والجداول والأشكال.

## إدراج شكل مستطيل

للتوضيح **إدراج شكل مستطيل**، استدعِ `InsertShape` مع `ShapeType.Rectangle`. تأخذ الطريقة نوع الشكل وعرضه/ارتفاعه بالنقاط (1 pt = 1/72 inch).

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

الآن يصبح المستطيل موجودًا في الصفحة الحالية. يمكنك تحريكه لاحقًا بتعديل خصائص `Left` و `Top` إذا لزم الأمر.

## إدراج شكل بيضاوي (اختياري)

المرافق الشائع للمستطيل هو الشكل البيضاوي. إضافة بيضاوي تتبع نفس النمط.

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

كلا الشكلين كائنات مستقلة يمكنك التعامل معها بشكل فردي.

## تجميع عدة أشكال

عندما تريد التعامل مع عدة أشكال كوحدة واحدة، **كيفية تجميع الأشكال** يتم عبر إنشاء `GroupShape`. يعمل التجميع كحاوية؛ أي تحويل يُطبق على المجموعة يؤثر على جميع الأشكال الفرعية.

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

في هذه المرحلة يصبح المستطيل والبيضاوي **مجموعة متعددة الأشكال** معًا. يمكنك تدوير، تغيير حجم، أو نقل المجموعة ككل.

## إخفاء شكل Word

أحيانًا تحتاج إلى وجود شكل في بنية المستند لكنه يبقى غير مرئي للقارئ. خاصية `Hidden` تُنفّذ **إخفاء شكل Word**.

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

عند ضبط `Hidden` إلى `true`، لا يظهر الشكل في المستند المعروض، لكنه يظل موجودًا في XML. هذا مفيد لتخزين بيانات وصفية أو عناصر نائبة يمكنك إظهارها لاحقًا برمجيًا.

## حفظ المستند الذي يحتوي على الأشكال المجمعة

أخيرًا، احفظ المستند على القرص. سيحتوي الملف على المجموعة المخفية، ويمكنك التحقق منها بفتح المستند في Microsoft Word وتفعيل “Show hidden text” (ملف → خيارات → عرض).

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

تشغيل البرنامج ينشئ `GroupedShapes.docx` في مجلد الإخراج. فتح الملف لا يُظهر أي أشكال مرئية لأن المجموعة مخفية، لكن XML لا يزال يشير إلى المستطيل والبيضاوي.

![مثال على أشكال مخصصة في Word](https://example.com/images/custom-shapes-word.png "مثال على أشكال مخصصة في Word")

*توضح اللقطة المجموعة المخفية (تظهر فقط عندما يتم تمكين النص المخفي).*

## تنويعات شائعة وحالات حافة

### إضافة أكثر من شكلين

يمكنك إلحاق أي عدد من الأشكال بـ `GroupShape`. ما عليك سوى استدعاء `groupShape.AppendChild` لكل شكل جديد. ضع في اعتبارك أن كل عنصر فرعي يجب أن يُنشأ باستخدام نفس نسخة `DocumentBuilder`؛ وإلا ستحصل على `ArgumentException`.

### تغيير الرؤية بعد الحفظ

إذا احتجت إلى إظهار شكل مخفي لاحقًا، حمّل المستند، حدد المجموعة، واضبط `Hidden = false`.

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### تموضع الأشكال بالنسبة للنص

بشكل افتراضي، تُثبت الأشكال المُدخلة إلى الفقرة التي يتواجد فيها الـ builder. لتثبيتها إلى صفحة أو هامش محدد، عدّل خصائص `RelativeHorizontalPosition` و `RelativeVerticalPosition`.

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### التوافق مع إصدارات Word القديمة

تكتب Aspose.Words تنسيق Open XML الحديث، الذي يمكن لـ Word 2007 وما بعده قراءته. إذا كنت بحاجة لدعم Word 2003، احفظ المستند كـ `.doc` بدلاً من `.docx`. تظل واجهات برمجة الأشكال كما هي.

## نصائح عملية

* **نصيحة محترف:** اضبط `Shape.WrapType = WrapType.None` عندما تريد أن يطفو الشكل فوق النص دون التأثير على التخطيط.  
* **احذر من:** إضافة شكل إلى مجموعة تحتوي بالفعل على نفس نسخة الشكل سيؤدي إلى رمي `InvalidOperationException`. احرص دائمًا على إنشاء شكل جديد قبل الإلحاق.  
* **ملاحظة أداء:** تجميع العديد من الأشكال قد يزيد حجم الملف لأن كل شكل يُخزن جيوميتريته بشكل منفصل. إذا كنت تحتاج إلى مركب بصري فقط، فكر في رسم شكل واحد بمسار معقد بدلاً من مجموعة.

## القائمة الكاملة للمصدر

فيما يلي البرنامج الكامل القابل للتنفيذ. انسخه إلى مشروع Console جديد، استعد حزمة NuGet، ثم نفّذه.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace CustomShapesWordDemo
{
    class Program
    {
        static void Main()
        {
            // Create a new document and a DocumentBuilder.
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // Insert a rectangle shape (100 pt × 50 pt).
            Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            rectangleShape.FillColor = System.Drawing.Color.LightBlue;
            rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;

            // Insert an ellipse shape (80 pt × 80 pt).
            Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
            ellipseShape.FillColor = System.Drawing.Color.LightCoral;
            ellipseShape.StrokeColor = System.Drawing.Color.Maroon;

            // Create a group shape and add both shapes to it.
            GroupShape groupShape = builder.InsertGroupShape();
            groupShape.AppendChild(rectangleShape);
            groupShape.AppendChild(ellipseShape);
            groupShape.Left = 100;
            groupShape.Top = 150;

            // Hide the entire group.
            groupShape.Hidden = true;

            // Save the document.
            doc.Save("GroupedShapes.docx");

            Console.WriteLine("Document created successfully.");
        }
    }
}
```

تشغيل البرنامج ينتج `GroupedShapes.docx`. فتح الملف في Word لا يُظهر أي أشكال مرئية ما لم يتم عرض النص المخفي، مما يؤكد أن **إخفاء شكل Word** قد تم بنجاح.

## الخلاصة

أنت الآن تعرف كيف تستخدم **أشكال مخصصة في Word** باستخدام C# لإدراج شكل مستطيل، **تجميع عدة أشكال**، و**إخفاء شكل Word** عند الحاجة. يُظهر المثال الكامل سير عمل عملي يمكنك تكييفه لسيناريوهات توليد مستندات أكثر تعقيدًا، مثل المخططات الديناميكية، العناصر النائبة للبيانات المستقبلية، أو القوالب التفاعلية.

**الخطوات التالية**

* استكشف أنواع أشكال أخرى مثل `ShapeType.Polygon` أو `ShapeType.Line`.  
* اجمع الأشكال المجمعة مع عناصر التحكم بالمحتوى لإنشاء قوالب قابلة لإعادة الاستخدام.  
* تعلم كيفية تصدير المستند إلى PDF مع الحفاظ على خصائص الأشكال.

لا تتردد في تجربة الكود، تعديل الأبعاد، أو إضافة نص داخل الأشكال. إتقان الأشكال المخصصة في Word يفتح لك باب الأتمتة المتقدمة التي تتجاوز النص العادي. برمجة سعيدة!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مصدر يتضمن أمثلة شفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create rectangle shape and group multiple shapes in C#](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [How to group shapes in Word using C# and Aspose.Words](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}