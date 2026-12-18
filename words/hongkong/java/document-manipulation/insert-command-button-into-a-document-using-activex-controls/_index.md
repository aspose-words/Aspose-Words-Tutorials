---
category: general
date: 2026-12-01
description: 使用 ActiveX 在文件中插入命令按鈕。學習如何新增互動按鈕、設定按鈕文字，以及在幾個步驟內加入 ActiveX 控制項。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: zh-hant
lastmod: 2026-12-01
og_description: 使用 ActiveX 控制項插入指令按鈕。本指南示範如何快速新增互動式按鈕、設定按鈕文字，以及加入 ActiveX 控制項。
og_image_alt: Diagram of a document with an inserted command button
og_title: 使用 ActiveX 插入指令按鈕 – 步驟指南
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
title: 使用 ActiveX 控制項在文件中插入命令按鈕
url: /zh-hant/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在文件中使用 ActiveX 控制項插入指令按鈕

如果您需要 **插入指令按鈕** 到文件中，本教學將展示完整流程。您將看到如何加入互動按鈕、設定其標題，並僅用幾行程式碼嵌入 ActiveX 控制項。

許多開發者想知道 **如何加入按鈕** 物件到 Word 風格的版面，而不必開啟完整 UI。閱讀完本指南後，您將擁有可重複使用的程式碼片段，適用於任何支援 OLE 的建構函式庫，並了解尺寸、定位與標題處理的常見陷阱。

## 前置條件

* 目標 .NET 6 或更新版本的 .NET 專案（此程式碼亦可在 .NET Framework 4.8 上執行）。  
* 參考提供 `builder.insertForms2OleControl` 的文件建構函式庫。  
* 具備 C# 以及 OLE/ActiveX 概念的基本了解。

除建構函式庫本身外，無需額外的 NuGet 套件。

## 使用文件建構函式插入指令按鈕

第一步是呼叫建構函式的 `insertForms2OleControl` 方法。此方法會建立類型為 **CommandButton** 的 OLE 控制項，並回傳一個可進一步設定的 `Forms2OleControl` 實例。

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

**為什麼這樣可行：**  
`InsertForms2OleControl` 會將控制項註冊為 OLE 物件，主文件會將其視為其他嵌入元素。此方法回傳一個強型別的包裝類別（`Forms2OleControl`），提供 `Caption`、`Enabled` 以及事件掛鉤等屬性。

## 將互動按鈕加入版面

控制項已在文件中存在後，您可能想讓它在視覺上更突出，或附加額外的 UI 行為。建構函式通常提供直接在回傳物件上設定屬性的方法。

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**專業提示：** 若您打算將文件分發給可能使用不同螢幕 DPI 設定的使用者，請優先使用點 (point) 單位（如範例所示），而非像素值。這可確保按鈕在各裝置上正確縮放。

## 設定按鈕文字（標題）

最常見的需求之一是 **設定按鈕文字**，讓使用者了解控制項的功能。`Caption` 屬性決定 CommandButton 上可見的標籤。

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

若之後需根據執行時條件變更標題，只需將新字串指派給 `Caption`。此變更會寫入 OLE 串流，文件在下次開啟時即會顯示新文字。

## 加入 ActiveX 控制項 – 最後考量

當您 **加入 ActiveX 控制項** 物件時，請留意以下要點：

| 考量項目          | 建議                                                         |
|-------------------|------------------------------------------------------------|
| 安全性設定        | 確保主應用程式信任此 ActiveX 控制項。                         |
| 相容性            | 於您欲支援的最低 Office 版本上測試。                         |
| 事件處理          | 大多數建構函式允許在插入後綁定 VBA 或 .NET 事件。               |
| 序列化            | 每次修改後儲存文件，以避免資料遺失。                         |

以下是一個精簡版本，將所有步驟合併於單一方法，您可在整個專案中重複使用：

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

**如何使用輔助方法加入按鈕**：

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

執行程式後會產生一個文件，內含可供使用者互動的完整功能 CommandButton。

## 預期輸出

當您在相容的主程式（例如 Microsoft Word）中開啟產生的文件時，應會看到：

* 一個矩形按鈕，距左邊緣 200 pt，距上邊緣 100 pt。  
* 按鈕尺寸為 150 pt × 50 pt。  
* 標籤顯示 **Click Me**（或您自行設定的任何標題）。

點擊按鈕將觸發其預設動作（通常為巨集佔位符），除非您附加自訂事件程式碼。

## 常見陷阱與避免方法

| 症狀               | 原因                                 | 解決方式                                 |
|--------------------|--------------------------------------|------------------------------------------|
| 按鈕顯示為空白方塊 | 主應用程式阻擋 ActiveX               | 調整安全性設定或為控制項簽名。           |
| 標題未顯示         | 屬性使用錯誤（`Text` 與 `Caption`）   | 對 CommandButton 控制項使用 `Caption`。 |
| 按鈕對齊錯誤       | 混用像素與點單位                     | 使用點單位；建構函式預期使用點。         |

## 後續步驟

* **加入互動按鈕** 動作，將控制項連結至 VBA 巨集或 .NET 事件處理程序。  
* 使用相同的 `InsertForms2OleControl` 模式探索其他 ActiveX 控制項（例如 `CheckBox`、`ComboBox`）。  
* 若需在多頁面 **加入互動按鈕**，請如上所示將插入邏輯封裝於工具類別中。

---

### 結論

您現在已了解如何 **插入指令按鈕** 到文件、**加入互動按鈕** 功能、**設定按鈕文字**，以及使用簡潔的 C# 程式碼正確 **加入 ActiveX 控制項**。可嘗試不同的尺寸、標題與事件綁定，以符合您的應用工作流程。

祝程式開發順利，歡迎在留言中分享您的變化！

## 接下來該學什麼？

以下教學涵蓋與本指南密切相關的主題，建立在所示技術之上。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通其他 API 功能，並在專案中探索替代實作方式。

- [如何在 Word 中插入 ActiveX 按鈕 – 設定按鈕標題](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [如何使用 Java 設定 Word 文件中按鈕位置](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [建立空白 Word 文件並加入 ActiveX 按鈕（Java）](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}