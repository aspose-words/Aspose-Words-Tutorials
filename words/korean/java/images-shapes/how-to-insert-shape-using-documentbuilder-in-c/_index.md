---
category: general
date: 2026-11-28
description: C#에서 DocumentBuilder를 사용하여 도형을 삽입하고 DOCX 파일에 그룹화된 도형을 만듭니다. 전체 코드가 포함된
  단계별 Aspose.Words 가이드를 따라하세요.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: ko
lastmod: 2026-11-28
og_description: C#의 DocumentBuilder를 사용하여 DOCX 파일에 그룹화된 사각형 모양을 삽입합니다. 전체 코드를 배우고,
  각 단계가 중요한 이유와 확장 방법을 알아보세요.
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: C#에서 DocumentBuilder를 사용해 도형 삽입하기 – 완전 가이드
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  headline: How to insert shape using DocumentBuilder in C#
  type: TechArticle
- description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  name: How to insert shape using DocumentBuilder in C#
  steps:
  - name: Expected output
    text: 'Running the program creates `GroupShape.docx`. Opening the file shows:'
  - name: Adding more shapes
    text: 'You can append additional shapes (e.g., `ShapeType.Ellipse`) to the same
      `GroupShape`:'
  - name: Changing group positioning
    text: 'After adding all child shapes, you might want to move the entire group:'
  - name: Using other shape types
    text: Aspose.Words supports many `ShapeType` values, such as `ShapeType.Line`,
      `ShapeType.Arrow`, `ShapeType.Picture`. Replace `ShapeType.Rectangle` with any
      other enum member to get different visuals.
  type: HowTo
tags:
- Aspose.Words
- C#
- DocumentBuilder
- Shapes
title: C#에서 DocumentBuilder를 사용하여 도형 삽입하는 방법
url: /ko/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# DocumentBuilder를 사용하여 C#에서 도형 삽입하는 방법

.docx 파일에 **DocumentBuilder를 사용하여 도형을 삽입**해야 하는 경우, 이 튜토리얼에서는 Aspose.Words for .NET을 사용해 정확히 수행하는 방법을 보여줍니다. 계약서, 보고서 또는 사용자 정의 다이어그램을 생성하든, 그룹 도형을 만들고, 사각형을 추가하고, 결과를 저장하는 방법을 몇 줄의 C# 코드로 배울 수 있습니다.

**DocumentBuilder**, **GroupShape**, 그리고 개별 **Rectangle shape** 객체 간의 관계를 이해하면 도형 작업이 간단해집니다. 이 가이드를 끝까지 따라 하면 재사용 가능한 코드 스니펫을 확보하고, 각 호출이 필요한 이유를 알게 되며, 다른 도형 유형에도 이 패턴을 적용할 준비가 됩니다.

## 사전 요구 사항

시작하기 전에 다음이 설치되어 있는지 확인하세요:

* .NET 6.0 (또는 그 이후 버전) 설치
* 유효한 Aspose.Words for .NET 라이선스 또는 임시 평가 라이선스
* C# 및 Visual Studio(또는 선호하는 IDE)에 대한 기본 지식

`Aspose.Words` 외에 추가 NuGet 패키지는 필요하지 않습니다.

## 튜토리얼에서 다루는 내용

* 빈 `Document`와 `DocumentBuilder` 생성
* 컨테이너 역할을 하는 **group shape** 삽입
* 컨테이너에 **rectangle shape** 추가
* 문서를 디스크에 저장
* 다른 도형 유형에 패턴 적용 확장

전체 실행 가능한 프로그램과 각 단계의 목적에 대한 간단한 설명을 확인할 수 있습니다.

## 단계 1: 프로젝트 설정 및 네임스페이스 가져오기

새 콘솔 프로젝트를 만들고 Aspose.Words 참조를 추가합니다:

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

`Program.cs`에서 필요한 네임스페이스를 가져옵니다:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

이 네임스페이스들을 통해 **C# 도형 삽입**에 필요한 `Document`, `DocumentBuilder`, 그리고 도형 관련 클래스를 사용할 수 있습니다.

## 단계 2: 문서와 DocumentBuilder 초기화

**DocumentBuilder를 사용하여 도형을 삽입**하려면 먼저 빈 `Document`를 만들고 여기에 `DocumentBuilder`를 연결합니다. 빌더는 도형을 포함한 콘텐츠를 추가하기 위한 유창한 메서드를 제공합니다.

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*왜 중요한가*: `Document`는 메모리 상의 전체 Word 파일을 나타냅니다. `DocumentBuilder`는 해당 문서를 채우는 주요 API이며, 빌더 없이는 `InsertShape`이나 `InsertGroupShape`를 호출할 수 없습니다.

## 단계 3: 컨테이너 역할을 하는 그룹 도형 삽입

