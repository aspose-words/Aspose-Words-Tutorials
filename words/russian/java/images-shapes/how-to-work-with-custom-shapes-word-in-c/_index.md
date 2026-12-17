---
category: general
date: 2026-12-01
description: Узнайте, как использовать пользовательские фигуры Word в C# для вставки
  прямоугольной фигуры, группировки нескольких фигур и скрытия фигур Word в документе
  Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: ru
lastmod: 2026-12-01
og_description: Custom shapes word в C# позволяет вставлять прямоугольные фигуры,
  группировать несколько фигур и скрывать фигуру слова с помощью нескольких строк
  кода.
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: Пользовательские фигуры Word в C# — вставка, группировка и скрытие фигур
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  headline: How to work with custom shapes word in C#
  type: TechArticle
- description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  name: How to work with custom shapes word in C#
  steps:
  - name: Adding more than two shapes
    text: You can append any number of shapes to a `GroupShape`. Just call `groupShape.AppendChild`
      for each new shape. Keep in mind that each child must be created with the same
      `DocumentBuilder` instance; otherwise, you’ll receive an `ArgumentException`.
  - name: Changing visibility after saving
    text: If you need to reveal a hidden shape later, load the document, locate the
      group, and set `Hidden = false`.
  - name: Positioning shapes relative to text
    text: By default, inserted shapes are anchored to the paragraph where the builder
      is positioned. To anchor them to a specific page or margin, adjust the `RelativeHorizontalPosition`
      and `RelativeVerticalPosition` properties.
  - name: Compatibility with older Word versions
    text: Aspose.Words writes the modern Open XML format, which Word 2007 and later
      can read. If you need to support Word 2003, save the document as `.doc` instead
      of `.docx`. The shape APIs remain the same.
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Как работать с пользовательскими фигурами Word в C#
url: /ru/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как работать с пользовательскими фигурами Word в C#

Если вам нужно работать с пользовательскими фигурами Word в файле .docx, это руководство покажет полный процесс. Вы узнаете, как вставить прямоугольную фигуру, сгруппировать несколько фигур и скрыть фигуру Word с помощью Aspose.Words for .NET.

Создание и управление фигурами в документах Word часто воспринимается как отдельная задача пользовательского интерфейса, но программный контроль дает повторяемые, автоматизированные результаты. Это руководство охватывает всё, что вам нужно, от настройки проекта до полностью готового примера.

## Предварительные требования

Прежде чем начать, убедитесь, что у вас есть:

* .NET 6.0 SDK или более поздняя версия, установленная  
* Visual Studio 2022 (или любая IDE, поддерживающая .NET)  
* Лицензия Aspose.Words for .NET (бесплатная пробная версия подходит для тестирования)  

Вам также нужна ссылка на пакет NuGet `Aspose.Words`:

```bash
dotnet add package Aspose.Words
```

## Создание пользовательских фигур в Word с помощью C#

