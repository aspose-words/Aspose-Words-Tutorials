---
category: general
date: 2026-12-20
description: Aspose.Words를 사용하여 Java에서 빈 Word 문서를 만들고, ActiveX 명령 버튼을 삽입하고, 버튼 크기를
  설정하며, 파일을 저장하는 방법을 배웁니다.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: ko
lastmod: 2026-12-20
og_description: Create blank Word document in Java using Aspose.Words, then insert
  an ActiveX command button, set its dimensions, and save the result.
og_image_alt: Blank Word document with an inserted ActiveX command button created
  using Java
og_title: Java에서 빈 Word 문서를 만들고 ActiveX 버튼을 추가하기
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create blank Word document in Java with Aspose.Words and learn how
    to insert an ActiveX command button, set button dimensions, and save the file.
  headline: Create blank Word document and add ActiveX button in Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- ActiveX
- Word automation
title: Java에서 빈 Word 문서를 만들고 ActiveX 버튼을 추가하기
url: /ko/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 빈 Word 문서를 만들고 Java에서 ActiveX 버튼 추가하기

Java에서 **빈 Word 문서를 만들** 필요가 있다면, 이 가이드는 Aspose.Words를 사용하여 방법을 보여줍니다. 또한 **ActiveX 버튼을 삽입하는 방법**, 크기 설정 및 최종 파일 저장 방법을 배울 수 있습니다. 이 단계는 최신 JDK와 무료 Aspose.Words for Java 체험판에서도 작동합니다.

프로그램matically Word 파일을 생성하면 수동 포맷팅을 피하고 자동 보고서 생성을 가능하게 합니다. 이 튜토리얼을 마치면 “Click Me” 라벨이 붙은 ActiveX 커맨드 버튼이 포함된 `.docx` 파일을 얻게 됩니다.

## 사전 요구 사항

- Java 17 이상 설치
- Maven 또는 Gradle을 사용한 의존성 관리
- Aspose.Words for Java 라이선스(또는 평가 버전)  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- Java 프로그래밍에 대한 기본 지식

> **팁:** 예제를 처음 실행할 때 Aspose.Words가 임시 라이선스 파일을 작성합니다. 평가 경고를 피하려면 파일을 컴파일된 JAR 옆에 두세요.

## Aspose.Words로 빈 Word 문서 만들기

첫 번째 단계는 `Document` 객체를 인스턴스화하는 것입니다. 빈 `Document`는 단락, 표 또는 기타 요소가 전혀 포함되지 않은 새로운 Word 파일을 나타냅니다.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder`는 콘텐츠 추가, 컨트롤 삽입 및 문서 트리 탐색을 위한 유창한 API를 제공합니다. 이 시점에서 파일은 아직 메모리 상에 존재하며 디스크에 기록되지 않았습니다.

## Word 문서에 ActiveX 버튼 삽입 방법

Aspose.Words는 레거시 ActiveX 컨트롤을 다루기 위해 `Forms2OleControl` 클래스를 제공합니다. 다음 호출은 **CommandButton** 컨트롤을 생성하고 커서를 삽입 위치에 배치합니다.

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

`insertForms2OleControl` 메서드는 문서를 저장하기 전에 구성할 수 있는 핸들을 반환합니다. 이것이 Java를 사용하여 Word 파일에 **activex 버튼을 삽입하는 방법**의 핵심입니다.

## 버튼 크기 설정 방법

너무 작거나 정렬이 맞지 않은 버튼은 비전문적으로 보입니다. 컨트롤의 속성을 통해 너비, 높이 및 좌표를 조정할 수 있습니다.

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

이 네 줄은 **버튼 크기를 설정하는 방법**을 신뢰성 있게 답합니다. 값은 포인트 단위(1 pt = 1/72 인치)로 표시되며, 이는 Word의 내부 측정 시스템과 일치합니다.

## 버튼 캡션 설정

버튼에 표시되는 텍스트는 `Caption` 속성으로 제어됩니다. 명확한 라벨을 설정하면 사용성이 향상됩니다.

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

`"Click Me"`를 애플리케이션에 맞는 문자열, 예를 들어 `"Submit"` 또는 `"Generate Report"` 등으로 교체할 수 있습니다.

## Word 파일 저장 및 확인

마지막으로 문서를 디스크에 저장합니다. 파일에는 빈 페이지와 새로 삽입된 ActiveX 버튼이 포함됩니다.

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

프로그램을 실행한 후 Microsoft Word에서 `output/CommandButton.docx`를 엽니다. 지정한 좌표에 배치된 버튼이 있는 단일 페이지가 표시됩니다. Word에서 버튼을 클릭하면 기본 ActiveX 동작이 트리거되며(보통 매크로를 연결하지 않으면 아무 동작도 하지 않음).

### 예상 출력

- `output` 폴더에 위치한 `CommandButton.docx` 파일.
- 문서에 빈 페이지가 하나 포함됩니다.
- ActiveX **CommandButton**이 (100 pt, 150 pt) 위치에 크기 120 pt × 30 pt, 캡션 “Click Me”로 표시됩니다.

## 전체 실행 가능한 예제

아래는 IDE에 복사하여 사용할 수 있는 전체 소스 파일입니다. 필요한 모든 import가 포함되어 있으며, 코드는 위에서 설명한 단계별 구조를 따릅니다.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // 1. Create a new blank document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2. Insert an ActiveX CommandButton control
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);

        // 3. Set button dimensions and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin

        // 4. Define the button caption
        commandBtn.setCaption("Click Me");

        // 5. Save the document
        doc.save("output/CommandButton.docx");
    }
}
```

