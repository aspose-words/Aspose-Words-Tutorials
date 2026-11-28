---
category: general
date: 2026-11-28
description: تعلم كيفية إدراج زر أمر ActiveX في مستند Word باستخدام C#. أضف زر الأمر،
  اضبط تسمية الزر، وأنشئ زرًا تفاعليًا باستخدام Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: ar
lastmod: 2026-11-28
og_description: كيفية إدراج زر أمر ActiveX في مستند Word باستخدام C#. اتبع الدليل
  خطوة بخطوة لإضافة زر، وتعيين تسميته، وإنشاء زر تفاعلي.
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: كيفية إدراج زر ActiveX في مستند Word (C#) – دليل كامل
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  headline: How to insert ActiveX button in a Word document (C#)
  type: TechArticle
- description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  name: How to insert ActiveX button in a Word document (C#)
  steps:
  - name: 'Create a new console project:'
    text: 'Create a new console project:'
  - name: 'Add the Aspose.Words package:'
    text: 'Add the Aspose.Words package:'
  - name: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
    text: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
  - name: Open the saved file in Microsoft Word.
    text: Open the saved file in Microsoft Word.
  - name: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
    text: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
  - name: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
    text: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Word automation
title: كيفية إدراج زر ActiveX في مستند Word (C#)
url: /ar/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إدراج زر ActiveX في مستند Word (C#)

إذا كنت بحاجة إلى معرفة **how to insert ActiveX** controls في ملف Word، يوضح لك هذا الدليل الخطوات الدقيقة باستخدام Aspose.Words for .NET. ستقوم **add command button**، **set button caption**، و**generate interactive button** التي تعمل عند فتح المستند.

إنشاء زر تفاعلي في مستند Word مفيد للنماذج، القوالب، أو أي سيناريو يحتاج فيه المستخدمون النهائيون إلى تشغيل ماكرو أو إجراء خارجي. الأقسام التالية تقودك عبر كل التفاصيل، من إعداد المشروع إلى اختبار ملف *.docx* النهائي.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من وجود ما يلي:

- .NET 6.0 SDK أو أحدث مثبت  
- Visual Studio 2022 (أو أي بيئة تطوير تدعم C#)  
- رخصة Aspose.Words for .NET سارية (الإصدار التجريبي المجاني يعمل للتقييم)  
- إلمام أساسي بـ C# ومفاهيم مستندات Word  

لا توجد حزم NuGet إضافية مطلوبة بخلاف **Aspose.Words**.

## الخطوة 1: إعداد Aspose.Words في مشروعك

1. إنشاء مشروع وحدة تحكم جديد:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. إضافة حزمة Aspose.Words:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. افتح ملف `Program.cs` الذي تم إنشاؤه؛ ستكتب كل الشيفرة هناك للسهولة.

> **نصيحة احترافية:** إذا كان لديك رخصة مدفوعة، استدعِ `License license = new License(); license.SetLicense("Aspose.Words.lic");` في بداية `Main` لتجنب علامات التقييم.

## الخطوة 2: إنشاء مستند فارغ جديد

الجزء الأول من **how to insert ActiveX** هو الحصول على كائن `Document` للعمل معه.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;          // for RectangleF

// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder provides a convenient API for editing the document
DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` يحدد موضع المؤشر، يُدرج النصوص، الصور، وبشكل مهم بالنسبة لنا، عناصر تحكم ActiveX.

## الخطوة 3: إضافة زر أمر (خطوة “add command button”)

يتم إدراج عناصر تحكم ActiveX عبر طريقة `InsertForms2OleControl`. هنا نضع **command button** في موقع محدد على الصفحة.

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

قيمة التعداد `OleControlType.CommandButton` تخبر Aspose.Words بإنشاء زر يمكنه رفع أحداث النقر عندما يُفتح المستند في Word.

## الخطوة 4: تعيين تسمية الزر (خطوة “set button caption”)

زر بدون تسمية يسبب ارتباكًا. استخدم الخاصية `Caption` لتحديد النص الذي يراه المستخدمون.

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

يمكنك أيضًا تعديل خصائص بصرية أخرى مثل `ForeColor`، `BackColor`، أو `Font`. هذه الخصائص جزء من فئة `Forms2OleControl` وتعمل كعناصر تحكم WinForms القياسية.

## الخطوة 5: حفظ المستند الذي يحتوي على الزر

الآن بعد تكوين الزر، احفظ المستند على القرص.

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

عند فتح `CommandButton.docx` في Microsoft Word، سترى زرًا قابلًا للنقر يحمل التسمية **Click Me!**. إذا سمحت إعدادات أمان الماكرو، سيؤدي النقر على الزر إلى رفع الإجراء الافتراضي (الذي يمكنك ربطه لاحقًا بماكرو VBA).

## الخطوة 6: إنشاء زر تفاعلي – اختبار النتيجة

للتأكد من أن الزر تفاعلي حقًا:

1. افتح الملف المحفوظ في Microsoft Word.  
2. إذا كان **Design Mode** غير مفعل، سترى زرًا عاديًا يمكن النقر عليه.  
3. انتقل إلى **Design Mode** (Developer → Design Mode) لتعديل خصائصه أو تعيين ماكرو.

> **لماذا يعمل هذا:** يتم تخزين عنصر التحكم ActiveX ككائن OLE داخل حزمة *.docx*. يقوم Word بتفسير بيانات OLE ويعرض العنصر أثناء التشغيل، مما يمنحك عنصر واجهة مستخدم حي وتفاعلي.

## المشكلات الشائعة عند تعلم كيفية إدراج ActiveX

| العَرَض | السبب | الحل |
|---------|-------|-----|
| الزر لا يظهر في Word | إحداثيات المستطيل خارج هوامش الصفحة | استخدم `builder.PageSetup` لاسترجاع أبعاد الصفحة واحفظ المستطيل داخلها |
| التسمية فارغة | تم تعيين خاصية `Caption` بعد حفظ المستند | دائمًا عيّن `Caption` **قبل** استدعاء `doc.Save` |
| تحذير أمان عند الفتح | إعدادات أمان ماكرو/ActiveX في Word | أرشد المستخدمين لتمكين عناصر تحكم ActiveX لموقع المستند، أو وقع المستند رقميًا |
| التحكم مشوه | نسبة العرض/الارتفاع غير صحيحة | عدّل قيم `RectangleF` للحفاظ على نسبة أبعاد مناسبة (مثلاً 120 × 30 نقطة) |

## الكود الكامل – إنشاء زر مستند Word في ملف واحد

فيما يلي البرنامج الكامل القابل للتنفيذ الذي يوضح **how to insert ActiveX**، **add command button**، **set button caption**، و**generate interactive button**. احفظه باسم `Program.cs` وشغّله باستخدام `dotnet run`.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;   // Provides RectangleF

namespace WordActiveXDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // ---------------------------------------------------------
            // Step 1: Initialize the document and builder
            // ---------------------------------------------------------
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // Step 2: Define where the button will be placed
            // ---------------------------------------------------------
            RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

            // ---------------------------------------------------------
            // Step 3: Insert the ActiveX CommandButton control
            // ---------------------------------------------------------
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                OleControlType.CommandButton,
                buttonRect);

            // ---------------------------------------------------------
            // Step 4: Set the button's visible properties
            // ---------------------------------------------------------
            commandButton.Caption = "Click Me!";
            commandButton.Name = "myCmdBtn";

            // ---------------------------------------------------------
            // Step 5: Save the document to disk
            // ---------------------------------------------------------
            string outputPath = @"C:\Temp\CommandButton.docx";
            doc.Save(outputPath);

            System.Console.WriteLine($"Document saved to {outputPath}");
        }
    }
}
```

**الناتج المتوقع:** بعد تشغيل البرنامج، يطبع الطرفية مسار الملف، وعند فتح `CommandButton.docx` المُنشأ ستظهر زرًا يحمل التسمية **Click Me!** موضعه 100 pt من الحافة اليسرى والعلوية للصفحة.

## توسيع الحل – الخطوات التالية

الآن بعد أن عرفت **how to insert ActiveX** ولديك مثال عملي على **create word document button**، يمكنك استكشاف:

- **تعيين ماكرو VBA** للزر (`commandButton.OnClick = "MyMacro"` عبر محرر ماكرو Word)  
- **إضافة عناصر تحكم ActiveX أخرى** مثل `CheckBox`، `ComboBox`، أو `TextBox` (غيّر تعداد `OleControlType`)  
- **تنسيق الزر**

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة شيفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك الخاصة.

- [كيفية إضافة زر ActiveX في مستند Word باستخدام Aspose.Words](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [إنشاء مستند Word مع زر ActiveX – دليل C#](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}