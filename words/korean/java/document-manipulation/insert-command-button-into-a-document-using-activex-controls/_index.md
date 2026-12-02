---
category: general
date: 2026-12-01
description: ActiveX를 사용하여 문서에 명령 버튼을 삽입합니다. 몇 단계만에 인터랙티브 버튼을 추가하고, 버튼 텍스트를 설정하며,
  ActiveX 컨트롤을 추가하는 방법을 배워보세요.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: ko
lastmod: 2026-12-01
og_description: ActiveX 컨트롤을 사용하여 명령 버튼을 삽입합니다. 이 가이드는 인터랙티브 버튼을 추가하고, 버튼 텍스트를 설정하며,
  ActiveX 컨트롤을 빠르게 추가하는 방법을 보여줍니다.
og_image_alt: Diagram of a document with an inserted command button
og_title: ActiveX를 사용한 명령 버튼 삽입 – 단계별 가이드
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Insert command button into a document with ActiveX. Learn how to add
    interactive button, set button text, and add activex control in a few steps.
  headline: Insert command button into a document using ActiveX controls
  type: TechArticle
tags:
- ActiveX
- OLE
- UI controls
- document automation
title: ActiveX 컨트롤을 사용하여 문서에 명령 버튼 삽입
url: /ko/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# ActiveX 컨트롤을 사용하여 문서에 명령 버튼 삽입

문서에 **명령 버튼을 삽입**해야 하는 경우, 이 튜토리얼은 전체 과정을 보여줍니다. 인터랙티브 버튼을 추가하고, 캡션을 설정하며, 몇 줄의 코드만으로 ActiveX 컨트롤을 삽입하는 방법을 확인할 수 있습니다.

많은 개발자들이 전체 UI를 열지 않고 Word‑스타일 레이아웃에 **버튼을 추가**하는 방법을 궁금해합니다. 이 가이드를 끝까지 읽으면 어떤 OLE‑인식 빌더 라이브러리와도 함께 사용할 수 있는 재사용 가능한 스니펫을 얻을 수 있으며, 크기 조정, 위치 지정, 캡션 처리의 함정도 이해하게 됩니다.

## 사전 요구 사항

시작하기 전에 다음을 확인하세요:

* .NET 6 이상을 대상으로 하는 .NET 프로젝트 (코드는 .NET Framework 4.8에서도 작동합니다).  
* `builder.insertForms2OleControl`을 제공하는 문서‑빌딩 라이브러리에 대한 참조.  
* C# 및 OLE/ActiveX 개념에 대한 기본적인 이해.

추가 NuGet 패키지는 빌더 라이브러리 자체 외에는 필요하지 않습니다.

## 문서 빌더로 명령 버튼 삽입

첫 번째 단계는 빌더의 `insertForms2OleControl` 메서드를 호출하는 것입니다. 이 메서드는 **CommandButton** 유형의 OLE 컨트롤을 생성하고, 추가 구성을 할 수 있는 `Forms2OleControl` 인스턴스를 반환합니다.

```csharp
using System;
using MyDocBuilder;   // Replace with the actual namespace of your builder library

class Program
{
    static void Main()
    {
        // Create a new document builder (adjust the constructor to your library)
        var builder = new DocumentBuilder();

        // Insert a CommandButton OLE control into the document.
        // Parameters: progId, width (pt), height (pt), left (pt), top (pt)
        Forms2OleControl commandButton = builder.InsertForms2OleControl(
            progId: "CommandButton",   // ProgID of the ActiveX control
            width: 150,                // Width in points
            height: 50,                // Height in points
            left: 200,                 // Left position in points
            top: 100);                 // Top position in points

        // The control is now part of the document; you can manipulate it further.
        Console.WriteLine("Command button inserted successfully.");
    }
}
```

**작동 원리:**  
`InsertForms2OleControl`은 컨트롤을 OLE 객체로 등록하므로 호스트 문서는 이를 다른 임베드 요소와 동일하게 취급합니다. 메서드는 `Caption`, `Enabled` 및 이벤트 훅과 같은 속성을 노출하는 강력한 타입 래퍼(`Forms2OleControl`)를 반환합니다.

## 레이아웃에 인터랙티브 버튼 추가

컨트롤이 문서에 존재하게 되면 시각적으로 구분되게 하거나 추가 UI 동작을 연결하고 싶을 수 있습니다. 빌더는 일반적으로 반환된 객체에 직접 속성을 설정하는 메서드를 제공합니다.

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**프로 팁:** 서로 다른 화면 DPI 설정을 가진 사용자에게 문서를 배포할 계획이라면 픽셀 값보다 포인트 단위(위 예시)를 사용하는 것이 좋습니다. 이렇게 하면 버튼이 다양한 장치에서 올바르게 스케일됩니다.

## 버튼 텍스트(캡션) 설정

가장 흔한 요구 사항 중 하나는 **버튼 텍스트를 설정**하여 사용자가 컨트롤의 기능을 알 수 있게 하는 것입니다. `Caption` 속성은 CommandButton에 표시되는 라벨을 제어합니다.

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

