---
category: general
date: 2026-12-20
description: Execute mail merge in C# quickly – learn to load a Word template, fill
  it with data, and automate the merge in minutes.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- execute mail merge
- mail merge word document
- load word template
- fill word template
- automate word merge
language: ar
lastmod: 2026-12-20
og_description: Execute mail merge in C# to load a Word template, fill it with data,
  and automate the merge. Follow the step‑by‑step guide for a complete, runnable solution.
og_image_alt: Screenshot of a C# console app performing a Word mail merge
og_title: تنفيذ دمج البريد في C# – تحميل، تعبئة، وأتمتة قالب Word
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  headline: How to execute mail merge in C# using a Word template
  type: TechArticle
- description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  name: How to execute mail merge in C# using a Word template
  steps:
  - name: Prerequisites
    text: '| Requirement | Reason | |-------------|--------| | .NET 6.0 or later |
      Provides modern language features and long‑term support. | | Aspose.Words for
      .NET (NuGet `Aspose.Words`) | Supplies the `Document` class and mail‑merge functionality.
      | | A Word template (`template.docx`) containing merge field'
  - name: – Load the Word template
    text: '```csharp using Aspose.Words; using System.IO;'
  - name: – Create and populate a `DataTable`
    text: '```csharp using System.Data;'
  - name: – Execute the mail‑merge
    text: '```csharp // Step 3: Perform the mail merge using the prepared DataTable
      doc.MailMerge.Execute(dataTable); ```'
  - name: – Save the merged result
    text: '```csharp // Step 4: Save the merged document to a new file string outputPath
      = Path.Combine(AppContext.BaseDirectory, "merged.docx"); doc.Save(outputPath);
      ```'
  - name: – Verify the operation
    text: '```csharp Console.WriteLine($"Merged document saved to: {outputPath}");
      ```'
  type: HowTo
tags:
- C#
- Aspose.Words
- Document Automation
title: كيفية تنفيذ دمج المراسلات في C# باستخدام قالب Word
url: /ar/net/working-with-fields/how-to-execute-mail-merge-in-c-using-a-word-template/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية تنفيذ دمج البريد في C# باستخدام قالب Word

إذا كنت بحاجة إلى **تنفيذ دمج البريد** في تطبيق .NET، يوضح لك هذا الدليل كيفية **تحميل قالب Word**، ملئه بـ `DataTable`، و **أتمتة دمج Word** ببضع أسطر من الشيفرة فقط. سواءً كنت تولد رسائل مخصصة، فواتير، أو شهادات، فإن النمط الموضح هنا يعمل مع أي **مستند دمج بريد Word**.

ستنتهي من الدرس ببرنامج كامل وجاهز‑للتشغيل ينشئ ملف `.docx` مدمج من قالب. المتطلبات المسبقة الوحيدة هي أحدث SDK لـ .NET ومكتبة Aspose.Words لـ .NET.

## ما ستتعلمه

* كيفية **تحميل قالب Word** بأمان.  
* كيفية **ملء قالب Word** باستخدام `DataTable`.  
* كيفية **تنفيذ دمج البريد** باستخدام واجهة برمجة التطبيقات المدمجة `Document.MailMerge`.  
* كيفية **أتمتة دمج Word** للمعالجة الدفعة أو الوظائف المجدولة.  
* نصائح للتعامل مع الحالات الحدية مثل الحقول المفقودة أو مجموعات البيانات الكبيرة.

### المتطلبات المسبقة

| المتطلب | السبب |
|-------------|--------|
| .NET 6.0 أو أحدث | يوفر ميزات لغة حديثة ودعم طويل الأمد. |
| Aspose.Words لـ .NET (NuGet `Aspose.Words`) | يوفر فئة `Document` ووظيفة دمج البريد. |
| قالب Word (`template.docx`) يحتوي على حقول دمج مثل `«FirstName»` و `«LastName»` | مصدر **مستند دمج بريد Word**. |
| معرفة أساسية بـ C# | مطلوبة لفهم تدفق الشيفرة. |

> **نصيحة احترافية:** احتفظ بالقالب في مجلد جزء من المشروع واضبط خاصية *Copy to Output Directory* إلى *Copy always*؛ هذا يضمن أن المسار يعمل في كل من Visual Studio وبعد النشر.

## تنفيذ دمج البريد باستخدام Aspose.Words

النواة في الحل هي تدفق من خمس خطوات يطابق مقتطف الشيفرة أدناه. يتم شرح كل خطوة، يليها برنامج كامل قابل للتنفيذ.

### الخطوة 1 – تحميل قالب Word

```csharp
using Aspose.Words;
using System.IO;

