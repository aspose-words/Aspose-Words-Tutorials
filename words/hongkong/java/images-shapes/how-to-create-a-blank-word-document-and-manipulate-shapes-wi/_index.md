---
category: general
date: 2026-12-31
description: 學習如何使用 Java 建立空白 Word 文件、將形狀群組以及隱藏它們。本指南涵蓋 Aspose.Words 中的形狀群組與隱藏。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to hide shapes
- how to group shapes
language: zh-hant
lastmod: 2026-12-31
og_description: 使用 Java 建立空白 Word 文件、將圖形分組並隱藏。跟隨本完整教學，掌握 Aspose.Words 的圖形處理。
og_image_alt: Screenshot of a Java editor showing code that creates a blank Word document
  and groups hidden shapes
og_title: 建立空白 Word 文件並於 Java 中管理圖形 – 逐步指南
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
title: 如何使用 Java 建立空白 Word 文件並操作圖形
url: /zh-hant/java/images-shapes/how-to-create-a-blank-word-document-and-manipulate-shapes-wi/
---

# 如何使用 Java 建立空白 Word 文件並操作圖形

如果您需要 **建立空白的 Word 文件**，之後再加入自訂圖形，本教學會一步步示範。您將會看到如何將多個繪圖物件分組、隱藏整個群組，最後將結果儲存為 `.docx` 檔案——全部使用 Java 與 Aspose.Words。

除了主要目標外，我們還會說明 **如何分組圖形** 以及 **如何隱藏圖形**，使其在文件開啟時不會顯示。完成本指南後，您將擁有一段可重複使用的程式碼片段，能直接放入任何 Java 專案中。

## 先決條件

在開始之前，請確保您已具備以下條件：

| 需求 | 原因 |
|------|------|
| Java 17 或更新版本 | 最新的語言功能與更佳的效能 |
| Aspose.Words for Java 24.10（或更新版本） | 提供範例中使用的 `Document`、`DocumentBuilder`、`GroupShape` 與 `Shape` API |
| Maven 或 Gradle 建置工具 | 簡化加入 Aspose.Words 相依性 |
| 如 IntelliJ IDEA 或 Eclipse 等 IDE | 方便編譯與除錯 |

