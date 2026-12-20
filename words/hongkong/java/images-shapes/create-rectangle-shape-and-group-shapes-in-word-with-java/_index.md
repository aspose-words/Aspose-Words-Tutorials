---
category: general
date: 2026-12-20
description: 使用 Java 在 Word 文件中建立矩形形狀，然後在 Word 中將形狀群組，加入線條形狀，設定填充顏色，並設定線條顏色。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create rectangle shape
- group shapes in word
- add line shape
- set fill color
- set line color
language: zh-hant
lastmod: 2026-12-20
og_description: 使用 Java 在 Word 文件中建立矩形形狀，然後在 Word 中將形狀群組，加入線條形狀，設定填色，並設定線條顏色。
og_image_alt: Screenshot of a Word document containing a grouped rectangle and line
  shape created with Java
og_title: 使用 Java 在 Word 中建立矩形形狀並群組形狀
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
title: 使用 Java 在 Word 中建立矩形形狀並將形狀群組
url: /zh-hant/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 使用 Java 在 Word 中建立矩形形狀並將形狀分組

如果您需要在 Word 文件中使用 Java **建立矩形形狀**，本指南將逐步說明。您還將學習 **在 Word 中分組形狀**、**新增線條形狀**、**設定填充顏色** 以及 **設定線條顏色**——全部於一個可執行的範例中完成。

以程式方式操作 Word 常常感覺像在處理許多小物件。本教學透過逐步說明，從初始化文件到儲存最終檔案，消除猜測的過程。完成後，您將得到一個包含矩形與線條、且皆包在 `GroupShape` 內的 `.docx` 檔案。

## 前置條件

* 已安裝 Java 17（或任何較新的 JDK）。
* 已將 Aspose.Words for Java 函式庫加入專案（Maven Central 坐標：`com.aspose:aspose-words:23.12`）。
* 具備 Java 語法與物件導向程式設計的基本概念。

不需要額外工具；程式碼可在任何支援 Java 的平台上執行。

## 步驟 1：使用 DocumentBuilder 建立矩形形狀

第一步是建立空白文件並插入矩形。此矩形稍後會成為分組形狀的一部分。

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

*此步驟的重要性：* `DocumentBuilder` 提供高階 API，可直接將物件插入文件流程。先建立 `GroupShape` 可確保矩形與線條共用相同座標空間，使之後的定位更可預測。

## 步驟 2：使用 GroupShape 在 Word 中分組形狀

`GroupShape` 如同畫布，可容納多個子形狀。將矩形加入群組可保持組織性，並允許整體變換（例如同時移動兩個形狀）。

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

*提示：* 調整 `setLeft` 與 `setTop` 以在群組內精確定位矩形。

## 步驟 3：將線條形狀加入群組

現在我們插入一條與矩形共用相同座標系統的線條。此示範如何 **新增線條形狀** 到分組集合中。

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

*此方法可行的原因：* 線條的視覺外觀由寬度與 `LineFormat` 屬性決定，而非高度。將高度設為 `0`，線條即可保持完全水平。

## 步驟 4：設定矩形的填充顏色

未設定填充的矩形在白色頁面上會看不見。使用 **set fill color** 讓它顯眼。

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*實務說明：* `java.awt.Color` 提供多種預定義顏色。亦可使用 `new Color(r, g, b)` 建立自訂顏色。

## 步驟 5：設定線條的顏色

同樣地，線條需要描邊顏色才能看見。此步驟示範 **set line color**。

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*提示：* `LineFormat` 不僅控制顏色，還可設定虛線樣式、粗細與端點形狀。可自行探索 `setWeight`、`setDashStyle` 等，以獲得更豐富的視覺效果。

## 步驟 6：儲存含有分組形狀的文件

最後，將文件寫入磁碟。產生的檔案包含矩形與線條，兩者皆位於同一個群組內。

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**預期結果：** 在 Microsoft Word 中開啟 `GroupShapeDemo.docx`，會看到淡灰色的矩形與藍色的水平線，兩者可作為單一分組物件一起選取。您可以同時移動、調整大小或旋轉它們，這對以程式方式建立複雜圖表非常理想。

## 完整、可執行的範例

以下為完整程式碼，未遺漏任何部分。請將其複製到 `InsertGroupShapeDemo.java` 檔案中，加入 Aspose.Words 相依性，然後執行。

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

使用以下指令執行程式：

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

產生的 `GroupShapeDemo.docx` 會位於目前目錄。

## 常見問題與邊緣情況

| Question | Answer |
|----------|--------|
| **我可以加入超過兩個形狀嗎？** | 可以。對每個額外的形狀呼叫 `group.appendChild(yourShape)`。 |
| **如果需要旋轉群組該怎麼辦？** | 建立群組後，使用 `group.setRotationAngle(angleInDegrees)` 來旋轉整個集合。 |
| **群組大小有上限嗎？** | 群組大小由傳遞給 `insertGroupShape(width, height)` 的尺寸決定。如果形狀超出目前範圍，請增大這些數值。 |
| **如何變更矩形的邊框？** | 使用 `rectangle.getLineFormat().setColor(Color.BLACK)` 以及 `rectangle.getLineFormat().setWeight(1.0)` 來設定邊框顏色與粗細。 |
| **需要哪個版本的 Aspose.Words？** | 此程式碼適用於 Aspose.Words for Java 23.12 及以上版本；較早的版本可能有不同的方法簽名。 |

## 結論

您已學會如何在 Word 文件中使用 Java **建立矩形形狀**、**在 Word 中分組形狀**、**新增線條形狀**、**設定填充顏色** 以及 **設定線條顏色**。這個端對端的範例為您以程式方式建立更豐富的 Word 文件奠定了堅實基礎。

接下來，您可以探索：

* **將文字套用至形狀** (`Shape.setText`)。
* **使用 `ShapeType.OVAL` 或 `ShapeType.PICTURE`** 以獲得更多視覺變化。
* **將文件匯出為 PDF** (`doc.save("output.pdf", SaveFormat.PDF)`)。

歡迎自行嘗試不同的顏色、尺寸與群組變換，以符合您自己的報告或圖表產生需求。祝開發愉快！

## 接下來該學什麼？

以下教學涵蓋與本指南密切相關的主題，並在此基礎上延伸。每個資源皆包含完整可執行的程式碼範例與逐步說明，協助您精通更多 API 功能，並在自己的專案中探索替代實作方式。

- [在 Java 中新增矩形形狀並分組形狀](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [如何使用 Aspose.Words 在 Word 文件的群組形狀中建立並插入橢圓與矩形形狀](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [使用 Java 建立 Word 文件 – 隱藏形狀並設定填充顏色](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}