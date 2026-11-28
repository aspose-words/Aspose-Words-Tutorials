---
category: general
date: 2026-11-28
description: Узнайте, как вставить кнопку управления ActiveX в документ Word с помощью
  C#. Добавьте кнопку управления, задайте её подпись и создайте интерактивную кнопку
  с помощью Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: ru
lastmod: 2026-11-28
og_description: Как вставить кнопку управления ActiveX в документ Word с помощью C#.
  Следуйте пошаговому руководству, чтобы добавить кнопку, задать её подпись и создать
  интерактивную кнопку.
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: Как вставить кнопку ActiveX в документ Word (C#) – полное руководство
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  headline: How to insert ActiveX button in a Word document (C#)
  type: TechArticle
- description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  name: How to insert ActiveX button in a Word document (C#)
  steps:
  - name: 'Create a new console project:'
    text: 'Create a new console project:'
  - name: 'Add the Aspose.Words package:'
    text: 'Add the Aspose.Words package:'
  - name: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
    text: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
  - name: Open the saved file in Microsoft Word.
    text: Open the saved file in Microsoft Word.
  - name: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
    text: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
  - name: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
    text: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Word automation
title: Как вставить кнопку ActiveX в документ Word (C#)
url: /ru/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как вставить кнопку ActiveX в документ Word (C#)

Если вам нужно знать **как вставить ActiveX**‑элементы в файл Word, это руководство покажет точные шаги с Aspose.Words для .NET. Вы **добавите кнопку команд**, **установите подпись кнопки** и **создадите интерактивную кнопку**, которая будет работать при открытии документа.

Создание интерактивной кнопки в документе Word полезно для форм, шаблонов или любых сценариев, когда конечным пользователям необходимо вызвать макрос или внешнее действие. В следующих разделах подробно рассматривается каждый шаг — от настройки проекта до тестирования готового *.docx*‑файла.

## Требования

Прежде чем начать, убедитесь, что у вас есть:

- .NET 6.0 SDK или более новая версия  
- Visual Studio 2022 (или любая IDE, поддерживающая C#)  
- Действующая лицензия Aspose.Words для .NET (бесплатная пробная версия подходит для оценки)  
- Базовые знания C# и концепций документов Word  

Дополнительные пакеты NuGet не требуются, кроме **Aspose.Words**.

## Шаг 1: Настройте Aspose.Words в проекте

1. Создайте новый консольный проект:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. Добавьте пакет Aspose.Words:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. Откройте сгенерированный файл `Program.cs`; для простоты весь код будет написан там.

> **Совет:** Если у вас есть платная лицензия, вызовите `License license = new License(); license.SetLicense("Aspose.Words.lic");` в начале `Main`, чтобы избавиться от водяных знаков оценки.

## Шаг 2: Создайте новый пустой документ

Первая часть **как вставить ActiveX** — иметь объект `Document`, с которым можно работать.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;          // for RectangleF

// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder provides a convenient API for editing the document
DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` позиционирует курсор, вставляет текст, изображения и, что важно для нас, элементы ActiveX.

## Шаг 3: Добавьте кнопку команд (шаг «add command button»)

Элементы ActiveX вставляются через метод `InsertForms2OleControl`. Здесь мы размещаем **кнопку команд** в определённом месте страницы.

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

Значение перечисления `OleControlType.CommandButton` сообщает Aspose.Words создать кнопку, способную генерировать события щелчка при открытии документа в Word.

## Шаг 4: Установите подпись кнопки (шаг «set button caption»)

Кнопка без подписи сбивает с толку. Используйте свойство `Caption`, чтобы задать текст, который увидят пользователи.

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

Вы также можете изменить другие визуальные свойства, такие как `ForeColor`, `BackColor` или `Font`. Эти свойства принадлежат классу `Forms2OleControl` и работают как стандартные элементы WinForms.

## Шаг 5: Сохраните документ с кнопкой

Теперь, когда кнопка настроена, сохраняем документ на диск.

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

При открытии `CommandButton.docx` в Microsoft Word вы увидите кликабельную кнопку с подписью **Click Me!**. Если политика безопасности макросов позволяет, щелчок по кнопке вызовет действие по умолчанию (которое позже можно привязать к VBA‑макросу).

## Шаг 6: Сгенерируйте интерактивную кнопку — тестирование результата

Чтобы убедиться, что кнопка действительно интерактивна:

1. Откройте сохранённый файл в Microsoft Word.  
2. Если **Design Mode** выключен, вы увидите обычную кнопку, по которой можно кликнуть.  
3. Перейдите в **Design Mode** (Developer → Design Mode), чтобы изменить её свойства или назначить макрос.

> **Почему это работает:** Элемент ActiveX хранится как OLE‑объект внутри пакета *.docx*. Word интерпретирует OLE‑данные и отображает элемент управления во время выполнения, предоставляя живой интерактивный UI‑элемент.

## Распространённые подводные камни при изучении как вставить ActiveX

| Симптом | Причина | Решение |
|---------|---------|---------|
| Кнопка не отображается в Word | Координаты прямоугольника находятся за пределами полей страницы | Используйте `builder.PageSetup` для получения размеров страницы и держите прямоугольник внутри них |
| Подпись пустая | Свойство `Caption` установлено после сохранения документа | Всегда задавайте `Caption` **до** вызова `doc.Save` |
| Предупреждение безопасности при открытии | Настройки безопасности макросов/ActiveX в Word | Попросите пользователей включить ActiveX‑элементы для расположения документа или подписать документ цифровой подписью |
| Элемент выглядит искажённым | Неправильное соотношение ширины/высоты | Скорректируйте значения `RectangleF`, чтобы сохранить правильное соотношение (например, 120 × 30 пунктов) |

## Полный исходный код — создание кнопки в документе Word в одном файле

Ниже представлена полностью готовая к запуску программа, демонстрирующая **как вставить ActiveX**, **добавить кнопку команд**, **установить подпись кнопки** и **создать интерактивную кнопку**. Сохраните её как `Program.cs` и выполните `dotnet run`.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;   // Provides RectangleF

namespace WordActiveXDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // ---------------------------------------------------------
            // Step 1: Initialize the document and builder
            // ---------------------------------------------------------
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // Step 2: Define where the button will be placed
            // ---------------------------------------------------------
            RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

            // ---------------------------------------------------------
            // Step 3: Insert the ActiveX CommandButton control
            // ---------------------------------------------------------
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                OleControlType.CommandButton,
                buttonRect);

            // ---------------------------------------------------------
            // Step 4: Set the button's visible properties
            // ---------------------------------------------------------
            commandButton.Caption = "Click Me!";
            commandButton.Name = "myCmdBtn";

            // ---------------------------------------------------------
            // Step 5: Save the document to disk
            // ---------------------------------------------------------
            string outputPath = @"C:\Temp\CommandButton.docx";
            doc.Save(outputPath);

            System.Console.WriteLine($"Document saved to {outputPath}");
        }
    }
}
```

**Ожидаемый результат:** После выполнения программы в консоли будет выведен путь к файлу, а открытый `CommandButton.docx` покажет кнопку с подписью **Click Me!**, расположенную на 100 pt от левого и верхнего краёв страницы.

## Расширяем решение — дальнейшие шаги

Теперь, когда вы знаете **как вставить ActiveX** и имеете работающий пример **create word document button**, вы можете исследовать:

- **Назначение VBA‑макроса** кнопке (`commandButton.OnClick = "MyMacro"` через редактор макросов Word)  
- **Добавление других элементов ActiveX** таких как `CheckBox`, `ComboBox` или `TextBox` (измените значение перечисления `OleControlType`)  
- **Стилизацию кнопки**  

## Что изучать дальше?


Следующие руководства охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью рабочие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы в собственных проектах.

- [How to add ActiveX button in a Word document with Aspose.Words](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [Create Word Document with ActiveX Button – C# Guide](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}