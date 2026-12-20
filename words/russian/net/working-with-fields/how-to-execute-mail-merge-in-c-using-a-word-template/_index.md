---
category: general
date: 2026-12-20
description: Быстро выполните слияние почты в C# — научитесь загружать шаблон Word,
  заполнять его данными и автоматизировать слияние за считанные минуты.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- execute mail merge
- mail merge word document
- load word template
- fill word template
- automate word merge
language: ru
lastmod: 2026-12-20
og_description: Выполните слияние почты в C#, загрузив шаблон Word, заполнив его данными
  и автоматизировав процесс слияния. Следуйте пошаговому руководству для получения
  полного, готового к запуску решения.
og_image_alt: Screenshot of a C# console app performing a Word mail merge
og_title: Выполнить слияние почты в C# – загрузить, заполнить и автоматизировать шаблон
  Word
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
title: Как выполнить слияние писем в C# с использованием шаблона Word
url: /ru/net/working-with-fields/how-to-execute-mail-merge-in-c-using-a-word-template/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как выполнить слияние писем в C# с использованием шаблона Word

Если вам нужно **выполнить слияние писем** в приложении .NET, это руководство покажет, как **загрузить шаблон Word**, заполнить его `DataTable` и **автоматизировать слияние Word** всего несколькими строками кода. Независимо от того, генерируете ли вы персонализированные письма, счета‑фактуры или сертификаты, продемонстрированный здесь шаблон работает с любым **документом Word для слияния писем**.

В конце руководства у вас будет полностью готовая к запуску программа, создающая объединённый файл `.docx` из шаблона. Единственными предварительными требованиями являются современный .NET SDK и библиотека Aspose.Words for .NET.

## Что вы узнаете

* Как безопасно **загружать шаблоны Word**.  
* Как **заполнять поля шаблона Word** с помощью `DataTable`.  
* Как **выполнять слияние писем** с использованием встроенного API `Document.MailMerge`.  
* Как **автоматизировать слияние Word** для пакетной обработки или запланированных задач.  
* Советы по обработке граничных случаев, таких как отсутствие полей или большие наборы данных.

### Требования

| Требование | Причина |
|------------|---------|
| .NET 6.0 или новее | Обеспечивает современные возможности языка и долгосрочную поддержку. |
| Aspose.Words for .NET (NuGet `Aspose.Words`) | Предоставляет класс `Document` и функциональность слияния писем. |
| Шаблон Word (`template.docx`) с полями слияния, например `«FirstName»` и `«LastName»` | Источник **документа Word для слияния писем**. |
| Базовые знания C# | Необходимы для понимания потока кода. |

> **Полезный совет:** Держите шаблон в папке, являющейся частью проекта, и установите для свойства *Copy to Output Directory* значение *Copy always*; это гарантирует, что путь будет работать как в Visual Studio, так и после публикации.

## Выполнение слияния писем с помощью Aspose.Words

Суть решения состоит из пяти шагов, отражающих приведённый ниже фрагмент кода. Каждый шаг объясняется, после чего следует полностью готовая к запуску программа.

### Шаг 1 – Загрузка шаблона Word

```csharp
using Aspose.Words;
using System.IO;

// Step 1: Load the template document that contains merge fields
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

*Почему это важно*: Загрузка шаблона создаёт объект `Document` в памяти, представляющий **документ Word для слияния писем**. Если файл не найден, Aspose.Words генерирует `FileNotFoundException`, поэтому использование `Path.Combine` с `AppContext.BaseDirectory` обеспечивает надёжный путь.

### Шаг 2 – Создание и заполнение `DataTable`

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

*Почему это важно*: `DataTable` служит источником данных для операции **заполнения шаблона Word**. Имена столбцов должны точно соответствовать именам полей слияния в шаблоне; в противном случае поле останется без изменений в результате.

### Шаг 3 – Выполнение слияния писем

```csharp
// Step 3: Perform the mail merge using the prepared DataTable
doc.MailMerge.Execute(dataTable);
```

Когда вы **выполняете слияние писем**, Aspose.Words проходит по каждой `DataRow`, заменяет соответствующие поля слияния и записывает результат обратно в `doc`. Метод генерирует `ArgumentException`, если какое‑либо имя столбца отсутствует в шаблоне, что помогает быстро обнаружить несоответствия.

### Шаг 4 – Сохранение объединённого результата

```csharp
// Step 4: Save the merged document to a new file
string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
doc.Save(outputPath);
```

Сохранение документа записывает вывод **автоматизации слияния Word** на диск. Полученный файл содержит один непрерывный документ, в котором все строки объединены последовательно. Если нужны отдельные файлы для каждой строки, можно пройтись по строкам и клонировать шаблон для каждой итерации (см. раздел «Продвинутый сценарий» ниже).

### Шаг 5 – Проверка операции

```csharp
Console.WriteLine($"Merged document saved to: {outputPath}");
```

Сообщение в консоли подтверждает успешное выполнение слияния и указывает, где находится файл.

## Загрузка шаблона Word – лучшие практики

* **Абсолютные vs. относительные пути** – Используйте `Path.Combine(AppContext.BaseDirectory, "template.docx")` для надёжного развертывания.  
* **Кодировка** – Шаблон должен быть корректным файлом Open XML `.docx`. Бинарные файлы `.doc` также поддерживаются, но могут потребовать конвертации.  
* **Защита от записи** – Если шаблон только для чтения, Aspose.Words всё равно его загрузит, но убедитесь, что путь вывода указывает на записываемое место.

```csharp
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

