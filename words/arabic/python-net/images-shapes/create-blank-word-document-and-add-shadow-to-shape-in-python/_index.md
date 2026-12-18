---
category: general
date: 2026-12-01
description: إنشاء مستند Word فارغ في بايثون، ثم تعلم كيفية إضافة ظل إلى شكل، وتطبيق
  تأثير الظل، وتغيير شفافية الظل للحصول على مستندات مصقولة.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to add shadow
- add shadow to shape
- apply shadow effect
- change shadow opacity
language: ar
lastmod: 2026-12-01
og_description: إنشاء مستند Word فارغ باستخدام Python، ثم إضافة ظل إلى شكل، وتطبيق
  تأثير الظل، وتغيير شفافية الظل للحصول على مستندات مصقولة.
og_image_alt: Illustration of create blank word document with a shape featuring a
  shadow effect
og_title: إنشاء مستند Word فارغ وإضافة ظل إلى الشكل في بايثون
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Create blank word document in Python, then learn how to add shadow
    to a shape, apply shadow effect, and change shadow opacity for polished documents.
  headline: Create blank word document and add shadow to shape in Python
  type: TechArticle
tags:
- Aspose.Words
- Python
- Word automation
- Shadow effect
title: إنشاء مستند Word فارغ وإضافة ظل إلى الشكل في Python
url: /ar/python/images-shapes/create-blank-word-document-and-add-shadow-to-shape-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# إنشاء مستند Word فارغ وإضافة ظل إلى الشكل في Python

إذا كنت بحاجة إلى **إنشاء مستند Word فارغ** باستخدام Aspose.Words for Python، فإن هذا الدليل يوضح لك الخطوات الدقيقة. ستكتشف أيضًا **كيفية إضافة ظل** إلى شكل، **تطبيق تأثير الظل**، و**تغيير شفافية الظل** للحصول على مظهر احترافي.

المستند الفارغ هو القالب لكل مهمة أتمتة Word. بنهاية هذا البرنامج التعليمي ستتمكن من إنشاء ملف `.docx` فارغ، وإدراج شكل، وتخصيص مظهر ظله—كل ذلك ببضع أسطر من كود Python.

## ما ستحتاجه

* Python 3.8 أو أحدث.
* حزمة `aspose-words` (`pip install aspose-words`).
* إلمام أساسي ببرمجة Python.
* بيئة تطوير متكاملة (IDE) أو محرر نصوص من اختيارك.

هذه المتطلبات المسبقة تضمن تشغيل الكود دون أي تكوين إضافي.

## إنشاء مستند Word فارغ – الإعداد الأولي

الخطوة الأولى هي إنشاء كائن `Document` فارغ. هذا الكائن يمثل ملف Word فارغ تمامًا يمكنك ملؤه لاحقًا بالمحتوى.

```python
import aspose.words as aw

# Step 1: Create a new blank document
doc = aw.Document()
```

`aw.Document()` ينشئ تمثيلًا في الذاكرة لملف `.docx` بدون فقرات أو جداول أو أشكال. البدء من صفحة نظيفة يضمن أن أي تنسيق تضيفه يكون تحت سيطرتك الكاملة.

## إضافة شكل إلى المستند

يمكن تطبيق الظل فقط على كائن رسم. هنا نقوم بإدراج شكل مستطيل بسيط في الصفحة الأولى.

```python
# Step 2: Insert a rectangle shape
builder = aw.DocumentBuilder(doc)
builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)  # width=100pt, height=50pt
```

`DocumentBuilder` يوفر واجهة برمجة تطبيقات مريحة لإدراج الكائنات. يصبح الشكل هو الطفل الأول في شجرة العقد الخاصة بالمستند، وهو ما يلزم للخطوة التالية التي تسترجع الشكل.

## كيفية إضافة ظل إلى شكل

الآن نحدد الشكل الذي أضفناه للتو ونفعل ظله. كائن `ShadowFormat` يتحكم في كل جانب بصري من الظل.

```python
# Step 3: Retrieve the first shape (index 0) and make the shadow visible
shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
shadow = shape.shadow_format
shadow.visible = True
```

ضبط `visible` إلى `True` يُفعِّل الظل. إذا كان المستند لا يحتوي على أي أشكال، فإن `get_child` سيُثير خطأ؛ لذلك تأكد من وجود شكل قبل استدعاء هذه الطريقة (كما فعلنا في الخطوة السابقة).

## تطبيق إعدادات تأثير الظل

مظهر الظل يُحدد بواسطة الإزاحة، نصف قطر الضبابية، واللون. تعديل هذه القيم يتيح لك محاكاة الإضاءة الواقعية.

```python
# Step 4: Configure shadow appearance
shadow.offset_x = 5          # Horizontal offset in points
shadow.offset_y = 5          # Vertical offset in points
shadow.blur = 3              # Blur radius – larger values create softer edges
shadow.color = aw.drawing.Color.black
```

* `offset_x` و `offset_y` يحركان الظل بالنسبة إلى الشكل.
* `blur` يحدد مدى تشوش حافة الظل.
* `color` يتيح لك اختيار أي قيمة RGB؛ الأسود هو الإعداد الافتراضي الشائع.

هذه المعلمات معًا تشكل منطق **تطبيق تأثير الظل** الذي تحتاجه لمعظم المستندات.

