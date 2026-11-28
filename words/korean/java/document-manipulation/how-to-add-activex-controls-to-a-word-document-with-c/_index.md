---
category: general
date: 2026-11-28
description: C#에서 ActiveX 컨트롤을 추가하는 방법을 배우세요—ActiveX 컨트롤 삽입, 명령 버튼 추가, 그리고 문서를 DOCX
  형식으로 저장합니다. 인터랙티브 워드 파일을 위한 단계별 가이드.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: ko
lastmod: 2026-11-28
og_description: C#에서 ActiveX 컨트롤을 추가하는 방법—ActiveX 컨트롤 삽입, 명령 버튼 추가, 그리고 문서를 DOCX로
  저장합니다. 인터랙티브 워드 파일을 위한 완전한 가이드를 따라보세요.
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: C#를 사용하여 Word 문서에 ActiveX 컨트롤 추가하는 방법
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  headline: How to add ActiveX controls to a Word document with C#
  type: TechArticle
- description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  name: How to add ActiveX controls to a Word document with C#
  steps:
  - name: Why use Forms2OleControl?
    text: '* **Compatibility** – ActiveX controls are fully supported by Microsoft
      Word on Windows. * **Interactivity** – Users can click the button to run a macro,
      launch a URL, or execute a COM object. * **Portability** – The control is stored
      inside the `.docx` package, so the file remains a single, self‑co'
  - name: Expected output
    text: 'Running the program prints:'
  - name: Next steps
    text: '* Explore **add interactive button** events by linking a VBA macro. * Replace
      the command button with other ActiveX types such as **insert activex control**
      → `Forms2OleControlType.CheckBox`. * Combine ActiveX controls with **Aspose.Words**
      content controls for richer user experiences. * Review the '
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Document automation
title: C#를 사용하여 Word 문서에 ActiveX 컨트롤 추가하는 방법
url: /ko/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C#를 사용하여 Word 문서에 ActiveX 컨트롤 추가하는 방법

Microsoft Word 파일에 **how to add activex**를 추가해야 하는 경우, 이 가이드는 정확한 단계들을 보여줍니다. ActiveX 컨트롤을 삽입하고, 명령 버튼을 추가하며, 마지막으로 IDE를 떠나지 않고 **save document as docx**를 수행하는 방법을 확인할 수 있습니다.

Word 문서에 인터랙티브 버튼을 추가하는 것은 사용자가 매크로나 외부 프로세스를 파일에서 직접 트리거해야 할 때 흔히 요구되는 기능입니다. 아래 섹션에서는 사전 요구 사항, 전체 코드 목록, 엣지 케이스 처리 팁 등을 모두 다룹니다.

## 사전 요구 사항

* .NET 6.0 또는 그 이후 버전 (예제는 .NET Core와 .NET Framework에서도 작동)
* **Aspose.Words for .NET** 라이선스 (무료 평가판으로 평가 가능)
* Visual Studio 2022 또는 C# 호환 편집기
* C#와 Word 객체 모델에 대한 기본 지식

> **Pro tip:** `dotnet add package Aspose.Words` 명령으로 Aspose.Words NuGet 패키지를 설치하면 수동 DLL 처리를 피할 수 있습니다.

## 단계 1: 프로젝트 설정 및 네임스페이스 가져오기

새 콘솔 애플리케이션을 만들고 필요한 `using` 지시문을 추가합니다. 이 단계는 Word 문서 작업을 위한 환경을 준비합니다.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

`Aspose.Words` 네임스페이스는 `Document`, `DocumentBuilder`, `Forms2OleControl` 클래스를 제공하며, 우리는 이를 사용해 **insert activex control**를 수행합니다.

## 단계 2: 빈 Word 문서 만들기

튜토리얼의 첫 실행 라인은 새 빈 문서 객체를 생성합니다. 이 객체는 메모리 내 전체 `.docx` 파일을 나타냅니다.

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

