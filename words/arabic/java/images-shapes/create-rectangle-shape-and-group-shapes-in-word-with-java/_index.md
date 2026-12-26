---
category: general
date: 2026-12-20
description: إنشاء شكل مستطيل في مستند Word باستخدام Java، ثم تجميع الأشكال في Word،
  إضافة شكل خط، تعيين لون التعبئة، وتعيين لون الخط.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create rectangle shape
- group shapes in word
- add line shape
- set fill color
- set line color
language: ar
lastmod: 2026-12-20
og_description: Create rectangle shape in a Word document using Java, then group shapes
  in Word, add line shape, set fill color, and set line color.
og_image_alt: Screenshot of a Word document containing a grouped rectangle and line
  shape created with Java
og_title: إنشاء شكل مستطيل وتجمّع الأشكال في Word باستخدام Java
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create rectangle shape in a Word document using Java, then group shapes
    in Word, add line shape, set fill color, and set line color.
  headline: Create rectangle shape and group shapes in Word with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: إنشاء شكل مستطيل وتجميع الأشكال في Word باستخدام Java
url: /ar/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# إنشاء شكل مستطيل وتجميع الأشكال في Word باستخدام Java

إذا كنت بحاجة إلى **إنشاء شكل مستطيل** في مستند Word باستخدام Java، فإن هذا الدليل يوضح لك بالضبط كيفية القيام بذلك. ستتعلم أيضًا **تجميع الأشكال في Word**، **إضافة شكل خط**، **تعيين لون التعبئة**، و**تعيين لون الخط**—كل ذلك في مثال واحد قابل للتنفيذ.

العمل مع Word برمجيًا غالبًا ما يشعر كالتلاعب بالعديد من الكائنات الصغيرة. يزيل هذا البرنامج التعليمي التخمين من خلال إرشادك عبر كل خطوة، من تهيئة المستند إلى حفظ الملف النهائي. في النهاية ستحصل على ملف `.docx` يحتوي على مستطيل وخط، كلاهما داخل `GroupShape`.

## المتطلبات المسبقة

* Java 17 (أو أي JDK حديث) مثبت.
* مكتبة Aspose.Words for Java مضافة إلى مشروعك (إحداثيات Maven Central: `com.aspose:aspose-words:23.12`).
* إلمام أساسي بصياغة Java والبرمجة الكائنية التوجه.

لا توجد أدوات إضافية مطلوبة؛ الكود يعمل على أي منصة تدعم Java.

## الخطوة 1: إنشاء شكل مستطيل باستخدام DocumentBuilder

المهمة الأولى هي إنشاء مستند فارغ وإدراج مستطيل. سيصبح المستطيل لاحقًا جزءًا من شكل مجمع.

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Initialize a new empty document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Insert a rectangle shape (300 × 200 points) as a container
        // This container will later hold the rectangle and the line.
        GroupShape group = builder.insertGroupShape(300, 200);
```

*لماذا هذه الخطوة مهمة:* `DocumentBuilder` توفر واجهة برمجة تطبيقات عالية المستوى لإدراج الكائنات مباشرةً في تدفق المستند. بإنشاء `GroupShape` أولاً، تضمن أن المستطيل والخط يشتركان في نفس مساحة الإحداثيات، مما يجعل تحديد المواقع لاحقًا متوقعًا.

## الخطوة 2: تجميع الأشكال في Word باستخدام GroupShape

`GroupShape` يعمل كقماش يمكنه احتواء عدة أشكال فرعية. إضافة المستطيل إلى المجموعة يحافظ على تنظيمه ويسمح بالتحولات الجماعية (مثل تحريك الشكلين معًا).

```java
        // Create a rectangle shape
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);          // Width in points
        rectangle.setHeight(80);          // Height in points
        rectangle.setLeft(10);            // X‑offset inside the group
        rectangle.setTop(10);             // Y‑offset inside the group

        // Add the rectangle to the group
        group.appendChild(rectangle);
```

*نصيحة:* اضبط `setLeft` و `setTop` لتحديد موقع المستطيل بدقة حيث تحتاجه داخل المجموعة.

## الخطوة 3: إضافة شكل خط إلى المجموعة

الآن نقوم بإدراج خط سيشارك نفس نظام الإحداثيات مع المستطيل. هذا يوضح كيفية **إضافة شكل خط** إلى مجموعة مجمعة.

```java
        // Create a line shape
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);               // Length of the line
        line.setHeight(0);                // Height is zero for a straight line
        line.setLeft(120);                // Position it to the right of the rectangle
        line.setTop(40);                  // Align vertically with the rectangle

        // Add the line to the same group
        group.appendChild(line);