Первый шаг — создать новый объект `Document` и `DocumentBuilder`. Builder предоставляет методы для размещения фигур в любом месте документа.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // Step 1: Create a new document and a DocumentBuilder to edit it.
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);
```

Класс `Document` представляет весь файл .docx, тогда как `DocumentBuilder` работает как курсор, позволяя добавлять абзацы, таблицы и фигуры.

## Вставка прямоугольной фигуры

Чтобы продемонстрировать **вставку прямоугольной фигуры**, вызовите `InsertShape` с параметром `ShapeType.Rectangle`. Метод принимает тип фигуры и её ширину/высоту в пунктах (1 pt = 1/72 дюйма).

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

Прямоугольник теперь находится на текущей странице. При необходимости вы можете переместить его позже, изменив свойства `Left` и `Top`.

## Вставка эллипса (необязательно)

Часто к прямоугольнику добавляют эллипс. Добавление эллипса следует той же схеме.

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

Обе фигуры являются независимыми объектами, которыми можно управлять по отдельности.

## Группировка нескольких фигур

Когда нужно рассматривать несколько фигур как единый объект, **как группировать фигуры**, создайте `GroupShape`. Группа действует как контейнер; любое преобразование, применённое к группе, затрагивает все дочерние фигуры.

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

На этом этапе прямоугольник и эллипс **группируются** вместе. Вы можете вращать, изменять размер или перемещать группу целиком.

## Скрытие фигуры Word

Иногда требуется, чтобы фигура присутствовала в структуре документа, но была невидима для читателя. Свойство `Hidden` реализует **скрытие фигуры Word**.

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

Когда `Hidden` равно `true`, фигура не отображается в отрендеренном документе, но остаётся в XML. Это полезно для хранения метаданных или заполнителей, которые позже раскрываются программно.

## Сохранение документа с группированными фигурами

Наконец, запишите документ на диск. Файл будет содержать скрытую группу, которую можно проверить, открыв документ в Microsoft Word и включив «Показать скрытый текст» (File → Options → Display).

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

Запуск программы создаёт `GroupedShapes.docx` в папке вывода. При открытии файла видимых фигур нет, потому что группа скрыта, но XML всё равно ссылается на прямоугольник и эллипс.

![Пример пользовательских фигур Word](https://example.com/images/custom-shapes-word.png "Пример пользовательских фигур Word")

*Скриншот иллюстрирует скрытую группу (видима только при включённом отображении скрытого текста).*

## Общие варианты и граничные случаи

### Добавление более двух фигур

Вы можете добавить любое количество фигур в `GroupShape`. Просто вызывайте `groupShape.AppendChild` для каждой новой фигуры. Учтите, что каждый дочерний объект должен быть создан тем же экземпляром `DocumentBuilder`; иначе вы получите `ArgumentException`.

### Изменение видимости после сохранения

Если позже нужно раскрыть скрытую фигуру, загрузите документ, найдите группу и установите `Hidden = false`.

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### Позиционирование фигур относительно текста

По умолчанию вставленные фигуры привязываются к абзацу, где находится builder. Чтобы привязать их к конкретной странице или полю, скорректируйте свойства `RelativeHorizontalPosition` и `RelativeVerticalPosition`.

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### Совместимость со старыми версиями Word

Aspose.Words записывает современный формат Open XML, который может читать Word 2007 и новее. Если необходимо поддерживать Word 2003, сохраняйте документ как `.doc` вместо `.docx`. API фигур остаются теми же.

## Практические советы

* **Pro tip:** Установите `Shape.WrapType = WrapType.None`, когда хотите, чтобы фигура плавала над текстом, не влияя на макет.  
* **Watch out for:** Добавление фигуры в группу, которая уже содержит тот же экземпляр фигуры, вызовет `InvalidOperationException`. Всегда создавайте новую фигуру перед добавлением.  
* **Performance note:** Группировка большого количества фигур может увеличить размер файла, поскольку геометрия каждой фигуры хранится отдельно. Если вам нужен только визуальный композит, рассмотрите возможность рисования одной сложной фигуры вместо группы.

## Полный листинг исходного кода

Ниже приведена полностью готовая к запуску программа. Скопируйте её в новый консольный проект, восстановите пакет NuGet и выполните.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace CustomShapesWordDemo
{
    class Program
    {
        static void Main()
        {
            // Create a new document and a DocumentBuilder.
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // Insert a rectangle shape (100 pt × 50 pt).
            Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            rectangleShape.FillColor = System.Drawing.Color.LightBlue;
            rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;

            // Insert an ellipse shape (80 pt × 80 pt).
            Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
            ellipseShape.FillColor = System.Drawing.Color.LightCoral;
            ellipseShape.StrokeColor = System.Drawing.Color.Maroon;

            // Create a group shape and add both shapes to it.
            GroupShape groupShape = builder.InsertGroupShape();
            groupShape.AppendChild(rectangleShape);
            groupShape.AppendChild(ellipseShape);
            groupShape.Left = 100;
            groupShape.Top = 150;

            // Hide the entire group.
            groupShape.Hidden = true;

            // Save the document.
            doc.Save("GroupedShapes.docx");

            Console.WriteLine("Document created successfully.");
        }
    }
}
```

Запуск программы создаёт `GroupedShapes.docx`. Открытие файла в Word показывает отсутствие видимых фигур, если не включён отображение скрытого текста, подтверждая, что **скрытие фигуры Word** сработало как ожидалось.

## Заключение

Теперь вы знаете, как использовать **пользовательские фигуры Word** в C# для вставки прямоугольной фигуры, **группировать несколько фигур** и **скрывать фигуру Word** при необходимости. Полный пример демонстрирует практический рабочий процесс, который можно адаптировать к более сложным сценариям генерации документов, таким как динамические диаграммы, заполнители для последующих данных или интерактивные шаблоны.

**Следующие шаги**

* Исследуйте другие типы фигур, такие как `ShapeType.Polygon` или `ShapeType.Line`.  
* Комбинируйте сгруппированные фигуры с элементами управления содержимым для создания переиспользуемых шаблонов.  
* Узнайте, как экспортировать документ в PDF, сохраняя свойства фигур.

Не стесняйтесь экспериментировать с кодом, менять размеры или добавлять текст внутри фигур. Овладение пользовательскими фигурами Word открывает двери к продвинутой автоматизации Word, выходящей за рамки простого текста. Приятного кодинга!

## Что вам стоит изучить дальше?

Следующие руководства охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полные рабочие примеры кода с пошаговыми объяснениями, помогающими освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create rectangle shape and group multiple shapes in C#](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [How to group shapes in Word using C# and Aspose.Words](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}