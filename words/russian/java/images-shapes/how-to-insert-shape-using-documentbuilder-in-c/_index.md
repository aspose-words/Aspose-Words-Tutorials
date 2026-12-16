---
category: general
date: 2026-11-28
description: Вставка фигуры с помощью DocumentBuilder в C# для создания сгруппированных
  фигур в файле DOCX. Следуйте этому пошаговому руководству Aspose.Words с полным
  кодом.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: ru
lastmod: 2026-11-28
og_description: Вставьте форму с помощью DocumentBuilder в C# для создания сгруппированных
  прямоугольных фигур в файле DOCX. Узнайте полный код, почему каждый шаг важен, и
  как его расширить.
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: Вставка фигуры с помощью DocumentBuilder в C# — полное руководство
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  headline: How to insert shape using DocumentBuilder in C#
  type: TechArticle
- description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  name: How to insert shape using DocumentBuilder in C#
  steps:
  - name: Expected output
    text: 'Running the program creates `GroupShape.docx`. Opening the file shows:'
  - name: Adding more shapes
    text: 'You can append additional shapes (e.g., `ShapeType.Ellipse`) to the same
      `GroupShape`:'
  - name: Changing group positioning
    text: 'After adding all child shapes, you might want to move the entire group:'
  - name: Using other shape types
    text: Aspose.Words supports many `ShapeType` values, such as `ShapeType.Line`,
      `ShapeType.Arrow`, `ShapeType.Picture`. Replace `ShapeType.Rectangle` with any
      other enum member to get different visuals.
  type: HowTo
tags:
- Aspose.Words
- C#
- DocumentBuilder
- Shapes
title: Как вставить форму с помощью DocumentBuilder в C#
url: /ru/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как вставить фигуру с помощью DocumentBuilder в C#

Если вам нужно **вставить фигуру с помощью DocumentBuilder** в файл .docx, этот учебник покажет, как это сделать с помощью Aspose.Words for .NET. Независимо от того, генерируете ли вы контракты, отчёты или пользовательские диаграммы, вы научитесь создавать групповую фигуру, добавлять прямоугольник и сохранять результат — всё в нескольких лаконичных строках C#.

Работа с фигурами становится простой, как только вы поймёте взаимосвязь между **DocumentBuilder**, **GroupShape** и отдельными объектами **Rectangle shape**. К концу этого руководства у вас будет переиспользуемый фрагмент кода, вы поймёте, почему каждый вызов необходим, и сможете адаптировать шаблон под другие типы фигур.

## Требования

Прежде чем начать, убедитесь, что у вас есть:

* .NET 6.0 (или новее) установлен.
* Действующая лицензия Aspose.Words for .NET или временная оценочная лицензия.
* Базовые знания C# и Visual Studio (или любой другой предпочитаемой IDE).

Дополнительные пакеты NuGet не требуются, кроме `Aspose.Words`.

## Что покрывается в учебнике

* Создание пустого `Document` и `DocumentBuilder`.
* Вставка **групповой фигуры**, выступающей в роли контейнера.
* Добавление **прямоугольной фигуры** в контейнер.
* Сохранение документа на диск.
* Расширение шаблона для других типов фигур.

Вы увидите полностью готовую к запуску программу и краткое обсуждение назначения каждого шага.

## Шаг 1: Настройка проекта и импорт пространств имён

Создайте новый консольный проект и добавьте ссылку на Aspose.Words:

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

В `Program.cs` импортируйте необходимые пространства имён:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

Эти пространства имён дают доступ к `Document`, `DocumentBuilder` и классам, связанным с фигурами, необходимыми для **вставки фигур в C#**.

## Шаг 2: Инициализация документа и DocumentBuilder

Первое, что нужно сделать, когда вы хотите **вставить фигуру с помощью DocumentBuilder**, — создать пустой `Document` и привязать к нему `DocumentBuilder`. Builder предоставляет удобные методы для добавления содержимого, включая фигуры.

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Почему это важно*: `Document` представляет весь файл Word в памяти. `DocumentBuilder` — основной API для заполнения этого документа. Без Builder вы не сможете вызвать `InsertShape` или `InsertGroupShape`.

## Шаг 3: Вставка групповой фигуры в качестве контейнера

