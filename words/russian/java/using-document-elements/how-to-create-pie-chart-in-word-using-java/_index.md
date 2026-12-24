---
category: general
date: 2026-12-20
description: Как создать круговую диаграмму в Word с помощью Java. Следуйте этому
  пошаговому руководству, чтобы вставить и отформатировать круговую диаграмму с Aspose.Words,
  включая взрыв срезов.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to create pie chart in word
- Aspose.Words pie chart
- Java insertChart example
- Word document chart API
- chart explosion distance
- format pie chart in Word
language: ru
lastmod: 2026-12-20
og_description: Как создать круговую диаграмму в Word с помощью Java. Этот учебник
  пошагово покажет, как вставить и отформатировать круговую диаграмму с использованием
  Aspose.Words, включая «взрыв» сектора.
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: Создайте круговую диаграмму в Word с помощью Java – пошаговое руководство
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  headline: How to create pie chart in Word using Java
  type: TechArticle
- description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  name: How to create pie chart in Word using Java
  steps:
  - name: Open the generated file in Word.
    text: Open the generated file in Word.
  - name: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
    text: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
  - name: Check that the first slice is visibly separated from the rest (explosion
      effect).
    text: Check that the first slice is visibly separated from the rest (explosion
      effect).
  - name: If you added a title or data labels, verify they display correctly.
    text: If you added a title or data labels, verify they display correctly.
  type: HowTo
tags:
- Aspose.Words
- Java
- Word automation
title: How to create pie chart in Word using Java
url: /ru/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как создать круговую диаграмму в Word с помощью Java

Создание круговой диаграммы в Word с помощью Java является распространённой задачей при программной генерации отчётов или панелей мониторинга. В этом руководстве вы узнаете, как вставить круговую диаграмму в документ Word с помощью **Aspose.Words for Java**, отформатировать её и выделить сектор, задав расстояние взрыва.

В результате вы получите файл `.docx`, содержащий полностью стилизованную круговую диаграмму, готовую к открытию в Microsoft Word или любом совместимом просмотрщике. После выполнения кода ручное редактирование не требуется. Руководство предполагает, что у вас есть базовые знания Java и установлена последняя версия Aspose.Words (24.10 или новее).

## Что понадобится

* Java 17 (или любой поддерживаемый JDK)
* Aspose.Words for Java 24.10+ – метод `setExplosion` был добавлен в этом выпуске
* IDE или система сборки (Maven/Gradle) для управления JAR‑файлом Aspose.Words
* Права записи в каталог вывода, где будет сохраняться файл Word

## Шаг 1: Настройка Aspose.Words для Java

Добавьте зависимость Aspose.Words в ваш проект. Если вы используете Maven, включите следующий фрагмент в `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

Для Gradle добавьте:

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

После того как библиотека окажется в classpath, вы можете импортировать необходимые классы:

```java
import com.aspose.words.*;
```

> **Pro tip:** Оставляйте JAR‑файл Aspose.Words в classpath во время выполнения; иначе классы `DocumentBuilder` и `Chart` не будут найдены.

## Шаг 2: Создание пустого документа Word

Объект `Document` представляет весь пакет `.docx`. Начало с пустого документа даёт вам полный контроль над добавляемым содержимым.

```java
// Create a new blank document
Document document = new Document();
```

Конструктор `Document` создаёт представление Word‑файла в памяти. На этом этапе не происходит ввода‑вывода файлов, поэтому операция быстра и безопасна.

## Шаг 3: Получение DocumentBuilder для добавления содержимого

`DocumentBuilder` — основной API для вставки текста, таблиц и диаграмм. Он работает как курсор, перемещающийся по документу.

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

Builder автоматически позиционируется в начале первой секции, готовый к следующей команде вставки.

## Шаг 4: Вставка круговой диаграммы с заданным размером

Aspose.Words предоставляет метод `insertChart`, который создаёт диаграмму требуемого `ChartType`. Метод возвращает объект `Chart`, который можно дальше настраивать.

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*Почему такой размер?* Ширина 400 pt (~5.5 in) и высота 300 pt (~4.2 in) дают диаграмму, которая удобно помещается на стандартной странице A4 или Letter без дополнительного масштабирования.

## Шаг 5: Выделение сектора путем задания расстояния взрыва

Свойство `Explosion` отодвигает сектор от центра круговой диаграммы, привлекая внимание читателя к этому сегменту. Эта возможность была введена в Aspose.Words 24.10, поэтому убедитесь, что используете эту версию или новее.

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*Как это работает:* `getSeries()` возвращает коллекцию серий данных; у круговой диаграммы обычно одна серия. `setExplosion(15)` смещает сектор на 15 pt наружу, создавая визуальное выделение.

### Дополнительные параметры форматирования (необязательно)

Вы можете дополнительно настроить диаграмму, получив доступ к её объектам `ChartData` и `ChartTitle`:

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

Эти вызовы не обязательны для базового сценария «как создать круговую диаграмму в Word», но демонстрируют гибкость **Word document chart API**.

## Шаг 6: Сохранение документа с отформатированной круговой диаграммой

Наконец, запишите документ на диск. Выберите место, в которое ваш процесс Java может записывать файлы.

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

Когда вы откроете `PieChart.docx` в Microsoft Word, вы увидите круговую диаграмму с первым сектором, взорванным на 15 pt, заголовком и подписью данных, если вы их добавили.

## Проверка результата

1. Откройте сгенерированный файл в Word.  
2. Убедитесь, что диаграмма отображается с ожидаемым размером (≈5.5 × 4.2 дюйма).  
3. Проверьте, что первый сектор явно отделён от остальных (эффект взрыва).  
4. Если вы добавили заголовок или подписи данных, убедитесь, что они отображаются корректно.  

Если диаграмма отсутствует или сектор не взорван, дважды проверьте, что вы используете Aspose.Words 24.10+ и что вызов `setExplosion` выполняется после создания диаграммы.

## Распространённые ошибки и как их избежать

| Проблема | Почему происходит | Как исправить |
|----------|-------------------|---------------|
| `NoSuchMethodError` для `setExplosion` | Используется более старая версия Aspose.Words | Обновите до версии 24.10 или новее |
| Диаграмма отображается пустой | Не добавлена серия данных или серия пуста | Заполните серию хотя бы одной точкой данных перед вызовом `setExplosion` |
| Файл не найден при сохранении | Каталог вывода не существует или нет прав записи | Создайте каталог (`new File("output").mkdirs()`) или выберите путь с правом записи |
| Размер диаграммы слишком велик для страницы | Ширина/высота превышают поля страницы | Уменьшите размеры (например, 350 × 250 pt) или скорректируйте поля страницы |

## Полный, исполняемый пример



## Что вам следует изучить дальше?

Следующие руководства охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полные рабочие примеры кода с пошаговыми объяснениями, помогая вам освоить дополнительные возможности API и исследовать альтернативные подходы в собственных проектах.

- [Как взорвать сектор круговой диаграммы в Java – руководство по Aspose.Words chart](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [Как создать круговую диаграмму в Word и сохранить docx как PDF](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [Как вставить круговую диаграмму в документ Word с помощью Java](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}