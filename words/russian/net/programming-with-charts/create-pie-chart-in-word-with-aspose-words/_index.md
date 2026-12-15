---
category: general
date: 2026-11-28
description: Узнайте, как создать круговую диаграмму в Word с помощью Aspose.Words,
  добавить выноски к диаграмме и полностью настроить диаграмму в документе Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: ru
lastmod: 2026-11-28
og_description: Быстро создавайте круговую диаграмму в Word с помощью Aspose.Words.
  Это руководство покажет, как добавить линии‑подсказки к диаграмме и настроить результат
  в документе Word.
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: Создайте круговую диаграмму в Word с помощью Aspose.Words
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  headline: Create pie chart in Word with Aspose.Words
  type: TechArticle
- description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  name: Create pie chart in Word with Aspose.Words
  steps:
  - name: – Create a new blank document
    text: First, instantiate a `Document` object and a `DocumentBuilder`. The builder
      gives you a fluent API for inserting content.
  - name: – Insert the pie chart into the Word document
    text: Aspose.Words provides `InsertChart` which creates a chart of the requested
      type and size. Here we ask for a **Pie** chart that is 400 × 300 points.
  - name: – Access the chart’s data series
    text: A pie chart contains a single data series by default. You retrieve it through
      the `Series` collection, which allows you to modify slice behavior and label
      options.
  - name: – Customize the series – explode slices and add leader lines
    text: 'Now we apply three common customizations:'
  - name: – Save the document containing the chart
    text: Finally, write the document to disk. The file can be opened in Microsoft
      Word, Google Docs, or any compatible viewer.
  - name: Add data to the pie series
    text: 'By default the chart contains placeholder data. Replace it with real values:'
  - name: Change chart size dynamically
    text: 'If the document layout requires a different size, adjust the dimensions
      when you call `InsertChart`:'
  - name: Use a doughnut chart instead of a pie
    text: 'Switch the chart type and keep the same series customizations:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Chart
- Word automation
title: Создание круговой диаграммы в Word с помощью Aspose.Words
url: /ru/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Создать круговую диаграмму в Word с Aspose.Words

Если вам нужно **create pie chart in Word**, это руководство показывает точные шаги для генерации профессионально выглядящей диаграммы непосредственно из C#. Вы также узнаете, как **add leader lines to chart**, что улучшает читаемость подписей, и увидите, как встроить диаграмму в документ Word.

Создание диаграммы в файле Word часто кажется многошаговым процессом, но Aspose.Words абстрагирует сложность. К концу этого урока вы сможете **create chart in Word document** программно, настроить её внешний вид и сохранить результат как файл .docx, готовый к распространению.

## Предварительные требования

* .NET 6.0 (или новее) установлен – Aspose.Words поддерживает .NET Standard 2.0 и выше.  
* Лицензированная копия **Aspose.Words for .NET** (бесплатная пробная версия подходит для экспериментов).  
* IDE, например Visual Studio 2022 или Visual Studio Code.

Дополнительные пакеты NuGet не требуются, кроме `Aspose.Words`.

## Как создать круговую диаграмму в Word

Основной рабочий процесс состоит из четырёх логических шагов: создать документ, вставить круговую диаграмму, отформатировать серию и сохранить файл. Каждый шаг объясняется ниже.

### Шаг 1 – Создать новый пустой документ

Сначала создайте объект `Document` и `DocumentBuilder`. Builder предоставляет удобный API для вставки содержимого.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Почему это важно*: `Document` представляет контейнер, который будет держать диаграмму, а `DocumentBuilder` отслеживает точку вставки. Начало с чистого документа гарантирует, что диаграмма появится на первой странице.

### Шаг 2 – Вставить круговую диаграмму в документ Word

Aspose.Words предоставляет `InsertChart`, который создаёт диаграмму требуемого типа и размера. Здесь мы запрашиваем **Pie** диаграмму размером 400 × 300 пунктов.

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Почему это важно*: `InsertChart` автоматически добавляет новый абзац, помещает диаграмму в него и возвращает объект `Chart`, который можно дальше настраивать. Диаграмма теперь является частью слоя рисунков документа Word.

### Шаг 3 – Доступ к серии данных диаграммы

Круговая диаграмма по умолчанию содержит одну серию данных. Вы получаете её через коллекцию `Series`, что позволяет изменять поведение секторов и параметры подписей.

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Почему это важно*: Объект `ChartSeries` раскрывает свойства, контролирующие визуальные аспекты, такие как взрыв секторов, размер отверстия кольца и линии‑указатели. Настройка этих свойств подгоняет диаграмму под ваш стиль отчётов.