// Step 1: Load the template document that contains merge fields
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

*لماذا هذا مهم*: تحميل القالب ينشئ كائن `Document` في الذاكرة يمثل **مستند دمج بريد Word**. إذا لم يُعثر على الملف، فإن Aspose.Words يرمي استثناء `FileNotFoundException`، لذا فإن استخدام `Path.Combine` مع `AppContext.BaseDirectory` يضمن مسارًا موثوقًا.

### الخطوة 2 – إنشاء وتعبئة `DataTable`

```csharp
using System.Data;

// Step 2: Build a DataTable that matches the merge fields
DataTable dataTable = new DataTable();
dataTable.Columns.Add("FirstName");
dataTable.Columns.Add("LastName");

// Add rows – each row becomes one merged document instance
dataTable.Rows.Add("John", "Doe");
dataTable.Rows.Add("Jane", "Smith");
```

*لماذا هذا مهم*: `DataTable` يعمل كمصدر بيانات لعملية **ملء قالب Word**. يجب أن تتطابق أسماء الأعمدة تمامًا مع أسماء حقول الدمج في القالب؛ وإلا سيبقى الحقل دون تغيير في الناتج.

### الخطوة 3 – تنفيذ دمج البريد

```csharp
// Step 3: Perform the mail merge using the prepared DataTable
doc.MailMerge.Execute(dataTable);
```

عند **تنفيذ دمج البريد**, تقوم Aspose.Words بالتكرار على كل `DataRow`، وتستبدل حقول الدمج المقابلة، وتكتب النتيجة مرة أخرى في `doc`. تُطلق الطريقة استثناء `ArgumentException` إذا كان أي اسم عمود غير موجود في القالب، مما يساعدك على اكتشاف عدم التطابق مبكرًا.

### الخطوة 4 – حفظ النتيجة المدمجة

```csharp
// Step 4: Save the merged document to a new file
string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
doc.Save(outputPath);
```

حفظ المستند يكتب ناتج **أتمتة دمج Word** إلى القرص. يحتوي الملف الناتج على مستند مستمر واحد مع دمج جميع الصفوف بالتتابع. إذا كنت بحاجة إلى ملفات منفصلة لكل صف، يمكنك التكرار على الصفوف واستنساخ القالب لكل تكرار (انظر قسم “السيناريو المتقدم” أدناه).

### الخطوة 5 – التحقق من العملية

```csharp
Console.WriteLine($"Merged document saved to: {outputPath}");
```

رسالة وحدة التحكم تؤكد أن الدمج نجح وتخبرك بمكان العثور على الملف.

## تحميل قالب Word – أفضل الممارسات

* **مسارات مطلقة مقابل نسبية** – استخدم `Path.Combine(AppContext.BaseDirectory, "template.docx")` للنشر الموثوق.  
* **الترميز** – يجب أن يكون القالب ملف Open XML صالح `.docx`. ملفات `.doc` الثنائية مدعومة أيضًا ولكن قد تتطلب تحويلًا.  
* **حماية القراءة‑فقط** – إذا كان القالب للقراءة فقط، فإن Aspose.Words لا يزال يحملها، لكن تأكد من أن مسار الإخراج يشير إلى موقع قابل للكتابة.

```csharp
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

## ملء قالب Word بالبيانات الديناميكية

بعيدًا عن `DataTable` البسيط، يمكنك توفير مجموعة من كائنات CLR القديمة البسيطة. تقوم Aspose.Words بربط أسماء الخصائص بحقول الدمج تلقائيًا.

```csharp
public class Person
{
    public string FirstName { get; set; }
    public string LastName  { get; set; }
}

// Example usage
var people = new List<Person>
{
    new Person { FirstName = "Alice", LastName = "Brown" },
    new Person { FirstName = "Bob",   LastName = "White" }
};

