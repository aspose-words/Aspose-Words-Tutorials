---
category: general
date: 2026-12-31
description: تعلم كيفية إنشاء مستند Word فارغ، تجميع الأشكال، وإخفائها باستخدام Java.
  يغطي هذا الدليل تجميع الأشكال وإخفائها في Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to hide shapes
- how to group shapes
language: ar
lastmod: 2026-12-31
og_description: أنشئ مستند Word فارغ، اجمع الأشكال في مجموعة، وأخفها باستخدام Java.
  اتبع هذا الدليل الكامل لإتقان التعامل مع الأشكال في Aspose.Words.
og_image_alt: Screenshot of a Java editor showing code that creates a blank Word document
  and groups hidden shapes
og_title: إنشاء مستند Word فارغ وإدارة الأشكال في Java – دليل خطوة بخطوة
schemas:
- author: Aspose
  dateModified: '2026-12-31'
  description: Learn how to create a blank Word document, group shapes, and hide them
    using Java. This guide covers shape grouping and hiding in Aspose.Words.
  headline: How to create a blank Word document and manipulate shapes with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: كيفية إنشاء مستند Word فارغ ومعالجة الأشكال باستخدام Java
url: /ar/java/images-shapes/how-to-create-a-blank-word-document-and-manipulate-shapes-wi/
---

# كيفية إنشاء مستند Word فارغ ومعالجة الأشكال باستخدام Java

إذا كنت بحاجة إلى **إنشاء مستند Word فارغ** يحتوي لاحقًا على رسومات مخصصة، فإن هذا الدرس يوضح لك الطريقة بالضبط. ستتعرف على كيفية تجميع عدة كائنات رسم، إخفاء المجموعة بالكامل، وأخيرًا حفظ النتيجة كملف `.docx`—كل ذلك باستخدام Java و Aspose.Words.

بالإضافة إلى الهدف الأساسي، سنغطي **كيفية تجميع الأشكال** و **كيفية إخفاء الأشكال** حتى لا تظهر عند فتح المستند. في نهاية هذا الدليل ستحصل على مقتطف كود قابل لإعادة الاستخدام يمكنك إدراجه في أي مشروع Java.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من توفر ما يلي:

| المتطلب | السبب |
|-------------|--------|
| Java 17 أو أحدث | أحدث ميزات اللغة وأداء أفضل |
| Aspose.Words for Java 24.10 (أو أحدث) | يوفر واجهات `Document`، `DocumentBuilder`، `GroupShape`، و `Shape` المستخدمة في المثال |
| أداة بناء Maven أو Gradle | تسهل إضافة تبعية Aspose.Words |
| بيئة تطوير متكاملة مثل IntelliJ IDEA أو Eclipse | لتسهيل التجميع وتصحيح الأخطاء |

