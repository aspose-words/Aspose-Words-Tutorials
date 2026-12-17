---
category: general
date: 2026-11-28
description: Узнайте, как добавить элементы управления ActiveX в C# — вставить элемент
  управления ActiveX, добавить кнопку‑команду и сохранить документ в формате DOCX.
  Пошаговое руководство по созданию интерактивных файлов Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: ru
lastmod: 2026-11-28
og_description: Как добавить элементы управления ActiveX в C# — вставить элемент управления
  ActiveX, добавить кнопку команды и сохранить документ в формате DOCX. Следуйте этому
  полному руководству по интерактивным файлам Word.
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: Как добавить элементы управления ActiveX в документ Word с помощью C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  headline: How to add ActiveX controls to a Word document with C#
  type: TechArticle
- description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  name: How to add ActiveX controls to a Word document with C#
  steps:
  - name: Why use Forms2OleControl?
    text: '* **Compatibility** – ActiveX controls are fully supported by Microsoft
      Word on Windows. * **Interactivity** – Users can click the button to run a macro,
      launch a URL, or execute a COM object. * **Portability** – The control is stored
      inside the `.docx` package, so the file remains a single, self‑co'
  - name: Expected output
    text: 'Running the program prints:'
  - name: Next steps
    text: '* Explore **add interactive button** events by linking a VBA macro. * Replace
      the command button with other ActiveX types such as **insert activex control**
      → `Forms2OleControlType.CheckBox`. * Combine ActiveX controls with **Aspose.Words**
      content controls for richer user experiences. * Review the '
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Document automation
title: Как добавить элементы управления ActiveX в документ Word с помощью C#
url: /ru/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как добавить элементы управления ActiveX в документ Word с помощью C#

Если вам нужно **how to add activex** в файл Microsoft Word, это руководство покажет вам точные шаги. Вы увидите, как вставить элемент управления ActiveX, добавить кнопку команды и, наконец, **save document as docx** без выхода из IDE.

Добавление интерактивной кнопки в документ Word — распространённая задача, когда вы хотите, чтобы пользователи запускали макросы или внешние процессы напрямую из файла. В разделах ниже мы охватываем всё необходимое, включая предварительные требования, полный список кода и советы по обработке граничных случаев.

## Предварительные требования

* .NET 6.0 или новее (пример работает с .NET Core и .NET Framework)
* Лицензия на **Aspose.Words for .NET** (бесплатная пробная версия подходит для оценки)
* Visual Studio 2022 или любой редактор, совместимый с C#
* Базовое знакомство с C# и объектной моделью Word

> **Pro tip:** Установите пакет NuGet Aspose.Words с помощью `dotnet add package Aspose.Words`, чтобы избежать ручного управления DLL.

## Шаг 1: Настройте проект и импортируйте пространства имён

Создайте новое консольное приложение и добавьте необходимые директивы `using`. Этот шаг подготавливает среду для работы с документами Word.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

Пространство имён `Aspose.Words` предоставляет классы `Document`, `DocumentBuilder` и `Forms2OleControl`, которые мы будем использовать для **insert activex control**.

## Шаг 2: Создайте пустой документ Word

Первая исполняемая строка в руководстве создаёт новый пустой объект документа. Этот объект представляет весь файл `.docx` в памяти.

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

Создание нового `Document` гарантирует, что скрытое форматирование не будет мешать элементу управления ActiveX, который мы добавим позже.

## Шаг 3: Инициализируйте DocumentBuilder

`DocumentBuilder` — это плавный API Aspose.Words для вставки контента. Инициализация связывает билдера с документом, который мы только что создали.

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

Наличие билдера позволяет позиционировать курсор, добавлять абзацы и, что самое важное, **add interactive button** элементы.

## Шаг 4: Вставьте кнопку команды ActiveX

Теперь мы действительно **add command button** — элемент управления ActiveX, который отображается как кликабельная кнопка внутри Word. Метод `InsertForms2OleControl` возвращает объект `Forms2OleControl`, который мы можем настроить.

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

Значение перечисления `Forms2OleControlType.CommandButton` указывает Aspose.Words создать стандартную кнопку команды Windows. Если вам нужен другой элемент управления (например, флажок), замените перечисление соответствующим образом.

### Почему использовать Forms2OleControl?

* **Compatibility** – Элементы управления ActiveX полностью поддерживаются Microsoft Word в Windows.
* **Interactivity** – Пользователи могут нажать кнопку, чтобы запустить макрос, открыть URL или выполнить COM‑объект.
* **Portability** – Элемент управления хранится внутри пакета `.docx`, поэтому файл остаётся единым, автономным документом.

## Шаг 5: Настройте подпись кнопки

Кнопка без текста сбивает с толку. Метод `SetCaption` задаёт подпись, которую видит конечный пользователь.

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

