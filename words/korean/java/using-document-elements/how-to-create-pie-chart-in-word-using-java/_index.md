---
category: general
date: 2026-12-20
description: Java를 사용하여 Word에서 파이 차트를 만드는 방법. Aspose.Words를 활용해 파이 차트를 삽입하고 서식 지정하는
  단계별 가이드를 따라보세요. 슬라이스 폭발(조각 강조)도 포함됩니다.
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
language: ko
lastmod: 2026-12-20
og_description: Java를 사용하여 Word에서 파이 차트를 만드는 방법. 이 튜토리얼에서는 Aspose.Words를 사용해 파이 차트를
  삽입하고 서식을 지정하는 과정을 단계별로 안내하며, 슬라이스를 분리하는 방법도 포함합니다.
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: Create a pie chart in Word with Java – step‑by‑step guide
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
url: /ko/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java를 사용하여 Word에서 원형 차트 만들기

Java를 사용하여 Word에서 원형 차트를 만드는 것은 보고서나 대시보드를 프로그래밍 방식으로 생성할 때 흔히 요구되는 작업입니다. 이 튜토리얼에서는 **Aspose.Words for Java**를 사용해 Word 문서에 원형 차트를 삽입하고, 차트를 서식 지정하며, 폭발 거리(`explosion distance`)를 설정해 슬라이스를 강조하는 방법을 배웁니다.

코드를 실행한 후에는 Microsoft Word 또는 호환 뷰어에서 열 수 있는 완전히 스타일이 적용된 원형 차트가 포함된 `.docx` 파일이 생성됩니다. 코드 실행 후 별도의 수동 편집이 필요하지 않습니다. 이 가이드는 기본적인 Java 지식과 최신 버전의 Aspose.Words(24.10 이상)가 설치되어 있다고 가정합니다.

## 필요 사항

* Java 17 (또는 지원되는 JDK)
* Aspose.Words for Java 24.10+ – `setExplosion` 메서드가 이 릴리스에 추가되었습니다
* IDE 또는 빌드 도구(Maven/Gradle) – Aspose.Words JAR 관리용
* Word 파일을 저장할 출력 디렉터리에 대한 쓰기 권한

## 1단계: Aspose.Words for Java 설정

프로젝트에 Aspose.Words 의존성을 추가합니다. Maven을 사용하는 경우 `pom.xml`에 다음 스니펫을 포함합니다:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

Gradle을 사용하는 경우 다음을 추가합니다:

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

라이브러리가 클래스패스에 포함되면 필요한 클래스를 임포트할 수 있습니다:

```java
import com.aspose.words.*;
```

> **팁:** 런타임에 Aspose.Words JAR가 클래스패스에 있어야 합니다. 그렇지 않으면 `DocumentBuilder`와 `Chart` 클래스를 찾을 수 없습니다.

## 2단계: 빈 Word 문서 만들기

`Document` 객체는 전체 `.docx` 패키지를 나타냅니다. 빈 문서부터 시작하면 추가할 콘텐츠를 완전히 제어할 수 있습니다.

```java
// Create a new blank document
Document document = new Document();
```

`Document` 생성자는 Word 파일의 메모리 내 표현을 생성합니다. 이 시점에서는 파일 I/O가 발생하지 않으므로 작업이 빠르고 안전합니다.

## 3단계: 콘텐츠 추가를 위한 DocumentBuilder 얻기

`DocumentBuilder`는 텍스트, 표, 차트를 삽입하기 위한 주요 API입니다. 문서 내부를 탐색하는 커서처럼 동작합니다.

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

빌더는 자동으로 첫 번째 섹션의 시작에 위치하며, 다음 삽입 명령을 받을 준비가 되어 있습니다.

## 4단계: 특정 크기의 원형 차트 삽입