Document doc = new Document(templatePath);
doc.MailMerge.Execute(people);
doc.Save(Path.Combine(AppContext.BaseDirectory, "merged_people.docx"));
```

هذا النهج يبدو أكثر طبيعية عندما تنبع بياناتك من ORM مثل Entity Framework.

## أتمتة دمج Word للوظائف الدفعية

عند الحاجة إلى توليد آلاف الرسائل المخصصة كل ليلة، غلف منطق الدمج في خدمة خلفية أو وظيفة Azure مجدولة. النقاط الرئيسية:

* **إعادة استخدام القالب** – حمّله مرة واحدة، ثم استنسخه لكل تكرار لتجنب عمليات الإدخال/الإخراج المتكررة.  
* **بث الإخراج** – استخدم `MemoryStream` لتجنب إدخال/إخراج القرص عندما يتم إرسال النتيجة مباشرة إلى البريد الإلكتروني أو التخزين السحابي.  
* **معالجة الحقول المفقودة** – اضبط `doc.MailMerge.UseNonMergeFields = true` لإبقاء الحقول غير المعروفة دون تعديل، أو سجّلها لتصحيحها لاحقًا.

```csharp
foreach (var person in people)
{
    // Clone the original template to keep it pristine
    Document clone = (Document)doc.Clone();

    // Execute the merge for a single record
    clone.MailMerge.Execute(new[] { person });

    // Write to a memory stream instead of a file
    using var stream = new MemoryStream();
    clone.Save(stream, SaveFormat.Docx);
    // Send `stream` to an email service or upload to Azure Blob Storage
}
```

## مثال كامل قابل للتنفيذ

انسخ الشيفرة أدناه إلى مشروع وحدة تحكم `.NET 6` جديد، أضف حزمة NuGet `Aspose.Words`، وضع ملف `template.docx` في جذر المشروع.

```csharp
using System;
using System.Data;
using System.IO;
using Aspose.Words;

namespace MailMergeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // Step 1: Load the Word template that contains merge fields
            // -----------------------------------------------------------------
            string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
            Document doc = new Document(templatePath);

            // -----------------------------------------------------------------
            // Step 2: Build the data source (DataTable) for the merge fields
            // -----------------------------------------------------------------
            DataTable dataTable = new DataTable();
            dataTable.Columns.Add("FirstName");
            dataTable.Columns.Add("LastName");
            dataTable.Rows.Add("John", "Doe");
            dataTable.Rows.Add("Jane", "Smith");

            // -----------------------------------------------------------------
            // Step 3: Execute the mail‑merge – this is where we *execute mail merge*
            // -----------------------------------------------------------------
            doc.MailMerge.Execute(dataTable);

            // -----------------------------------------------------------------
            // Step 4: Save the merged document – the result of the *automate word merge* step
            // -----------------------------------------------------------------
            string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
            doc.Save(outputPath);

            // -----------------------------------------------------------------
            // Step 5: Verify the operation
            // -----------------------------------------------------------------
            Console.WriteLine($"Merged document saved to: {outputPath}");
        }
    }
}
```

**الناتج المتوقع**

```
Merged document saved to: C:\YourProject\bin\Debug\net6.0\merged.docx
```

افتح `merged.docx` – سترى رسالتين، واحدة لـ **John Doe** وأخرى لـ **Jane Smith**، كل منهما مع استبدال حقول الدمج وفقًا لذلك.

## أسئلة شائعة ومعالجة الحالات الحدية

| السؤال | الإجابة |
|----------|--------|
| *ماذا لو كان حقل دمج مفقودًا في القالب؟* | `doc.MailMerge.Execute` يرمي استثناء `ArgumentException`. تحقق من أسماء الأعمدة أولاً، أو اضبط `doc.MailMerge.UseNonMergeFields = true` لتجاهل الحقول المفقودة. |
| *هل يمكنني دمج صور أو محتوى غني؟* | نعم. نفّذ `doc.MailMerge.FieldMergingCallback` واستدعِ `DocumentBuilder.InsertImage` داخل الـ callback. |
| *كيف يمكنني إنشاء ملفات منفصلة لكل صف؟* | تكرّر عبر `DataTable.Rows`، استنسخ الـ `Document` الأصلي لكل صف، نفّذ الدمج لهذا الصف الواحد، واستدعِ `Save` باسم ملف فريد. |
| *هل الدمج آمن للـ thread؟* | فئة `Document` **ليست** آمنة للـ thread. أنشئ نسخة منفصلة من `Document` لكل thread أو احمِ الدمج باستخدام lock. |

## الخلاصة

أنت الآن تعرف كيف **تنفّذ دمج البريد** في C# عن طريق تحميل قالب Word، ملئه بالبيانات، و **أتمتة دمج Word** لكل من سيناريوهات المستند الفردي والدفعي. من هنا يمكنك تجربة callbacks مخصصة للصور، بث الإخراج إلى خدمات السحابة، أو دمج المنطق في عمال خلفية لتوليد مستندات على نطاق واسع. برمجة سعيدة!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مصدر يتضمن أمثلة شيفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [كيفية دمج البريد وتحويل DOCX إلى PDF في C# – دليل Aspose الكامل](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [الانتقال إلى حقل الدمج في مستند Word](/words/english/net/add-content-using-documentbuilder/move-to-merge-field/)
- [إدراج مستند في دمج البريد](/words/english/net/clone-and-combine-documents/insert-document-at-mail-merge/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}