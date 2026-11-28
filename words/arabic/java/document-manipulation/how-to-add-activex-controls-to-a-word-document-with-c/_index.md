---
category: general
date: 2026-11-28
description: تعلم كيفية إضافة عناصر تحكم ActiveX في C# — إدراج عنصر تحكم ActiveX،
  إضافة زر أمر، وحفظ المستند بصيغة DOCX. دليل خطوة بخطوة لإنشاء ملفات Word تفاعلية.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: ar
lastmod: 2026-11-28
og_description: كيفية إضافة عناصر تحكم ActiveX في C# — إدراج عنصر تحكم ActiveX، إضافة
  زر أمر، وحفظ المستند بصيغة DOCX. اتبع هذا الدليل الكامل لإنشاء ملفات Word تفاعلية.
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: كيفية إضافة عناصر تحكم ActiveX إلى مستند Word باستخدام C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  headline: How to add ActiveX controls to a Word document with C#
  type: TechArticle
- description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  name: How to add ActiveX controls to a Word document with C#
  steps:
  - name: Why use Forms2OleControl?
    text: '* **Compatibility** – ActiveX controls are fully supported by Microsoft
      Word on Windows. * **Interactivity** – Users can click the button to run a macro,
      launch a URL, or execute a COM object. * **Portability** – The control is stored
      inside the `.docx` package, so the file remains a single, self‑co'
  - name: Expected output
    text: 'Running the program prints:'
  - name: Next steps
    text: '* Explore **add interactive button** events by linking a VBA macro. * Replace
      the command button with other ActiveX types such as **insert activex control**
      → `Forms2OleControlType.CheckBox`. * Combine ActiveX controls with **Aspose.Words**
      content controls for richer user experiences. * Review the '
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Document automation
title: كيفية إضافة عناصر تحكم ActiveX إلى مستند Word باستخدام C#
url: /ar/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إضافة عناصر تحكم ActiveX إلى مستند Word باستخدام C#

إذا كنت بحاجة إلى **how to add activex** إلى ملف Microsoft Word، فإن هذا الدليل يوضح لك الخطوات الدقيقة. ستتعرف على كيفية إدراج عنصر تحكم ActiveX، إضافة زر أمر، وأخيرًا **save document as docx** دون مغادرة بيئة التطوير المتكاملة.

إضافة زر تفاعلي إلى مستند Word هو طلب شائع عندما تريد أن يتمكن المستخدمون من تشغيل ماكرو أو عمليات خارجية مباشرة من الملف. في الأقسام أدناه نغطي كل ما تحتاجه—بما في ذلك المتطلبات المسبقة، قائمة الكود الكاملة، ونصائح للتعامل مع الحالات الخاصة.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من أن لديك:

* .NET 6.0 أو أحدث (المثال يعمل مع .NET Core و .NET Framework)
* ترخيص لـ **Aspose.Words for .NET** (الإصدار التجريبي المجاني مناسب للتقييم)
* Visual Studio 2022 أو أي محرر متوافق مع C#
* إلمام أساسي بـ C# ونموذج كائنات Word

> **نصيحة احترافية:** قم بتثبيت حزمة NuGet الخاصة بـ Aspose.Words باستخدام `dotnet add package Aspose.Words` لتجنب التعامل اليدوي مع ملفات DLL.

## الخطوة 1: إعداد المشروع واستيراد المساحات الاسمية

أنشئ تطبيقًا جديدًا من نوع console وأضف توجيهات `using` المطلوبة. هذه الخطوة تُعد البيئة للعمل مع مستندات Word.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

توفر مساحة الاسم `Aspose.Words` الفئات `Document` و `DocumentBuilder` و `Forms2OleControl` التي سنستخدمها لـ **insert activex control**.

## الخطوة 2: إنشاء مستند Word فارغ

السطر القابل للتنفيذ الأول في البرنامج يُنشئ كائن مستند جديد وفارغ. هذا الكائن يمثل ملف `.docx` بالكامل في الذاكرة.

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

إنشاء `Document` جديد يضمن عدم تدخل تنسيقات مخفية مع عنصر تحكم ActiveX الذي سنضيفه لاحقًا.

## الخطوة 3: تهيئة DocumentBuilder

`DocumentBuilder` هو API السلس من Aspose.Words لإدراج المحتوى. تهيئته يربط الـ builder بالمستند الذي أنشأناه للتو.

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

وجود builder يتيح لنا وضع المؤشر، إضافة فقرات، والأهم من ذلك **add interactive button**.

## الخطوة 4: إدراج زر أمر ActiveX

الآن نضيف فعليًا **add command button**—عنصر التحكم ActiveX الذي يظهر كزر قابل للنقر داخل Word. تُعيد طريقة `InsertForms2OleControl` كائن `Forms2OleControl` يمكننا تكوينه.

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

قيمة التعداد `Forms2OleControlType.CommandButton` تخبر Aspose.Words بإنشاء زر أمر Windows قياسي. إذا احتجت إلى عنصر تحكم مختلف (مثل مربع اختيار)، استبدل التعداد وفقًا لذلك.

### لماذا نستخدم Forms2OleControl؟

* **التوافق** – عناصر تحكم ActiveX مدعومة بالكامل من قبل Microsoft Word على نظام Windows.
* **التفاعلية** – يمكن للمستخدمين النقر على الزر لتشغيل ماكرو، فتح عنوان URL، أو تنفيذ كائن COM.
* **القابلية للنقل** – يتم تخزين العنصر داخل حزمة `.docx`، لذا يبقى الملف مستندًا واحدًا ومتكاملًا.

## الخطوة 5: ضبط تسمية الزر

