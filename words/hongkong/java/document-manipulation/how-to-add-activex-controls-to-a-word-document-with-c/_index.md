---
category: general
date: 2026-11-28
description: 學習如何在 C# 中加入 ActiveX 控制項——插入 ActiveX 控制項、加入指令按鈕，並將文件儲存為 DOCX。一步一步的互動式
  Word 檔案教學指南。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: zh-hant
lastmod: 2026-11-28
og_description: 如何在 C# 中加入 ActiveX 控制項——插入 ActiveX 控制項、加入指令按鈕，並將文件儲存為 DOCX。請參考此完整指南，製作互動式
  Word 檔案。
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: 如何使用 C# 為 Word 文件加入 ActiveX 控制項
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
title: 如何使用 C# 向 Word 文件加入 ActiveX 控制項
url: /zh-hant/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Word 文件中使用 C# 添加 ActiveX 控制項

如果您需要 **how to add activex** 到 Microsoft Word 檔案，本指南會向您展示完整步驟。您將會看到如何插入 ActiveX 控制項、加入指令按鈕，最後 **save document as docx** 而不必離開 IDE。

在 Word 文件中加入互動按鈕是一項常見需求，當您希望使用者直接從檔案觸發巨集或外部程序時。以下各節將涵蓋您所需的一切——包括先決條件、完整程式碼清單，以及處理邊緣情況的技巧。

## 前置條件

* .NET 6.0 或更新版本（此範例適用於 .NET Core 與 .NET Framework）
* **Aspose.Words for .NET** 授權（免費試用版可用於評估）
* Visual Studio 2022 或任何相容 C# 的編輯器
* 基本熟悉 C# 與 Word 物件模型

> **Pro tip:** 使用 `dotnet add package Aspose.Words` 安裝 Aspose.Words NuGet 套件，以避免手動處理 DLL。

## 步驟 1：設定專案並匯入命名空間

建立一個新的主控台應用程式，並加入所需的 `using` 指令。此步驟會為處理 Word 文件的環境做準備。

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

`Aspose.Words` 命名空間提供 `Document`、`DocumentBuilder` 與 `Forms2OleControl` 類別，我們將使用它們來 **insert activex control**。

## 步驟 2：建立空白的 Word 文件

本教學中的第一行可執行程式碼會建立一個新的空白文件物件。此物件在記憶體中代表整個 `.docx` 檔案。

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

建立全新的 `Document` 可確保不會有隱藏的格式干擾我們稍後要加入的 ActiveX 控制項。

## 步驟 3：初始化 DocumentBuilder

`DocumentBuilder` 是 Aspose.Words 用於插入內容的流暢 API。初始化它會將建構器與我們剛建立的文件關聯起來。

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

擁有建構器讓我們能定位游標、加入段落，且最重要的是 **add interactive button** 元素。

## 步驟 4：插入 ActiveX 指令按鈕

現在我們實際 **add command button**——這個在 Word 內顯示為可點擊按鈕的 ActiveX 控制項。`InsertForms2OleControl` 方法會回傳一個可供設定的 `Forms2OleControl` 物件。

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

`Forms2OleControlType.CommandButton` 列舉值告訴 Aspose.Words 建立標準的 Windows 指令按鈕。若您需要其他控制項（例如核取方塊），請相應地更換列舉值。

### 為何使用 Forms2OleControl？

* **Compatibility** – ActiveX 控制項在 Windows 上的 Microsoft Word 完全受支援。
* **Interactivity** – 使用者可點擊按鈕以執行巨集、開啟 URL，或執行 COM 物件。
* **Portability** – 控制項儲存在 `.docx` 套件內，使檔案保持為單一、獨立的文件。

## 步驟 5：設定按鈕的標題

沒有文字的按鈕會讓人困惑。`SetCaption` 方法定義最終使用者看到的標籤。

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

您也可以調整其他屬性，例如大小、字型或巨集名稱。作為快速示範，標題「Click Me」已足夠。