**group shape**는 여러 그리기 객체를 하나로 묶어 함께 이동·크기 조정되게 합니다. 복합 다이어그램을 만들거나 여러 도형을 단일 단위로 다루고 싶을 때 유용합니다.

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape`는 현재 커서 위치에 `GroupShape` 객체를 반환합니다. 이후 크기, 위치, 회전을 조정할 수 있습니다.

## 단계 4: 사각형 도형 삽입 및 그룹에 추가

이제 가장 일반적인 도형 중 하나인 **rectangle shape**를 추가합니다. `ShapeType.RECTANGLE`을 `ShapeType.ELLIPSE`, `ShapeType.POLYLINE` 등 다른 `ShapeType`으로 교체하면 다양한 그래픽을 만들 수 있습니다.

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*`AppendChild`를 사용하는 이유*: 사각형은 문서의 메인 스토리에서 생성되지만, 이를 그룹에 포함시키려면 `AppendChild`를 사용해 사각형을 그룹의 내부 컬렉션으로 이동시켜 그룹 변환을 상속받게 합니다.

사각형 내부에 채우기 색, 선 스타일 또는 텍스트를 설정할 수도 있습니다:

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

이러한 선택적 설정은 도형 외관을 맞춤화하는 방법을 보여줍니다.

## 단계 5: 문서 저장

마지막으로 문서를 디스크에 저장합니다. `Save` 메서드는 모든 그룹 도형을 포함한 DOCX 파일을 자동으로 작성합니다.

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

Microsoft Word에서 생성된 파일을 열면 “Demo”라는 레이블이 붙은 연한 파란색 사각형이 포함된 단일 그룹 객체가 표시됩니다.

## 전체 실행 가능한 예제

아래는 복사·붙여넣기 후 바로 실행할 수 있는 완전한 프로그램입니다. 앞서 설명한 모든 단계와 몇 가지 유용한 주석이 포함되어 있습니다.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ShapeDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Create a new blank document and a DocumentBuilder
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // 2️⃣ Insert a group shape that will serve as a container
            GroupShape groupShape = builder.InsertGroupShape();

            // 3️⃣ Insert a rectangle shape (100 pt wide, 50 pt tall)
            Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            // Optional styling
            rectangle.FillColor = System.Drawing.Color.LightBlue;
            rectangle.Line.Color = System.Drawing.Color.DarkBlue;
            rectangle.TextPath.Text = "Demo";
            rectangle.TextPath.FontFamily = "Arial";

            // 4️⃣ Add the rectangle to the group so it moves with the container
            groupShape.AppendChild(rectangle);

            // 5️⃣ Save the document to the output folder
            string outputPath = "GroupShape.docx";
            doc.Save(outputPath);
            Console.WriteLine($"Document saved as {outputPath}");
        }
    }
}
```

### 예상 출력

프로그램을 실행하면 `GroupShape.docx`가 생성됩니다. 파일을 열면 다음과 같은 내용이 표시됩니다:

* 하나의 **group shape** 안에 하나의 **rectangle shape**가 포함됨
* 사각형 크기: 100 pt × 50 pt, 연한 파란색 채우기, 진한 파란색 테두리, 텍스트 “Demo” 표시
* 그룹 전체를 선택해 크기 조정이나 회전을 하면 사각형도 동일하게 변함

## 패턴 확장하기

### 더 많은 도형 추가

같은 `GroupShape`에 추가 도형(예: `ShapeType.Ellipse`)을 이어 붙일 수 있습니다:

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### 그룹 위치 변경

모든 자식 도형을 추가한 뒤 전체 그룹을 이동하고 싶을 수 있습니다:

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### 다른 도형 유형 사용

Aspose.Words는 `ShapeType.Line`, `ShapeType.Arrow`, `ShapeType.Picture` 등 다양한 `ShapeType` 값을 지원합니다. `ShapeType.Rectangle`을 다른 열거형 멤버로 교체하면 다른 시각 효과를 얻을 수 있습니다.

## 일반적인 함정 및 전문가 팁

| 문제 | 발생 원인 | 해결 방법 |
|------|-----------|-----------|
| 도형이 잘못된 페이지에 표시됨 | 그룹을 삽입하기 전에 빌더 커서가 이동됨 | `InsertGroupShape` 전에 `builder.MoveToDocumentEnd()`를 호출하거나 `builder.CurrentParagraph`를 설정하세요. |
| 그룹에 도형이 포함되지 않음 | 그룹 삽입 후 `InsertShape`를 호출했지만 `AppendChild`를 빼먹음 | 도형을 그룹에 연결하려면 항상 `groupShape.AppendChild(shape)`를 사용하세요. |
| 저장된 파일이 손상됨 | 라이선스가 없으면 평가 워터마크가 파일을 잘라내어 손상시킴 | 유효한 라이선스를 적용하세요 (`License license = new License(); license.SetLicense("Aspose.Words.lic");`). |

## 결론

이제 **DocumentBuilder를 사용하여 도형을 삽입**하고 Word 문서에 그룹 그래픽을 만드는 방법을 알게 되었습니다. 완전한 솔루션은 `GroupShape`를 생성하고, `Rectangle shape`를 추가·외관을 맞춤화한 뒤 파일을 저장합니다. 여기서부터는 다른 도형 유형, 다중 그룹, 동적 위치 지정 등을 실험해 문서 생성 요구에 맞게 확장할 수 있습니다.

---

*다음 단계*: **group shape** 변환(회전, 스케일링) 탐색, 그룹 안에 **pictures** 삽입, 여러 도형을 결합해 흐름도 스타일 다이어그램 생성 등을 시도해 보세요. 모두 여기서 시연한 **Aspose.Words DocumentBuilder** 기본 원리를 기반으로 합니다.

## 다음에 배워야 할 내용은?

다음 튜토리얼은 이 가이드에서 시연한 기술을 기반으로 하는 밀접한 주제를 다룹니다. 각 자료에는 완전한 코드 예제와 단계별 설명이 포함되어 있어 추가 API 기능을 마스터하고 프로젝트에 적용할 수 있는 다양한 구현 방법을 탐색할 수 있습니다.

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [Insert Content Using DocumentBuilder in Aspose.Words for .NET](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}