## تغيير شفافية الظل للحصول على مظهر مضبوط بدقة

الشفافية تتحكم في مدى شفافية الظل. القيمة `0` تعني شفافية كاملة، بينما `1` تعني عدم شفافية مطلق.

```python
# Step 5: Adjust shadow transparency
shadow.opacity = 0.5   # 50 % opacity – semi‑transparent shadow
```

من خلال تعديل `opacity`، يمكنك إنشاء إشارات عمق خفيفة أو ظلال جريئة ودرامية. هذا يُكمل جزء **تغيير شفافية الظل** من البرنامج التعليمي.

## حفظ المستند

بعد ضبط الظل، احفظ المستند على القرص. يمكنك فتح الملف الناتج في Microsoft Word للتحقق من التأثير.

```python
# Step 6: Save the document
output_path = "ShadowShape.docx"
doc.save(output_path)
print(f"Document saved to {output_path}")
```

عند فتح *ShadowShape.docx*، سترى صفحة فارغة تحتوي على مستطيل بظل ناعم شبه شفاف مُزاح بمقدار 5 pt في كلا الاتجاهين.

![نتيجة إنشاء مستند Word فارغ مع شكل يحتوي على تأثير الظل](https://example.com/placeholder-image.png){: .center-image alt="نتيجة إنشاء مستند Word فارغ مع شكل يحتوي على تأثير الظل"}

*الصورة أعلاه تُظهر النتيجة النهائية: شكل مستطيل مع ظل مرئي مُطبق.*

## مثال كامل قابل للتنفيذ

جمع جميع الخطوات معًا يمنحك سكريبتًا مستقلًا يمكنك تشغيله فورًا.

```python
import aspose.words as aw

def create_document_with_shadow(output_path: str):
    # Create a blank document
    doc = aw.Document()

    # Insert a rectangle shape
    builder = aw.DocumentBuilder(doc)
    builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)

    # Retrieve the shape and enable shadow
    shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
    shadow = shape.shadow_format
    shadow.visible = True

    # Configure shadow appearance
    shadow.offset_x = 5
    shadow.offset_y = 5
    shadow.blur = 3
    shadow.color = aw.drawing.Color.black

    # Change shadow opacity
    shadow.opacity = 0.5

    # Save the document
    doc.save(output_path)
    print(f"Document saved to {output_path}")

if __name__ == "__main__":
    create_document_with_shadow("ShadowShape.docx")
```

**الناتج المتوقع:** ملف باسم *ShadowShape.docx* يحتوي على صفحة واحدة بها مستطيل يلقي ظلًا بنسبة 50 % شفافية، مع ضبابية وإزاحة بمقدار 5 pt.

## المشكلات الشائعة ونصائح الممارسات الأفضل

* **وجود الشكل:** يجب دائمًا إضافة شكل قبل محاولة الوصول إلى `shadow_format`. محاولة استرجاع شكل غير موجود تُثير `ValueError`.
* **الوحدات:** الإزاحات والضبابية تُقاس بالنقاط (1 pt = 1/72 in). اضبط هذه القيم بناءً على تخطيط المستند النهائي.
* **الأداء:** تمكين الظلال على العديد من الأشكال قد يزيد من حجم الملف. استخدمها باعتدال للعناوين أو الرسومات التوضيحية.
* **اتساق اللون:** إذا كان مستندك يستخدم لوحة ألوان الشركة، اضبط `shadow.color` لتطابق اللوحة للحصول على مظهر متناسق.

## الخلاصة

أنت الآن تعرف كيفية **إنشاء مستند Word فارغ** في Python، **إضافة ظل إلى الشكل**، **تطبيق تأثير الظل**، و**تغيير شفافية الظل** لتحقيق نمط بصري مصقول. المثال الكامل يُظهر سير عمل بسيط لكنه فعال يمكن توسيعه لسيناريوهات أكثر تعقيدًا مثل عدة أشكال، ظلال متدرجة، أو شفافية ديناميكية بناءً على إدخال المستخدم.

### ما التالي؟

* استكشف **إضافة ظل إلى الشكل** باستخدام قيم `ShapeType` مختلفة (مثل `ELLIPSE`، `CLOUD`).
* اجمع الظلال مع خيارات تنسيق أخرى مثل الحواف أو الانعكاسات.
* قم بأتمتة معالجة دفعة من المستندات الحالية لإضافة تنسيق ظل متسق عبر مجموعة التقارير.

لا تتردد في تجربة المعلمات ودمج هذه التقنية في خطوط إنتاج المستندات الخاصة بك. برمجة سعيدة!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مصدر يتضمن أمثلة كود كاملة تعمل مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [إنشاء مستند Word فارغ وإضافة ظل إلى الشكل – دليل Python كامل](/words/english/python-net/images-shapes/create-blank-word-document-and-add-shadow-to-shape-full-pyth/)
- [كيفية إضافة ظل إلى شكل Word باستخدام Python](/words/english/python-net/images-shapes/how-to-add-shadow-to-a-word-shape-using-python/)
- [إضافة ظل إلى الشكل في Word باستخدام Python – دليل كامل](/words/english/python-net/images-shapes/add-shadow-to-shape-in-word-with-python-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}