Aspose.Words는 요청된 `ChartType`에 따라 차트를 생성하는 `insertChart` 메서드를 제공합니다. 이 메서드는 추가 커스터마이징이 가능한 `Chart` 객체를 반환합니다.

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*왜 이 크기인가?* 가로 400 pt(~5.5 in), 세로 300 pt(~4.2 in)의 차트는 표준 A4 또는 Letter 페이지에 추가 스케일링 없이도 편안하게 들어갑니다.

## 5단계: 폭발 거리 설정으로 슬라이스 강조

`Explosion` 속성은 원형 차트의 슬라이스를 중심에서 떨어뜨려 독자의 시선을 해당 구간으로 유도합니다. 이 기능은 Aspose.Words 24.10에 도입되었으니 해당 버전 이상을 사용하고 있는지 확인하세요.

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*작동 방식:* `getSeries()`는 데이터 시리즈 컬렉션을 반환합니다; 원형 차트는 일반적으로 하나의 시리즈만 가집니다. `setExplosion(15)`는 슬라이스를 15 pt 외부로 이동시켜 시각적 강조를 만듭니다.

### 추가 서식 옵션 (선택)

`ChartData`와 `ChartTitle` 객체에 접근해 차트를 더욱 커스터마이징할 수 있습니다:

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

이 호출들은 기본 “Word에서 원형 차트 만들기” 시나리오에 필수는 아니지만, **Word 문서 차트 API**의 유연성을 보여줍니다.

## 6단계: 서식이 적용된 원형 차트가 포함된 문서 저장

마지막으로 문서를 디스크에 씁니다. Java 프로세스가 쓸 수 있는 위치를 선택하세요.

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

`PieChart.docx`를 Microsoft Word에서 열면 첫 번째 슬라이스가 15 pt 만큼 폭발된 원형 차트와 제목, 데이터 레이블(추가한 경우)이 표시됩니다.

## 결과 확인

1. 생성된 파일을 Word에서 엽니다.  
2. 차트가 예상 크기(≈5.5 × 4.2 인치)로 표시되는지 확인합니다.  
3. 첫 번째 슬라이스가 나머지와 명확히 분리되어 있는지(폭발 효과) 확인합니다.  
4. 제목이나 데이터 레이블을 추가했다면 올바르게 표시되는지 검증합니다.

차트가 보이지 않거나 슬라이스가 폭발되지 않았다면 Aspose.Words 24.10+를 사용하고 있는지, `setExplosion` 호출이 차트 생성 후에 실행되었는지 다시 확인하세요.

## 흔히 발생하는 문제와 해결 방법

| Issue | Why it happens | Fix |
|-------|----------------|-----|
| `NoSuchMethodError` for `setExplosion` | 오래된 Aspose.Words 버전을 사용 | 24.10 이상으로 업그레이드 |
| Chart appears blank | 데이터 시리즈가 추가되지 않았거나 비어 있음 | `setExplosion` 호출 전에 최소 하나의 데이터 포인트를 시리즈에 채워 넣기 |
| File not found on save | 출력 디렉터리가 없거나 쓰기 권한이 없음 | `new File("output").mkdirs()` 로 디렉터리 생성하거나 쓰기 가능한 경로 선택 |
| Chart size is too large for the page | 가로/세로가 페이지 여백을 초과 | 크기 축소(예: 350 × 250 pt)하거나 페이지 여백 조정 |

## 완전한 실행 예제



## 다음에 배워야 할 내용

다음 튜토리얼들은 이 가이드에서 시연한 기술을 기반으로 하는 밀접한 주제를 다룹니다. 각 리소스는 단계별 설명과 완전한 코드 예제를 제공하여 추가 API 기능을 마스터하고 프로젝트에 다양한 구현 방식을 적용할 수 있도록 도와줍니다.

- [How to explode pie slice in Java – Aspose.Words chart tutorial](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [How to create pie chart in Word and save docx as PDF](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [How to insert a pie chart into a Word document using Java](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}