زر بدون نص يسبب الارتباك. تُعرّف طريقة `SetCaption` التسمية التي يراها المستخدم النهائي.

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

يمكنك أيضًا تعديل خصائص أخرى مثل الحجم، الخط، أو اسم الماكرو. للعرض السريع، التسمية “Click Me” كافية.

## الخطوة 6: حفظ المستند كملف DOCX

أخيرًا، **save document as docx**. تُكتب طريقة `Save` التمثيل في الذاكرة إلى القرص، مدمجةً عنصر التحكم ActiveX داخل الملف.

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

الملف `ActiveXExample.docx` الآن يحتوي على زر تفاعلي يعمل في Microsoft Word (Windows فقط). فتح الملف في Word سيظهر زرًا قابلًا للنقر **add interactive button**.

> **ملاحظة:** إذا فتحت الملف المُولد على macOS أو في Office Online، سيظهر عنصر التحكم ActiveX معطلاً لأن تلك المنصات لا تدعم ActiveX.

## مثال كامل قابل للتنفيذ

لجمع كل الأجزاء معًا، إليك برنامج كامل يمكنك نسخه، لصقه، وتشغيله:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ActiveXDemo
{
    class Program
    {
        static void Main()
        {
            // 1. Create a new empty document
            Document document = new Document();

            // 2. Initialise a DocumentBuilder for the document
            DocumentBuilder builder = new DocumentBuilder(document);

            // 3. Insert a CommandButton ActiveX control
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                Forms2OleControlType.CommandButton);

            // 4. Set the button caption
            commandButton.SetCaption("Click Me");

            // 5. Save the document as DOCX
            document.Save("ActiveXExample.docx", SaveFormat.Docx);

            Console.WriteLine("Document created successfully: ActiveXExample.docx");
        }
    }
}
```

### النتيجة المتوقعة

تشغيل البرنامج يطبع:

```
Document created successfully: ActiveXExample.docx
```

عند فتح `ActiveXExample.docx` في Microsoft Word (Windows)، سترى زرًا مُسمى **Click Me**. النقر عليه لا يفعل شيئًا افتراضيًا لأن لا ماكرو مرفق، لكن العنصر يعمل بالكامل ويمكن ربطه بماكرو VBA لاحقًا.

## الاختلافات الشائعة وحالات الحافة

| السيناريو | كيفية التعامل معه |
|----------|------------------|
| **إضافة ماكرو إلى الزر** | بعد إدراج العنصر، استخدم نموذج كائنات Word (`Microsoft.Office.Interop.Word`) لتعيين اسم الماكرو عبر `commandButton.MacroName = "MyMacro"` (يتطلب COM interop). |
| **تغيير حجم الزر** | استدعِ `commandButton.SetSize(width, height)` حيث يُقاس العرض والارتفاع بالنقاط. |
| **إدراج أنواع أخرى من ActiveX** | استبدل `Forms2OleControlType.CommandButton` بـ `Forms2OleControlType.CheckBox` أو `ComboBox`، إلخ. |
| **استهداف منصات غير Windows** | ActiveX مخصص لنظام Windows فقط؛ فكر في استخدام عناصر التحكم بالمحتوى (`InsertContentControl`) للتفاعل عبر المنصات. |
| **أزرار متعددة في مستند واحد** | كرّر الخطوات 3‑5 لكل زر، مع تحريك مؤشر الـ builder حسب الحاجة (`builder.Writeln();`). |

## نصائح احترافية لتنفيذ قوي

* **Dispose objects** – غلف `Document` و `DocumentBuilder` بعبارات `using` إذا كنت تعمل داخل تطبيق أكبر لتحرير الموارد غير المُدارة بسرعة.
* **Version compatibility** – يدعم Aspose.Words 24.10+ إدراج ActiveX بالكامل. قد تتطلب الإصدارات القديمة نداء API مختلف.
* **Testing** – اختبر دائمًا ملف DOCX المُولد على نسخة Word المستهدفة لأن إعدادات الأمان قد تحظر عناصر تحكم ActiveX افتراضيًا.
* **Security** – إذا قمت بتوزيع المستند خارجيًا، وقع الماكرو (إن وجد) وأخبر المستخدمين بأن الملف يحتوي على مكونات ActiveX.

## الخلاصة

أنت الآن تعرف **how to add activex** إلى مستند Word باستخدام C#. غطى الدليل إنشاء مستند، **insert activex control**، **add command button**، تخصيص تسمية الزر، و**save document as docx**. مع الكود الكامل القابل للتنفيذ يمكنك البدء في بناء ملفات Word تفاعلية لأدوات داخلية، تقارير، أو نماذج إدخال بيانات.

### الخطوات التالية

* استكشاف أحداث **add interactive button** عن طريق ربط ماكرو VBA.
* استبدال زر الأمر بأنواع أخرى من ActiveX مثل **insert activex control** → `Forms2OleControlType.CheckBox`.
* دمج عناصر تحكم ActiveX مع عناصر التحكم بالمحتوى في **Aspose.Words** لتجربة مستخدم أغنى.
* مراجعة وثائق Aspose.Words على [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) لمزيد من التخصيص المتعمق.

لا تتردد في تجربة الكود، تكييفه مع سير عملك الخاص، ومشاركة نتائجك في التعليقات!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات التي تم توضيحها في هذا الدليل. كل مورد يتضمن أمثلة شاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف نهج تنفيذ بديلة في مشاريعك.

- [كيفية إضافة عنصر تحكم ActiveX إلى Word باستخدام C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [كيفية إضافة زر أمر برمجيًا في مستند Word](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [إنشاء مستند Word برمجيًا وإضافة زر ActiveX](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}