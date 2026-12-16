---
category: general
date: 2026-11-28
description: C#를 사용하여 Word 문서에 ActiveX 명령 버튼을 삽입하는 방법을 배웁니다. 명령 버튼을 추가하고, 버튼 캡션을 설정하며,
  Aspose.Words로 인터랙티브 버튼을 생성합니다.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: ko
lastmod: 2026-11-28
og_description: C#를 사용하여 Word 문서에 ActiveX 명령 버튼을 삽입하는 방법. 단계별 가이드를 따라 버튼을 추가하고 캡션을
  설정하며 인터랙티브한 버튼을 생성하세요.
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: Word 문서에 ActiveX 버튼 삽입 방법 (C#) – 완전 가이드
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  headline: How to insert ActiveX button in a Word document (C#)
  type: TechArticle
- description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  name: How to insert ActiveX button in a Word document (C#)
  steps:
  - name: 'Create a new console project:'
    text: 'Create a new console project:'
  - name: 'Add the Aspose.Words package:'
    text: 'Add the Aspose.Words package:'
  - name: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
    text: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
  - name: Open the saved file in Microsoft Word.
    text: Open the saved file in Microsoft Word.
  - name: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
    text: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
  - name: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
    text: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Word automation
title: Word 문서에 ActiveX 버튼을 삽입하는 방법 (C#)
url: /ko/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Word 문서에 ActiveX 버튼 삽입하는 방법 (C#)

Word 파일에 **ActiveX 삽입 방법**을 알아야 한다면, 이 가이드는 Aspose.Words for .NET을 사용한 정확한 단계들을 보여줍니다. **명령 버튼을 추가하고**, **버튼 캡션을 설정하며**, 문서를 열었을 때 작동하는 **대화형 버튼을 생성**합니다.

Word 문서에 대화형 버튼을 만드는 것은 양식, 템플릿 또는 최종 사용자가 매크로나 외부 동작을 트리거해야 하는 모든 시나리오에 유용합니다. 다음 섹션에서는 프로젝트 설정부터 최종 *.docx* 파일 테스트까지 모든 세부 사항을 단계별로 안내합니다.

## 전제 조건

시작하기 전에 다음이 설치되어 있는지 확인하십시오:

- .NET 6.0 SDK 또는 그 이상이 설치됨  
- Visual Studio 2022 (또는 C#를 지원하는 IDE)  
- 활성화된 Aspose.Words for .NET 라이선스 (무료 체험판도 평가에 사용 가능)  
- C# 및 Word 문서 개념에 대한 기본적인 이해  

**Aspose.Words** 외에 추가 NuGet 패키지는 필요하지 않습니다.

## Step 1: Set up Aspose.Words in your project

1. 새 콘솔 프로젝트를 생성합니다:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. Aspose.Words 패키지를 추가합니다:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. 생성된 `Program.cs` 파일을 엽니다; 여기에서 모든 코드를 작성합니다(간편함을 위해).

> **Pro tip:** 유료 라이선스가 있는 경우 `Main` 시작 부분에 `License license = new License(); license.SetLicense("Aspose.Words.lic");` 를 호출하여 평가 워터마크를 방지하십시오.

## Step 2: Create a new blank document

**ActiveX 삽입 방법**의 첫 번째 단계는 작업할 `Document` 객체를 확보하는 것입니다.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;          // for RectangleF

// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder provides a convenient API for editing the document
DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder`는 커서를 위치시키고, 텍스트와 이미지 등을 삽입하며, 특히 우리에게 필요한 ActiveX 컨트롤을 삽입합니다.

## Step 3: Add command button (the “add command button” step)

ActiveX 컨트롤은 `InsertForms2OleControl` 메서드를 통해 삽입됩니다. 여기서는 페이지의 특정 위치에 **명령 버튼**을 배치합니다.

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

`OleControlType.CommandButton` 열거형 값은 Aspose.Words에게 문서를 Word에서 열 때 클릭 이벤트를 발생시킬 수 있는 버튼을 만들도록 지시합니다.

## Step 4: Set button caption (the “set button caption” step)

라벨이 없는 버튼은 혼란을 줍니다. `Caption` 속성을 사용하여 사용자가 보는 텍스트를 정의하십시오.

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

`ForeColor`, `BackColor`, `Font`와 같은 다른 시각 속성도 조정할 수 있습니다. 이러한 속성은 `Forms2OleControl` 클래스의 일부이며 표준 WinForms 컨트롤과 동일하게 동작합니다.

## Step 5: Save the document containing the button

버튼 구성이 완료되었으니, 이제 문서를 디스크에 저장합니다.

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

Microsoft Word에서 `CommandButton.docx`를 열면 **Click Me!** 라는 라벨이 붙은 클릭 가능한 버튼이 표시됩니다. 매크로 보안이 허용한다면, 버튼을 클릭했을 때 기본 Action이 발생하며(나중에 VBA 매크로에 연결 가능).

## Step 6: Generate interactive button – testing the result

버튼이 실제로 대화형인지 확인하려면:

1. 저장된 파일을 Microsoft Word에서 엽니다.  
2. **Design Mode**가 꺼져 있으면 클릭 가능한 일반 버튼이 보입니다.  
3. **Design Mode**(Developer → Design Mode)로 전환하여 속성을 편집하거나 매크로를 할당합니다.

> **Why this works:** ActiveX 컨트롤은 *.docx* 패키지 내부에 OLE 객체로 저장됩니다. Word는 OLE 데이터를 해석하여 실행 시 컨트롤을 렌더링하므로 실시간 대화형 UI 요소가 제공됩니다.

## Common pitfalls when learning how to insert ActiveX

| Symptom | Cause | Fix |
|---------|-------|-----|
| Word에 버튼이 표시되지 않음 | 사각형 좌표가 페이지 여백 밖에 있음 | `builder.PageSetup`을 사용해 페이지 크기를 가져오고 사각형을 그 안에 유지 |
| 캡션이 비어 있음 | `Caption` 속성을 문서 저장 후에 설정함 | `doc.Save` 호출 **이전**에 반드시 `Caption`을 설정 |
| 열 때 보안 경고 발생 | Word 매크로/ActiveX 보안 설정 | 사용자가 문서 위치에 대해 ActiveX 컨트롤을 활성화하도록 안내하거나, 문서를 디지털 서명 |
| 컨트롤이 왜곡됨 | 너비/높이 비율이 올바르지 않음 | `RectangleF` 값을 조정해 적절한 종횡비(예: 120 × 30 포인트) 유지 |

## Complete source code – create word document button in one file

아래는 **ActiveX 삽입 방법**, **명령 버튼 추가**, **버튼 캡션 설정**, **대화형 버튼 생성**을 모두 보여주는 전체 실행 가능한 프로그램입니다. `Program.cs`로 저장하고 `dotnet run`을 실행하십시오.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;   // Provides RectangleF

namespace WordActiveXDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // ---------------------------------------------------------
            // Step 1: Initialize the document and builder
            // ---------------------------------------------------------
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // Step 2: Define where the button will be placed
            // ---------------------------------------------------------
            RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

            // ---------------------------------------------------------
            // Step 3: Insert the ActiveX CommandButton control
            // ---------------------------------------------------------
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                OleControlType.CommandButton,
                buttonRect);

            // ---------------------------------------------------------
            // Step 4: Set the button's visible properties
            // ---------------------------------------------------------
            commandButton.Caption = "Click Me!";
            commandButton.Name = "myCmdBtn";

            // ---------------------------------------------------------
            // Step 5: Save the document to disk
            // ---------------------------------------------------------
            string outputPath = @"C:\Temp\CommandButton.docx";
            doc.Save(outputPath);

            System.Console.WriteLine($"Document saved to {outputPath}");
        }
    }
}
```

**Expected output:** 프로그램 실행 후 콘솔에 파일 경로가 출력되며, 생성된 `CommandButton.docx`를 열면 페이지 왼쪽 및 위쪽 가장자리에서 각각 100 pt 떨어진 위치에 **Click Me!** 라는 라벨이 붙은 버튼이 표시됩니다.

## Extend the solution – next steps

이제 **ActiveX 삽입 방법**과 작동하는 **워드 문서 버튼 생성** 예제를 알게 되었으니, 다음을 탐색해 볼 수 있습니다:

- 버튼에 **VBA 매크로 할당** (`commandButton.OnClick = "MyMacro"` 를 Word 매크로 편집기에서 지정)  
- `CheckBox`, `ComboBox`, `TextBox` 등 **다른 ActiveX 컨트롤 추가** (`OleControlType` 열거형 변경)  
- **버튼 스타일링**  

## What Should You Learn Next?

다음 튜토리얼은 이 가이드에서 시연한 기술을 기반으로 하는 밀접한 주제를 다룹니다. 각 리소스는 완전한 코드 예제와 단계별 설명을 포함하여 추가 API 기능을 마스터하고 프로젝트에서 대체 구현 방식을 탐색하도록 돕습니다.

- [How to add ActiveX button in a Word document with Aspose.Words](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [Create Word Document with ActiveX Button – C# Guide](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}