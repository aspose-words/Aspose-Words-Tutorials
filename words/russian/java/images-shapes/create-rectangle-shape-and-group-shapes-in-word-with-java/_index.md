---
category: general
date: 2026-12-20
description: Create rectangle shape in a Word document using Java, then group shapes
  in Word, add line shape, set fill color, and set line color.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create rectangle shape
- group shapes in word
- add line shape
- set fill color
- set line color
language: ru
lastmod: 2026-12-20
og_description: Create rectangle shape in a Word document using Java, then group shapes
  in Word, add line shape, set fill color, and set line color.
og_image_alt: Screenshot of a Word document containing a grouped rectangle and line
  shape created with Java
og_title: Создайте прямоугольную форму и сгруппируйте формы в Word с помощью Java
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create rectangle shape in a Word document using Java, then group shapes
    in Word, add line shape, set fill color, and set line color.
  headline: Create rectangle shape and group shapes in Word with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Создание прямоугольной фигуры и группировка фигур в Word с помощью Java
url: /ru/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Создание прямоугольной фигуры и группировка фигур в Word с помощью Java

Если вам нужно **создать прямоугольную фигуру** в документе Word, используя Java, это руководство покажет, как это сделать. Вы также узнаете, как **группировать фигуры в Word**, **добавлять линейную фигуру**, **устанавливать цвет заливки** и **устанавливать цвет линии** — всё в одном, готовом к запуску примере.

Работа с Word программно часто напоминает жонглирование множеством мелких объектов. Этот учебник убирает догадки, шаг за шагом проводя вас от инициализации документа до сохранения конечного файла. К концу вы получите файл `.docx`, содержащий прямоугольник и линию, обе обёрнутые в `GroupShape`.

## Требования

Прежде чем начать, убедитесь, что у вас есть:

* Java 17 (или любой современный JDK) установлен.
* Библиотека Aspose.Words for Java, добавленная в ваш проект (координаты Maven Central: `com.aspose:aspose-words:23.12`).
* Базовое знакомство с синтаксисом Java и объектно‑ориентированным программированием.

Дополнительные инструменты не требуются; код работает на любой платформе, поддерживающей Java.

## Шаг 1: Создание прямоугольной фигуры с помощью DocumentBuilder

Первая задача — создать пустой документ и вставить прямоугольник. Прямоугольник позже станет частью групповой фигуры.

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Initialize a new empty document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Insert a rectangle shape (300 × 200 points) as a container
        // This container will later hold the rectangle and the line.
        GroupShape group = builder.insertGroupShape(300, 200);
```

*Почему этот шаг важен:* `DocumentBuilder` предоставляет высокоуровневый API для вставки объектов непосредственно в поток документа. Создавая `GroupShape` сначала, вы гарантируете, что и прямоугольник, и линия будут использовать одну и ту же систему координат, что делает последующее позиционирование предсказуемым.

## Шаг 2: Группировка фигур в Word с помощью GroupShape

`GroupShape` работает как холст, способный содержать несколько дочерних фигур. Добавление прямоугольника в группу упорядочивает его и позволяет выполнять коллективные трансформации (например, перемещать обе фигуры одновременно).

```java
        // Create a rectangle shape
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);          // Width in points
        rectangle.setHeight(80);          // Height in points
        rectangle.setLeft(10);            // X‑offset inside the group
        rectangle.setTop(10);             // Y‑offset inside the group

        // Add the rectangle to the group
        group.appendChild(rectangle);
```

*Подсказка:* Отрегулируйте `setLeft` и `setTop`, чтобы точно разместить прямоугольник там, где вам нужно внутри группы.

## Шаг 3: Добавление линейной фигуры в группу

Теперь вставим линию, которая будет использовать ту же систему координат, что и прямоугольник. Это демонстрирует, как **добавлять линейную фигуру** в сгруппированную коллекцию.

```java
        // Create a line shape
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);               // Length of the line
        line.setHeight(0);                // Height is zero for a straight line
        line.setLeft(120);                // Position it to the right of the rectangle
        line.setTop(40);                  // Align vertically with the rectangle

        // Add the line to the same group
        group.appendChild(line);