## Заполнение шаблона Word динамическими данными

Помимо простого `DataTable`, вы можете предоставить коллекцию обычных CLR‑объектов. Aspose.Words автоматически сопоставляет имена свойств с полями слияния.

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

Такой подход кажется более естественным, когда ваши данные поступают из ORM, например Entity Framework.

## Автоматизация слияния Word для пакетных задач

Когда необходимо генерировать тысячи персонализированных писем каждую ночь, оберните логику слияния в фоновый сервис или запланированную Azure Function. Ключевые моменты:

* **Повторное использование шаблона** – Загрузите его один раз, затем клонируйте для каждой итерации, чтобы избежать повторных операций ввода‑вывода.  
* **Потоковый вывод** – Используйте `MemoryStream`, чтобы избежать дискового ввода‑вывода, когда результат отправляется напрямую по электронной почте или в облачное хранилище.  
* **Обработка отсутствующих полей** – Установите `doc.MailMerge.UseNonMergeFields = true`, чтобы оставить неизвестные поля нетронутыми, либо запишите их в журнал для последующей коррекции.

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

## Полный пример, готовый к запуску

Скопируйте код ниже в новый консольный проект `.NET 6`, добавьте пакет NuGet `Aspose.Words` и разместите файл `template.docx` в корне проекта.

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

**Ожидаемый вывод**

```
Merged document saved to: C:\YourProject\bin\Debug\net6.0\merged.docx
```

Откройте `merged.docx` — вы увидите два письма, одно для **John Doe**, другое для **Jane Smith**, каждое с заменёнными полями слияния.

## Часто задаваемые вопросы и обработка граничных случаев

| Вопрос | Ответ |
|--------|-------|
| *Что делать, если поле слияния отсутствует в шаблоне?* | `doc.MailMerge.Execute` генерирует `ArgumentException`. Сначала проверьте имена столбцов или установите `doc.MailMerge.UseNonMergeFields = true`, чтобы игнорировать отсутствующие поля. |
| *Можно ли сливать изображения или богатый контент?* | Да. Реализуйте `doc.MailMerge.FieldMergingCallback` и вызывайте `DocumentBuilder.InsertImage` внутри обратного вызова. |
| *Как генерировать отдельные файлы для каждой строки?* | Пройдитесь по `DataTable.Rows`, клонируйте оригинальный `Document` для каждой строки, выполните слияние для этой единственной строки и вызовите `Save` с уникальным именем файла. |
| *Является ли слияние потокобезопасным?* | Класс `Document` **не** является потокобезопасным. Создавайте отдельный экземпляр `Document` для каждого потока или защищайте слияние с помощью блокировки. |

## Заключение

Теперь вы знаете, как **выполнять слияние писем** в C#, загружая шаблон Word, заполняя его данными и **автоматизируя слияние Word** как для одиночного документа, так и для пакетных сценариев. Дальше вы можете экспериментировать с пользовательскими обратными вызовами для изображений, передавать вывод в облачные сервисы или интегрировать логику в фоновые задачи для масштабной генерации документов. Приятного кодирования!

## Что изучать дальше?

Следующие руководства охватывают тесно связанные темы, основанные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, помогающими освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Как выполнить слияние писем и конвертировать DOCX в PDF в C# – Полное руководство Aspose](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [Перейти к полю слияния в документе Word](/words/english/net/add-content-using-documentbuilder/move-to-merge-field/)
- [Вставить документ при слиянии писем](/words/english/net/clone-and-combine-documents/insert-document-at-mail-merge/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}