## 일반적인 질문 및 엣지 케이스

| Question | Answer |
|----------|--------|
| **버튼이 모든 버전의 Word에서 작동합니까?** | CommandButton은 Windows용 데스크톱 Word 버전에서 지원되는 레거시 ActiveX 컨트롤입니다. macOS용 Word나 Word Online에서는 표시되지 않습니다. |
| **클릭 핸들러 매크로를 프로그래밍으로 추가할 수 있나요?** | Aspose.Words는 VBA 코드를 삽입하지 않습니다. 문서가 생성된 후 매크로를 수동으로 추가하거나 Word 객체 모델을 통해 추가해야 합니다. |
| **다른 컨트롤 유형이 필요하면 어떻게 하나요?** | `Forms2OleControlType.COMMAND_BUTTON`을 `CHECK_BOX` 또는 `OPTION_BUTTON`과 같은 다른 열거값으로 교체하십시오. |
| **버튼의 글꼴이나 색상을 어떻게 변경하나요?** | `Forms2OleControl` 객체의 `setFontName`, `setFontSize`, `setForeColor` 메서드를 사용하십시오. |
| **기존 문서에 버튼을 삽입하는 방법이 있나요?** | `new Document("Existing.docx")` 로 기존 파일을 로드한 다음 동일한 삽입 단계를 따르세요. |

## 다음 단계

- **create word document java** 기술을 탐색하여 표, 이미지 및 스타일 텍스트 추가 방법을 알아보세요.
- 버튼을 VBA 매크로와 결합하여 사용자가 클릭할 때 사용자 정의 동작을 수행하도록 하세요.
- Aspose.Words의 메일 병합 기능을 사용하여 ActiveX 컨트롤이 포함된 개인화된 편지를 생성하세요.
- 크로스 플랫폼 솔루션을 위해서는 웹용 Word에서 지원되는 Content Controls(`StructuredDocumentTag`)를 ActiveX 대신 사용하는 것을 고려하세요.

---

이 튜토리얼을 따라 하면 이제 Java를 사용하여 **빈 Word 문서를 만들고**, **ActiveX 커맨드 버튼을 삽입하며**, **버튼 크기를 설정**하는 방법을 알게 됩니다. 이 접근 방식은 최신 JDK와 함께 작동하며 Word 파일에 대한 완전한 프로그래밍 제어를 제공하여 보고서, 양식 및 인터랙티브 템플릿의 자동 문서 생성을 가능하게 합니다.

## 다음에 배워야 할 내용은?

다음 튜토리얼은 이 가이드에서 시연한 기술을 기반으로 하는 밀접한 관련 주제를 다룹니다. 각 자료에는 단계별 설명과 함께 완전한 코드 예제가 포함되어 있어 추가 API 기능을 마스터하고 프로젝트에서 대체 구현 방식을 탐색하는 데 도움이 됩니다.

- [빈 Word 문서를 만들고 ActiveX 버튼을 추가하기 (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [Java를 사용하여 Word 문서에 커맨드 버튼 삽입 방법](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [Aspose.Words for Java로 빈 Word 문서 만들기](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}