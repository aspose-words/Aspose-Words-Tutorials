---
category: general
date: 2026-12-31
description: Java를 사용하여 빈 Word 문서를 만들고, 도형을 그룹화하고 숨기는 방법을 배웁니다. 이 가이드는 Aspose.Words에서
  도형 그룹화 및 숨기기를 다룹니다.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to hide shapes
- how to group shapes
language: ko
lastmod: 2026-12-31
og_description: 빈 Word 문서를 만든 후 도형을 그룹화하고 Java로 숨깁니다. Aspose.Words에서 도형 처리를 마스터하려면
  이 전체 튜토리얼을 따라보세요.
og_image_alt: Screenshot of a Java editor showing code that creates a blank Word document
  and groups hidden shapes
og_title: 빈 워드 문서를 만들고 Java에서 도형을 관리하는 단계별 가이드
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
title: Java로 빈 Word 문서를 만들고 도형을 조작하는 방법
url: /ko/java/images-shapes/how-to-create-a-blank-word-document-and-manipulate-shapes-wi/
---

# Java로 빈 Word 문서를 만들고 도형을 조작하는 방법

맞춤 그래픽을 포함할 **빈 Word 문서 만들기**가 필요하다면, 이 튜토리얼이 정확히 방법을 보여줍니다. 여러 그리기 객체를 그룹화하고, 전체 그룹을 숨기며, 최종적으로 결과를 `.docx` 파일로 저장하는 과정을 Java와 Aspose.Words로 진행합니다.

주된 목표 외에도 **도형을 그룹화하는 방법**과 **도형을 숨기는 방법**을 다루어 문서를 열 때 도형이 나타나지 않도록 합니다. 이 가이드를 끝까지 따라하면 어떤 Java 프로젝트에도 바로 삽입할 수 있는 재사용 가능한 코드 스니펫을 얻게 됩니다.

## 전제 조건

시작하기 전에 다음이 준비되어 있는지 확인하세요:

| 요구 사항 | 이유 |
|-----------|------|
| Java 17 또는 그 이상 | 최신 언어 기능과 향상된 성능 |
| Aspose.Words for Java 24.10 (이상) | 예제에 사용된 `Document`, `DocumentBuilder`, `GroupShape`, `Shape` API 제공 |
| Maven 또는 Gradle 빌드 도구 | Aspose.Words 의존성 추가를 간소화 |
| IntelliJ IDEA 또는 Eclipse 같은 IDE | 손쉬운 컴파일 및 디버깅 |

