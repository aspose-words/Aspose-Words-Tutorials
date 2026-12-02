---
category: general
date: 2026-12-01
description: إدراج زر أمر في مستند باستخدام ActiveX. تعلّم كيفية إضافة زر تفاعلي،
  تعيين نص الزر، وإضافة عنصر تحكم ActiveX في بضع خطوات.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: ar
lastmod: 2026-12-01
og_description: إدراج زر أمر باستخدام عناصر التحكم ActiveX. يوضح هذا الدليل كيفية
  إضافة زر تفاعلي، وتعيين نص الزر، وإضافة عنصر التحكم ActiveX بسرعة.
og_image_alt: Diagram of a document with an inserted command button
og_title: إدراج زر أمر باستخدام ActiveX – دليل خطوة بخطوة
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Insert command button into a document with ActiveX. Learn how to add
    interactive button, set button text, and add activex control in a few steps.
  headline: Insert command button into a document using ActiveX controls
  type: TechArticle
tags:
- ActiveX
- OLE
- UI controls
- document automation
title: إدراج زر أمر في مستند باستخدام عناصر تحكم ActiveX
url: /ar/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# إدراج زر أمر في مستند باستخدام عناصر تحكم ActiveX

إذا كنت بحاجة إلى **إدراج زر أمر** في مستند، فإن هذا الدرس يوضح العملية بالكامل. سترى كيف تضيف زرًا تفاعليًا، وتحدد تسميته، وتدمج عنصر تحكم ActiveX ببضع أسطر من الشيفرة فقط.

يتساءل العديد من المطورين **كيف يتم إضافة أزرار** إلى تخطيط شبيه بـ Word دون فتح الواجهة الكاملة. بنهاية هذا الدليل ستحصل على مقتطف قابل لإعادة الاستخدام يعمل مع أي مكتبة بناء تدعم OLE، وستفهم المشكلات المتعلقة بالحجم، والموضع، ومعالجة التسمية.

## المتطلبات المسبقة

* مشروع .NET يستهدف .NET 6 أو أحدث (الشيفرة تعمل أيضًا على .NET Framework 4.8).  
* إشارة إلى مكتبة بناء المستند التي تُظهر `builder.insertForms2OleControl`.  
* إلمام أساسي بـ C# ومفاهيم OLE/ActiveX.

لا توجد حزم NuGet إضافية مطلوبة بخلاف مكتبة البناء نفسها.

## إدراج زر أمر باستخدام مُنشئ المستند

الخطوة الأولى هي استدعاء طريقة `insertForms2OleControl` الخاصة بالمُنشئ. هذه الطريقة تُنشئ عنصر تحكم OLE من النوع **CommandButton** وتُعيد كائن `Forms2OleControl` يمكنك تكوينه لاحقًا.

```csharp
using System;
using MyDocBuilder;   // Replace with the actual namespace of your builder library

class Program
{
    static void Main()
    {
        // Create a new document builder (adjust the constructor to your library)
        var builder = new DocumentBuilder();

        // Insert a CommandButton OLE control into the document.
        // Parameters: progId, width (pt), height (pt), left (pt), top (pt)
        Forms2OleControl commandButton = builder.InsertForms2OleControl(
            progId: "CommandButton",   // ProgID of the ActiveX control
            width: 150,                // Width in points
            height: 50,                // Height in points
            left: 200,                 // Left position in points
            top: 100);                 // Top position in points

        // The control is now part of the document; you can manipulate it further.
        Console.WriteLine("Command button inserted successfully.");
    }
}
```

**لماذا يعمل هذا:**  
`InsertForms2OleControl` يسجل العنصر ككائن OLE، والذي يتعامل معه المستند المضيف كأي عنصر مدمج آخر. تُعيد الطريقة غلافًا مُعرفًا بقوة (`Forms2OleControl`) يُظهر خصائص مثل `Caption`، `Enabled`، وربط الأحداث.

## إضافة زر تفاعلي إلى التخطيط

بعد وجود العنصر في المستند، قد ترغب في جعله مميزًا بصريًا أو إرفاق سلوك واجهة مستخدم إضافي. عادةً ما يوفر المُنشئ طرقًا لتعيين الخصائص مباشرةً على الكائن المُعاد.

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**نصيحة احترافية:** عندما تخطط لتوزيع المستند على مستخدمين قد يكون لديهم إعدادات DPI مختلفة للشاشة، يفضَّل استخدام وحدات النقطة (كما هو موضح) بدلاً من قيم البكسل. هذا يضمن أن الزر يتناسب بشكل صحيح عبر الأجهزة.

## تعيين نص الزر (التسمية)

