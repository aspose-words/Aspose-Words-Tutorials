---
category: general
date: 2026-12-01
description: 在 Python 中建立空白 Word 文件，然後學習如何為形狀加入陰影、套用陰影效果，並調整陰影不透明度，以製作精緻的文件。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to add shadow
- add shadow to shape
- apply shadow effect
- change shadow opacity
language: zh-hant
lastmod: 2026-12-01
og_description: 使用 Python 建立空白 Word 文件，然後為形狀加入陰影、套用陰影效果，並調整陰影不透明度，以製作精緻的文件。
og_image_alt: Illustration of create blank word document with a shape featuring a
  shadow effect
og_title: 在 Python 中建立空白 Word 文件並為形狀添加陰影
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Create blank word document in Python, then learn how to add shadow
    to a shape, apply shadow effect, and change shadow opacity for polished documents.
  headline: Create blank word document and add shadow to shape in Python
  type: TechArticle
tags:
- Aspose.Words
- Python
- Word automation
- Shadow effect
title: 在 Python 中建立空白 Word 文件並為形狀添加陰影
url: /zh-hant/python/images-shapes/create-blank-word-document-and-add-shadow-to-shape-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 Python 中建立空白 Word 文件並為形狀添加陰影

如果您需要 **建立空白 Word 文件**（使用 Aspose.Words for Python），本指南將一步步示範確切的操作流程。您還會學會 **如何為形狀添加陰影**、**套用陰影效果**，以及 **變更陰影不透明度**，讓文件看起來更專業。

空白文件是所有 Word 自動化任務的畫布。完成本教學後，您將能產生一個空的 `.docx`、插入形狀，並以幾行 Python 程式碼自訂其陰影外觀。

## 需要的環境

在開始之前，請確保您已具備：

* Python 3.8 或更新版本。
* `aspose-words` 套件（`pip install aspose-words`）。
* 具備基本的 Python 程式撰寫經驗。
* 您慣用的 IDE 或文字編輯器。

上述前置條件可確保程式碼在不需額外設定的情況下順利執行。

## 建立空白 Word 文件 – 初始設定

第一步是實例化一個空的 `Document` 物件。此物件代表一個完全空白的 Word 檔案，之後您可以自行加入內容。

```python
import aspose.words as aw

# Step 1: Create a new blank document
doc = aw.Document()
```

`aw.Document()` 會在記憶體中建立一個沒有段落、表格或圖形的 `.docx` 檔案。從乾淨的畫布開始，可確保您之後加入的任何格式完全受控。

## 向文件中加入圖形

陰影只能套用在繪圖物件上。此處我們在第一頁插入一個簡單的矩形圖形。

```python
# Step 2: Insert a rectangle shape
builder = aw.DocumentBuilder(doc)
builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)  # width=100pt, height=50pt
```

`DocumentBuilder` 提供便利的 API 來插入物件。該圖形會成為文件節點樹的第一個子節點，這是後續取得圖形所必須的前置條件。

## 如何為圖形添加陰影

現在我們定位剛才加入的圖形，並啟用其陰影。`ShadowFormat` 物件負責控制陰影的所有視覺屬性。

```python
# Step 3: Retrieve the first shape (index 0) and make the shadow visible
shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
shadow = shape.shadow_format
shadow.visible = True
```

將 `visible` 設為 `True` 即可開啟陰影。若文件中沒有圖形，`get_child` 會拋出錯誤；因此在呼叫此方法前，請先確保圖形已存在（如前一步所示）。

## 套用陰影效果設定

陰影的外觀由偏移量、模糊半徑與顏色決定。調整這些數值即可模擬真實光源的效果。

```python
# Step 4: Configure shadow appearance
shadow.offset_x = 5          # Horizontal offset in points
shadow.offset_y = 5          # Vertical offset in points
shadow.blur = 3              # Blur radius – larger values create softer edges
shadow.color = aw.drawing.Color.black
```

* `offset_x` 與 `offset_y` 會相對於圖形移動陰影的位置。
* `blur` 決定陰影邊緣的模糊程度。
* `color` 讓您選擇任意 RGB 顏色；黑色是常見的預設值。

以上參數共同構成 **套用陰影效果** 的核心邏輯，足以應付大多數文件需求。

## 變更陰影不透明度以微調外觀

