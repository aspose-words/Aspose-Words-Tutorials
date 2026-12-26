---
category: general
date: 2026-12-20
description: Java를 사용하여 Word 문서에 사각형 모양을 만든 다음, Word에서 도형을 그룹화하고, 선 모양을 추가하며, 채우기
  색과 선 색을 설정합니다.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create rectangle shape
- group shapes in word
- add line shape
- set fill color
- set line color
language: ko
lastmod: 2026-12-20
og_description: Java를 사용하여 Word 문서에 사각형 모양을 만든 다음, Word에서 도형을 그룹화하고, 선 모양을 추가하며, 채우기
  색상을 설정하고, 선 색상을 설정합니다.
og_image_alt: Screenshot of a Word document containing a grouped rectangle and line
  shape created with Java
og_title: Java로 Word에서 사각형 도형을 만들고 도형을 그룹화하기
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
title: Create rectangle shape and group shapes in Word with Java
url: /ko/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java로 Word에서 사각형 모양 만들기 및 모양 그룹화

Java를 사용하여 Word 문서에 **create rectangle shape**를 만들어야 한다면, 이 가이드는 정확한 방법을 보여줍니다. 또한 **group shapes in Word**, **add line shape**, **set fill color**, **set line color**를 배울 수 있으며, 모두 하나의 실행 가능한 예제로 제공됩니다.

프로그래밍으로 Word를 다루는 것은 많은 작은 객체들을 동시에 다루는 느낌일 수 있습니다. 이 튜토리얼은 문서 초기화부터 최종 파일 저장까지 모든 단계를 차근차근 안내하여 추측을 없애줍니다. 끝까지 진행하면 사각형과 선이 `GroupShape` 안에 포함된 `.docx` 파일을 얻게 됩니다.

## 전제 조건

* Java 17(또는 최신 JDK) 설치
* 프로젝트에 Aspose.Words for Java 라이브러리 추가 (Maven Central 좌표: `com.aspose:aspose-words:23.12`)
* Java 문법 및 객체‑지향 프로그래밍에 대한 기본 이해

추가 도구는 필요하지 않으며, 코드는 Java를 지원하는 모든 플랫폼에서 실행됩니다.

## 단계 1: DocumentBuilder로 사각형 모양 만들기

첫 번째 작업은 빈 문서를 만든 뒤 사각형을 삽입하는 것입니다. 이 사각형은 이후 그룹화된 모양의 일부가 됩니다.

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

*Why this step matters:* `DocumentBuilder`는 객체를 문서 흐름에 직접 삽입할 수 있는 고수준 API를 제공합니다. 먼저 `GroupShape`를 생성하면 사각형과 선이 동일한 좌표 공간을 공유하게 되어 이후 위치 지정이 예측 가능해집니다.

## 단계 2: GroupShape를 사용하여 Word에서 모양 그룹화

`GroupShape`는 여러 자식 모양을 담을 수 있는 캔버스와 같습니다. 사각형을 그룹에 추가하면 정리된 상태를 유지하고, 두 모양을 동시에 이동하는 등 집합적인 변환이 가능합니다.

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

*Tip:* `setLeft`와 `setTop`을 조정하여 사각형을 그룹 내부에서 정확히 원하는 위치에 배치하세요.

## 단계 3: 그룹에 선 모양 추가

이제 사각형과 동일한 좌표 체계를 공유하는 선을 삽입합니다. 이는 **add line shape**를 그룹 컬렉션에 추가하는 방법을 보여줍니다.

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

*Why this works:* 선의 시각적 모습은 높이가 아니라 너비와 `LineFormat` 속성으로 정의됩니다. 높이를 `0`으로 설정하면 선이 완전히 수평을 유지합니다.

## 단계 4: 사각형에 채우기 색상 설정

