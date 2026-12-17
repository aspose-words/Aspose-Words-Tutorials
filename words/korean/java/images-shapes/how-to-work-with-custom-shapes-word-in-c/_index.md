---
category: general
date: 2026-12-01
description: C#에서 사용자 정의 도형을 사용하여 사각형 도형을 삽입하고, 여러 도형을 그룹화하며, Word 문서에서 도형을 숨기는 방법을
  배워보세요.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: ko
lastmod: 2026-12-01
og_description: C#의 Custom shapes word는 몇 줄의 코드만으로 사각형 모양을 삽입하고, 여러 모양을 그룹화하며, 워드
  모양을 숨길 수 있게 해줍니다.
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: C#에서 Word의 사용자 정의 도형 – 삽입, 그룹화 및 숨기기
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  headline: How to work with custom shapes word in C#
  type: TechArticle
- description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  name: How to work with custom shapes word in C#
  steps:
  - name: Adding more than two shapes
    text: You can append any number of shapes to a `GroupShape`. Just call `groupShape.AppendChild`
      for each new shape. Keep in mind that each child must be created with the same
      `DocumentBuilder` instance; otherwise, you’ll receive an `ArgumentException`.
  - name: Changing visibility after saving
    text: If you need to reveal a hidden shape later, load the document, locate the
      group, and set `Hidden = false`.
  - name: Positioning shapes relative to text
    text: By default, inserted shapes are anchored to the paragraph where the builder
      is positioned. To anchor them to a specific page or margin, adjust the `RelativeHorizontalPosition`
      and `RelativeVerticalPosition` properties.
  - name: Compatibility with older Word versions
    text: Aspose.Words writes the modern Open XML format, which Word 2007 and later
      can read. If you need to support Word 2003, save the document as `.doc` instead
      of `.docx`. The shape APIs remain the same.
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: C#에서 Word의 사용자 정의 도형을 사용하는 방법
url: /ko/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C#에서 custom shapes word 사용 방법

.docx 파일에서 custom shapes word를 사용해야 할 경우, 이 가이드는 전체 과정을 보여줍니다. 사각형 도형 삽입, 여러 도형을 그룹화, 그리고 Aspose.Words for .NET을 사용한 Word 도형 숨기기를 배울 수 있습니다.

Word 문서에서 도형을 만들고 관리하는 작업은 종종 별도의 UI 작업처럼 느껴지지만, 프로그래밍 방식으로 제어하면 반복 가능하고 자동화된 결과를 얻을 수 있습니다. 이 튜토리얼은 프로젝트 설정부터 완전 실행 가능한 예제까지 필요한 모든 내용을 다룹니다.

## Prerequisites

시작하기 전에 다음이 설치되어 있는지 확인하세요:

* .NET 6.0 SDK 이상  
* Visual Studio 2022 (또는 .NET을 지원하는 IDE)  
* Aspose.Words for .NET 라이선스 (무료 체험판으로 테스트 가능)  

또한 `Aspose.Words` NuGet 패키지에 대한 참조가 필요합니다:

```bash
dotnet add package Aspose.Words
```

## Create custom shapes in Word with C#

첫 번째 단계는 새 `Document` 객체와 `DocumentBuilder`를 만드는 것입니다. 빌더는 문서 어디에든 도형을 배치할 수 있는 메서드를 제공합니다.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // Step 1: Create a new document and a DocumentBuilder to edit it.
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`Document` 클래스는 전체 .docx 파일을 나타내고, `DocumentBuilder`는 커서처럼 동작하여 단락, 표 및 도형을 추가할 수 있게 해 줍니다.

## Insert a rectangle shape

**insert rectangle shape**를 보여주기 위해 `InsertShape`에 `ShapeType.Rectangle`을 전달합니다. 이 메서드는 도형 유형과 가로·세로 크기(포인트 단위, 1 pt = 1/72 인치)를 받습니다.

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

이제 사각형이 현재 페이지에 존재합니다. 필요에 따라 `Left`와 `Top` 속성을 조정해 나중에 이동시킬 수 있습니다.

## Insert an ellipse shape (optional)

사각형과 자주 짝을 이루는 도형이 타원입니다. 타원 추가도 동일한 패턴을 따릅니다.

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

두 도형은 각각 독립적인 객체이며 개별적으로 조작할 수 있습니다.

## Group multiple shapes

여러 도형을 하나의 단위로 다루고 싶을 때는 `GroupShape`를 만들어 **how to group shapes**를 수행합니다. 그룹은 컨테이너 역할을 하며, 그룹에 적용된 모든 변환은 자식 도형 전체에 영향을 미칩니다.

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

이 시점에서 사각형과 타원은 **group multiple shapes**로 함께 묶였습니다. 그룹 전체를 회전, 크기 조정 또는 이동할 수 있습니다.

## Hide a Word shape

때때로 도형이 문서 구조에 존재하지만 독자에게는 보이지 않게 해야 할 때가 있습니다. `Hidden` 속성을 사용하면 **hide word shape**를 구현할 수 있습니다.

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

`Hidden`이 `true`이면 도형은 렌더링된 문서에 나타나지 않지만 XML에는 그대로 남아 있습니다. 이는 메타데이터나 나중에 프로그래밍으로 표시할 자리표시자를 저장하는 데 유용합니다.

## Save the document containing the grouped shapes

마지막으로 문서를 디스크에 저장합니다. 파일에는 숨겨진 그룹이 포함되며, Microsoft Word에서 “숨은 텍스트 표시”(파일 → 옵션 → 표시) 를 켜면 확인할 수 있습니다.

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

