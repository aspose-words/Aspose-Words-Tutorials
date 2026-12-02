---
category: general
date: 2026-12-01
description: Узнайте, как группировать фигуры в Word с помощью Aspose.Words C#. Это
  пошаговое руководство охватывает создание фигур, их группировку и сохранение документа.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: ru
lastmod: 2026-12-01
og_description: Как группировать фигуры в Word с помощью Aspose.Words C#. Следуйте
  этому руководству, чтобы создавать прямоугольники, круги и группировать их программно.
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: Как группировать фигуры в Word с помощью Aspose.Words – полное руководство
  по C#
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  headline: How to group shapes in Word using Aspose.Words C#
  type: TechArticle
- description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  name: How to group shapes in Word using Aspose.Words C#
  steps:
  - name: 3.1 Rectangle shape
    text: '```csharp // Create a rectangle with explicit size Shape rectangle = new
      Shape(doc, ShapeType.Rectangle) { Width = 200, // points; 1 point = 1/72 inch
      Height = 100, // Optional: give it a visible border and fill color StrokeColor
      = System.Drawing.Color.Black, FillColor = System.Drawing.Color.LightGr'
  - name: 3.2 Circle (ellipse) shape
    text: '```csharp // Create an ellipse that will look like a perfect circle because
      width == height Shape circle = new Shape(doc, ShapeType.Ellipse) { Width = 100,
      Height = 100, Left = 50, // Horizontal offset relative to the rectangle StrokeColor
      = System.Drawing.Color.DarkBlue, FillColor = System.Drawing.'
  - name: What the group does
    text: '* All child shapes move together when you drag the group in Word. * Resizing
      the group proportionally scales each child. * You can still access individual
      members via `group.GetChildNodes(NodeType.Shape, true)` if you need fine‑grained
      control later.'
  - name: Expected output
    text: 'Running the program prints a confirmation line such as:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Как сгруппировать фигуры в Word с помощью Aspose.Words C#
url: /ru/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как группировать фигуры в Word с помощью Aspose.Words C#

Если вам нужно **группировать фигуры в Word** для отчёта, листовки или автоматизированного документа, это руководство предоставляет готовое решение. С помощью API Aspose.Words C# вы можете создать любую комбинацию прямоугольников, эллипсов или пользовательских рисунков, а затем собрать их в одну групповую фигуру, которая будет вести себя как единый объект.

Группировка фигур упрощает позиционирование, изменение размеров и применение общих форматов — то, что вы ожидаете при ручном выборе нескольких объектов в интерфейсе Word. В следующих разделах мы пройдём каждый шаг, объясним, почему каждый вызов важен, и покажем полный, готовый к запуску код.

Вы также увидите, как функция **группировки фигур Aspose.Words** интегрируется с **C# Word shape API**, как использовать метод **InsertGroupShape**, и что учитывать в особых случаях, таких как вложенные группы или разные форматы документов.

## Предварительные требования

Прежде чем начать, убедитесь, что у вас есть:

* .NET 6.0 (или новее) — Aspose.Words поддерживает .NET Standard 2.0+.
* Действующая лицензия Aspose.Words (или бесплатный оценочный ключ), чтобы избавиться от водяных знаков.
* Visual Studio 2022 (или любой другой C# IDE) для сборки и запуска примера.
* Базовые знания синтаксиса C# и модели объектов Word.

Дополнительные пакеты NuGet не требуются, кроме `Aspose.Words`.

## Шаг 1: Создание проекта и импорт пространств имён

Создайте новый консольный проект и добавьте пакет Aspose.Words:

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

Затем откройте `Program.cs` и добавьте необходимые директивы `using`:

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

Эти пространства имён предоставляют **C# Word shape API**, позволяющий создавать, позиционировать и группировать фигуры.

## Шаг 2: Создание пустого документа и DocumentBuilder

`Document` представляет файл Word, а `DocumentBuilder` предоставляет удобный интерфейс для вставки содержимого.

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Почему это важно*: Builder отслеживает точку вставки, поэтому любая добавленная фигура появится там, где сейчас находится курсор.

## Шаг 3: Определение отдельных фигур

### 3.1 Прямоугольная фигура

```csharp
// Create a rectangle with explicit size
Shape rectangle = new Shape(doc, ShapeType.Rectangle)
{
    Width = 200,   // points; 1 point = 1/72 inch
    Height = 100,
    // Optional: give it a visible border and fill color
    StrokeColor = System.Drawing.Color.Black,
    FillColor = System.Drawing.Color.LightGray
};
```

### 3.2 Круг (эллипс)

```csharp
// Create an ellipse that will look like a perfect circle because width == height
Shape circle = new Shape(doc, ShapeType.Ellipse)
{
    Width = 100,
    Height = 100,
    Left = 50,                 // Horizontal offset relative to the rectangle
    StrokeColor = System.Drawing.Color.DarkBlue,
    FillColor = System.Drawing.Color.LightBlue
};
```

*Почему это важно*: Установка `Left` позиционирует круг относительно начала прямоугольника, что определяет, как две фигуры перекрываются после группировки.

## Шаг 4: Группировка фигур вместе

Aspose.Words предоставляет метод `InsertGroupShape`, который принимает массив объектов `Shape` и возвращает новую родительскую `Shape`, содержащую их.

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### Что делает группа

* Все дочерние фигуры перемещаются вместе, когда вы перетаскиваете группу в Word.
* При изменении размера группы пропорционально масштабируются все дочерние элементы.
* При необходимости вы всё ещё можете получить доступ к отдельным членам через `group.GetChildNodes(NodeType.Shape, true)`.

## Шаг 5: Сохранение документа

Наконец, запишите документ на диск. Вы можете выбрать любой поддерживаемый формат (`.docx`, `.pdf`, `.html` и т.д.). Здесь мы сохраняем как документ Word:

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

Когда откроете `GroupShapeExample.docx` в Microsoft Word, вы увидите прямоугольник с частично перекрывающим его кругом, оба зафиксированы внутри одной группы.

## Полный, готовый к запуску пример

Ниже приведена полная программа, которую можно скопировать, вставить и запустить без изменений (за исключением лицензии, если она у вас есть).

```csharp
using System;
using System.IO;
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize document and builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Create rectangle
        Shape rectangle = new Shape(doc, ShapeType.Rectangle)
        {
            Width = 200,
            Height = 100,
            StrokeColor = System.Drawing.Color.Black,
            FillColor = System.Drawing.Color.LightGray
        };

        // 3️⃣ Create circle (ellipse)
        Shape circle = new Shape(doc, ShapeType.Ellipse)
        {
            Width = 100,
            Height = 100,
            Left = 50,
            StrokeColor = System.Drawing.Color.DarkBlue,
            FillColor = System.Drawing.Color.LightBlue
        };

        // 4️⃣ Group them together
        Shape group = builder.InsertGroupShape(new[] { rectangle, circle });
        group.Title = "MyGroup";
        group.StrokeColor = System.Drawing.Color.DarkRed; // optional styling

        // 5️⃣ Save the file
        string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
        doc.Save(outputPath);
        Console.WriteLine($"Document saved to {outputPath}");
    }
}
```

### Ожидаемый вывод

Запуск программы выводит строку подтверждения, например:

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

Открытие сгенерированного `.docx` показывает сгруппированные фигуры точно так, как описано.

## Часто задаваемые вопросы и обработка особых случаев

| Question | Answer |
|----------|--------|
| **Can I group more than two shapes?** | Yes. Pass any number of `Shape` objects to `InsertGroupShape`. |
| **What if I need nested groups?** | Create a group, then treat that group as a shape and pass it to another `InsertGroupShape` call. |
| **Will the group work in older Word versions (e.g., Word 2003)?** | Aspose.Words saves the group using the Office Open XML schema, which is supported by Word 2007+. For legacy `.doc` files you must first convert the document to the newer format. |
| **How do I ungroup programmatically?** | Iterate over `group.GetChildNodes(NodeType.Shape, true)` and insert each child back into the document, then remove the group shape. |
| **Is there a performance impact with many groups?** | Grouping itself is cheap; performance concerns arise only when dealing with thousands of shapes, at which point you should consider simplifying the layout. |

## Профессиональные советы для надёжной группировки фигур

* **Установите `WrapType`** у каждой дочерней фигуры, если после группировки требуется определённое обтекание текстом.
* **Используйте `RelativeHorizontalPosition`** и `RelativeVerticalPosition`, чтобы группа реагировала на поля страницы или колонки.
* **Примените прозрачную заливку** (`FillColor = System.Drawing.Color.Transparent`) к группе, если не хотите, чтобы фон мешал содержимому под ней.
* **Лицензируйте рано**: вызовите `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");` до создания любого документа, чтобы избавиться от водяных знаков оценки.

## Заключение

В этом руководстве вы узнали **как группировать фигуры в Word** с помощью библиотеки Aspose.Words C#. Мы рассмотрели создание отдельных фигур, их позиционирование, использование метода **InsertGroupShape** и сохранение результата. С предоставленным кодом вы теперь можете автоматизировать создание сложных диаграмм, генерировать фирменные шаблоны или строить динамические отчёты, где связанные графические элементы находятся в одной группе.

Далее изучайте связанные темы, такие как **добавление текста в сгруппированную фигуру**, **применение анимационных эффектов** или **экспорт сгруппированного документа в PDF** — все это реализуемо тем же API **Aspose.Words shape grouping**.

Счастливого кодинга, экспериментируйте с различными фигурами, цветами и иерархиями групп, чтобы удовлетворить ваши задачи автоматизации документов!

## Что изучать дальше?

Следующие учебники охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс содержит полностью работающие примеры кода с пошаговыми объяснениями, помогающими освоить дополнительные возможности API и исследовать альтернативные подходы в ваших проектах.

- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Group Shapes in Word with Aspose.Words – Complete C# Guide](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}