채우기 색상이 없는 사각형은 흰 페이지에서 보이지 않습니다. **set fill color**를 사용해 눈에 띄게 만드세요.

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*Practical note:* `java.awt.Color`는 다양한 사전 정의 색상을 제공합니다. `new Color(r, g, b)`를 사용해 사용자 정의 색상도 만들 수 있습니다.

## 단계 5: 선에 선 색상 설정

선도 가시성을 위해 스트로크 색상이 필요합니다. 이 단계에서는 **set line color**를 시연합니다.

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*Tip:* `LineFormat`은 색상뿐 아니라 대시 스타일, 두께, 끝 모양도 제어합니다. `setWeight`, `setDashStyle` 등을 활용해 보다 풍부한 시각 효과를 탐색해 보세요.

## 단계 6: 그룹화된 모양으로 문서 저장

마지막으로 문서를 디스크에 기록합니다. 결과 파일에는 사각형과 선이 하나의 그룹 안에 포함됩니다.

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**Expected result:** Microsoft Word에서 `GroupShapeDemo.docx`를 열면 연회색 사각형과 파란색 수평선이 단일 그룹 객체로 선택 가능하게 표시됩니다. 두 모양을 함께 이동, 크기 조정 또는 회전할 수 있어 복잡한 다이어그램을 프로그래밍으로 만들기에 이상적입니다.

## 전체 실행 가능한 예제

아래는 누락된 부분 없이 완전한 프로그램입니다. `InsertGroupShapeDemo.java` 파일에 복사하고 Aspose.Words 의존성을 추가한 뒤 실행하세요.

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

Run the program with:

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

생성된 `GroupShapeDemo.docx`는 현재 디렉터리에 저장됩니다.

## 일반적인 질문 및 엣지 케이스

| Question | Answer |
|----------|--------|
| **Can I add more than two shapes?** | Yes. Call `group.appendChild(yourShape)` for every additional shape. |
| **What if I need a rotated group?** | After creating the group, use `group.setRotationAngle(angleInDegrees)` to rotate the entire collection. |
| **Is there a limit to the group size?** | The group size is defined by the dimensions you pass to `insertGroupShape(width, height)`. Increase these values if your shapes extend beyond the current bounds. |
| **How do I change the rectangle’s border?** | Use `rectangle.getLineFormat().setColor(Color.BLACK)` and `rectangle.getLineFormat().setWeight(1.0)` to set border color and thickness. |
| **What version of Aspose.Words is required?** | The code works with Aspose.Words for Java 23.12 and later; earlier versions may have different method signatures. |

## 결론

Java로 Word 문서에 **create rectangle shape**를 만들고, **group shapes in Word**, **add line shape**, **set fill color**, **set line color**를 수행하는 방법을 배웠습니다. 이 엔드‑투‑엔드 예제는 프로그래밍으로 보다 풍부한 Word 문서를 구축하기 위한 탄탄한 기반을 제공합니다.

다음 주제를 살펴보세요:

* **Applying text to shapes** (`Shape.setText`).
* **Using `ShapeType.OVAL` or `ShapeType.PICTURE`** for more visual variety.
* **Exporting the document to PDF** (`doc.save("output.pdf", SaveFormat.PDF)`).

다양한 색상, 크기 및 그룹 변환을 실험해 보면서 보고서나 다이어그램 생성 요구에 맞게 활용해 보세요. Happy coding!

## 다음에 배워야 할 내용은?

다음 튜토리얼들은 이 가이드에서 시연한 기술을 기반으로 하는 밀접한 주제를 다룹니다. 각 리소스는 완전한 코드 예제와 단계별 설명을 포함하여 추가 API 기능을 마스터하고 프로젝트에 적용할 수 있는 대체 구현 방식을 탐색하도록 돕습니다.

- [Java에서 사각형 모양 추가 및 모양 그룹화](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [Aspose.Words를 사용하여 Word 문서의 그룹 모양 안에 타원 및 사각형 모양 삽입하기](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Java로 Word 문서 만들기 – 모양 숨기기 및 채우기 색상 설정](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}