أضف تبعية Aspose.Words إلى ملف `pom.xml` إذا كنت تستخدم Maven:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
</dependency>
```

أو إلى `build.gradle` إذا كنت تستخدم Gradle:

```gradle
implementation 'com.aspose:aspose-words:24.10'
```

## الخطوة 1: إنشاء مستند Word فارغ

الخطوة الأولى هي إنشاء كائن `Document` فارغ. يمثل هذا الكائن الملف Word بالكامل ويبدأ دون أي محتوى.

```java
// Step 1: Create a new blank document and a builder to edit it
Document doc = new Document();                 // Empty .docx container
DocumentBuilder builder = new DocumentBuilder(doc); // Helper for inserting elements
```

*لماذا هذا مهم*: المستند الفارغ يمنحك لوحة رسم نظيفة. يُسهّل `DocumentBuilder` إدراج الأشكال والفقرات والعناصر الأخرى دون الحاجة إلى التنقل يدويًا في شجرة المستند.

## الخطوة 2: إدراج مجموعة أشكال لاحتواء كائنات الرسم الأخرى

**مجموعة الأشكال** تعمل كحاوية؛ أي شكل تضيفه إليها يتحرك ويتنسيق معًا. هذا هو جوهر **كيفية تجميع الأشكال** في Aspose.Words.

```java
// Step 2: Insert a group shape that will contain other drawing objects
// Width = 400 points, Height = 300 points (1 point = 1/72 inch)
GroupShape group = builder.insertGroupShape(400, 300);
```

*لماذا هذا مهم*: تجميع الأشكال مفيد عندما تحتاج إلى التعامل مع عدة رسومات كوحدة واحدة—مثلاً، نقل الشعار مع التسمية التوضيحية معًا.

## الخطوة 3: إضافة شكل مستطيل داخل المجموعة

الآن نقوم بإنشاء مستطيل، ضبط أبعاده، وربطه بالمجموعة التي أنشأناها مسبقًا.

```java
// Step 3: Create a rectangle shape, set its size, and add it to the group
Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
rectangle.setWidth(200);   // 200 points ≈ 2.78 inches
rectangle.setHeight(100);  // 100 points ≈ 1.39 inches
group.appendChild(rectangle); // Place rectangle inside the group
```

*لماذا هذا مهم*: بإلحاق المستطيل بـ `GroupShape`، يرث رؤية الموقع وتنسيق المجموعة. يمكنك إضافة أي عدد من الأشكال حسب الحاجة—خطوط، صور، مربعات نصية—باستخدام نفس طريقة `appendChild`.

## الخطوة 4: إخفاء المجموعة بالكامل بحيث لا تكون مرئية عند فتح المستند

أحيانًا تحتاج إلى تخزين بيانات وصفية أو رسومات نائبة يجب أن تظل غير مرئية حتى خطوة لاحقة. هذا هو جوهر **كيفية إخفاء الأشكال**.

```java
// Step 4: Hide the entire group so it is not visible when the document opens
group.setHidden(true);
```

*لماذا هذا مهم*: ضبط `Hidden` إلى `true` يجعل المجموعة غير مرئية في واجهة Word. تبقى بيانات الشكل موجودة في الملف، مما يتيح لك إظهارها برمجيًا لاحقًا إذا لزم الأمر.

## الخطوة 5: حفظ المستند على القرص

أخيرًا، احفظ المستند في الموقع الذي تختاره. سيحتوي الملف على مجموعة الأشكال المخفية.

```java
// Step 5: Save the document with the group shape
String outputPath = "output/GroupShapeExample.docx";
doc.save(outputPath);
System.out.println("Document saved to " + outputPath);
```

*لماذا هذا مهم*: الحفظ يُكمل جميع التغييرات. يجب أن يكون مجلد `output` موجودًا أو يمكنك إنشاؤه برمجيًا باستخدام `new File("output").mkdirs();`.

## مثال كامل قابل للتنفيذ

بتجميع كل ما سبق، إليك برنامج Java مستقل يمكنك تجميعه وتشغيله مباشرة.

```java
import com.aspose.words.*;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class GroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Ensure output directory exists
        Path outDir = Path.of("output");
        if (!Files.exists(outDir)) {
            Files.createDirectory(outDir);
        }

        // 1️⃣ Create a blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Insert a group shape (400x300 points)
        GroupShape group = builder.insertGroupShape(400, 300);

        // 3️⃣ Create a rectangle (200x100 points) and add it to the group
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(200);
        rectangle.setHeight(100);
        group.appendChild(rectangle);

        // 4️⃣ Hide the whole group
        group.setHidden(true);

        // 5️⃣ Save the file
        String outputFile = outDir.resolve("GroupShapeExample.docx").toString();
        doc.save(outputFile);
        System.out.println("Document successfully created at: " + outputFile);
    }
}
```

**الناتج المتوقع**

عند فتح `GroupShapeExample.docx` في Microsoft Word، سيظهر المستند فارغًا تمامًا لأن مجموعة الأشكال مخفية. إذا فحصت الملف باستخدام لوحة “Selection Pane” في Word (`Home → Editing → Select → Selection Pane…`)، ستلاحظ مجموعة مخفية باسم “GroupShape”. إلغاء تحديد أيقونة العين سيظهر المستطيل.

## أسئلة شائعة وتعامل مع الحالات الخاصة

| السؤال | الجواب |
|----------|--------|
| *هل يمكن إظهار المجموعة لاحقًا؟* | نعم. استرجع المجموعة عبر `doc.getChildNodes(NodeType.GROUP_SHAPE, true)` واستدعِ `setHidden(false)`. |
| *ماذا لو احتجت إلى عدة أشكال داخل نفس المجموعة؟* | استدعِ `group.appendChild(otherShape)` لكل شكل إضافي. جميع الأطفال يشاركون رؤية وتحويل المجموعة. |
| *هل يؤثر علم الإخفاء على الطباعة؟* | الأشكال المخفية **لا** تُطبع افتراضيًا، وفق سلوك Word. |
| *هل هناك تأثير على الأداء عندما توجد مجموعات مخفية كثيرة؟* | تأثير ضئيل. تظل العقد المخفية جزءًا من شجرة المستند، لكنها لا تزيد من زمن العرض بشكل ملحوظ. |
| *هل يمكن ضبط خصائص أخرى (مثل الدوران) على المجموعة؟* | بالتأكيد. استخدم `group.setRotation(double angle)` أو `group.setLeft(double x)`, `group.setTop(double y)` لإعادة تموضع أو تدوير المجموعة بالكامل. |

## نصائح احترافية

- **استخدم أسماء وصفية**: عيّن اسمًا ذا معنى للمجموعة (`group.setName("LogoGroup")`) لتسهيل الاسترجاع لاحقًا.
- **إخفاء/إظهار دفعي**: إذا احتجت لتبديل الرؤية لعدة مجموعات، قم بالتكرار عليها وضبط `Hidden` مرة واحدة لتقليل استدعاءات API.
- **دمج مع العلامات المرجعية (Bookmarks)**: اجمع المجموعات المخفية مع العلامات المرجعية لإنشاء قوالب تفاعلية يمكن كشفها برمجيًا بناءً على مدخلات المستخدم.

## الخطوات التالية

الآن بعد أن أتقنت **إنشاء مستند Word فارغ**، **كيفية تجميع الأشكال**، و **كيفية إخفاء الأشكال**، يمكنك استكشاف ما يلي:

- إضافة صور إلى مجموعة أشكال (`ShapeType.IMAGE`).
- تطبيق حدود وألوان تعبئة على الأشكال للحصول على مظهر أكثر غنى.
- استخدام **لوحة الاختيار** برمجيًا لسرد جميع الكائنات المخفية.
- تحويل ملف `.docx` الناتج إلى PDF مع الحفاظ على العناصر المخفية (استخدم `doc.save("output.pdf")`).

تتيح لك هذه الإضافات بناء قوالب مستندات متقدمة، مولدات تقارير آلية، ومكونات واجهة مستخدم ديناميكية تعتمد على Word.

---

*لقد تعلمت كيفية إنشاء مستند Word فارغ، تجميع كائنات الرسم، إخفائها، وحفظ الملف باستخدام Java. لا تتردد في تعديل الكود لسيناريوهات الأتمتة الخاصة بك، وشارك نتائجك في التعليقات!*

## ما الذي ينبغي أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مصدر يتضمن أمثلة شاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [How to create a blank Word document and group shapes in Java](/words/english/java/images-shapes/how-to-create-a-blank-word-document-and-group-shapes-in-java/)
- [How to create and insert ellipse and rectangle shapes inside a group shape in a Word document using Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Create a Word document programmatically, add and hide a shape in Java using Aspose.Words](/words/english/java/images-shapes/create-word-document-programmatically-and-add-a-shape-in-jav/)