Maven을 사용하는 경우 `pom.xml`에 Aspose.Words 의존성을 추가합니다:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
</dependency>
```

Gradle을 사용하는 경우 `build.gradle`에 추가합니다:

```gradle
implementation 'com.aspose:aspose-words:24.10'
```

## 1단계: 빈 Word 문서 만들기

첫 번째 단계는 빈 `Document` 객체를 인스턴스화하는 것입니다. 이 객체는 전체 Word 파일을 나타내며 처음에는 내용이 없습니다.

```java
// Step 1: Create a new blank document and a builder to edit it
Document doc = new Document();                 // Empty .docx container
DocumentBuilder builder = new DocumentBuilder(doc); // Helper for inserting elements
```

*왜 중요한가*: 빈 문서는 깨끗한 캔버스를 제공합니다. `DocumentBuilder`를 사용하면 도형, 단락 및 기타 노드를 문서 트리를 직접 탐색하지 않고도 쉽게 삽입할 수 있습니다.

## 2단계: 다른 그리기 객체를 담을 그룹 도형 삽입

**그룹 도형**은 컨테이너 역할을 하며, 여기에 추가된 모든 도형은 함께 이동하고 서식이 적용됩니다. 이는 Aspose.Words에서 **도형을 그룹화하는 방법**의 핵심입니다.

```java
// Step 2: Insert a group shape that will contain other drawing objects
// Width = 400 points, Height = 300 points (1 point = 1/72 inch)
GroupShape group = builder.insertGroupShape(400, 300);
```

*왜 중요한가*: 여러 그래픽을 하나의 단위로 취급해야 할 때(예: 로고와 캡션을 함께 이동) 그룹화가 유용합니다.

## 3단계: 그룹 안에 사각형 도형 추가

이제 사각형을 만들고 크기를 설정한 뒤, 앞서 만든 그룹에 연결합니다.

```java
// Step 3: Create a rectangle shape, set its size, and add it to the group
Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
rectangle.setWidth(200);   // 200 points ≈ 2.78 inches
rectangle.setHeight(100);  // 100 points ≈ 1.39 inches
group.appendChild(rectangle); // Place rectangle inside the group
```

*왜 중요한가*: 사각형을 `GroupShape`에 추가하면 그룹의 가시성 및 위치 지정 속성을 상속받습니다. 같은 `appendChild` 메서드를 사용해 선, 이미지, 텍스트 상자 등 원하는 만큼 도형을 추가할 수 있습니다.

## 4단계: 문서를 열 때 보이지 않도록 전체 그룹 숨기기

때때로 메타데이터나 자리표시자 그래픽을 나중 단계까지 보이지 않게 저장해야 할 때가 있습니다. 이것이 바로 **도형을 숨기는 방법**의 핵심입니다.

```java
// Step 4: Hide the entire group so it is not visible when the document opens
group.setHidden(true);
```

*왜 중요한가*: `Hidden`을 `true`로 설정하면 Word UI에서 그룹이 보이지 않게 표시됩니다. 도형 데이터는 파일에 그대로 남아 있어 필요 시 프로그램matically 다시 표시할 수 있습니다.

## 5단계: 문서를 디스크에 저장

마지막으로 문서를 원하는 위치에 저장합니다. 파일에는 숨겨진 그룹 도형이 포함됩니다.

```java
// Step 5: Save the document with the group shape
String outputPath = "output/GroupShapeExample.docx";
doc.save(outputPath);
System.out.println("Document saved to " + outputPath);
```

*왜 중요한가*: 저장은 모든 변경 사항을 최종 확정합니다. `output` 폴더가 존재하지 않으면 `new File("output").mkdirs();` 로 프로그래밍적으로 생성할 수 있습니다.

## 전체 실행 가능한 예제

모든 내용을 하나로 모은 자체 포함 Java 프로그램은 다음과 같습니다.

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

**예상 출력**

`GroupShapeExample.docx`를 Microsoft Word에서 열면 그룹 도형이 숨겨져 있기 때문에 문서가 완전히 비어 있는 것처럼 보입니다. Word의 “Selection Pane”(홈 → 편집 → 선택 → Selection Pane…)을 열어 보면 “GroupShape”이라는 숨겨진 그룹이 표시됩니다. 눈 아이콘을 해제하면 사각형이 나타납니다.

## 흔히 묻는 질문 및 예외 상황 처리

| 질문 | 답변 |
|------|------|
| *그룹을 나중에 다시 표시할 수 있나요?* | 예. `doc.getChildNodes(NodeType.GROUP_SHAPE, true)` 로 그룹을 가져와 `setHidden(false)` 를 호출하면 됩니다. |
| *같은 그룹에 여러 도형을 넣고 싶다면?* | 추가 도형마다 `group.appendChild(otherShape)` 를 호출하세요. 모든 자식은 그룹의 가시성과 변환을 공유합니다. |
| *숨김 플래그가 인쇄에 영향을 미치나요?* | 숨긴 도형은 기본적으로 **인쇄되지 않으며**, Word 동작과 동일합니다. |
| *많은 숨긴 그룹이 존재하면 성능에 영향을 주나요?* | 최소 수준입니다. 숨긴 노드도 문서 트리의 일부이지만 렌더링 시간에 눈에 띄는 영향을 주지는 않습니다. |
| *그룹에 다른 속성(예: 회전)을 설정할 수 있나요?* | 물론 가능합니다. `group.setRotation(double angle)` 혹은 `group.setLeft(double x)`, `group.setTop(double y)` 로 전체 그룹을 재배치하거나 회전시킬 수 있습니다. |

## 전문가 팁

- **설명적인 이름 사용**: `group.setName("LogoGroup")` 와 같이 의미 있는 이름을 지정하면 나중에 찾기 쉽습니다.
- **일괄 숨기기/보이기**: 여러 그룹의 가시성을 토글해야 할 경우, 루프를 돌면서 한 번에 `Hidden` 속성을 설정하면 API 호출을 줄일 수 있습니다.
- **북마크와 결합**: 숨긴 그룹을 북마크와 함께 사용하면 사용자 입력에 따라 프로그래밍적으로 표시되는 인터랙티브 템플릿을 만들 수 있습니다.

## 다음 단계

이제 **빈 Word 문서 만들기**, **도형 그룹화**, **도형 숨기기**를 마스터했으니 다음을 탐색해 보세요:

- 그룹 도형에 이미지 추가 (`ShapeType.IMAGE`).
- 도형에 테두리와 채우기 색상 적용으로 시각 효과 강화.
- **Selection Pane**을 프로그래밍적으로 사용해 모든 숨긴 객체 목록 가져오기.
- 숨긴 요소를 유지하면서 결과 `.docx`를 PDF로 변환 (`doc.save("output.pdf")` 사용).

이러한 확장을 통해 정교한 문서 템플릿, 자동 보고서 생성기, 동적 Word 기반 UI 컴포넌트를 구축할 수 있습니다.

---

*빈 Word 문서를 만들고, 그리기 객체를 그룹화·숨기고, Java로 파일을 저장하는 방법을 배웠습니다. 자신의 자동화 시나리오에 코드를 적용하고, 결과를 댓글로 공유해 주세요!*

## 다음에 배울 내용은?

다음 튜토리얼들은 이 가이드에서 시연한 기술을 기반으로 하는 밀접한 주제를 다룹니다. 각 리소스는 완전한 코드 예제와 단계별 설명을 제공하여 추가 API 기능을 마스터하고 프로젝트에 다양한 구현 방식을 적용할 수 있도록 돕습니다.

- [How to create a blank Word document and group shapes in Java](/words/english/java/images-shapes/how-to-create-a-blank-word-document-and-group-shapes-in-java/)
- [How to create and insert ellipse and rectangle shapes inside a group shape in a Word document using Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Create a Word document programmatically, add and hide a shape in Java using Aspose.Words](/words/english/java/images-shapes/create-word-document-programmatically-and-add-a-shape-in-jav/)