### Шаг 4 – Настроить серию – взорвать сегменты и добавить линии‑указатели

Теперь применим три распространённых настройки:

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Почему это важно*:  

* **Exploding slices** привлекает внимание к каждому сегменту, что полезно в презентациях.  
* **DoughnutHoleSize** имеет значение только для кольцевых диаграмм, но свойство оставлено для полноты.  
* **ShowLeaderLines** (шаг **add leader lines to chart**) делает линии подписей видимыми, предотвращая их наложение, когда подписи длинные.

### Шаг 5 – Сохранить документ, содержащий диаграмму

Наконец, запишите документ на диск. Файл можно открыть в Microsoft Word, Google Docs или любом совместимом просмотрщике.

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

Когда вы откроете `PieChart.docx`, вы увидите круговую диаграмму с взорванными сегментами и чёткими линиями‑указателями, соединяющими каждую подпись с её сегментом.

## Создание диаграммы в документе Word – альтернативные сценарии

Ниже представлены несколько вариантов, с которыми вы можете столкнуться при **create chart in Word document** для разных бизнес‑задач.

### Добавить данные в серию круговой диаграммы

По умолчанию диаграмма содержит данные‑заполнители. Замените их реальными значениями:

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### Динамически изменить размер диаграммы

Если макет документа требует другого размера, скорректируйте размеры при вызове `InsertChart`:

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### Использовать кольцевую диаграмму вместо круговой

Переключите тип диаграммы и сохраните те же настройки серии:

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

Несмотря на то, что основной фокус этого руководства — **create pie chart in Word**, тот же шаблон работает для других типов диаграмм, поддерживаемых Aspose.Words.

## Ожидаемый результат

Запуск полной программы создаёт файл `PieChart.docx`. При открытии файла отображается:

* Одна страница с центрированной круговой диаграммой.  
* Каждый сегмент взорван наружу на 15 %.  
* Линии‑указатели, проведённые от каждой подписи к её сегменту.  
* Нет отверстия кольца (поскольку тип диаграммы — Pie).

Визуальный результат соответствует типичным стандартам бизнес‑отчётов и может быть скопирован, изменён в размере или стилизован дальше в Word.

## Полный исходный код

Ниже приведён полностью готовый к запуску пример, включающий каждый шаг, описанный выше.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

class Program
{
    static void Main()
    {
        // 1️⃣ Create a new blank document and a DocumentBuilder
        Document document = new Document();
        DocumentBuilder builder = new DocumentBuilder(document);

        // 2️⃣ Insert a Pie chart with the desired size
        Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);

        // 3️⃣ Access the first series of the chart (the data series)
        ChartSeries pieSeries = pieChart.Series[0];

        // 4️⃣ Apply formatting to the series
        pieSeries.PieSliceExplosion = 15;   // explode each slice by 15 %
        pieSeries.DoughnutHoleSize = 30;    // ignored for Pie, kept for completeness
        pieSeries.ShowLeaderLines = true;   // **add leader lines to chart**

        // Optional: replace placeholder data with real values
        pieSeries.DataLabelCollection.ShowCategoryName = true;
        pieSeries.DataLabelCollection.ShowValue = true;
        pieSeries.Clear();
        pieSeries.Add(40, "Apples");
        pieSeries.Add(30, "Bananas");
        pieSeries.Add(30, "Cherries");

        // 5️⃣ Save the document containing the chart
        document.Save("PieChart.docx");
    }
}
```

> **Tip:** Если вы столкнётесь с исключением лицензирования, убедитесь, что применили вашу лицензию Aspose.Words перед созданием объекта `Document`:

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## Заключение

Теперь вы знаете, как **create pie chart in Word** программно с помощью Aspose.Words, как **add leader lines to chart**, и как встроить результат в документ Word. Такой же подход позволяет **create chart in Word document** для других типов диаграмм, менять данные и точно настраивать визуальные свойства.

Отсюда вы можете изучить:

* Adding titles and

## Что изучать дальше?

Следующие руководства охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полные работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Как создать круговую диаграмму в документе Word с Aspose.Words](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [Создать документ Word с круговой диаграммой с Aspose.Words](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [Как добавить круговую диаграмму в документ Word с помощью Java](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}