Вы также можете настроить другие свойства, такие как размер, шрифт или имя макроса. Для быстрой демонстрации подпись «Click Me» достаточна.

## Шаг 6: Сохраните документ как файл DOCX

Наконец, мы **save document as docx**. Метод `Save` записывает представление в памяти на диск, встраивая элемент управления ActiveX в файл.

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

Файл `ActiveXExample.docx` теперь содержит интерактивную кнопку, работающую в Microsoft Word (только Windows). Открытие файла в Word отобразит кликабельный **add interactive button**.

> **Note:** Если открыть сгенерированный файл на macOS или в Office Online, элемент управления ActiveX будет отображаться отключённым, поскольку эти платформы не поддерживают ActiveX.

## Полный, исполняемый пример

Объединив все части, представляем полный пример программы, который вы можете скопировать, вставить и запустить:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ActiveXDemo
{
    class Program
    {
        static void Main()
        {
            // 1. Create a new empty document
            Document document = new Document();

            // 2. Initialise a DocumentBuilder for the document
            DocumentBuilder builder = new DocumentBuilder(document);

            // 3. Insert a CommandButton ActiveX control
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                Forms2OleControlType.CommandButton);

            // 4. Set the button caption
            commandButton.SetCaption("Click Me");

            // 5. Save the document as DOCX
            document.Save("ActiveXExample.docx", SaveFormat.Docx);

            Console.WriteLine("Document created successfully: ActiveXExample.docx");
        }
    }
}
```

### Ожидаемый вывод

Запуск программы выводит:

```
Document created successfully: ActiveXExample.docx
```

Когда вы откроете `ActiveXExample.docx` в Microsoft Word (Windows), вы увидите кнопку с надписью **Click Me**. По умолчанию при нажатии ничего не происходит, поскольку макрос не привязан, но элемент управления полностью функционален и позже может быть связан с VBA‑макросом.

## Общие варианты и граничные случаи

| Сценарий | Как решить |
|----------|------------|
| **Add a macro to the button** | После вставки элемента управления используйте объектную модель Word (`Microsoft.Office.Interop.Word`), чтобы назначить имя макроса через `commandButton.MacroName = "MyMacro"` (требуется COM‑interop). |
| **Change button size** | Вызовите `commandButton.SetSize(width, height)`, где ширина и высота измеряются в пунктах. |
| **Insert other ActiveX types** | Замените `Forms2OleControlType.CommandButton` на `Forms2OleControlType.CheckBox`, `ComboBox` и т.д. |
| **Target non‑Windows platforms** | ActiveX доступен только на Windows; рассмотрите использование элементов управления содержимым (`InsertContentControl`) для кроссплатформенной интерактивности. |
| **Multiple buttons in one document** | Повторите шаги 3‑5 для каждой кнопки, перемещая курсор билдера по мере необходимости (`builder.Writeln();`). |

## Профессиональные советы для надёжной реализации

* **Dispose objects** – Оберните `Document` и `DocumentBuilder` в конструкции `using`, если вы работаете внутри более крупного приложения, чтобы быстро освобождать неуправляемые ресурсы.
* **Version compatibility** – Aspose.Words 24.10+ полностью поддерживает вставку ActiveX. Более старые версии могут требовать другой вызов API.
* **Testing** – Всегда тестируйте сгенерированный DOCX в целевой версии Word, так как настройки безопасности могут по умолчанию блокировать элементы управления ActiveX.
* **Security** – Если вы распространяете документ внешне, подпишите макрос (если он есть) и проинформируйте пользователей, что файл содержит компоненты ActiveX.

## Заключение

Теперь вы знаете **how to add activex** элементы управления в документ Word с помощью C#. Руководство охватило создание документа, **insert activex control**, **add command button**, настройку подписи кнопки и **save document as docx**. Имея полный, исполняемый код, вы можете начать создавать интерактивные файлы Word для внутренних инструментов, отчётов или форм ввода данных.

### Следующие шаги

* Исследуйте события **add interactive button**, связывая их с VBA‑макросом.
* Замените кнопку команды другими типами ActiveX, например **insert activex control** → `Forms2OleControlType.CheckBox`.
* Комбинируйте элементы управления ActiveX с элементами управления содержимым **Aspose.Words** для более богатого пользовательского опыта.
* Ознакомьтесь с документацией Aspose.Words по [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) для более глубокой настройки.

Не стесняйтесь экспериментировать с кодом, адаптировать его под свой рабочий процесс и делиться результатами в комментариях!

## Что вам следует изучить дальше?

Следующие руководства охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полные работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Как добавить элемент управления ActiveX в Word с помощью C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [Как программно добавить кнопку команды в документ Word](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [Создать документ Word программно и добавить кнопку ActiveX](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}