不透明度決定陰影的透明程度。`0` 代表完全透明，`1` 代表完全不透明。

```python
# Step 5: Adjust shadow transparency
shadow.opacity = 0.5   # 50 % opacity – semi‑transparent shadow
```

透過調整 `opacity`，您可以製作細膩的深度感或大膽的戲劇性陰影。此步驟即完成 **變更陰影不透明度** 的教學內容。

## 儲存文件

完成陰影設定後，將文件寫入磁碟。您可以在 Microsoft Word 中開啟產生的檔案，以驗證效果。

```python
# Step 6: Save the document
output_path = "ShadowShape.docx"
doc.save(output_path)
print(f"Document saved to {output_path}")
```

當您開啟 *ShadowShape.docx* 時，會看到一個空白頁面，裡面有一個矩形，陰影呈現柔和、半透明，且在兩個方向上各偏移 5 pt。

![Result of create blank word document with a shape featuring a shadow effect](https://example.com/placeholder-image.png){: .center-image alt="建立空白 Word 文件並為形狀添加陰影效果的結果"}

*上圖顯示最終輸出：一個帶有可見陰影的矩形圖形。*

## 完整可執行範例

將所有步驟整合，即可得到一個可直接執行的完整腳本。

```python
import aspose.words as aw

def create_document_with_shadow(output_path: str):
    # Create a blank document
    doc = aw.Document()

    # Insert a rectangle shape
    builder = aw.DocumentBuilder(doc)
    builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)

    # Retrieve the shape and enable shadow
    shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
    shadow = shape.shadow_format
    shadow.visible = True

    # Configure shadow appearance
    shadow.offset_x = 5
    shadow.offset_y = 5
    shadow.blur = 3
    shadow.color = aw.drawing.Color.black

    # Change shadow opacity
    shadow.opacity = 0.5

    # Save the document
    doc.save(output_path)
    print(f"Document saved to {output_path}")

if __name__ == "__main__":
    create_document_with_shadow("ShadowShape.docx")
```

**預期結果：** 產生名為 *ShadowShape.docx* 的檔案，內含單一頁面，頁面上有一個矩形，其陰影不透明度為 50%，模糊，且在兩個方向上各偏移 5 pt。

## 常見問題與最佳實踐

* **圖形是否存在：** 必須先加入圖形，才能存取其 `shadow_format`。若嘗試取得不存在的圖形，會拋出 `ValueError`。
* **單位說明：** 偏移量與模糊值以點 (pt) 為單位 (1 pt = 1/72 in)。請依最終文件版面調整數值。
* **效能考量：** 為大量圖形啟用陰影會增加檔案大小。建議僅在標題或說明性圖形上使用。
* **顏色一致性：** 若文件使用企業色系，請將 `shadow.color` 設為相同的調色盤顏色，以維持視覺統一。

## 結論

現在您已掌握如何在 Python 中 **建立空白 Word 文件**、**為圖形添加陰影**、**套用陰影效果**，以及 **變更陰影不透明度**，以打造精緻的視覺風格。完整範例示範了最小且可行的工作流程，您可依此擴充至多圖形、漸層陰影，或根據使用者輸入動態調整不透明度等更複雜的情境。

### 接下來可以做什麼？

* 探索 **為不同 ShapeType**（例如 `ELLIPSE`、`CLOUD`）加入陰影的方式。
* 將陰影與其他格式化選項（如斜角或反射）結合使用。
* 自動化批次處理既有文件，為報告套件加入一致的陰影樣式。

歡迎自行調整參數，將此技巧整合到您自己的文件產生流程中。祝開發順利！

## 接下來該學什麼？

以下教學與本指南緊密相關，能進一步深化您對 API 的運用，並提供完整範例與逐步說明，協助您在專案中探索其他實作方式。

- [Create Blank Word Document and Add Shadow to Shape – Full Python Guide](/words/english/python-net/images-shapes/create-blank-word-document-and-add-shadow-to-shape-full-pyth/)
- [How to add shadow to a Word shape using Python](/words/english/python-net/images-shapes/how-to-add-shadow-to-a-word-shape-using-python/)
- [Add Shadow to Shape in Word with Python – Complete Guide](/words/english/python-net/images-shapes/add-shadow-to-shape-in-word-with-python-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}