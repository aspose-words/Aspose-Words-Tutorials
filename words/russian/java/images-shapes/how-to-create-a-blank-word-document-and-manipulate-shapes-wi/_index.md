---
category: general
date: 2026-12-31
description: Узнайте, как создать пустой документ Word, сгруппировать фигуры и скрыть
  их с помощью Java. Это руководство охватывает группировку фигур и их скрытие в Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to hide shapes
- how to group shapes
language: ru
lastmod: 2026-12-31
og_description: Создайте пустой документ Word, сгруппируйте фигуры и скройте их с
  помощью Java. Следуйте этому полному руководству, чтобы освоить работу с фигурами
  в Aspose.Words.
og_image_alt: Screenshot of a Java editor showing code that creates a blank Word document
  and groups hidden shapes
og_title: Создайте пустой документ Word и управляйте фигурами в Java — пошаговое руководство
schemas:
- author: Aspose
  dateModified: '2026-12-31'
  description: Learn how to create a blank Word document, group shapes, and hide them
    using Java. This guide covers shape grouping and hiding in Aspose.Words.
  headline: How to create a blank Word document and manipulate shapes with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Как создать пустой документ Word и управлять фигурами с помощью Java
url: /ru/java/images-shapes/how-to-create-a-blank-word-document-and-manipulate-shapes-wi/
---

# Как создать пустой документ Word и управлять фигурами с помощью Java

Если вам нужно **создать пустой документ Word**, который позже будет содержать пользовательскую графику, этот учебник покажет вам, как это сделать. Вы увидите, как группировать несколько графических объектов, скрыть всю группу и, наконец, сохранить результат в файл `.docx` — всё с помощью Java и Aspose.Words.

В дополнение к основной цели мы рассмотрим **как группировать фигуры** и **как скрывать фигуры**, чтобы они не отображались при открытии документа. К концу этого руководства у вас будет переиспользуемый фрагмент кода, который можно вставить в любой Java‑проект.

## Требования

Перед началом убедитесь, что у вас есть:

| Требование | Причина |
|------------|---------|
| Java 17 или новее | Последние возможности языка и лучшая производительность |
| Aspose.Words for Java 24.10 (или новее) | Предоставляет API `Document`, `DocumentBuilder`, `GroupShape` и `Shape`, используемые в примере |
| Инструмент сборки Maven или Gradle | Упрощает добавление зависимости Aspose.Words |
| IDE, например IntelliJ IDEA или Eclipse | Для удобной компиляции и отладки |

