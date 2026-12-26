---
category: general
date: 2026-12-20
description: كيفية إنشاء مخطط دائري في Word باستخدام Java. اتبع هذا الدليل خطوة بخطوة
  لإدراج وتنسيق مخطط دائري باستخدام Aspose.Words، بما في ذلك تفجير القطاعات.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to create pie chart in word
- Aspose.Words pie chart
- Java insertChart example
- Word document chart API
- chart explosion distance
- format pie chart in Word
language: ar
lastmod: 2026-12-20
og_description: كيفية إنشاء مخطط دائري في Word باستخدام Java. يشرح هذا الدرس خطوة
  بخطوة كيفية إدراج وتنسيق مخطط دائري باستخدام Aspose.Words، بما في ذلك تفجير شريحة.
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: Create a pie chart in Word with Java – step‑by‑step guide
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  headline: How to create pie chart in Word using Java
  type: TechArticle
- description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  name: How to create pie chart in Word using Java
  steps:
  - name: Open the generated file in Word.
    text: Open the generated file in Word.
  - name: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
    text: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
  - name: Check that the first slice is visibly separated from the rest (explosion
      effect).
    text: Check that the first slice is visibly separated from the rest (explosion
      effect).
  - name: If you added a title or data labels, verify they display correctly.
    text: If you added a title or data labels, verify they display correctly.
  type: HowTo
tags:
- Aspose.Words
- Java
- Word automation
title: كيفية إنشاء مخطط دائري في Word باستخدام Java
url: /ar/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إنشاء مخطط دائري في Word باستخدام Java

إنشاء مخطط دائري في Word باستخدام Java هو طلب شائع عند توليد تقارير أو لوحات معلومات برمجياً. في هذا الدرس ستتعلم كيفية إدراج مخطط دائري في مستند Word باستخدام **Aspose.Words for Java**، وتنسيقه، وتأكيد شريحة معينة عن طريق ضبط مسافة الانفجار الخاصة بها.

ستحصل في النهاية على ملف `.docx` يحتوي على مخطط دائري مُنسق بالكامل، جاهز للفتح في Microsoft Word أو أي عارض متوافق. لا تحتاج إلى أي تعديل يدوي بعد تشغيل الكود. يفترض الدليل أن لديك معرفة أساسية بـ Java وإصدار حديث من Aspose.Words (24.10 أو أحدث) مثبتاً.

## ما ستحتاجه

* Java 17 (أو أي JDK مدعوم)
* Aspose.Words for Java 24.10+ – تم إضافة طريقة `setExplosion` في هذا الإصدار
* بيئة تطوير متكاملة أو أداة بناء (Maven/Gradle) لإدارة ملف JAR الخاص بـ Aspose.Words
* صلاحية كتابة في الدليل الذي سيُحفظ فيه ملف Word

## الخطوة 1: إعداد Aspose.Words for Java

