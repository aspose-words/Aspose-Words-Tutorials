---
category: general
date: 2026-12-20
description: Create blank Word document in Java with Aspose.Words and learn how to
  insert an ActiveX command button, set button dimensions, and save the file.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: ar
lastmod: 2026-12-20
og_description: إنشاء مستند Word فارغ في Java باستخدام Aspose.Words، ثم إدراج زر أمر
  ActiveX، وتحديد أبعاده، وحفظ النتيجة.
og_image_alt: Blank Word document with an inserted ActiveX command button created
  using Java
og_title: إنشاء مستند Word فارغ وإضافة زر ActiveX في Java
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create blank Word document in Java with Aspose.Words and learn how
    to insert an ActiveX command button, set button dimensions, and save the file.
  headline: Create blank Word document and add ActiveX button in Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- ActiveX
- Word automation
title: Create blank Word document and add ActiveX button in Java
url: /ar/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# إنشاء مستند Word فارغ وإضافة زر ActiveX في Java

إذا كنت بحاجة إلى **إنشاء مستند Word فارغ** في Java، يوضح لك هذا الدليل كيفية القيام بذلك باستخدام Aspose.Words. ستتعلم أيضًا **كيفية إدراج زر ActiveX**، وتكوين حجمه، وحفظ الملف النهائي. تعمل الخطوات مع أي JDK حديث والإصدار التجريبي المجاني من Aspose.Words for Java.

إنشاء ملف Word برمجيًا يوفر عليك التنسيق اليدوي ويسمح بإنشاء تقارير تلقائية. بنهاية هذا الدليل ستحصل على ملف `.docx` يحتوي على زر أمر ActiveX مُسمى “Click Me”.

## المتطلبات المسبقة

- Java 17 أو أحدث مثبت
- Maven أو Gradle لإدارة التبعيات
- رخصة Aspose.Words for Java (أو نسخة التقييم)  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- معرفة أساسية ببرمجة Java

> **نصيحة احترافية:** عندما تقوم بتشغيل المثال للمرة الأولى، تقوم Aspose.Words بكتابة ملف ترخيص مؤقت. احتفظ بالملف بجانب ملف JAR المترجم لتجنب تحذيرات التقييم.

## إنشاء مستند Word فارغ باستخدام Aspose.Words

الخطوة الأولى هي إنشاء كائن `Document`. يمثل `Document` الفارغ ملف Word جديد تمامًا لا يحتوي على فقرات أو جداول أو أي عناصر أخرى.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` يوفر واجهة برمجة تطبيقات سلسة لإضافة المحتوى، وإدراج العناصر، والتنقل في شجرة المستند. في هذه المرحلة لا يزال الملف في الذاكرة؛ لم يتم كتابة أي شيء إلى القرص.

## كيفية إدراج زر ActiveX في مستند Word

تُظهر Aspose.Words الفئة `Forms2OleControl` للعمل مع عناصر ActiveX القديمة. ينشئ الاستدعاء التالي عنصر **CommandButton** ويضع المؤشر عند نقطة الإدراج.

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

طريقة `insertForms2OleControl` تُعيد مقبضًا يمكنك تكوينه قبل حفظ المستند. هذا هو جوهر **كيفية إدراج زر activex** في ملف Word باستخدام Java.

## كيفية ضبط أبعاد الزر

زر صغير جدًا أو غير محاذى يبدو غير احترافي. يمكنك ضبط عرضه وارتفاعه وإحداثياته عبر خصائص العنصر.

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

هذه الأسطر الأربعة تجيب على **كيفية ضبط أبعاد الزر** بشكل موثوق. القيم مُعبر عنها بالنقاط (1 pt = 1/72 inch)، وهو ما يتطابق مع نظام القياس الداخلي في Word.

## تعيين تسمية الزر

النص الذي يظهر على الزر يتم التحكم به عبر خاصية `Caption`. تعيين تسمية واضحة يحسن من قابلية الاستخدام.

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

يمكنك استبدال `"Click Me"` بأي سلسلة تناسب تطبيقك، مثل `"Submit"` أو `"Generate Report"`.

## حفظ والتحقق من ملف Word

أخيرًا، احفظ المستند على القرص. سيحتوي الملف على الصفحة الفارغة والزر ActiveX الذي تم إدراجه حديثًا.

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

بعد تشغيل البرنامج، افتح `output/CommandButton.docx` في Microsoft Word. يجب أن ترى صفحة واحدة مع زر موضعه عند الإحداثيات التي حددتها. النقر على الزر في Word سيُفعل سلوك ActiveX الافتراضي (وهو عادةً لا يفعل شيئًا ما لم تقم بإرفاق ماكرو).

### النتيجة المتوقعة

- ملف اسمه `CommandButton.docx` موجود في مجلد `output`.
- المستند يحتوي على صفحة فارغة واحدة.
- زر ActiveX **CommandButton** يُعرض عند (100 pt, 150 pt) بحجم 120 pt × 30 pt ومع التسمية “Click Me”.

## مثال كامل قابل للتنفيذ

فيما يلي ملف المصدر الكامل الذي يمكنك نسخه إلى بيئة التطوير المتكاملة (IDE) الخاصة بك. جميع الاستيرادات المطلوبة مشمولة، ويتبع الكود الهيكل خطوة بخطوة الموضح أعلاه.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // 1. Create a new blank document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2. Insert an ActiveX CommandButton control
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);

        // 3. Set button dimensions and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin

        // 4. Define the button caption
        commandBtn.setCaption("Click Me");

        // 5. Save the document
        doc.save("output/CommandButton.docx");
    }
}
```

