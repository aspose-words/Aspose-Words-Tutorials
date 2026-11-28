---
category: general
date: 2026-11-28
description: Aspose.Words를 사용하여 Word에서 파이 차트를 만드는 방법, 차트에 리더 라인을 추가하는 방법, 그리고 Word
  문서에서 차트를 완전히 사용자 정의하는 방법을 배워보세요.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: ko
lastmod: 2026-11-28
og_description: Aspose.Words를 사용하여 Word에서 파이 차트를 빠르게 만들 수 있습니다. 이 가이드는 차트에 리더 라인을
  추가하고 Word 문서에서 결과를 맞춤 설정하는 방법을 보여줍니다.
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: Aspose.Words를 사용하여 Word에서 파이 차트 만들기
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
title: Aspose.Words를 사용하여 Word에서 원형 차트 만들기
url: /ko/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Words를 사용하여 Word에서 원형 차트 만들기

Word에서 **원형 차트를 만들** 필요가 있다면, 이 가이드는 C#에서 직접 전문적인 차트를 생성하는 정확한 단계들을 보여줍니다. 또한 **차트에 리더 라인을 추가**하는 방법을 배워 레이블 가독성을 향상시키고, 차트를 Word 문서에 삽입하는 방법을 확인할 수 있습니다.

Word 파일에 차트를 생성하는 것은 종종 여러 단계가 필요한 과정처럼 느껴지지만, Aspose.Words가 복잡성을 추상화합니다. 이 튜토리얼을 마치면 프로그래밍 방식으로 **Word 문서에 차트를 만들** 수 있고, 외관을 사용자 정의하며, 배포 준비가 된 .docx 파일로 저장할 수 있게 됩니다.

## 사전 요구 사항

Before you start, make sure you have:

* .NET 6.0(이상) 설치 – Aspose.Words는 .NET Standard 2.0 이상을 지원합니다.
* **Aspose.Words for .NET** 라이선스 사본(무료 체험판으로 실험 가능).
* Visual Studio 2022 또는 Visual Studio Code와 같은 IDE.

`Aspose.Words` 외에 추가 NuGet 패키지는 필요하지 않습니다.

## Word에서 원형 차트를 만드는 방법

The core workflow consists of four logical steps: create a document, insert a pie chart, format the series, and save the file. Each step is explained below.

### 단계 1 – 새 빈 문서 만들기

First, instantiate a `Document` object and a `DocumentBuilder`. The builder gives you a fluent API for inserting content.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Why this matters*: `Document`는 차트를 담을 컨테이너를 나타내고, `DocumentBuilder`는 삽입 위치를 추적합니다. 깨끗한 문서로 시작하면 차트가 첫 페이지에 나타나게 됩니다.

### 단계 2 – Word 문서에 원형 차트 삽입

Aspose.Words는 요청된 유형과 크기의 차트를 생성하는 `InsertChart`를 제공합니다. 여기서는 400 × 300 포인트 크기의 **Pie** 차트를 요청합니다.

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Why this matters*: `InsertChart`는 자동으로 새 단락을 추가하고 차트를 그 안에 배치하며, 추가 사용자 정의가 가능한 `Chart` 객체를 반환합니다. 이제 차트가 Word 문서의 그리기 레이어에 포함됩니다.

### 단계 3 – 차트 데이터 시리즈에 접근하기

원형 차트는 기본적으로 단일 데이터 시리즈를 포함합니다. `Series` 컬렉션을 통해 이를 가져오며, 이를 통해 슬라이스 동작 및 레이블 옵션을 수정할 수 있습니다.

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Why this matters*: `ChartSeries` 객체는 슬라이스 폭발, 도넛 구멍 크기, 리더 라인 등 시각적 요소를 제어하는 속성을 제공합니다. 이러한 속성을 조정하면 차트를 보고서 스타일에 맞게 맞출 수 있습니다.

### 단계 4 – 시리즈 사용자 정의 – 슬라이스 폭발 및 리더 라인 추가

