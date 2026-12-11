---
"description": "تعرّف على كيفية تعيين خيارات افتراضية لعلامات البيانات في مخطط بياني باستخدام Aspose.Words لـ .NET. اتبع دليلنا خطوة بخطوة لإنشاء المخططات البيانية وتخصيصها بسهولة."
"linktitle": "تعيين الخيارات الافتراضية لعناوين البيانات في الرسم البياني"
"second_title": "واجهة برمجة تطبيقات معالجة المستندات Aspose.Words"
"title": "تعيين الخيارات الافتراضية لعناوين البيانات في الرسم البياني"
"url": "/ar/net/programming-with-charts/default-options-for-data-labels/"
"weight": 10
date: 2025-03-10
lastmod: 2025-04-30
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/main-container >}}

{{< blocks/products/pf/tutorial-page-section >}}

# تعيين الخيارات الافتراضية لعناوين البيانات في الرسم البياني

## مقدمة

أهلاً! هل أنت متحمس للانطلاق في عالم أتمتة المستندات؟ سنستكشف اليوم كيفية استخدام Aspose.Words لـ .NET لإنشاء مستندات برمجية رائعة. Aspose.Words مكتبة فعّالة تُمكّنك من التعامل مع مستندات Word بسهولة، وفي هذا البرنامج التعليمي، سنركز على تعيين خيارات افتراضية لعناوين البيانات في المخططات. سواءً كنت مطورًا محترفًا أو مبتدئًا، سيرشدك هذا الدليل خطوة بخطوة ليساعدك على البدء في العمل بسرعة.

## المتطلبات الأساسية

قبل أن نبدأ، تأكد من تجهيز كل ما تحتاجه لمتابعة هذا البرنامج التعليمي. إليك قائمة مرجعية سريعة:

- Visual Studio أو أي بيئة تطوير متكاملة أخرى متوافقة مع .NET: هذا هو المكان الذي ستكتب فيه التعليمات البرمجية الخاصة بك وتشغلها.
- Aspose.Words لـ .NET: يمكنك [تنزيل أحدث إصدار](https://releases.aspose.com/words/net/) وتثبيته في مشروعك.
- المعرفة الأساسية ببرمجة C#: على الرغم من أن هذا الدليل مناسب للمبتدئين، إلا أن القليل من المعرفة بـ C# سيكون مفيدًا.
- تم تثبيت .NET Framework: تأكد من تثبيت .NET Framework على جهازك.
- ترخيص مؤقت لـ Aspose.Words: احصل على واحد [هنا](https://purchase.aspose.com/temporary-license/) لفتح الوظائف الكاملة.

بمجرد حصولك على هذه المتطلبات الأساسية، سنكون جاهزين للانطلاق!

## استيراد مساحات الأسماء

أولاً، لنُعِدّ مشروعنا ونستورد مساحات الأسماء اللازمة. هذه المساحات أساسية للوصول إلى وظيفة Aspose.Words.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.ReportingServices;
```

## الخطوة 1: إنشاء مستند جديد


تبدأ الرحلة بإنشاء مستند جديد وتهيئة `DocumentBuilder`. ال `DocumentBuilder` توفر الفئة مجموعة من الأساليب للتعامل مع محتوى المستند بسهولة.

```csharp
// المسار إلى دليل المستندات الخاص بك
string dataDir = "YOUR DOCUMENT DIRECTORY";

// إنشاء مستند جديد
Document doc = new Document();

// تهيئة DocumentBuilder
DocumentBuilder builder = new DocumentBuilder(doc);
```

### توضيح

في هذه الخطوة، قمنا بإعداد المستند والمنشئ الذي سنستخدمه لإدراج المحتوى وتنسيقه. `dataDir` يحتوي المتغير على المسار الذي سنحفظ فيه مستندنا النهائي.

## الخطوة 2: إدراج مخطط

بعد ذلك، سنضيف مخططًا دائريًا إلى مستندنا. `InsertChart` طريقة `DocumentBuilder` تجعل هذه الفئة هذا الأمر سهلاً للغاية.

```csharp
// إدراج مخطط دائري
Shape shape = builder.InsertChart(ChartType.Pie, 432, 252);

// الوصول إلى كائن الرسم البياني
Chart chart = shape.Chart;
```

### توضيح

هنا، نقوم بإدراج مخطط دائري في مستندنا. `InsertChart` تتطلب هذه الطريقة نوع المخطط، وعرضه، وارتفاعه كمعلمات. بعد إدراج المخطط، يمكننا الوصول إلى كائن المخطط لمزيد من التعديل عليه.

## الخطوة 3: تخصيص سلسلة المخططات

الآن، سنمسح أي سلسلة موجودة في الرسم البياني ونضيف سلسلتنا المخصصة. ستمثل هذه السلسلة نقاط بياناتنا.

```csharp
// مسح سلسلة المخططات الموجودة
chart.Series.Clear();

// إضافة سلسلة جديدة إلى الرسم البياني
ChartSeries series = chart.Series.Add("Aspose Series 1",
    new string[] { "Category 1", "Category 2", "Category 3" },
    new double[] { 2.7, 3.2, 0.8 });
```

### توضيح

في هذه الخطوة، نتأكد من أن مخططنا فارغ بمسح أي سلسلة موجودة مسبقًا. ثم نضيف سلسلة جديدة بفئات وقيم مخصصة، والتي ستظهر في مخططنا الدائري.

## الخطوة 4: تعيين الخيارات الافتراضية لعناوين البيانات

تُعدّ تسميات البيانات أساسيةً لجعل مخططك غنيّاً بالمعلومات. سنُحدّد خياراتٍ لعرض النسبة المئوية والقيمة، وسنُخصّص الفاصل.

```csharp
// الوصول إلى مجموعة تسميات البيانات
ChartDataLabelCollection labels = series.DataLabels;

// تعيين خيارات تسمية البيانات
labels.ShowPercentage = true;
labels.ShowValue = true;
labels.ShowLeaderLines = false;
labels.Separator = " - ";
```

### توضيح

هنا، نقوم بالوصول إلى `DataLabels` خاصية سلسلتنا لتخصيص مظهر كل علامة بيانات والمعلومات المعروضة عليها. اخترنا عرض النسبة المئوية والقيمة، وإخفاء الخطوط الرئيسية، وتعيين فاصل مخصص.

## الخطوة 5: حفظ المستند

أخيرًا، سنحفظ مستندنا في المجلد المحدد. تضمن هذه الخطوة كتابة جميع تغييراتنا في ملف.

```csharp
// حفظ المستند
doc.Save(dataDir + "WorkingWithCharts.DefaultOptionsForDataLabels.docx");
```

### توضيح

في هذه الخطوة الأخيرة، نقوم بحفظ مستندنا باستخدام `Save` الطريقة. سيتم حفظ المستند في الدليل المحدد بواسطة `dataDir`، باسم "WorkingWithCharts.DefaultOptionsForDataLabels.docx".

## خاتمة

ها قد انتهيت! لقد أنشأتَ بنجاح مستند Word بمخطط دائري مُخصّص باستخدام Aspose.Words لـ .NET. تُسهّل هذه المكتبة الفعّالة أتمتة إنشاء المستندات ومعالجتها، مما يوفر عليك الوقت والجهد. سواءً كنت تُنشئ تقارير أو فواتير أو أي نوع آخر من المستندات، فإن Aspose.Words يُلبّي جميع احتياجاتك.

لا تتردد في استكشاف [توثيق Aspose.Words](https://reference.aspose.com/words/net/) لمزيد من الميزات والأمثلة. برمجة ممتعة!

## الأسئلة الشائعة

### هل يمكنني استخدام Aspose.Words مجانًا؟
يمكنك استخدام Aspose.Words مجانًا مع [رخصة مؤقتة](https://purchase.aspose.com/temporary-license/) أو استكشف ميزاته باستخدام [نسخة تجريبية مجانية](https://releases.aspose.com/).

### كيف أحصل على الدعم لـ Aspose.Words؟
يمكنك الحصول على الدعم من خلال [منتدى دعم Aspose.Words](https://forum.aspose.com/c/words/8).

### هل يمكنني إضافة أنواع أخرى من الرسوم البيانية؟
نعم، يدعم Aspose.Words أنواعًا مختلفة من المخططات، مثل المخططات الشريطية والخطية والعمودية. تحقق من [التوثيق](https://reference.aspose.com/words/net/) لمزيد من التفاصيل.

### هل Aspose.Words متوافق مع .NET Core؟
نعم، Aspose.Words متوافق مع .NET Core. يمكنك العثور على مزيد من المعلومات في [التوثيق](https://reference.aspose.com/words/net/).

### كيف يمكنني شراء ترخيص لـ Aspose.Words؟
يمكنك شراء ترخيص من [متجر أسبووز](https://purchase.aspose.com/buy).




{{< /blocks/products/pf/tutorial-page-section >}}


{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}


{{< blocks/products/products-backtop-button >}}