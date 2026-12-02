---
category: general
date: 2026-12-01
description: تصدير معادلات Word إلى LaTeX باستخدام Python. يوضح هذا الدليل كيفية حفظ
  ملف Word كملف txt وتحويل معادلات Word إلى LaTeX بكفاءة.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export word equations latex
- save word as txt
- convert word math latex
- save document plain text
language: ar
lastmod: 2026-12-01
og_description: صدّر معادلات Word إلى LaTeX باستخدام Python. تعلّم حفظ ملف Word كـ
  txt وتحويل معادلات Word إلى LaTeX في ثلاث خطوات فقط.
og_image_alt: Screenshot of Python code exporting Word equations to LaTeX
og_title: تصدير معادلات Word إلى LaTeX باستخدام Python – دليل سريع
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Export Word equations to LaTeX using Python. This guide shows how to
    save Word as txt and convert Word math LaTeX efficiently.
  headline: Export Word equations to LaTeX using Python
  type: TechArticle
tags:
- Aspose.Words
- Python
- LaTeX
title: تصدير معادلات Word إلى LaTeX باستخدام بايثون
url: /ar/python/document-conversion/export-word-equations-to-latex-using-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# تصدير معادلات Word إلى LaTeX باستخدام Python

إذا كنت بحاجة إلى **تصدير معادلات Word إلى LaTeX**، فإن هذا الدرس في Python يوضح لك كيفية القيام بذلك في ثلاث خطوات بسيطة. ستتعلم أيضًا كيفية **حفظ Word كملف txt** و**تحويل رياضيات Word إلى LaTeX** دون مغادرة بيئة التطوير الخاصة بك.

هذا الدليل يغطي كل ما يلزم لتحويل ملف `.docx` يحتوي على كائنات Office Math إلى ملف نصي `.txt` حيث تظهر كل معادلة ككود LaTeX صالح. لا نسخ‑لصق يدوي، ولا محولات خارجية—فقط مكتبة Aspose.Words for Python.

## ما ستحتاجه

- Python 3.8 أو أحدث  
- حزمة `aspose-words` (`pip install aspose-words`)  
- مستند Word (`.docx`) يحتوي على معادلة واحدة على الأقل  
- صلاحية كتابة إلى دليل الإخراج  

وجود هذه المتطلبات يضمن تشغيل السكربت دون أخطاء صلاحية أو استثناءات نقص التبعيات.

## تصدير معادلات Word إلى LaTeX – الخطوة 1: تحميل المستند

العملية الأولى هي تحميل ملف Word المصدر. تقوم Aspose.Words بقراءة بنية المستند بالكامل، بما في ذلك كائنات Office Math المخفية، بحيث يمكن للخطوة اللاحقة الوصول إلى كل معادلة.

```python
import aspose.words as aw

# Replace the path with the location of your .docx file
source_path = "YOUR_DIRECTORY/equations.docx"
doc = aw.Document(source_path)

print(f"Document loaded: {source_path}")
```

*لماذا هذا مهم*: تحميل المستند ينشئ تمثيلًا في الذاكرة (`aw.Document`) يحافظ على التنسيق الأصلي وبيانات المعادلات. بدون هذا الكائن، لا تستطيع المكتبة تحويل Office Math إلى LaTeX.

## حفظ Word كملف txt مع معادلات بصيغة LaTeX

بعد ذلك، قم بتهيئة `TxtSaveOptions` لإخبار Aspose.Words بتصدير كل عنصر `OfficeMath` كـ LaTeX. الخاصية `office_math_export_mode` تقبل عدة قيم؛ `LATEX` ينتج الصياغة الدقيقة المطلوبة في معظم خطوط النشر العلمي.

```python
# Configure TXT save options
txt_opts = aw.saving.TxtSaveOptions()
txt_opts.office_math_export_mode = aw.saving.OfficeMathExportMode.LATEX

# Define the output file name
output_path = "YOUR_DIRECTORY/out.txt"

# Save the document as plain text; equations become LaTeX strings
doc.save(output_path, txt_opts)

print(f"File saved as plain text with LaTeX equations: {output_path}")
```

*لماذا هذا مهم*: ضبط `office_math_export_mode` إلى `LATEX` يضمن أن ملف `.txt` الناتج يحتوي على تنسيق LaTeX مثل `\frac{a}{b}` بدلاً من تمثيلات Unicode أو MathML الافتراضية. هذه الخطوة **تحفظ المستند كنص عادي** مع الحفاظ على المعنى الرياضي.

## تحويل رياضيات Word إلى LaTeX والتحقق من النتيجة

بعد الحفظ، قد ترغب في فحص الملف المُولد للتأكد من أن المعادلات تم تحويلها بشكل صحيح. المقتطف أدناه يقرأ الملف مرة أخرى ويطبع الأسطر القليلة الأولى، وهو مفيد لتصحيح الأخطاء في المستندات الكبيرة.

```python
# Verify the output (optional but recommended)
with open(output_path, "r", encoding="utf-8") as f:
    lines = f.readlines()

print("\n--- First 10 lines of the exported file ---")
for line in lines[:10]:
    print(line.rstrip())
```

