---
category: general
date: 2026-11-28
description: 學習如何使用 C# 在 Word 文件中插入 ActiveX 命令按鈕。新增命令按鈕、設定按鈕說明文字，並使用 Aspose.Words
  產生互動式按鈕。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: zh-hant
lastmod: 2026-11-28
og_description: 如何使用 C# 在 Word 文件中插入 ActiveX 命令按鈕。請參考逐步指南，新增按鈕、設定標題，並產生互動式按鈕。
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: 如何在 Word 文件中插入 ActiveX 按鈕（C#）– 完整指南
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
title: 如何在 Word 文件中插入 ActiveX 按鈕 (C#)
url: /zh-hant/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Word 文件中插入 ActiveX 按鈕 (C#)

如果你想了解 **如何在 Word 檔案中插入 ActiveX** 控制項，本指南將示範使用 Aspose.Words for .NET 的完整步驟。你將 **新增指令按鈕**、**設定按鈕標題**，並 **產生可互動的按鈕**，讓文件開啟時即可使用。

在 Word 文件中建立可互動的按鈕，對於表單、範本或任何需要使用者觸發巨集或外部動作的情境都非常有用。以下各節將從專案設定說明到最終 *.docx* 檔案測試的每個細節。

## 前置條件

開始之前，請確保你已具備：

- 已安裝 .NET 6.0 SDK 或更新版本  
- Visual Studio 2022（或任何支援 C# 的 IDE）  
- 有效的 Aspose.Words for .NET 授權（免費試用版可用於評估）  
- 具備 C# 與 Word 文件概念的基本知識  

除 **Aspose.Words** 之外，無需其他 NuGet 套件。

## 步驟 1：在專案中設定 Aspose.Words

1. 建立一個新的 Console 專案：  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. 新增 Aspose.Words 套件：  

   ```bash
   dotnet add package Aspose.Words
   ```

3. 開啟產生的 `Program.cs` 檔案；為了簡化示範，所有程式碼都寫在此檔案內。

> **小技巧：** 若你有付費授權，請在 `Main` 方法開頭加入 `License license = new License(); license.SetLicense("Aspose.Words.lic");`，以避免評估浮水印。

## 步驟 2：建立新的空白文件

**如何插入 ActiveX** 的第一步是取得一個 `Document` 物件。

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

`DocumentBuilder` 可定位游標、插入文字、圖片，並且最重要的是插入 ActiveX 控制項。

## 步驟 3：新增指令按鈕（「新增指令按鈕」步驟）

ActiveX 控制項透過 `InsertForms2OleControl` 方法插入。此處我們在頁面特定位置放置一個 **指令按鈕**。

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

`OleControlType.CommandButton` 列舉值告訴 Aspose.Words 建立一個在 Word 開啟時可觸發點擊事件的按鈕。

## 步驟 4：設定按鈕標題（「設定按鈕標題」步驟）

沒有標籤的按鈕會讓使用者感到困惑。使用 `Caption` 屬性定義使用者看到的文字。

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

你也可以調整其他視覺屬性，如 `ForeColor`、`BackColor` 或 `Font`。這些屬性屬於 `Forms2OleControl` 類別，行為與標準 WinForms 控制項相同。

## 步驟 5：儲存包含按鈕的文件

按鈕設定完成後，將文件寫入磁碟。

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

當你在 Microsoft Word 中開啟 `CommandButton.docx`，會看到一個標示為 **Click Me!** 的可點擊按鈕。若巨集安全性允許，點擊按鈕將觸發預設 Action（之後可自行綁定 VBA 巨集）。

## 步驟 6：產生可互動的按鈕 – 測試結果

確認按鈕真的可互動：

1. 在 Microsoft Word 中開啟已儲存的檔案。  
2. 若 **設計模式** 關閉，會看到一個可直接點擊的普通按鈕。  
3. 切換至 **設計模式**（開發人員 → 設計模式）即可編輯屬性或指派巨集。

> **為什麼會這樣運作：** ActiveX 控制項以 OLE 物件的形式儲存在 *.docx* 套件內。Word 會解析 OLE 資料，於執行時渲染控制項，從而呈現即時、可互動的 UI 元素。

## 常見問題與解決方法

| 症狀 | 原因 | 解決方式 |
|------|------|----------|
| 按鈕在 Word 中未顯示 | 矩形座標超出頁面邊界 | 使用 `builder.PageSetup` 取得頁面尺寸，確保矩形位於頁面內 |
| 標題為空 | `Caption` 屬性在儲存文件之後才設定 | 必須在呼叫 `doc.Save` **之前** 設定 `Caption` |
| 開啟時出現安全警告 | Word 的巨集/ActiveX 安全設定 | 指示使用者為文件所在位置啟用 ActiveX，或為文件簽署數位簽章 |
| 控制項變形 | 寬度/高度比例不正確 | 調整 `RectangleF` 的數值，保持適當的長寬比（例如 120 × 30 點） |

## 完整原始碼 – 單檔建立 Word 按鈕

以下程式碼示範 **如何插入 ActiveX**、**新增指令按鈕**、**設定按鈕標題**，以及 **產生可互動的按鈕**。將其儲存為 `Program.cs`，然後執行 `dotnet run`。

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

**預期結果：** 執行程式後，主控台會印出檔案路徑；開啟產生的 `CommandButton.docx` 時，會看到一個標示 **Click Me!**、距離左、上邊緣各 100 點的按鈕。

## 延伸應用 – 往後步驟

既然已掌握 **如何插入 ActiveX**，且有可執行的 **建立 Word 文件按鈕** 範例，你可以進一步探索：

- **指派 VBA 巨集** 給按鈕（透過 Word 巨集編輯器設定 `commandButton.OnClick = "MyMacro"`）  
- **加入其他 ActiveX 控制項** 如 `CheckBox`、`ComboBox`、`TextBox`（變更 `OleControlType` 列舉）  
- **自訂按鈕樣式**  

## 接下來該學什麼？

以下教學與本指南內容密切相關，能幫助你進一步掌握 API 功能並在專案中探索其他實作方式：

- [How to add ActiveX button in a Word document with Aspose.Words](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [Create Word Document with ActiveX Button – C# Guide](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}