## أسئلة شائعة وحالات خاصة

| السؤال | الجواب |
|----------|--------|
| **هل سيعمل الزر على جميع إصدارات Word؟** | زر CommandButton هو عنصر ActiveX قديم مدعوم من إصدارات Word المكتبية على Windows. لا يظهر في Word لنظام macOS أو Word Online. |
| **هل يمكنني إضافة ماكرو معالج النقر برمجيًا؟** | Aspose.Words لا يضمّ شفرة VBA. يجب إضافة ماكرو يدويًا أو عبر نموذج كائن Word بعد إنشاء المستند. |
| **ماذا إذا احتجت إلى نوع عنصر مختلف؟** | استبدل `Forms2OleControlType.COMMAND_BUTTON` بأي قيمة تعداد أخرى، مثل `CHECK_BOX` أو `OPTION_BUTTON`. |
| **كيف يمكن تغيير خط الزر أو لونه؟** | استخدم طرق `setFontName` و `setFontSize` و `setForeColor` على كائن `Forms2OleControl`. |
| **هل هناك طريقة لإدراج الزر في مستند موجود؟** | حمّل الملف الموجود باستخدام `new Document("Existing.docx")` ثم اتبع خطوات الإدراج نفسها. |

## الخطوات التالية

- استكشف تقنيات **create word document java** لإضافة الجداول والصور والنص المنسق.
- اجمع الزر مع ماكرو VBA لتنفيذ إجراءات مخصصة عند نقر المستخدم عليه.
- استخدم ميزة دمج البريد في Aspose.Words لإنشاء رسائل مخصصة تتضمن عناصر ActiveX.
- لحلول متعددة المنصات، فكر في استخدام عناصر التحكم بالمحتوى (`StructuredDocumentTag`) بدلاً من ActiveX، حيث أنها مدعومة في Word للويب.

---

باتباعك لهذا الدليل، أصبحت الآن تعرف كيفية **إنشاء مستند Word فارغ**، **إدراج زر أمر ActiveX**، و **ضبط أبعاد الزر** باستخدام Java. تعمل هذه الطريقة مع أي JDK حديث وتمنحك تحكمًا برمجيًا كاملًا في ملفات Word، مما يتيح إنشاء مستندات تلقائيًا للتقارير والنماذج والقوالب التفاعلية.

## ما الذي ينبغي أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات التي تم توضيحها في هذا الدليل. كل مصدر يتضمن أمثلة كود كاملة تعمل مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [إنشاء مستند Word فارغ وإضافة زر ActiveX (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [كيفية إدراج زر أمر في مستند Word باستخدام Java](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [كيفية إنشاء مستند Word فارغ باستخدام Aspose.Words for Java](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}