새 `Document`를 만들면 나중에 추가할 ActiveX 컨트롤에 숨겨진 서식이 방해되지 않도록 보장됩니다.

## 단계 3: DocumentBuilder 초기화

`DocumentBuilder`는 Aspose.Words의 유창한 API로, 콘텐츠 삽입을 담당합니다. 이를 초기화하면 방금 만든 문서와 빌더가 연결됩니다.

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

빌더가 있으면 커서를 위치시키고, 단락을 추가하며, 가장 중요한 **add interactive button** 요소를 삽입할 수 있습니다.

## 단계 4: ActiveX 명령 버튼 삽입

이제 실제로 **add command button**을 추가합니다—Word 내부에 클릭 가능한 버튼 형태로 나타나는 ActiveX 컨트롤입니다. `InsertForms2OleControl` 메서드는 구성 가능한 `Forms2OleControl` 객체를 반환합니다.

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

`Forms2OleControlType.CommandButton` 열거형 값은 Aspose.Words에게 표준 Windows 명령 버튼을 만들도록 지시합니다. 다른 컨트롤이 필요하면(예: 체크박스) 해당 열거형을 교체하면 됩니다.

### Forms2OleControl를 사용하는 이유

* **Compatibility** – ActiveX 컨트롤은 Windows용 Microsoft Word에서 완전히 지원됩니다.
* **Interactivity** – 사용자는 버튼을 클릭해 매크로를 실행하거나 URL을 열거나 COM 객체를 실행할 수 있습니다.
* **Portability** – 컨트롤은 `.docx` 패키지 내부에 저장되므로 파일은 단일, 자체 포함 문서로 유지됩니다.

## 단계 5: 버튼 캡션 설정

텍스트가 없는 버튼은 혼란을 줍니다. `SetCaption` 메서드는 최종 사용자가 보는 레이블을 정의합니다.

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

크기, 글꼴, 매크로 이름 등 다른 속성도 조정할 수 있습니다. 간단한 데모용으로 캡션 “Click Me”이면 충분합니다.

## 단계 6: 문서를 DOCX 파일로 저장

마지막으로 **save document as docx**를 수행합니다. `Save` 메서드는 메모리 내 표현을 디스크에 기록하며, 파일 안에 ActiveX 컨트롤을 포함합니다.

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

`ActiveXExample.docx` 파일에는 이제 Microsoft Word(Windows 전용)에서 작동하는 인터랙티브 버튼이 들어 있습니다. Word에서 파일을 열면 클릭 가능한 **add interactive button**이 표시됩니다.

> **Note:** macOS나 Office Online에서 생성된 파일을 열면 해당 플랫폼이 ActiveX를 지원하지 않기 때문에 컨트롤이 비활성화된 상태로 나타납니다.

## 전체 실행 가능한 예제