## 步驟 6：將文件儲存為 DOCX 檔案

最後，我們 **save document as docx**。`Save` 方法會將記憶體中的表示寫入磁碟，並將 ActiveX 控制項嵌入檔案中。

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

檔案 `ActiveXExample.docx` 現在包含一個可在 Microsoft Word（僅限 Windows）中運作的互動按鈕。於 Word 中開啟此檔案會顯示可點擊的 **add interactive button**。

> **Note:** 若您在 macOS 或 Office Online 開啟產生的檔案，ActiveX 控制項會顯示為停用，因為這些平台不支援 ActiveX。

## 完整、可執行的範例

將所有部件組合起來，以下是一個完整的程式，您可以複製、貼上並執行：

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

### 預期輸出

執行程式會印出：

```
Document created successfully: ActiveXExample.docx
```

當您在 Microsoft Word（Windows）中開啟 `ActiveXExample.docx` 時，會看到標示為 **Click Me** 的按鈕。預設情況下點擊它不會有任何動作，因為未附加巨集，但此控制項已完整運作，之後可連結至 VBA 巨集。

## 常見變化與邊緣情況

| 情境 | 處理方式 |
|----------|------------------|
| **Add a macro to the button** | 插入控制項後，使用 Word 物件模型（`Microsoft.Office.Interop.Word`）透過 `commandButton.MacroName = "MyMacro"` 指定巨集名稱（需要 COM interop）。 |
| **Change button size** | 呼叫 `commandButton.SetSize(width, height)`，其中 width 與 height 以點為單位。 |
| **Insert other ActiveX types** | 將 `Forms2OleControlType.CommandButton` 替換為 `Forms2OleControlType.CheckBox`、`ComboBox` 等。 |
| **Target non‑Windows platforms** | ActiveX 僅支援 Windows；可考慮使用內容控制項（`InsertContentControl`）以實現跨平台互動。 |
| **Multiple buttons in one document** | 為每個按鈕重複步驟 3‑5，並根據需要移動建構器的游標（`builder.Writeln();`）。 |

## 實作穩健性的專業技巧

* **Dispose objects** – 若在較大型的應用程式中使用，請將 `Document` 與 `DocumentBuilder` 包在 `using` 陳述式中，以即時釋放非受管理資源。
* **Version compatibility** – Aspose.Words 24.10 以上完整支援 ActiveX 插入。較舊版本可能需要不同的 API 呼叫。
* **Testing** – 必須在目標 Word 版本上測試產生的 DOCX，因為安全性設定預設可能會阻擋 ActiveX 控制項。
* **Security** – 若將文件外部發佈，請簽署巨集（若有）並告知使用者檔案包含 ActiveX 元件。

## 結論

您現在已了解如何使用 C# **how to add activex** 控制項至 Word 文件。本教學涵蓋了建立文件、**insert activex control**、**add command button**、自訂按鈕標題，以及 **save document as docx**。有了完整、可執行的程式碼，您即可開始為內部工具、報告或資料輸入表單打造互動式 Word 檔案。

### 後續步驟

* 探索透過連結 VBA 巨集的 **add interactive button** 事件。
* 將指令按鈕替換為其他 ActiveX 類型，例如 **insert activex control** → `Forms2OleControlType.CheckBox`。
* 結合 ActiveX 控制項與 **Aspose.Words** 內容控制項，以提供更豐富的使用者體驗。
* 查閱 Aspose.Words 文件中關於 [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) 的說明，以進一步自訂。

歡迎自行試驗程式碼，將其套用於您的工作流程，並在留言中分享您的成果！

## 接下來該學什麼？

以下教學涵蓋與本指南緊密相關的主題，並以此為基礎。每個資源皆提供完整可運作的程式碼範例與逐步說明，協助您精通其他 API 功能，並在自己的專案中探索替代實作方式。

- [How to add an ActiveX control word in Word with C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [How to add a command button programmatically in a Word document](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [Create word document programmatically and add ActiveX button](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}