```

*Почему это работает:* Визуальное представление линии определяется её шириной и свойствами `LineFormat`, а не высотой. Установив высоту в `0`, линия остаётся идеально горизонтальной.

## Шаг 4: Установка цвета заливки для прямоугольника

Прямоугольник без заливки невидим на белой странице. Используйте **установку цвета заливки**, чтобы он выделялся.

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*Практическое замечание:* `java.awt.Color` предоставляет широкий набор предопределённых цветов. Вы также можете создавать пользовательские цвета с помощью `new Color(r, g, b)`.

## Шаг 5: Установка цвета линии для линии

Аналогично, линии нужен цвет обводки, чтобы быть видимой. Этот шаг демонстрирует **установку цвета линии**.

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*Подсказка:* `LineFormat` управляет не только цветом, но и стилем штриха, толщиной и концами. Не стесняйтесь исследовать `setWeight`, `setDashStyle` и т.д. для более богатой визуализации.

## Шаг 6: Сохранение документа с группированными фигурами

Наконец, запишите документ на диск. Получившийся файл содержит прямоугольник и линию, обе внутри одной группы.

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**Ожидаемый результат:** При открытии `GroupShapeDemo.docx` в Microsoft Word отображается светло‑серый прямоугольник и синяя горизонтальная линия, обе выделяемые как один сгруппированный объект. Их можно перемещать, изменять размер или вращать вместе, что идеально подходит для программного создания сложных диаграмм.

## Полный, готовый к запуску пример

Ниже представлен полный код программы без пропусков. Скопируйте его в файл `InsertGroupShapeDemo.java`, добавьте зависимость Aspose.Words и запустите.

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Step 2: Insert a GroupShape that will act as a container
        GroupShape group = builder.insertGroupShape(300, 200);

        // Step 3: Create a rectangle, configure its size, position and fill
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);
        rectangle.setHeight(80);
        rectangle.setLeft(10);
        rectangle.setTop(10);
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
        group.appendChild(rectangle);

        // Step 4: Create a line, set its dimensions, position and color
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);
        line.setHeight(0);
        line.setLeft(120);
        line.setTop(40);
        line.getLineFormat().setColor(java.awt.Color.BLUE);
        group.appendChild(line);

        // Step 5: Save the document
        doc.save("GroupShapeDemo.docx");
    }
}
```

Запустите программу командой:

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

Сгенерированный `GroupShapeDemo.docx` будет находиться в текущем каталоге.

## Часто задаваемые вопросы и особые случаи

| Вопрос | Ответ |
|----------|--------|
| **Можно ли добавить более двух фигур?** | Да. Вызывайте `group.appendChild(yourShape)` для каждой дополнительной фигуры. |
| **Как повернуть группу?** | После создания группы используйте `group.setRotationAngle(angleInDegrees)`, чтобы повернуть всю коллекцию. |
| **Есть ли ограничение на размер группы?** | Размер группы задаётся параметрами, передаваемыми в `insertGroupShape(width, height)`. Увеличьте эти значения, если ваши фигуры выходят за текущие границы. |
| **Как изменить границу прямоугольника?** | Используйте `rectangle.getLineFormat().setColor(Color.BLACK)` и `rectangle.getLineFormat().setWeight(1.0)`, чтобы задать цвет и толщину границы. |
| **Какая версия Aspose.Words требуется?** | Код работает с Aspose.Words for Java 23.12 и новее; в более ранних версиях могут быть другие сигнатуры методов. |

## Заключение

Вы научились **создавать прямоугольную фигуру** в документе Word с помощью Java, **группировать фигуры в Word**, **добавлять линейную фигуру**, **устанавливать цвет заливки** и **устанавливать цвет линии**. Этот сквозной пример даёт прочную основу для создания более богатых Word‑документов программно.

Дальше можете изучить:

* **Применение текста к фигурам** (`Shape.setText`).
* **Использование `ShapeType.OVAL` или `ShapeType.PICTURE`** для большего визуального разнообразия.
* **Экспорт документа в PDF** (`doc.save("output.pdf", SaveFormat.PDF)`).

Экспериментируйте с различными цветами, размерами и трансформациями группы, чтобы удовлетворить свои потребности в отчётности или генерации диаграмм. Приятного кодинга!

## Что изучать дальше?

Следующие учебники охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, помогая вам освоить дополнительные возможности API и исследовать альтернативные подходы в собственных проектах.

- [Add rectangle shape and group shapes in Java](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [How to create and insert ellipse and rectangle shapes inside a group shape in a Word document using Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Create word document java – hide shape and set fill color](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}