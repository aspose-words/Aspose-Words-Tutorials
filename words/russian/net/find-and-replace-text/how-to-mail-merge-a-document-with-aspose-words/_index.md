---
category: general
date: 2026-11-28
description: Как выполнить слияние писем в документе с помощью Aspose.Words, быстро
  создавать объединённые файлы, заменять заполнители и разбивать секции docx.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to mail merge
- create merged document
- how to use aspose
- how to split docx
- aspose words mail merge
language: ru
lastmod: 2026-11-28
og_description: Как выполнить слияние писем в документе с помощью Aspose.Words, создать
  объединённый документ, заменить заполнители и эффективно разбить файлы docx.
og_image_alt: Screenshot of Aspose.Words mail merge workflow in Visual Studio
og_title: Как выполнить почтовое слияние документа с помощью Aspose.Words
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to mail merge a document with Aspose.Words and create merged document
    files quickly, replace placeholders, and split docx sections.
  headline: How to mail merge a document with Aspose.Words
  type: TechArticle
- description: How to mail merge a document with Aspose.Words and create merged document
    files quickly, replace placeholders, and split docx sections.
  name: How to mail merge a document with Aspose.Words
  steps:
  - name: – Prepare the data source
    text: '```csharp // An anonymous type array represents the data rows. // Each
      property name must match a merge field in the template. var people = new[] {
      new { Name = "John", Age = 30 }, new { Name = "Anna", Age = 28 } }; ```'
  - name: – Execute the mail merge
    text: '```csharp using Aspose.Words.LowCode;'
  - name: – Define placeholder mappings
    text: '```csharp var placeholderMap = new Dictionary<string, string> { { "{{Company}}",
      "Acme Corp" }, { "{{LogoUrl}}", "https://example.com/logo.png" } }; ```'
  - name: – Run the replacer
    text: '```csharp var replacer = new Replacer();'
  - name: – Call the splitter
    text: '```csharp var splitter = new Splitter();'
  type: HowTo
tags:
- Aspose.Words
- mail merge
- document automation
title: Как выполнить слияние писем в документе с помощью Aspose.Words
url: /ru/net/find-and-replace-text/how-to-mail-merge-a-document-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как выполнить mail merge документа с Aspose.Words

Если вам нужно **выполнить mail merge** данных в шаблон Word, это руководство покажет полное решение от начала до конца. Вы узнаете, как создавать объединённые файлы документов, заменять массовые плейсхолдеры и разбивать большой DOCX по заголовкам — всё с помощью Aspose.Words LowCode API.

В руководстве рассматриваются три практических задачи:

1. Выполнить mail merge простого массива объектов в шаблон.  
2. Выполнить массовую замену плейсхолдеров в объединённом файле.  
3. Разбить большой DOCX на отдельные файлы в зависимости от уровней заголовков.  

Никакие внешние инструменты не требуются; единственное предположение — наличие среды разработки .NET (Visual Studio 2022 или новее) и лицензии Aspose.Words for .NET.

![Aspose.Words mail merge workflow in Visual Studio](image.png)

---

## Как выполнить mail merge документа с Aspose.Words

Mail merge вставляет строки данных в заранее определённые поля слияния внутри шаблона Word. Класс LowCode `MailMerger` абстрагирует работу с низкоуровневым OpenXML, позволяя сосредоточиться на данных.

### Шаг 1 – Подготовка источника данных

```csharp
// An anonymous type array represents the data rows.
// Each property name must match a merge field in the template.
var people = new[]
{
    new { Name = "John", Age = 30 },
    new { Name = "Anna", Age = 28 }
};
```

> **Почему это важно:** Имена свойств (`Name`, `Age`) напрямую сопоставляются с полями слияния, такими как `{{Name}}` и `{{Age}}` в `Template.docx`. Если поле отсутствует, Aspose.Words оставляет плейсхолдер нетронутым, что помогает быстро обнаружить несоответствия.

### Шаг 2 – Выполнение mail merge

```csharp
using Aspose.Words.LowCode;

// Create the merger instance.
var mailMerger = new MailMerger();

// Perform the merge.
//   1️⃣ Input template path
//   2️⃣ Data source (people array)
//   3️⃣ Output path for the merged document
mailMerger.Execute(
    "YOUR_DIRECTORY/Template.docx",
    people,
    "YOUR_DIRECTORY/Result.docx");
```

> **Результат:** `Result.docx` теперь содержит отдельную страницу для каждого человека, при этом поля слияния заменены соответствующими значениями.

#### Совет профессионала
Если ваш шаблон содержит повторяющиеся секции (например, строку таблицы), разместите поля слияния внутри **повторяемого элемента управления содержимым**. Aspose.Words автоматически расширяет элемент для каждой строки данных.

---

## Как создать объединённый документ с массовой заменой плейсхолдеров

После mail merge вам может потребоваться вставить общекорпоративные значения (URL логотипа, название компании и т.д.), которые не входят в источник данных. Класс `Replacer` эффективно обрабатывает массовую замену плейсхолдеров.

### Шаг 3 – Определение сопоставлений плейсхолдеров

```csharp
var placeholderMap = new Dictionary<string, string>
{
    { "{{Company}}", "Acme Corp" },
    { "{{LogoUrl}}", "https://example.com/logo.png" }
};
```

