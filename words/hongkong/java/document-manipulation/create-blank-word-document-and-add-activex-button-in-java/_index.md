---
category: general
date: 2026-12-20
description: 使用 Aspose.Words 在 Java 中建立空白 Word 文件，並學習如何插入 ActiveX 指令按鈕、設定按鈕尺寸，以及儲存檔案。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: zh-hant
lastmod: 2026-12-20
og_description: 使用 Aspose.Words 在 Java 中建立空白 Word 文件，然後插入 ActiveX 命令按鈕，設定其尺寸，並儲存結果。
og_image_alt: Blank Word document with an inserted ActiveX command button created
  using Java
og_title: Create blank Word document and add ActiveX button in Java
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
title: 在 Java 中建立空白 Word 文件並加入 ActiveX 按鈕
url: /zh-hant/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 Java 中建立空白 Word 文件並加入 ActiveX 按鈕

如果您需要在 Java 中 **建立空白的 Word 文件**，本指南將示範如何使用 Aspose.Words。您還將學習 **如何插入 ActiveX 按鈕**、設定其尺寸，並儲存最終檔案。此步驟適用於任何近期的 JDK 以及免費的 Aspose.Words for Java 試用版。

以程式方式建立 Word 檔案可避免手動排版，並支援自動化報告產生。完成本教學後，您將擁有一個包含標示為「Click Me」的 ActiveX 指令按鈕的 `.docx` 檔案。

## 前置條件

- 已安裝 Java 17 或更新版本
- 用於相依性管理的 Maven 或 Gradle
- Aspose.Words for Java 授權（或評估版）  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- 基本的 Java 程式設計知識

> **專業提示：** 第一次執行範例時，Aspose.Words 會寫入一個暫存授權檔。請將該檔案放在編譯好的 JAR 旁邊，以避免評估警告。

## 使用 Aspose.Words 建立空白 Word 文件

第一步是實例化一個 `Document` 物件。空的 `Document` 代表一個全新的 Word 檔案，裡面不含段落、表格或其他元素。

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` 提供流暢的 API 以加入內容、插入控制項，並在文件樹中導航。此時檔案仍在記憶體中，尚未寫入磁碟。

## 如何在 Word 文件中插入 ActiveX 按鈕

Aspose.Words 釋出 `Forms2OleControl` 類別，以處理傳統的 ActiveX 控制項。以下呼叫會建立一個 **CommandButton** 控制項，並將游標放在插入點。

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

`insertForms2OleControl` 方法會回傳一個可在文件儲存前進行設定的控制代號。這就是使用 Java **如何插入 ActiveX 按鈕** 到 Word 檔案的核心。

## 如何設定按鈕尺寸

過小或位置不正確的按鈕會顯得不專業。您可以透過控制項的屬性調整其寬度、高度與座標。

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

這四行程式碼可靠地說明了 **如何設定按鈕尺寸**。數值以點 (pt) 為單位 (1 pt = 1/72 英吋)，與 Word 內部的測量系統相同。

## 設定按鈕標題

按鈕上顯示的文字由 `Caption` 屬性控制。設定清晰的標籤可提升可用性。

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

您可以將 `"Click Me"` 替換為任何符合應用程式需求的字串，例如 `"Submit"` 或 `"Generate Report"`。

## 儲存並驗證 Word 檔案

最後，將文件寫入磁碟。檔案將包含空白頁面以及剛剛插入的 ActiveX 按鈕。

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

執行程式後，於 Microsoft Word 開啟 `output/CommandButton.docx`。您應該會看到一個單頁，按鈕位於您指定的座標。於 Word 中點擊該按鈕會觸發預設的 ActiveX 行為（通常不會執行任何操作，除非您附加了巨集）。

### 預期輸出

- 一個名為 `CommandButton.docx` 的檔案，位於 `output` 資料夾中。
- 文件包含一個空白頁面。
- 一個 ActiveX **CommandButton** 顯示於 (100 pt, 150 pt) 位置，尺寸為 120 pt × 30 pt，標題為 “Click Me”。

## 完整、可執行的範例

以下是完整的來源檔案，您可以複製到 IDE 中。已包含所有必要的匯入，且程式碼遵循上述逐步說明的結構。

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

## 常見問題與邊緣案例

| Question | Answer |
|----------|--------|
| **按鈕能在所有版本的 Word 上運作嗎？** | CommandButton 是傳統的 ActiveX 控制項，受 Windows 桌面版 Word 支援。它不會出現在 macOS 版 Word 或 Word Online 中。 |
| **我能以程式方式加入點擊處理巨集嗎？** | Aspose.Words 不會嵌入 VBA 程式碼。您必須在文件產生後，手動或透過 Word 物件模型加入巨集。 |
| **如果需要不同類型的控制項該怎麼辦？** | 將 `Forms2OleControlType.COMMAND_BUTTON` 替換為其他列舉值，例如 `CHECK_BOX` 或 `OPTION_BUTTON`。 |
| **如何變更按鈕的字型或顏色？** | 在 `Forms2OleControl` 物件上使用 `setFontName`、`setFontSize` 與 `setForeColor` 方法。 |
| **有沒有方法將按鈕插入現有文件？** | 使用 `new Document("Existing.docx")` 載入現有檔案，然後依照相同的插入步驟操作。 |

## 往後步驟

- 探索 **create word document java** 技術，以加入表格、圖片與樣式化文字。
- 將按鈕與 VBA 巨集結合，讓使用者點擊時執行自訂動作。
- 使用 Aspose.Words 的合併列印功能，產生包含 ActiveX 控制項的個人化信件。
- 若需跨平台解決方案，可考慮使用內容控制項（`StructuredDocumentTag`）取代 ActiveX，因其在 Word 網頁版中受支援。

---

透過本教學，您現在已了解如何 **建立空白 Word 文件**、**插入 ActiveX 指令按鈕**，以及使用 Java **設定按鈕尺寸**。此方法適用於任何近期的 JDK，讓您能完整程式化控制 Word 檔案，實現報告、表單與互動範本的自動化文件產生。

## 接下來該學什麼？

以下教學涵蓋與本指南緊密相關的主題，建立於本教學示範的技巧之上。每個資源皆提供完整可運作的程式碼範例與逐步說明，協助您精通其他 API 功能，並在專案中探索替代實作方式。

- [在 Java 中建立空白 Word 文件並加入 ActiveX 按鈕](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [如何在 Word 文件中使用 Java 插入指令按鈕](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [如何使用 Aspose.Words for Java 建立空白 Word 文件](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}