Now we apply three common customizations:

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Why this matters*:  

* **Exploding slices**는 각 세그먼트에 주의를 끌어 주며, 프레젠테이션에 유용합니다.  
* **DoughnutHoleSize**는 도넛 차트에만 적용되지만, 완전성을 위해 유지됩니다.  
* **ShowLeaderLines** (**차트에 리더 라인 추가** 단계) 는 레이블 라인을 보이게 하여 슬라이스 레이블이 길 때 겹침을 방지합니다.

### 단계 5 – 차트를 포함한 문서 저장

마지막으로, 문서를 디스크에 씁니다. 파일은 Microsoft Word, Google Docs 또는 호환 가능한 뷰어에서 열 수 있습니다.

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

`PieChart.docx`를 열면 폭발된 슬라이스와 각 레이블을 슬라이스에 연결하는 명확한 리더 라인이 있는 원형 차트를 볼 수 있습니다.

## Word 문서에 차트 만들기 – 대체 시나리오

다음은 다양한 비즈니스 요구에 맞게 **Word 문서에 차트를 만들** 때 마주할 수 있는 몇 가지 변형입니다.

### 파이 시리즈에 데이터 추가

기본적으로 차트에는 자리 표시자 데이터가 포함됩니다. 실제 값으로 교체하세요:

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### 차트 크기 동적 변경

문서 레이아웃에 다른 크기가 필요하면 `InsertChart` 호출 시 차원 값을 조정합니다:

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### 파이 대신 도넛 차트 사용

차트 유형을 전환하고 동일한 시리즈 사용자 정의를 유지합니다:

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

이 튜토리얼의 주요 초점은 **Word에서 원형 차트를 만들** 이지만, 동일한 패턴이 Aspose.Words가 지원하는 다른 차트 유형에도 적용됩니다.

## 예상 출력

전체 프로그램을 실행하면 `PieChart.docx` 파일이 생성됩니다. 파일을 열면 다음과 같습니다:

* 가운데 정렬된 원형 차트가 포함된 단일 페이지.
* 각 슬라이스가 15 %씩 바깥쪽으로 폭발됨.
* 각 데이터 레이블에서 해당 슬라이스로 연결된 리더 라인.
* 도넛 구멍 없음(차트 유형이 Pie이기 때문).

시각적 결과는 일반적인 비즈니스 보고서 표준에 부합하며, Word 내에서 복사, 크기 조정 또는 추가 스타일링이 가능합니다.

## 전체 소스 코드

아래는 위에서 설명한 모든 단계를 포함한 완전한 실행 예제입니다.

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

> **Tip:** 라이선스 예외가 발생하면 `Document` 객체를 만들기 전에 Aspose.Words 라이선스를 적용했는지 확인하세요:

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## 결론

이제 Aspose.Words를 사용해 프로그래밍 방식으로 **Word에서 원형 차트를 만들**, **차트에 리더 라인을 추가**, 그리고 결과를 Word 문서에 삽입하는 방법을 알게 되었습니다. 동일한 접근 방식으로 다른 차트 유형에 대해 **Word 문서에 차트를 만들**, 데이터를 조정하고 시각적 속성을 미세 조정할 수 있습니다.

다음 단계로 탐색할 수 있습니다:

* 제목 추가 및

## 다음에 배워야 할 내용은?

다음 튜토리얼은 이 가이드에서 시연한 기술을 기반으로 하는 밀접하게 관련된 주제를 다룹니다. 각 자료에는 단계별 설명과 함께 완전한 작동 코드 예제가 포함되어 있어 추가 API 기능을 마스터하고 자체 프로젝트에서 대체 구현 방법을 탐색하는 데 도움이 됩니다.

- [Aspose.Words를 사용하여 Word 문서에 원형 차트 만드는 방법](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [Aspose.Words로 원형 차트 Word 문서 만들기](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [Java를 사용하여 Word 문서에 원형 차트 추가하는 방법](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}