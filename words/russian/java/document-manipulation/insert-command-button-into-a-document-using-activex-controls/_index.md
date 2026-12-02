---
category: general
date: 2026-12-01
description: Вставьте кнопку команды в документ с помощью ActiveX. Узнайте, как добавить
  интерактивную кнопку, установить её текст и добавить элемент управления ActiveX
  за несколько шагов.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: ru
lastmod: 2026-12-01
og_description: Вставка командной кнопки с помощью ActiveX‑элементов. В этом руководстве
  показано, как быстро добавить интерактивную кнопку, установить текст кнопки и добавить
  элемент ActiveX.
og_image_alt: Diagram of a document with an inserted command button
og_title: Вставка командной кнопки с ActiveX – пошаговое руководство
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Insert command button into a document with ActiveX. Learn how to add
    interactive button, set button text, and add activex control in a few steps.
  headline: Insert command button into a document using ActiveX controls
  type: TechArticle
tags:
- ActiveX
- OLE
- UI controls
- document automation
title: Вставка кнопки команды в документ с использованием ActiveX‑элементов управления
url: /ru/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Вставка command button в документ с использованием ActiveX‑контролов

Если вам нужно **вставить command button** в документ, этот учебник покажет полный процесс. Вы увидите, как добавить интерактивную кнопку, задать её подпись и встроить ActiveX‑контрол всего несколькими строками кода.

Многие разработчики задаются вопросом **how to add button** объектов в макет в стиле Word без открытия полного пользовательского интерфейса. К концу этого руководства у вас будет переиспользуемый фрагмент кода, который работает с любой OLE‑aware библиотекой построения, и вы поймёте подводные камни размеров, позиционирования и обработки подписи.

## Требования

* Проект .NET, нацеленный на .NET 6 или новее (код также работает на .NET Framework 4.8).  
* Ссылка на библиотеку построения документов, которая предоставляет `builder.insertForms2OleControl`.  
* Базовое знакомство с C# и концепциями OLE/ActiveX.

Дополнительные пакеты NuGet не требуются, кроме самой библиотеки построения.

## Вставка command button с помощью document builder

Первый шаг — вызвать метод `insertForms2OleControl` билдера. Этот метод создаёт OLE‑контроль типа **CommandButton** и возвращает экземпляр `Forms2OleControl`, который можно дальше настраивать.

```csharp
using System;
using MyDocBuilder;   // Replace with the actual namespace of your builder library

class Program
{
    static void Main()
    {
        // Create a new document builder (adjust the constructor to your library)
        var builder = new DocumentBuilder();

        // Insert a CommandButton OLE control into the document.
        // Parameters: progId, width (pt), height (pt), left (pt), top (pt)
        Forms2OleControl commandButton = builder.InsertForms2OleControl(
            progId: "CommandButton",   // ProgID of the ActiveX control
            width: 150,                // Width in points
            height: 50,                // Height in points
            left: 200,                 // Left position in points
            top: 100);                 // Top position in points

        // The control is now part of the document; you can manipulate it further.
        Console.WriteLine("Command button inserted successfully.");
    }
}
```

**Почему это работает:**  
`InsertForms2OleControl` регистрирует контроль как OLE‑объект, который хост‑документ воспринимает как любой другой встроенный элемент. Метод возвращает строго типизированный обёртку (`Forms2OleControl`), которая предоставляет свойства, такие как `Caption`, `Enabled` и обработчики событий.

## Добавление интерактивной кнопки в макет

После того как контроль появился в документе, вы можете захотеть сделать его визуально отличимым или добавить дополнительное поведение UI. Билдер обычно предоставляет методы для установки свойств непосредственно у возвращённого объекта.

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**Совет:** При планировании распространения документа среди пользователей с различными настройками DPI экрана предпочтительно использовать единицы измерения в пунктах (как показано), а не пиксели. Это гарантирует корректное масштабирование кнопки на разных устройствах.

## Установка текста кнопки (caption)

