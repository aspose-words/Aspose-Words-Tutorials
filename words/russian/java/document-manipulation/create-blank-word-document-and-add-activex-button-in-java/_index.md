---
category: general
date: 2026-12-20
description: Создайте пустой документ Word на Java с помощью Aspose.Words и узнайте,
  как вставить кнопку ActiveX, задать её размеры и сохранить файл.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: ru
lastmod: 2026-12-20
og_description: Создайте пустой документ Word на Java с помощью Aspose.Words, затем
  вставьте кнопку команд ActiveX, задайте её размеры и сохраните результат.
og_image_alt: Blank Word document with an inserted ActiveX command button created
  using Java
og_title: Создать пустой документ Word и добавить кнопку ActiveX в Java
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create blank Word document in Java with Aspose.Words and learn how
    to insert an ActiveX command button, set button dimensions, and save the file.
  headline: Create blank Word document and add ActiveX button in Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- ActiveX
- Word automation
title: Создать пустой документ Word и добавить кнопку ActiveX в Java
url: /ru/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Создать пустой документ Word и добавить кнопку ActiveX на Java

Если вам нужно **создать пустой документ Word** на Java, это руководство покажет, как сделать это с помощью Aspose.Words. Вы также узнаете, **как вставить кнопку ActiveX**, настроить её размер и сохранить окончательный файл. Шаги работают с любой современной JDK и бесплатной пробной версией Aspose.Words for Java.

Программное создание файла Word избавляет от ручного форматирования и позволяет автоматизировать генерацию отчетов. К концу этого руководства у вас будет файл `.docx`, содержащий кнопку ActiveX с надписью «Click Me».

## Требования

- Установлен Java 17 или новее
- Maven или Gradle для управления зависимостями
- Лицензия Aspose.Words for Java (или версия для оценки)  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- Базовые знания программирования на Java

> **Полезный совет:** При первом запуске примера Aspose.Words записывает временный файл лицензии. Держите этот файл рядом с скомпилированным JAR, чтобы избежать предупреждений об оценочной версии.

## Создание пустого документа Word с помощью Aspose.Words

Первый шаг — создать объект `Document`. Пустой `Document` представляет совершенно новый файл Word, в котором нет ни абзацев, ни таблиц, ни других элементов.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` предоставляет удобный API для добавления содержимого, вставки элементов управления и навигации по дереву документа. На данном этапе файл находится только в памяти; ничего ещё не записано на диск.

## Как вставить кнопку ActiveX в документ Word

Aspose.Words предоставляет класс `Forms2OleControl` для работы с устаревшими элементами управления ActiveX. Следующий вызов создаёт элемент управления **CommandButton** и размещает курсор в точке вставки.

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

Метод `insertForms2OleControl` возвращает дескриптор, который можно настроить перед сохранением документа. Это и есть ядро **как вставить кнопку activex** в файл Word с помощью Java.

## Как задать размеры кнопки

Кнопка, слишком маленькая или смещённая, выглядит непрофессионально. Вы можете изменить её ширину, высоту и координаты через свойства элемента управления.

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

Эти четыре строки отвечают на вопрос **как задать размеры кнопки** надёжно. Значения задаются в пунктах (1 pt = 1/72 дюйма), что соответствует внутренней системе измерений Word.

## Установка подписи кнопки

Текст, отображаемый на кнопке, управляется свойством `Caption`. Ясная подпись повышает удобство использования.

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

Вы можете заменить `"Click Me"` любой строкой, подходящей вашему приложению, например `"Submit"` или `"Generate Report"`.

## Сохранение и проверка файла Word

Наконец, сохраняем документ на диск. Файл будет содержать пустую страницу и только что вставленную кнопку ActiveX.

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

После выполнения программы откройте `output/CommandButton.docx` в Microsoft Word. Вы должны увидеть одну страницу с кнопкой, расположенной в указанных координатах. Нажатие кнопки в Word вызовет стандартное поведение ActiveX (обычно ничего не делает, если не привязать макрос).

### Ожидаемый результат

- Файл с именем `CommandButton.docx` в папке `output`.
- Документ содержит одну пустую страницу.
- ActiveX **CommandButton** отображается в точке (100 pt, 150 pt) с размером 120 pt × 30 pt и подписью «Click Me».

## Полный, готовый к запуску пример

Ниже приведён полный исходный файл, который можно скопировать в свою IDE. Все необходимые импорты включены, а код следует пошаговой структуре, описанной выше.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // 1. Create a new blank document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2. Insert an ActiveX CommandButton control
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);

        // 3. Set button dimensions and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin

        // 4. Define the button caption
        commandBtn.setCaption("Click Me");

        // 5. Save the document
        doc.save("output/CommandButton.docx");
    }
}
```

## Часто задаваемые вопросы и особые случаи

| Вопрос | Ответ |
|----------|--------|
| **Будет ли кнопка работать во всех версиях Word?** | CommandButton — устаревший элемент управления ActiveX, поддерживаемый настольными версиями Word на Windows. В Word для macOS и Word Online она не отображается. |
| **Можно ли программно добавить макрос‑обработчик клика?** | Aspose.Words не встраивает VBA‑код. Макрос необходимо добавить вручную или через объектную модель Word после генерации документа. |
| **Что делать, если нужен другой тип элемента управления?** | Замените `Forms2OleControlType.COMMAND_BUTTON` на любое другое значение перечисления, например `CHECK_BOX` или `OPTION_BUTTON`. |
| **Как изменить шрифт или цвет кнопки?** | Используйте методы `setFontName`, `setFontSize` и `setForeColor` у объекта `Forms2OleControl`. |
| **Можно ли вставить кнопку в существующий документ?** | Загрузите существующий файл с помощью `new Document("Existing.docx")` и выполните те же шаги вставки. |

## Следующие шаги

- Изучите техники **create word document java** для добавления таблиц, изображений и стилизованного текста.
- Скомбинируйте кнопку с макросом VBA, чтобы выполнять пользовательские действия при её нажатии.
- Используйте функцию слияния почты Aspose.Words для генерации персонализированных писем, включающих элементы управления ActiveX.
- Для кроссплатформенных решений рассмотрите использование управляющих элементов содержимого (`StructuredDocumentTag`) вместо ActiveX, которые поддерживаются в Word для веба.

---

Следуя этому руководству, вы теперь знаете, как **создать пустой документ Word**, **вставить кнопку ActiveX**, и **задать размеры кнопки** с помощью Java. Этот подход работает с любой современной JDK и даёт вам полный программный контроль над файлами Word, позволяя автоматизировать генерацию документов для отчётов, форм и интерактивных шаблонов.


## Что изучать дальше?


Следующие руководства охватывают тесно связанные темы, расширяющие техники, продемонстрированные в этом пособии. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы в собственных проектах.

- [Create a blank Word document and add an ActiveX button (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [How to insert command button in a Word document using Java](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [How to create blank word document with Aspose.Words for Java](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}