*لماذا هذا مهم*: التحقق من النتيجة يساعدك على اكتشاف الحالات الخاصة—مثل المعادلات التي تحتوي على رموز غير مدعومة أو ماكرو مخصص—في مرحلة مبكرة من دورة التطوير. إذا لم تُظهر معادلة بشكل صحيح في مترجم LaTeX الخاص بك، يمكنك تعديل محتوى Word الأصلي أو معالجة ملف `.txt` مسبقًا.

### معالجة الحالات الشائعة

| الحالة | النهج الموصى به |
|-----------|----------------------|
| المستند لا يحتوي على معادلات | لا يزال السكربت ينشئ ملف نصي؛ يمكنك تخطي خطوة التصدير إذا كان `doc.get_child_nodes(aw.NodeType.OFFICE_MATH, True).count == 0`. |
| المعادلات تستخدم رموزًا مخصصة غير معروفة لـ LaTeX | استبدل الرموز بعد التصدير باستخدام حلقة استبدال سلسلة بسيطة (مثال: `line.replace('α', r'\alpha')`). |
| دليل الإخراج غير موجود | أنشئ الدليل باستخدام `os.makedirs(os.path.dirname(output_path), exist_ok=True)` قبل استدعاء `doc.save`. |
| تحتاج إلى MathML بدلاً من LaTeX | غيّر `txt_opts.office_math_export_mode = aw.saving.OfficeMathExportMode.MATHML`. |

**نصيحة احترافية**: احتفظ بكائن `TxtSaveOptions` قابلاً لإعادة الاستخدام إذا كنت تخطط لمعالجة مستندات متعددة دفعة واحدة. إنشاءه مرة واحدة يقلل من الحمل ويضمن إعدادات تصدير متسقة.

## السكربت الكامل – جاهز للتنفيذ

فيما يلي البرنامج الكامل القابل للتنفيذ في Python الذي يجمع جميع الخطوات السابقة. انسخه إلى ملف باسم `export_word_eq_to_latex.py` وشغّله باستخدام `python export_word_eq_to_latex.py`.

```python
import os
import aspose.words as aw

def export_word_equations_to_latex(source_docx: str, output_txt: str) -> None:
    """
    Loads a Word document, exports all Office Math objects as LaTeX,
    and saves the result as a plain‑text file.
    """
    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_txt), exist_ok=True)

    # Step 1: Load the Word document containing equations
    doc = aw.Document(source_docx)
    print(f"Document loaded: {source_docx}")

    # Step 2: Set up TXT save options to export equations as LaTeX
    txt_opts = aw.saving.TxtSaveOptions()
    txt_opts.office_math_export_mode = aw.saving.OfficeMathExportMode.LATEX

    # Step 3: Save the document as a plain‑text file with LaTeX‑formatted equations
    doc.save(output_txt, txt_opts)
    print(f"File saved as plain text with LaTeX equations: {output_txt}")

    # Optional verification
    with open(output_txt, "r", encoding="utf-8") as f:
        lines = f.readlines()
    print("\n--- First 10 lines of the exported file ---")
    for line in lines[:10]:
        print(line.rstrip())

if __name__ == "__main__":
    # Update these paths to match your environment
    source_path = "YOUR_DIRECTORY/equations.docx"
    output_path = "YOUR_DIRECTORY/out.txt"

    export_word_equations_to_latex(source_path, output_path)
```

تشغيل السكربت ينتج ملفًا (`out.txt`) يحتوي على النص الأصلي من Word بالإضافة إلى كل معادلة مُصوَّرة كـ LaTeX. يمكنك الآن تمرير هذا الملف مباشرة إلى مترجم LaTeX، أو مولد موقع ثابت، أو أي خط أنابيب معالجة لاحق.

## الخلاصة

أنت الآن تعرف كيف **تصدّر معادلات Word إلى LaTeX** باستخدام Python، وكيف **تحفظ Word كملف txt**، وكيف **تحول رياضيات Word إلى LaTeX** مع **حفظ المستند كنص عادي**. سير العمل المكوّن من ثلاث خطوات—التحميل، التهيئة، الحفظ—يغطي أكثر السيناريوهات شيوعًا ويتضمن نصائح لمعالجة الحالات الخاصة.

بعد ذلك، فكر في استكشاف المواضيع ذات الصلة:

- **معالجة دفعات متعددة من ملفات Word** (`convert word math latex` في حلقة)  
- **دمج LaTeX المُصدّر في مشروع LaTeX أكبر** (`save document plain text` كجزء من تقرير)  
- **تخصيص عرض المعادلات** (مثل إضافة حزم LaTeX أو ماكرو)  

لا تتردد في تجربة الكود، تعديل المسارات، أو دمج المنطق في خط أنابيب أتمتة أكبر. إذا وجدت هذا الدليل مفيدًا، شاركه مع زملائك أو ضع نجمة على المستودع الذي يستضيف مثال الكود. برمجة سعيدة!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مصدر يتضمن أمثلة شفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [save docx as txt – Export Word Math to LaTeX with Python](/words/english/python-net/document-conversion/save-docx-as-txt-export-word-math-to-latex-with-python/)
- [Convert docx to txt and export Word equations to LaTeX](/words/english/python-net/document-conversion/convert-docx-to-txt-and-export-word-equations-to-latex/)
- [Save Document as TXT – Export Word Math to LaTeX with Aspose.Words](/words/english/python-net/document-conversion/save-document-as-txt-export-word-math-to-latex-with-aspose-w/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}