런타임 조건에 따라 캡션을 변경해야 할 경우, `Caption`에 새로운 문자열을 할당하면 됩니다. 변경 내용은 OLE 스트림에 저장되므로 문서를 다음에 열 때 새로운 텍스트가 반영됩니다.

## ActiveX 컨트롤 추가 – 최종 고려 사항

**activex 컨트롤** 객체를 추가할 때는 다음을 유념하세요:

| 고려 사항                | 권장 사항                                                |
|--------------------------|----------------------------------------------------------|
| 보안 설정                | 호스트 애플리케이션이 ActiveX 컨트롤을 신뢰하도록 설정 |
| 호환성                    | 지원하려는 가장 낮은 Office 버전에서 테스트            |
| 이벤트 처리              | 대부분의 빌더는 삽입 후 VBA 또는 .NET 이벤트를 바인딩 가능 |
| 직렬화                  | 데이터 손실을 방지하기 위해 수정 후마다 문서를 저장   |

아래는 모든 단계를 하나의 메서드로 결합한 간결한 버전으로, 프로젝트 전반에서 재사용할 수 있습니다:

```csharp
public static Forms2OleControl InsertCommandButton(
    DocumentBuilder builder,
    double left = 200,
    double top = 100,
    double width = 150,
    double height = 50,
    string caption = "Click Me")
{
    // Insert the ActiveX CommandButton
    var btn = builder.InsertForms2OleControl(
        progId: "CommandButton",
        width: width,
        height: height,
        left: left,
        top: top);

    // Configure basic properties
    btn.Enabled = true;
    btn.Caption = caption;
    btn.ToolTip = $"Button at ({left},{top})";

    return btn;
}
```

**버튼을 추가**하는 헬퍼 사용 예:

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

프로그램을 실행하면 사용자와 상호 작용할 수 있는 완전한 기능의 CommandButton이 포함된 문서가 생성됩니다.

## 예상 출력

호환 가능한 호스트(예: Microsoft Word)에서 생성된 문서를 열면 다음과 같이 표시됩니다:

* 왼쪽 가장자리에서 200 pt, 위쪽 가장자리에서 100 pt 떨어진 위치에 사각형 버튼이 배치됩니다.  
* 버튼 크기는 150 pt × 50 pt입니다.  
* 라벨은 **Click Me**(또는 지정한 캡션)으로 표시됩니다.  

버튼을 클릭하면 기본 동작(보통 매크로 자리표시자)이 트리거됩니다. 별도의 이벤트 코드를 연결하지 않은 경우를 제외하고 말이죠.

## 일반적인 함정 및 회피 방법

| 증상                              | 원인                                          | 해결 방법 |
|-----------------------------------|-----------------------------------------------|-----------|
| 버튼이 빈 상자처럼 보임           | 호스트 애플리케이션이 ActiveX 차단            | 보안 설정을 조정하거나 컨트롤에 서명 |
| 캡션이 표시되지 않음              | 잘못된 속성 사용(`Text` vs `Caption`)          | CommandButton에는 `Caption` 사용 |
| 버튼이 정렬되지 않음              | 픽셀과 포인트 단위 혼용                        | 포인트만 사용; 빌더는 포인트를 기대 |

## 다음 단계

* **인터랙티브 버튼** 동작을 VBA 매크로나 .NET 이벤트 핸들러에 연결합니다.  
* 동일한 `InsertForms2OleControl` 패턴을 사용해 다른 ActiveX 컨트롤(`CheckBox`, `ComboBox` 등)을 탐색합니다.  
* 여러 페이지에 **인터랙티브 버튼**을 추가해야 할 경우, 위에서 보여준 유틸리티 클래스로 삽입 로직을 캡슐화합니다.

---

### 결론

이제 **문서에 명령 버튼을 삽입**, **인터랙티브 버튼 기능 추가**, **버튼 텍스트 설정**, 그리고 간단한 C# 스니펫으로 **activex 컨트롤을 올바르게 추가**하는 방법을 알게 되었습니다. 다양한 크기, 캡션, 이벤트 바인딩을 실험해 보면서 버튼을 애플리케이션 워크플로에 맞게 맞춤 설정해 보세요.

행복한 코딩 되시길 바라며, 변형 사례를 댓글에 자유롭게 공유해주세요!

## 다음에 배울 내용은?

다음 튜토리얼은 이 가이드에서 시연한 기술을 기반으로 하는 밀접한 주제를 다룹니다. 각 리소스는 완전한 코드 예제와 단계별 설명을 포함하여 추가 API 기능을 마스터하고 프로젝트에 적용할 수 있는 대체 구현 방식을 탐색하도록 돕습니다.

- [Word에서 ActiveX 버튼 삽입 방법 – 버튼 캡션 설정](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [Java로 Word 문서에서 버튼 위치 설정](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [빈 Word 문서를 만들고 ActiveX 버튼 추가 (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}