모든 요소를 합치면 복사·붙여넣기·실행이 가능한 완전한 프로그램은 다음과 같습니다:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ActiveXDemo
{
    class Program
    {
        static void Main()
        {
            // 1. Create a new empty document
            Document document = new Document();

            // 2. Initialise a DocumentBuilder for the document
            DocumentBuilder builder = new DocumentBuilder(document);

            // 3. Insert a CommandButton ActiveX control
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                Forms2OleControlType.CommandButton);

            // 4. Set the button caption
            commandButton.SetCaption("Click Me");

            // 5. Save the document as DOCX
            document.Save("ActiveXExample.docx", SaveFormat.Docx);

            Console.WriteLine("Document created successfully: ActiveXExample.docx");
        }
    }
}
```

### 예상 출력

프로그램을 실행하면 다음과 같이 출력됩니다:

```
Document created successfully: ActiveXExample.docx
```

`ActiveXExample.docx`를 Microsoft Word(Windows)에서 열면 **Click Me** 라벨이 붙은 버튼이 보입니다. 기본적으로 매크로가 연결되지 않아 클릭해도 동작하지 않지만, 컨트롤은 완전히 작동하며 이후 VBA 매크로에 연결할 수 있습니다.

## 일반적인 변형 및 엣지 케이스

| Scenario | How to handle it |
|----------|------------------|
| **Add a macro to the button** | 컨트롤을 삽입한 후 Word 객체 모델(`Microsoft.Office.Interop.Word`)을 사용해 `commandButton.MacroName = "MyMacro"`와 같이 매크로 이름을 할당합니다( COM 인터옵 필요). |
| **Change button size** | `commandButton.SetSize(width, height)`를 호출합니다. 여기서 width와 height는 포인트 단위입니다. |
| **Insert other ActiveX types** | `Forms2OleControlType.CommandButton`을 `Forms2OleControlType.CheckBox`, `ComboBox` 등으로 교체합니다. |
| **Target non‑Windows platforms** | ActiveX는 Windows 전용이므로, 크로스 플랫폼 인터랙티브를 위해 `InsertContentControl` 같은 콘텐츠 컨트롤 사용을 고려합니다. |
| **Multiple buttons in one document** | 각 버튼마다 3‑5 단계를 반복하고, 필요에 따라 빌더 커서를 이동시킵니다(`builder.Writeln();`). |

## 견고한 구현을 위한 프로 팁

* **Dispose objects** – 더 큰 애플리케이션 내부에서 작업한다면 `Document`와 `DocumentBuilder`를 `using` 구문으로 감싸서 비관리 리소스를 즉시 해제합니다.
* **Version compatibility** – Aspose.Words 24.10 이상은 ActiveX 삽입을 완전히 지원합니다. 이전 버전은 다른 API 호출이 필요할 수 있습니다.
* **Testing** – 보안 설정 때문에 ActiveX 컨트롤이 기본적으로 차단될 수 있으니, 대상 Word 버전에서 생성된 DOCX를 항상 테스트합니다.
* **Security** – 외부에 문서를 배포할 경우 매크로가 있다면 서명하고, 파일에 ActiveX 구성 요소가 포함되어 있음을 사용자에게 알립니다.

## 결론

이제 C#를 사용해 Word 문서에 **how to add activex** 컨트롤을 추가하는 방법을 알게 되었습니다. 튜토리얼에서는 문서 생성, **insert activex control**, **add command button**, 버튼 캡션 커스터마이징, **save document as docx**까지 다루었습니다. 완전한 실행 가능한 코드를 통해 내부 도구, 보고서, 데이터 입력 양식 등 인터랙티브 Word 파일을 손쉽게 만들 수 있습니다.

### 다음 단계

* VBA 매크로와 연결해 **add interactive button** 이벤트를 탐색합니다.
* 명령 버튼을 **insert activex control** → `Forms2OleControlType.CheckBox`와 같은 다른 ActiveX 타입으로 교체합니다.
* ActiveX 컨트롤을 **Aspose.Words** 콘텐츠 컨트롤과 결합해 보다 풍부한 사용자 경험을 제공합니다.
* 더 깊은 커스터마이징을 위해 [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) 문서를 검토합니다.

코드를 자유롭게 실험하고, 워크플로에 맞게 조정한 뒤, 댓글에 결과를 공유해 주세요!

## 다음에 배워야 할 내용은?

다음 튜토리얼은 이 가이드에서 시연한 기술을 기반으로 하는 밀접한 주제를 다룹니다. 각 리소스는 완전한 코드 예제와 단계별 설명을 포함해 추가 API 기능을 마스터하고 프로젝트에 대체 구현 방식을 탐색하도록 돕습니다.

- [C#를 사용하여 Word에 ActiveX 컨트롤 추가하는 방법](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [Word 문서에 명령 버튼을 프로그래밍 방식으로 추가하는 방법](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [프로그램matically Word 문서를 만들고 ActiveX 버튼 추가](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}