如果您使用 Maven，請將 Aspose.Words 相依性加入 `pom.xml`：

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
</dependency>
```

或在 Gradle 的 `build.gradle` 中加入：

```gradle
implementation 'com.aspose:aspose-words:24.10'
```

## 步驟 1：建立空白 Word 文件

第一步是實例化一個空的 `Document` 物件。此物件代表整個 Word 檔案，起始時不含任何內容。

```java
// Step 1: Create a new blank document and a builder to edit it
Document doc = new Document();                 // Empty .docx container
DocumentBuilder builder = new DocumentBuilder(doc); // Helper for inserting elements
```

*為什麼這很重要*：空白文件提供乾淨的畫布。`DocumentBuilder` 簡化了插入圖形、段落及其他節點的操作，無需手動瀏覽文件樹。

## 步驟 2：插入群組圖形以容納其他繪圖物件

**群組圖形**（group shape）就像容器；您加入其中的任何圖形都會一起移動與格式化。這就是 Aspose.Words 中 **如何分組圖形** 的核心。

```java
// Step 2: Insert a group shape that will contain other drawing objects
// Width = 400 points, Height = 300 points (1 point = 1/72 inch)
GroupShape group = builder.insertGroupShape(400, 300);
```

*為什麼這很重要*：當您需要將多個圖形視為單一單位時（例如，同時移動標誌與其說明文字），分組圖形非常有用。

## 步驟 3：在群組內加入矩形圖形

現在我們建立一個矩形，設定其尺寸，並將其附加到先前建立的群組中。

```java
// Step 3: Create a rectangle shape, set its size, and add it to the group
Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
rectangle.setWidth(200);   // 200 points ≈ 2.78 inches
rectangle.setHeight(100);  // 100 points ≈ 1.39 inches
group.appendChild(rectangle); // Place rectangle inside the group
```

*為什麼這很重要*：將矩形加入 `GroupShape` 後，它會繼承群組的可見性與位置。您可以使用相同的 `appendChild` 方法加入任意數量的圖形——線條、圖片、文字方塊等。

## 步驟 4：隱藏整個群組，使其在文件開啟時不可見

有時您需要儲存中繼資料或佔位圖形，這些圖形應保持隱形直至後續步驟。這正是 **如何隱藏圖形** 的核心。

```java
// Step 4: Hide the entire group so it is not visible when the document opens
group.setHidden(true);
```

*為什麼這很重要*：將 `Hidden` 設為 `true` 後，群組在 Word 使用者介面中會被標記為不可見。圖形資料仍保留於檔案中，日後可透過程式碼將其取消隱藏。

## 步驟 5：將文件儲存至磁碟

最後，將文件寫入您指定的位置。檔案中將包含已隱藏的群組圖形。

```java
// Step 5: Save the document with the group shape
String outputPath = "output/GroupShapeExample.docx";
doc.save(outputPath);
System.out.println("Document saved to " + outputPath);
```

*為什麼這很重要*：儲存會將所有變更寫入檔案。`output` 資料夾必須已存在，或可使用 `new File("output").mkdirs();` 程式碼自行建立。

## 完整、可執行的範例

將上述所有步驟整合起來，以下是一個獨立的 Java 程式，您可以直接編譯與執行。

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

**預期輸出**

當您在 Microsoft Word 中開啟 `GroupShapeExample.docx` 時，文件會顯示完全空白，因為群組圖形已被隱藏。若使用 Word 的「選取窗格」(`Home → Editing → Select → Selection Pane…`) 檢視檔案，會看到名為「GroupShape」的隱藏群組。取消勾選眼睛圖示即可顯示矩形。

## 常見問題與邊緣案例處理

| 問題 | 答案 |
|------|------|
| *我可以稍後取消隱藏群組嗎？* | 可以。透過 `doc.getChildNodes(NodeType.GROUP_SHAPE, true)` 取得群組，然後呼叫 `setHidden(false)`。 |
| *如果需要在同一群組中放入多個圖形怎麼辦？* | 對每個額外的圖形呼叫 `group.appendChild(otherShape)`。所有子圖形會共享群組的可見性與變形。 |
| *隱藏旗標會影響列印嗎？* | 預設情況下，隱藏的圖形 **不會** 被列印，這與 Word 的行為一致。 |
| *當存在大量隱藏群組時會有效能影響嗎？* | 影響很小。隱藏節點仍屬於文件樹的一部份，但不會顯著增加渲染時間。 |
| *我可以為群組設定其他屬性（例如旋轉）嗎？* | 當然可以。使用 `group.setRotation(double angle)` 或 `group.setLeft(double x)`、`group.setTop(double y)` 來重新定位或旋轉整個群組。 |

## 專業提示

- **使用具描述性的名稱**：為群組指定有意義的名稱（例如 `group.setName("LogoGroup")`），以便日後更容易取得。
- **批次隱藏/取消隱藏**：若需同時切換多個群組的可見性，可遍歷它們一次性設定 `Hidden`，以減少 API 呼叫次數。
- **結合書籤使用**：將隱藏群組與書籤配合，可建立可互動的範本，依使用者輸入以程式方式顯示。

## 後續步驟

既然您已掌握 **建立空白 Word 文件**、**如何分組圖形** 以及 **如何隱藏圖形**，接下來可以探索：

- 將圖片加入群組圖形（`ShapeType.IMAGE`）。
- 為圖形套用邊框與填色，以提升視覺效果。
- 以程式方式使用 **Selection Pane** 列出所有隱藏物件。
- 將產生的 `.docx` 轉換為 PDF，同時保留隱藏元素（使用 `doc.save("output.pdf")`）。

這些延伸功能讓您能打造複雜的文件範本、自動化報告產生器，以及動態的 Word 為基礎的 UI 元件。

---

*您已學會如何使用 Java 建立空白 Word 文件、分組繪圖物件、隱藏它們，並儲存檔案。歡迎將程式碼套用於自己的自動化情境，並在留言中分享您的成果！*

## 接下來該學什麼？

以下教學涵蓋與本指南密切相關的主題，並在此基礎上延伸。每篇資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通更多 API 功能，並在自己的專案中探索替代實作方式。

- [如何使用 Java 建立空白 Word 文件並分組圖形](/words/zh-hant/java/images-shapes/how-to-create-a-blank-word-document-and-group-shapes-in-java/)
- [如何在 Word 文件的群組圖形中建立並插入橢圓與矩形圖形（使用 Aspose.Words）](/words/zh-hant/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [以程式方式建立 Word 文件、加入並隱藏圖形（使用 Java 與 Aspose.Words）](/words/zh-hant/java/images-shapes/create-word-document-programmatically-and-add-a-shape-in-jav/)