**Групповая фигура** объединяет несколько графических объектов, чтобы они перемещались и масштабировались вместе. Это полезно для составных диаграмм или когда нужно рассматривать несколько фигур как единое целое.

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` возвращает объект `GroupShape`, расположенный в текущей позиции курсора. Позже вы сможете изменить его размер, положение или вращение.

## Шаг 4: Вставка прямоугольной фигуры и добавление её в группу

Теперь добавим **прямоугольную фигуру** — один из самых распространённых типов фигур. Вы можете заменить `ShapeType.RECTANGLE` на любой другой `ShapeType` (например, `ELLIPSE`, `POLYLINE`), чтобы создать другую графику.

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*Почему мы используем `AppendChild`*: Прямоугольник создаётся в основной истории документа, но мы хотим, чтобы он принадлежал группе. `AppendChild` перемещает прямоугольник во внутреннюю коллекцию группы, обеспечивая наследование трансформаций группы.

Вы также можете задать цвет заливки, стиль линии или текст внутри прямоугольника:

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

Эти необязательные настройки показывают, как настроить внешний вид фигуры.

## Шаг 5: Сохранение документа

Наконец, сохраняем документ на диск. Метод `Save` автоматически записывает файл DOCX, включая все сгруппированные фигуры.

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

Когда вы откроете сгенерированный файл в Microsoft Word, вы увидите один сгруппированный объект, содержащий светло‑голубой прямоугольник с подписью «Demo».

## Полный, готовый к запуску пример

Ниже приведена полная программа, которую можно скопировать, вставить и запустить. Она включает все описанные выше шаги и несколько полезных комментариев.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ShapeDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Create a new blank document and a DocumentBuilder
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // 2️⃣ Insert a group shape that will serve as a container
            GroupShape groupShape = builder.InsertGroupShape();

            // 3️⃣ Insert a rectangle shape (100 pt wide, 50 pt tall)
            Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            // Optional styling
            rectangle.FillColor = System.Drawing.Color.LightBlue;
            rectangle.Line.Color = System.Drawing.Color.DarkBlue;
            rectangle.TextPath.Text = "Demo";
            rectangle.TextPath.FontFamily = "Arial";

            // 4️⃣ Add the rectangle to the group so it moves with the container
            groupShape.AppendChild(rectangle);

            // 5️⃣ Save the document to the output folder
            string outputPath = "GroupShape.docx";
            doc.Save(outputPath);
            Console.WriteLine($"Document saved as {outputPath}");
        }
    }
}
```

### Ожидаемый результат

Запуск программы создаёт `GroupShape.docx`. При открытии файла вы увидите:

* Один **групповой объект**, содержащий один **прямоугольный объект**.
* Прямоугольник размером 100 pt × 50 pt, залитый светло‑голубым цветом, с темно‑синей границей и текстом «Demo».
* Группу можно выбрать целиком и изменить её размер или вращение, что одинаково влияет на прямоугольник.

## Расширение шаблона

### Добавление дополнительных фигур

Вы можете добавить дополнительные фигуры (например, `ShapeType.Ellipse`) в тот же `GroupShape`:

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### Изменение позиционирования группы

После добавления всех дочерних фигур вы можете переместить всю группу:

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### Использование других типов фигур

Aspose.Words поддерживает множество значений `ShapeType`, таких как `ShapeType.Line`, `ShapeType.Arrow`, `ShapeType.Picture`. Замените `ShapeType.Rectangle` на любой другой элемент перечисления, чтобы получить иной визуальный результат.

## Частые ошибки и профессиональные советы

| Проблема | Почему происходит | Решение |
|----------|-------------------|---------|
| Фигуры появляются на неправильной странице | Курсор Builder был перемещён до вставки группы | Вызовите `builder.MoveToDocumentEnd()` или установите `builder.CurrentParagraph` перед `InsertGroupShape`. |
| Группа не содержит фигуру | Вы вызвали `InsertShape` после группы, но забыли `AppendChild` | Всегда используйте `groupShape.AppendChild(shape)`, чтобы прикрепить фигуру к группе. |
| Сохранённый файл повреждён | Отсутствующая лицензия приводит к водяным знакам оценки, которые обрезают файл | Примените действующую лицензию (`License license = new License(); license.SetLicense("Aspose.Words.lic");`). |

## Заключение

Теперь вы знаете, как **вставить фигуру с помощью DocumentBuilder**, чтобы создавать сгруппированные графические элементы в документе Word на C#. Полное решение создаёт `GroupShape`, добавляет `Rectangle shape`, настраивает её внешний вид и сохраняет файл. Далее вы можете экспериментировать с другими типами фигур, несколькими группами или динамическим позиционированием, чтобы удовлетворить потребности генерации документов.

---

*Следующие шаги*: Исследуйте трансформации **групповой фигуры** (вращение, масштабирование), внедряйте **изображения** внутри групп или создавайте диаграммы в стиле блок‑схем, комбинируя несколько фигур. Всё это опирается на те же фундаментальные принципы **Aspose.Words DocumentBuilder**, продемонстрированные здесь.

## Что изучать дальше?

Следующие учебники охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы в собственных проектах.

- [Как вставить фигуру и сгруппировать несколько фигур с помощью Aspose.Words DocumentBuilder в C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Создание групповой фигуры в документе Word с использованием Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [Вставка содержимого с помощью DocumentBuilder в Aspose.Words for .NET](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}