أضف تبعية Aspose.Words إلى مشروعك. إذا كنت تستخدم Maven، أدرج المقتطف التالي في `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

لـ Gradle، أضف:

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

بعد إضافة المكتبة إلى مسار الفئات (classpath)، يمكنك استيراد الفئات المطلوبة:

```java
import com.aspose.words.*;
```

> **نصيحة احترافية:** احرص على إبقاء ملف JAR الخاص بـ Aspose.Words في مسار الفئات أثناء وقت التشغيل؛ وإلا لن يتم العثور على فئات `DocumentBuilder` و `Chart`.

## الخطوة 2: إنشاء مستند Word فارغ

كائن `Document` يمثل حزمة `.docx` بالكامل. بدءاً بمستند فارغ يمنحك تحكمًا كاملاً في المحتوى الذي تضيفه.

```java
// Create a new blank document
Document document = new Document();
```

منشئ `Document` ينشئ تمثيلًا في الذاكرة لملف Word. لا يحدث أي إدخال/إخراج للملفات في هذه المرحلة، لذا تكون العملية سريعة وآمنة.

## الخطوة 3: الحصول على DocumentBuilder لإضافة المحتوى

`DocumentBuilder` هو الواجهة الأساسية لإدراج النصوص والجداول والمخططات. يعمل كالمؤشر الذي يتجول عبر المستند.

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

يتم وضع الـ builder تلقائيًا في بداية القسم الأول، جاهزًا لأمر الإدراج التالي.

## الخطوة 4: إدراج مخطط دائري بحجم محدد

توفر Aspose.Words طريقة `insertChart`، التي تنشئ مخططًا من النوع `ChartType` المطلوب. تُعيد الطريقة كائن `Chart` يمكنك تخصيصه أكثر.

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*لماذا هذا الحجم؟* عرض 400 pt (~5.5 in) وارتفاع 300 pt (~4.2 in) ينتج مخططًا يتناسب بشكل مريح مع صفحة A4 أو Letter القياسية دون الحاجة لتكبير إضافي.

## الخطوة 5: إبراز شريحة بتعيين مسافة الانفجار

خاصية `Explosion` تسحب شريحة بعيدًا عن مركز الدائرة، مما يجذب انتباه القارئ إلى تلك القطعة. تم تقديم هذه الميزة في Aspose.Words 24.10، لذا تأكد من أنك تستخدم هذا الإصدار أو أحدث.

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*كيف تعمل:* `getSeries()` تُعيد مجموعة من سلاسل البيانات؛ المخطط الدائري عادةً ما يحتوي على سلسلة واحدة. `setExplosion(15)` يحرك الشريحة 15 pt إلى الخارج، مُنشئًا إبرازًا بصريًا.

### خيارات تنسيق إضافية (اختياري)

يمكنك تخصيص المخطط أكثر عبر الوصول إلى كائنات `ChartData` و `ChartTitle`:

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

هذه الاستدعاءات ليست ضرورية لسيناريو "كيفية إنشاء مخطط دائري في Word" الأساسي، لكنها تُظهر مرونة **API مخططات مستند Word**.

## الخطوة 6: حفظ المستند الذي يحتوي على المخطط الدائري المُنسق

أخيرًا، اكتب المستند إلى القرص. اختر موقعًا يمكن لعملية Java الخاصة بك الكتابة فيه.

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

عند فتح `PieChart.docx` في Microsoft Word، سترى مخططًا دائريًا مع الشريحة الأولى منفجرة بمقدار 15 pt، وعنوان، وعلامات بيانات إذا أضفتها.

## التحقق من النتيجة

1. افتح الملف المُولد في Word.  
2. تأكد من أن المخطط يظهر بالحجم المتوقع (≈5.5 × 4.2 بوصة).  
3. تحقق من أن الشريحة الأولى منفصلة بوضوح عن البقية (تأثير الانفجار).  
4. إذا أضفت عنوانًا أو علامات بيانات، تأكد من عرضها بشكل صحيح.

إذا كان المخطط مفقودًا أو لم تُنفجر الشريحة، راجع أنك تستخدم Aspose.Words 24.10+ وأن استدعاء `setExplosion` تم تنفيذه بعد إنشاء المخطط.

## الأخطاء الشائعة وكيفية تجنبها

| المشكلة | لماذا يحدث | الحل |
|-------|----------------|-----|
| `NoSuchMethodError` لـ `setExplosion` | استخدام نسخة أقدم من Aspose.Words | الترقية إلى 24.10 أو أحدث |
| المخطط يظهر فارغًا | لم تُضاف سلسلة بيانات أو السلسلة فارغة | أضف على الأقل نقطة بيانات واحدة إلى السلسلة قبل استدعاء `setExplosion` |
| الملف غير موجود عند الحفظ | دليل الإخراج غير موجود أو لا يملك صلاحية كتابة | أنشئ الدليل (`new File("output").mkdirs()`) أو اختر مسارًا قابلًا للكتابة |
| حجم المخطط كبير جدًا بالنسبة للصفحة | العرض/الارتفاع يتجاوزان هوامش الصفحة | قلل الأبعاد (مثلاً 350 × 250 pt) أو عدل هوامش الصفحة |

## مثال كامل قابل للتنفيذ



## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة شفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [How to explode pie slice in Java – Aspose.Words chart tutorial](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [How to create pie chart in Word and save docx as PDF](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [How to insert a pie chart into a Word document using Java](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}