```

*لماذا هذا يعمل:* المظهر البصري للخط يُحدد بعرضه وخصائص `LineFormat`، وليس بالارتفاع. بتعيين الارتفاع إلى `0` يبقى الخط أفقيًا تمامًا.

## الخطوة 4: تعيين لون التعبئة للمستطيل

المستطيل بدون تعبئة يكون غير مرئي على صفحة بيضاء. استخدم **set fill color** لجعله بارزًا.

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*ملاحظة عملية:* `java.awt.Color` توفر مجموعة واسعة من الألوان المعرفة مسبقًا. يمكنك أيضًا إنشاء ألوان مخصصة باستخدام `new Color(r, g, b)`.

## الخطوة 5: تعيين لون الخط للخط

وبالمثل، يحتاج الخط إلى لون للحد ليكون مرئيًا. هذه الخطوة توضح **set line color**.

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*نصيحة:* `LineFormat` يتحكم ليس فقط في اللون بل أيضًا في نمط الشرط، الوزن، ونهايات الخط. لا تتردد في استكشاف `setWeight`، `setDashStyle`، إلخ، للحصول على مرئيات أغنى.

## الخطوة 6: حفظ المستند مع الأشكال المجمعة

أخيرًا، احفظ المستند إلى القرص. الملف الناتج يحتوي على المستطيل والخط، كلاهما داخل مجموعة واحدة.

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**النتيجة المتوقعة:** عند فتح `GroupShapeDemo.docx` في Microsoft Word يظهر مستطيل رمادي فاتح وخط أفقي أزرق، كلاهما قابل للتحديد ككائن مجمع واحد. يمكنك تحريكهما، تغيير حجمهما، أو تدويرهما معًا، وهو مثالي لإنشاء مخططات معقدة برمجيًا.

## مثال كامل قابل للتنفيذ

فيما يلي البرنامج الكامل دون أي أجزاء محذوفة. انسخه إلى ملف `InsertGroupShapeDemo.java`، أضف تبعية Aspose.Words، وشغّله.

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Step 2: Insert a GroupShape that will act as a container
        GroupShape group = builder.insertGroupShape(300, 200);

        // Step 3: Create a rectangle, configure its size, position and fill
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);
        rectangle.setHeight(80);
        rectangle.setLeft(10);
        rectangle.setTop(10);
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
        group.appendChild(rectangle);

        // Step 4: Create a line, set its dimensions, position and color
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);
        line.setHeight(0);
        line.setLeft(120);
        line.setTop(40);
        line.getLineFormat().setColor(java.awt.Color.BLUE);
        group.appendChild(line);

        // Step 5: Save the document
        doc.save("GroupShapeDemo.docx");
    }
}
```

شغّل البرنامج باستخدام:

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

سيتم وضع `GroupShapeDemo.docx` المُولد في الدليل الحالي.

## الأسئلة الشائعة والحالات الخاصة

| السؤال | الإجابة |
|----------|--------|
| **هل يمكنني إضافة أكثر من شكلين؟** | نعم. استدعِ `group.appendChild(yourShape)` لكل شكل إضافي. |
| **ماذا لو احتجت مجموعة مدوّرة؟** | بعد إنشاء المجموعة، استخدم `group.setRotationAngle(angleInDegrees)` لتدوير المجموعة بأكملها. |
| **هل هناك حد لحجم المجموعة؟** | حجم المجموعة يُحدد بالأبعاد التي تمررها إلى `insertGroupShape(width, height)`. زد هذه القيم إذا امتدت أشكالك خارج الحدود الحالية. |
| **كيف يمكنني تغيير حدود المستطيل؟** | استخدم `rectangle.getLineFormat().setColor(Color.BLACK)` و `rectangle.getLineFormat().setWeight(1.0)` لتعيين لون الحدود وسماكتها. |
| **ما نسخة Aspose.Words المطلوبة؟** | الكود يعمل مع Aspose.Words for Java 23.12 وما بعده؛ قد تكون الإصدارات الأقدم لها توقيعات طرق مختلفة. |

## الخلاصة

لقد تعلمت كيفية **إنشاء شكل مستطيل** في مستند Word باستخدام Java، **تجميع الأشكال في Word**، **إضافة شكل خط**، **تعيين لون التعبئة**، و**تعيين لون الخط**. يقدم لك هذا المثال المتكامل أساسًا قويًا لبناء مستندات Word أغنى برمجيًا.

بعد ذلك، فكر في استكشاف:

* **تطبيق نص على الأشكال** (`Shape.setText`).
* **استخدام `ShapeType.OVAL` أو `ShapeType.PICTURE`** لمزيد من التنوع البصري.
* **تصدير المستند إلى PDF** (`doc.save("output.pdf", SaveFormat.PDF)`).

لا تتردد في تجربة ألوان وأحجام وتحولات مجموعة مختلفة لتناسب احتياجاتك في التقارير أو إنشاء المخططات. برمجة سعيدة!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة شفرة كاملة تعمل مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [إضافة شكل مستطيل وتجميع الأشكال في Java](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [كيفية إنشاء وإدراج أشكال إهليلجية ومستطيلة داخل شكل مجموعة في مستند Word باستخدام Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [إنشاء مستند Word باستخدام Java – إخفاء الشكل وتعيين لون التعبئة](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}