أحد أكثر المتطلبات شيوعًا هو **تعيين نص الزر** حتى يعرف المستخدمون ما يفعله العنصر. خاصية `Caption` تتحكم في التسمية الظاهرة على زر CommandButton.

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

إذا كنت تحتاج لاحقًا لتغيير التسمية بناءً على ظروف وقت التشغيل، ما عليك سوى إسناد سلسلة جديدة إلى `Caption`. يتم حفظ التغيير في تدفق OLE، لذا سيظهر المستند النص الجديد في المرة التالية التي يُفتح فيها.

## إضافة عنصر تحكم ActiveX – اعتبارات نهائية

عند **إضافة كائنات activex control**، ضع في اعتبارك ما يلي:

| الاعتبار               | التوصية                                                   |
|------------------------|-----------------------------------------------------------|
| إعدادات الأمان         | تأكد من أن تطبيق المضيف يثق في عنصر تحكم ActiveX.        |
| التوافق                | اختبر على أقدم نسخة من Office تريد دعمها.                |
| معالجة الأحداث        | معظم المُنشئات تسمح بربط أحداث VBA أو .NET بعد الإدراج.   |
| التسلسل               | احفظ المستند بعد كل تعديل لتجنب فقدان البيانات.          |

فيما يلي نسخة مختصرة تجمع جميع الخطوات في طريقة واحدة يمكنك إعادة استخدامها عبر مشروعك:

```csharp
public static Forms2OleControl InsertCommandButton(
    DocumentBuilder builder,
    double left = 200,
    double top = 100,
    double width = 150,
    double height = 50,
    string caption = "Click Me")
{
    // Insert the ActiveX CommandButton
    var btn = builder.InsertForms2OleControl(
        progId: "CommandButton",
        width: width,
        height: height,
        left: left,
        top: top);

    // Configure basic properties
    btn.Enabled = true;
    btn.Caption = caption;
    btn.ToolTip = $"Button at ({left},{top})";

    return btn;
}
```

**كيفية إضافة زر** باستخدام المساعد:

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

تشغيل البرنامج ينشئ مستندًا يحتوي على زر CommandButton كامل الوظيفة جاهز لتفاعل المستخدم.

## النتيجة المتوقعة

عند فتح المستند المُولد في مضيف متوافق (مثل Microsoft Word)، يجب أن ترى:

* زر مستطيل موضعه 200 pt من الحافة اليسرى و100 pt من الحافة العليا.  
* حجم الزر هو 150 pt × 50 pt.  
* التسمية تُظهر **Click Me** (أو أي تسمية قمت بتحديدها).  

النقر على الزر سيُطلق الإجراء الافتراضي (عادةً ما يكون عنصر ماكرو placeholder) ما لم تقم بإرفاق كود حدث مخصص.

## المشكلات الشائعة وكيفية تجنبها

| العَرَض                         | السبب                                   | الحل                                            |
|--------------------------------|----------------------------------------|-------------------------------------------------|
| الزر يظهر كمربع فارغ           | تطبيق المضيف يمنع ActiveX               | ضبط إعدادات الأمان أو توقيع العنصر.            |
| التسمية لا تظهر                | خاصية خاطئة (`Text` بدلاً من `Caption`) | استخدم `Caption` لعناصر CommandButton.        |
| الزر غير محاذى                | خلط وحدات البكسل والنقطة                | التزم بوحدات النقطة؛ المُنشئ يتوقع نقاط.      |

## الخطوات التالية

* **إضافة إجراءات زر تفاعلي** عن طريق ربط العنصر بماكرو VBA أو معالج حدث .NET.  
* استكشاف عناصر تحكم ActiveX أخرى (مثل `CheckBox`، `ComboBox`) باستخدام نمط `InsertForms2OleControl` نفسه.  
* إذا كنت بحاجة إلى **إضافة زر تفاعلي** عبر صفحات متعددة، غلف منطق الإدراج في فئة مساعدة كما هو موضح أعلاه.

---

### الخاتمة

أنت الآن تعرف كيف **تُدرج زر أمر** في مستند، وتضيف ميزات **زر تفاعلي**، وتُحدد **نص الزر**، وتضيف عنصر تحكم **activex** بشكل صحيح باستخدام مقتطف C# بسيط. جرّب أحجامًا مختلفة، وتسميات، وربط أحداث لتخصيص الزر وفقًا لسير عمل تطبيقك.

برمجة سعيدة، ولا تتردد في مشاركة تنويعاتك في التعليقات!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مصدر يتضمن أمثلة شيفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [كيفية إدراج زر ActiveX في Word – تعيين تسمية الزر](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [كيفية تعيين موضع الزر في مستند Word باستخدام Java](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [إنشاء مستند Word فارغ وإضافة زر ActiveX (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}