프로그램을 실행하면 출력 폴더에 `GroupedShapes.docx`가 생성됩니다. 파일을 열면 그룹이 숨겨져 있기 때문에 보이는 도형이 없지만, XML에는 사각형과 타원이 여전히 참조됩니다.

![custom shapes word 예시](https://example.com/images/custom-shapes-word.png "custom shapes word 예시")

*스크린샷은 숨은 텍스트가 활성화된 경우에만 보이는 숨겨진 그룹을 보여줍니다.*

## Common variations and edge cases

### Adding more than two shapes

`GroupShape`에 원하는 만큼 도형을 추가할 수 있습니다. 새 도형마다 `groupShape.AppendChild`를 호출하면 됩니다. 각 자식은 동일한 `DocumentBuilder` 인스턴스로 생성되어야 하며, 그렇지 않으면 `ArgumentException`이 발생합니다.

### Changing visibility after saving

숨겨진 도형을 나중에 표시해야 하면, 문서를 로드하고 그룹을 찾아 `Hidden = false`로 설정합니다.

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### Positioning shapes relative to text

기본적으로 삽입된 도형은 빌더가 위치한 단락에 고정됩니다. 특정 페이지나 여백에 고정하려면 `RelativeHorizontalPosition`와 `RelativeVerticalPosition` 속성을 조정합니다.

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### Compatibility with older Word versions

Aspose.Words는 최신 Open XML 형식으로 저장하므로 Word 2007 이후 버전에서 읽을 수 있습니다. Word 2003을 지원해야 한다면 `.docx` 대신 `.doc` 형식으로 저장하면 됩니다. 도형 API는 동일하게 유지됩니다.

## Practical tips

* **Pro tip:** 텍스트 레이아웃에 영향을 주지 않고 도형을 텍스트 위에 띄우려면 `Shape.WrapType = WrapType.None`을 설정하세요.  
* **Watch out for:** 이미 같은 도형 인스턴스를 포함하고 있는 그룹에 도형을 추가하면 `InvalidOperationException`이 발생합니다. 항상 새 도형을 만든 뒤 추가하세요.  
* **Performance note:** 많은 도형을 그룹화하면 각 도형의 기하학 정보가 별도로 저장되므로 파일 크기가 증가할 수 있습니다. 시각적인 합성이 필요할 경우 복잡한 경로를 가진 단일 도형을 그리는 것이 좋습니다.

## Full source listing

아래는 완전한 실행 가능한 프로그램 전체 코드입니다. 새 콘솔 프로젝트에 복사하고 NuGet 패키지를 복원한 뒤 실행하세요.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace CustomShapesWordDemo
{
    class Program
    {
        static void Main()
        {
            // Create a new document and a DocumentBuilder.
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // Insert a rectangle shape (100 pt × 50 pt).
            Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            rectangleShape.FillColor = System.Drawing.Color.LightBlue;
            rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;

            // Insert an ellipse shape (80 pt × 80 pt).
            Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
            ellipseShape.FillColor = System.Drawing.Color.LightCoral;
            ellipseShape.StrokeColor = System.Drawing.Color.Maroon;

            // Create a group shape and add both shapes to it.
            GroupShape groupShape = builder.InsertGroupShape();
            groupShape.AppendChild(rectangleShape);
            groupShape.AppendChild(ellipseShape);
            groupShape.Left = 100;
            groupShape.Top = 150;

            // Hide the entire group.
            groupShape.Hidden = true;

            // Save the document.
            doc.Save("GroupedShapes.docx");

            Console.WriteLine("Document created successfully.");
        }
    }
}
```

프로그램을 실행하면 `GroupedShapes.docx`가 생성됩니다. Word에서 파일을 열면 숨은 텍스트가 표시되지 않는 한 보이는 도형이 없으며, **hide word shape**가 정상적으로 동작했음을 확인할 수 있습니다.

## Conclusion

이제 C#에서 **custom shapes word**를 사용해 사각형 도형을 삽입하고, **group multiple shapes**를 수행하며, 필요할 때 **hide word shape**를 적용하는 방법을 알게 되었습니다. 전체 예제는 동적 다이어그램, 나중에 데이터를 채울 자리표시자, 인터랙티브 템플릿 등 보다 복잡한 문서 생성 시나리오에 적용할 수 있는 실용적인 워크플로우를 보여줍니다.

**Next steps**

* `ShapeType.Polygon`이나 `ShapeType.Line` 같은 다른 도형 유형을 살펴보세요.  
* 그룹화된 도형을 콘텐츠 컨트롤과 결합해 재사용 가능한 템플릿을 만들어 보세요.  
* 도형 속성을 유지하면서 PDF로 문서를 내보내는 방법을 학습하세요.

코드를 자유롭게 실험하고, 크기를 조정하거나 도형 안에 텍스트를 추가해 보세요. custom shapes word를 마스터하면 일반 텍스트를 넘어서는 정교한 Word 자동화의 문을 열 수 있습니다. 즐거운 코딩 되세요!


## What Should You Learn Next?

다음 튜토리얼은 이 가이드에서 다룬 기술을 기반으로 하는 관련 주제를 다룹니다. 각 리소스에는 단계별 설명과 완전한 코드 예제가 포함되어 있어 추가 API 기능을 마스터하고 프로젝트에 다양한 구현 방식을 적용하는 데 도움이 됩니다.

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create rectangle shape and group multiple shapes in C#](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [How to group shapes in Word using C# and Aspose.Words](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}