> **Зачем использовать словарь:** Он обеспечивает время поиска O(1) для каждого плейсхолдера, делая проход замены линейным от размера документа.

### Шаг 4 – Запуск replacer

```csharp
var replacer = new Replacer();

replacer.Replace(
    "YOUR_DIRECTORY/Result.docx",   // source document (the merged file)
    placeholderMap,                // map of placeholders → values
    "YOUR_DIRECTORY/Replaced.docx" // output document with replacements
);
```

> **Результат:** `Replaced.docx` содержит название компании и URL логотипа во всех вхождениях `{{Company}}` и `{{LogoUrl}}`.

#### Распространённая ошибка
Плейсхолдеры должны быть **точно** такими же, как они указаны в документе, включая фигурные скобки и регистр. Несоответствующий ключ бесшумно оставит плейсхолдер без изменений.

---

## Как разбить файлы docx по заголовкам с помощью Aspose.Words

Большие контракты или отчёты часто организованы с помощью стилей заголовков (Heading 1, Heading 2, …). Разделение такого документа на отдельные секции упрощает последующую обработку.

### Шаг 5 – Вызов splitter

```csharp
var splitter = new Splitter();

splitter.SplitByHeading(
    "YOUR_DIRECTORY/LargeDocument.docx", // document to split
    "YOUR_DIRECTORY/OutputFolder");      // folder where each split file is saved
```

> **Что происходит:** API сканирует исходный файл в поисках абзацев‑заголовков. Для каждого заголовка он создаёт новый DOCX, начинающийся с этого заголовка и включающий всё последующее содержимое до следующего заголовка того же уровня.

#### Обработка граничных случаев
* **Вложенные заголовки:** Если у вас есть Heading 2 под Heading 1, splitter создаёт отдельные файлы для каждого Heading 2, сохраняя иерархию внутри каждого файла.
* **Пустые секции:** Splitter пропускает заголовки, за которыми нет содержимого, предотвращая создание файлов нулевого размера.

---

## Как использовать Aspose.Words LowCode API в реальном проекте

Ниже приведено минимальное, **исполняемое** консольное приложение, которое объединяет три шага. Скопируйте код в новый консольный проект .NET 6, замените `YOUR_DIRECTORY` на абсолютный или относительный путь, и запустите.

```csharp
using System;
using System.Collections.Generic;
using Aspose.Words.LowCode;

namespace AsposeMailMergeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Mail merge
            var people = new[]
            {
                new { Name = "John", Age = 30 },
                new { Name = "Anna", Age = 28 }
            };

            var mailMerger = new MailMerger();
            mailMerger.Execute(
                "Docs/Template.docx",
                people,
                "Docs/Result.docx");

            // 2️⃣ Bulk placeholder replacement
            var placeholderMap = new Dictionary<string, string>
            {
                { "{{Company}}", "Acme Corp" },
                { "{{LogoUrl}}", "https://example.com/logo.png" }
            };

            var replacer = new Replacer();
            replacer.Replace(
                "Docs/Result.docx",
                placeholderMap,
                "Docs/Replaced.docx");

            // 3️⃣ Split large document by heading
            var splitter = new Splitter();
            splitter.SplitByHeading(
                "Docs/LargeDocument.docx",
                "Docs/SplitOutput");

            Console.WriteLine("All operations completed successfully.");
        }
    }
}
```

**Ожидаемый вывод**

```
All operations completed successfully.
```

Консоль подтверждает, что три операции завершились без исключений. Откройте папку `Docs`, чтобы проверить:

* `Result.docx` – только объединённые данные.  
* `Replaced.docx` – объединённые данные + плейсхолдеры компании.  
* `SplitOutput\*.docx` – один файл на каждый заголовок из `LargeDocument.docx`.

---

## Заключение

Теперь вы знаете **как выполнять mail merge** данных с помощью Aspose.Words, **как создавать объединённые документы**, заменять массовые плейсхолдеры и **как разбивать docx** файлы по заголовкам. LowCode API устраняет шаблонный код OpenXML, сохраняя при этом читаемость и поддерживаемость кода.

**Следующие шаги**

* Изучите **как использовать aspose** для расширенных функций, таких как условные поля, вставка изображений или конвертация в PDF.  
* Скомбинируйте splitter с фоновой службой для автоматической обработки входящих контрактов.  
* Поэкспериментируйте с пользовательскими источниками данных (например, `DataTable` или JSON), чтобы расширить сценарии **создания объединённого документа**.

Не стесняйтесь адаптировать пример под свои шаблоны, модели данных и структуру папок. Счастливой автоматизации!

## Что вам стоит изучить дальше?

Следующие руководства охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, помогая вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в собственных проектах.

- [Как заменить плейсхолдеры в файлах docx с помощью Aspose.Words](/words/english/net/find-and-replace-text/how-to-replace-placeholders-in-docx-files-with-aspose-words/)
- [Как выполнить Mail Merge и конвертировать DOCX в PDF на C# – Полное руководство Aspose](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [Как объединить несколько файлов DOCX с помощью Aspose.Words для Java](/words/english/java/document-merging/using-document-merging/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}