Добавьте зависимость Aspose.Words в ваш `pom.xml`, если используете Maven:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
</dependency>
```

Или в `build.gradle` для Gradle:

```gradle
implementation 'com.aspose:aspose-words:24.10'
```

## Шаг 1: Создать пустой документ Word

Первый шаг — создать пустой объект `Document`. Этот объект представляет весь файл Word и изначально не содержит контента.

```java
// Step 1: Create a new blank document and a builder to edit it
Document doc = new Document();                 // Empty .docx container
DocumentBuilder builder = new DocumentBuilder(doc); // Helper for inserting elements
```

*Почему это важно*: Пустой документ дает вам чистый холст. `DocumentBuilder` упрощает вставку фигур, абзацев и других узлов без ручного перемещения по дереву документа.

## Шаг 2: Вставить групповую фигуру для размещения других графических объектов

**Group shape** работает как контейнер; любая фигура, добавленная в него, перемещается и форматируется вместе. Это основа **как группировать фигуры** в Aspose.Words.

```java
// Step 2: Insert a group shape that will contain other drawing objects
// Width = 400 points, Height = 300 points (1 point = 1/72 inch)
GroupShape group = builder.insertGroupShape(400, 300);
```

*Почему это важно*: Группировка фигур полезна, когда нужно рассматривать несколько графических элементов как единое целое — например, перемещать логотип и подпись одновременно.

## Шаг 3: Добавить прямоугольную фигуру внутри группы

Теперь создаём прямоугольник, задаём его размеры и присоединяем к ранее созданной группе.

```java
// Step 3: Create a rectangle shape, set its size, and add it to the group
Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
rectangle.setWidth(200);   // 200 points ≈ 2.78 inches
rectangle.setHeight(100);  // 100 points ≈ 1.39 inches
group.appendChild(rectangle); // Place rectangle inside the group
```

*Почему это важно*: При добавлении прямоугольника в `GroupShape` он наследует видимость и позицию группы. Вы можете добавить столько фигур, сколько потребуется — линии, изображения, текстовые поля — используя тот же метод `appendChild`.

## Шаг 4: Скрыть всю группу, чтобы она не была видна при открытии документа

Иногда необходимо хранить метаданные или заполнитель‑графику, которые должны оставаться невидимыми до более позднего шага. Это суть **как скрывать фигуры**.

```java
// Step 4: Hide the entire group so it is not visible when the document opens
group.setHidden(true);
```

*Почему это важно*: Установка `Hidden` в `true` помечает группу как невидимую в пользовательском интерфейсе Word. Данные фигуры остаются в файле, позволяя позже программно сделать её видимой, если потребуется.

## Шаг 5: Сохранить документ на диск

Наконец, сохраняем документ в выбранное вами место. Файл будет содержать скрытую групповую фигуру.

```java
// Step 5: Save the document with the group shape
String outputPath = "output/GroupShapeExample.docx";
doc.save(outputPath);
System.out.println("Document saved to " + outputPath);
```

*Почему это важно*: Сохранение фиксирует все изменения. Папка `output` должна существовать, либо её можно создать программно с помощью `new File("output").mkdirs();`.

## Полный, готовый к запуску пример

Объединив всё вместе, получаем автономную Java‑программу, которую можно сразу скомпилировать и запустить.

```java
import com.aspose.words.*;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class GroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Ensure output directory exists
        Path outDir = Path.of("output");
        if (!Files.exists(outDir)) {
            Files.createDirectory(outDir);
        }

        // 1️⃣ Create a blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Insert a group shape (400x300 points)
        GroupShape group = builder.insertGroupShape(400, 300);

        // 3️⃣ Create a rectangle (200x100 points) and add it to the group
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(200);
        rectangle.setHeight(100);
        group.appendChild(rectangle);

        // 4️⃣ Hide the whole group
        group.setHidden(true);

        // 5️⃣ Save the file
        String outputFile = outDir.resolve("GroupShapeExample.docx").toString();
        doc.save(outputFile);
        System.out.println("Document successfully created at: " + outputFile);
    }
}
```

**Ожидаемый результат**

При открытии `GroupShapeExample.docx` в Microsoft Word документ будет полностью пустым, потому что групповая фигура скрыта. Если открыть панель «Выбор объектов» Word (`Home → Editing → Select → Selection Pane…`), вы увидите скрытую группу с именем «GroupShape». Снятие галочки с иконки глаза сделает видимым прямоугольник.

## Часто задаваемые вопросы и обработка граничных случаев

| Вопрос | Ответ |
|--------|-------|
| *Могу ли я позже сделать группу видимой?* | Да. Получите группу через `doc.getChildNodes(NodeType.GROUP_SHAPE, true)` и вызовите `setHidden(false)`. |
| *Что делать, если мне нужно несколько фигур в одной группе?* | Вызовите `group.appendChild(otherShape)` для каждой дополнительной фигуры. Все дочерние элементы наследуют видимость и трансформацию группы. |
| *Влияет ли флаг скрытия на печать?* | Скрытые фигуры **не** печатаются по умолчанию, что соответствует поведению Word. |
| *Есть ли влияние на производительность при большом количестве скрытых групп?* | Минимальное. Скрытые узлы остаются частью дерева документа, но не увеличивают заметно время рендеринга. |
| *Можно ли задать другие свойства (например, вращение) группе?* | Абсолютно. Используйте `group.setRotation(double angle)` или `group.setLeft(double x)`, `group.setTop(double y)` для перемещения или вращения всей группы. |

## Профессиональные советы

- **Используйте описательные имена**: Присвойте группе осмысленное имя (`group.setName("LogoGroup")`), чтобы упростить последующее извлечение.
- **Пакетное скрытие/показ**: Если нужно переключать видимость нескольких групп, пройдитесь по ним в цикле и задайте `Hidden` за один проход, уменьшая количество вызовов API.
- **Комбинируйте с закладками**: Сочетайте скрытые группы с закладками, чтобы создавать интерактивные шаблоны, которые могут программно раскрываться в зависимости от ввода пользователя.

## Следующие шаги

Теперь, когда вы освоили **create blank word document**, **how to group shapes** и **how to hide shapes**, вы можете изучить:

- Добавление изображений в групповую фигуру (`ShapeType.IMAGE`).
- Применение границ и заливок к фигурам для более яркой визуализации.
- Программное использование **Selection Pane** для перечисления всех скрытых объектов.
- Преобразование полученного `.docx` в PDF с сохранением скрытых элементов (используйте `doc.save("output.pdf")`).

Эти расширения позволяют создавать сложные шаблоны документов, автоматические генераторы отчётов и динамические UI‑компоненты на основе Word.

---

*Вы узнали, как создать пустой документ Word, сгруппировать графические объекты, скрыть их и сохранить файл с помощью Java. Не стесняйтесь адаптировать код под свои сценарии автоматизации и делиться результатами в комментариях!*

## Что следует изучить дальше?

Следующие учебники охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы в собственных проектах.

- [Как создать пустой документ Word и группировать фигуры в Java](/words/english/java/images-shapes/how-to-create-a-blank-word-document-and-group-shapes-in-java/)
- [Как создать и вставить эллипс и прямоугольник внутри групповой фигуры в документе Word с помощью Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Создать документ Word программно, добавить и скрыть фигуру в Java с использованием Aspose.Words](/words/english/java/images-shapes/create-word-document-programmatically-and-add-a-shape-in-jav/)