Одно из самых распространённых требований — **set button text**, чтобы пользователи знали, что делает контроль. Свойство `Caption` управляет видимой меткой на CommandButton.

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

Если позже понадобится изменить подпись в зависимости от условий выполнения, просто присвойте новое значение строке `Caption`. Изменение сохраняется в OLE‑потоке, поэтому документ отобразит новый текст при следующем открытии.

## Добавление ActiveX‑контроля — окончательные соображения

Когда вы **add activex control** объекты, имейте в виду следующее:

| Рассмотрение                | Рекомендация                                            |
|------------------------------|-----------------------------------------------------------|
| Настройки безопасности            | Убедитесь, что хост‑приложение доверяет ActiveX‑контролю.   |
| Совместимость                | Проверьте на самой низкой версии Office, которую вы планируете поддерживать. |
| Обработка событий               | Большинство билдеров позволяют привязывать VBA или .NET события после вставки. |
| Сериализация                | Сохраняйте документ после каждого изменения, чтобы избежать потери данных. |

Ниже представлена компактная версия, объединяющая все шаги в один метод, который вы можете переиспользовать по всему проекту:

```csharp
public static Forms2OleControl InsertCommandButton(
    DocumentBuilder builder,
    double left = 200,
    double top = 100,
    double width = 150,
    double height = 50,
    string caption = "Click Me")
{
    // Insert the ActiveX CommandButton
    var btn = builder.InsertForms2OleControl(
        progId: "CommandButton",
        width: width,
        height: height,
        left: left,
        top: top);

    // Configure basic properties
    btn.Enabled = true;
    btn.Caption = caption;
    btn.ToolTip = $"Button at ({left},{top})";

    return btn;
}
```

**How to add button** с помощью вспомогательной функции:

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

Запуск программы создаёт документ, содержащий полностью функциональный CommandButton, готовый к взаимодействию с пользователем.

## Ожидаемый результат

При открытии сгенерированного документа в совместимом хосте (например, Microsoft Word) вы должны увидеть:

* Прямоугольную кнопку, расположенную на 200 pt от левого края и 100 pt от верхнего края.  
* Размер кнопки — 150 pt × 50 pt.  
* Подпись гласит **Click Me** (или любую другую указанную вами подпись).  

Нажатие на кнопку вызовет её действие по умолчанию (обычно заглушка макроса), если только вы не привяжете пользовательский код события.

## Распространённые подводные камни и как их избежать

| Симптом                              | Причина                              | Решение |
|--------------------------------------|------------------------------------|-----|
| Кнопка отображается как пустой прямоугольник       | Хост‑приложение блокирует ActiveX   | Отрегулируйте настройки безопасности или подпишите контроль. |
| Подпись не отображается                | Неправильное свойство (`Text` вместо `Caption`) | Используйте `Caption` для контролов CommandButton. |
| Кнопка смещена                  | Смешивание единиц пикселей и пунктов       | Используйте только пункты; билдер ожидает пункты. |

## Следующие шаги

* **Add interactive button** действия путем привязки контрола к VBA‑макросу или .NET‑обработчику событий.  
* Исследуйте другие ActiveX‑контролы (например, `CheckBox`, `ComboBox`), используя тот же шаблон `InsertForms2OleControl`.  
* Если вам нужно **add interactive button** на нескольких страницах, инкапсулируйте логику вставки в вспомогательный класс, как показано выше.

---

### Заключение

Теперь вы знаете, как **insert command button** в документ, как добавить функции **add interactive button**, **set button text**, и правильно **add activex control** с помощью простого фрагмента кода C#. Экспериментируйте с различными размерами, подписями и привязками событий, чтобы адаптировать кнопку к рабочему процессу вашего приложения.

Удачной разработки, и не стесняйтесь делиться своими вариантами в комментариях!

## Что вам стоит изучить дальше?

Следующие учебники охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Как вставить ActiveX‑кнопку в Word – установить подпись кнопки](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [Как установить позицию кнопки в документе Word с помощью Java](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [Создать пустой документ Word и добавить ActiveX‑кнопку (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}