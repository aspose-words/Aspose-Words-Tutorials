---
category: general
date: 2026-12-01
description: 使用 Python 匯出 Word 方程式為 LaTeX。本指南說明如何將 Word 另存為 txt，並高效地將 Word 數學公式轉換為
  LaTeX。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export word equations latex
- save word as txt
- convert word math latex
- save document plain text
language: zh-hant
lastmod: 2026-12-01
og_description: 使用 Python 匯出 Word 方程式為 LaTeX。學習如何將 Word 儲存為 txt，並在三個步驟內將 Word 數學式轉換為
  LaTeX。
og_image_alt: Screenshot of Python code exporting Word equations to LaTeX
og_title: 使用 Python 將 Word 方程式匯出為 LaTeX – 快速指南
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Export Word equations to LaTeX using Python. This guide shows how to
    save Word as txt and convert Word math LaTeX efficiently.
  headline: Export Word equations to LaTeX using Python
  type: TechArticle
tags:
- Aspose.Words
- Python
- LaTeX
title: 使用 Python 匯出 Word 方程式至 LaTeX
url: /zh-hant/python/document-conversion/export-word-equations-to-latex-using-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 將 Word 方程式匯出為 LaTeX（使用 Python）

如果你需要 **export Word equations to LaTeX**，本 Python 教學會示範如何在三個簡單步驟內完成。你亦會學習如何 **save Word as txt** 以及 **convert Word math LaTeX**，而無需離開開發環境。

本指南涵蓋將包含 Office Math 物件的 `.docx` 檔案轉換為純文字 `.txt` 檔案的全部需求，且每個方程式皆以有效的 LaTeX 程式碼呈現。無需手動複製貼上，亦無需外部轉換工具——只需使用 Aspose.Words for Python 函式庫。

## 需要的環境

- Python 3.8 或更新版本  
- `aspose-words` 套件（`pip install aspose-words`）  
- 含有至少一個方程式的 Word 文件（`.docx`）  
- 對輸出目錄的寫入權限  

具備上述前置條件可確保腳本執行時不會出現權限錯誤或缺少相依性例外。

## Export Word equations to LaTeX – 第一步：載入文件

第一步是載入來源 Word 檔案。Aspose.Words 會讀取完整的文件結構，包括隱藏的 Office Math 物件，讓後續的匯出步驟能存取每個方程式。

```python
import aspose.words as aw

# Replace the path with the location of your .docx file
source_path = "YOUR_DIRECTORY/equations.docx"
doc = aw.Document(source_path)

print(f"Document loaded: {source_path}")
```

*Why this matters*：載入文件會建立一個記憶體中的表示 (`aw.Document`)，保留原始格式與方程式的中繼資料。若沒有此物件，函式庫將無法將 Office Math 轉換為 LaTeX。

## Save Word as txt with LaTeX‑formatted equations

接下來，設定 `TxtSaveOptions` 以告訴 Aspose.Words 將每個 `OfficeMath` 元素匯出為 LaTeX。`office_math_export_mode` 屬性接受多種值；`LATEX` 會產生大多數科學出版流程所需的精確語法。

```python
# Configure TXT save options
txt_opts = aw.saving.TxtSaveOptions()
txt_opts.office_math_export_mode = aw.saving.OfficeMathExportMode.LATEX

# Define the output file name
output_path = "YOUR_DIRECTORY/out.txt"

# Save the document as plain text; equations become LaTeX strings
doc.save(output_path, txt_opts)

print(f"File saved as plain text with LaTeX equations: {output_path}")
```

*Why this matters*：將 `office_math_export_mode` 設為 `LATEX` 可確保產生的 `.txt` 檔案包含 LaTeX 標記，例如 `\frac{a}{b}`，而非預設的 Unicode 或 MathML 表示。此步驟直接 **save document plain text**，同時保留數學意義。

## Convert Word math to LaTeX 並驗證輸出

儲存後，你可能想檢查產生的檔案，以確認方程式已正確轉換。以下程式碼會重新讀取檔案並印出前幾行，對於除錯大型文件相當有用。

```python
# Verify the output (optional but recommended)
with open(output_path, "r", encoding="utf-8") as f:
    lines = f.readlines()

print("\n--- First 10 lines of the exported file ---")
for line in lines[:10]:
    print(line.rstrip())
```

*Why this matters*：驗證輸出可協助你在開發週期早期捕捉邊緣案例——例如包含未支援符號或自訂巨集的方程式。若方程式在 LaTeX 編譯器中無法正確呈現，你可以調整來源 Word 內容或預先處理 `.txt` 檔案。

### 處理常見的邊緣案例

| Situation | Recommended approach |
|-----------|----------------------|
| 文件中不含任何方程式 | 腳本仍會建立純文字檔；若 `doc.get_child_nodes(aw.NodeType.OFFICE_MATH, True).count == 0`，可跳過匯出步驟。 |
| 方程式使用 LaTeX 無法辨識的自訂符號 | 匯出後使用簡單的字串取代迴圈替換這些符號（例如 `line.replace('α', r'\alpha')`）。 |
| 輸出目錄不存在 | 在呼叫 `doc.save` 前，使用 `os.makedirs(os.path.dirname(output_path), exist_ok=True)` 建立目錄。 |
| 需要 MathML 而非 LaTeX | 將 `txt_opts.office_math_export_mode = aw.saving.OfficeMathExportMode.MATHML` 變更為 MathML。 |

**Pro tip**：若計畫批次處理多個文件，請保持 `TxtSaveOptions` 物件可重複使用。只建立一次即可減少開銷，並確保匯出設定一致。

## 完整腳本 – 可直接執行

以下是結合上述所有步驟的完整可執行 Python 程式。將其複製到名為 `export_word_eq_to_latex.py` 的檔案中，並使用 `python export_word_eq_to_latex.py` 執行。

```python
import os
import aspose.words as aw

def export_word_equations_to_latex(source_docx: str, output_txt: str) -> None:
    """
    Loads a Word document, exports all Office Math objects as LaTeX,
    and saves the result as a plain‑text file.
    """
    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_txt), exist_ok=True)

    # Step 1: Load the Word document containing equations
    doc = aw.Document(source_docx)
    print(f"Document loaded: {source_docx}")

    # Step 2: Set up TXT save options to export equations as LaTeX
    txt_opts = aw.saving.TxtSaveOptions()
    txt_opts.office_math_export_mode = aw.saving.OfficeMathExportMode.LATEX

    # Step 3: Save the document as a plain‑text file with LaTeX‑formatted equations
    doc.save(output_txt, txt_opts)
    print(f"File saved as plain text with LaTeX equations: {output_txt}")

    # Optional verification
    with open(output_txt, "r", encoding="utf-8") as f:
        lines = f.readlines()
    print("\n--- First 10 lines of the exported file ---")
    for line in lines[:10]:
        print(line.rstrip())

if __name__ == "__main__":
    # Update these paths to match your environment
    source_path = "YOUR_DIRECTORY/equations.docx"
    output_path = "YOUR_DIRECTORY/out.txt"

    export_word_equations_to_latex(source_path, output_path)
```

執行腳本後會產生一個檔案（`out.txt`），其中包含原始 Word 文字以及以 LaTeX 呈現的每個方程式。你現在可以直接將此檔案輸入 LaTeX 編譯器、靜態網站產生器，或任何後續處理管線。

## 結論

現在你已了解如何使用 Python **export Word equations to LaTeX**、如何 **save Word as txt**，以及如何在 **saving document plain text** 的同時 **convert Word math LaTeX**。這個「載入、設定、儲存」的三步工作流程涵蓋最常見的情境，並提供處理邊緣案例的技巧。

接下來，可探索以下相關主題：

- **Batch processing multiple Word files**（在迴圈中 `convert word math latex`）  
- **Embedding the exported LaTeX into a larger LaTeX project**（將 `save document plain text` 作為報告的一部份）  
- **Customizing equation rendering**（例如加入 LaTeX 套件或巨集）  

歡迎自行試驗程式碼、調整路徑，或將此邏輯整合至更大的自動化流程。若你覺得本指南對你有幫助，請與同事分享或為託管範例程式碼的倉庫加星。祝開發愉快！

## 接下來該學什麼？

以下教學涵蓋與本指南技術緊密相關的主題，並在此基礎上延伸。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助你精通更多 API 功能，並在自己的專案中探索其他實作方式。

- [save docx as txt – Export Word Math to LaTeX with Python](/words/english/python-net/document-conversion/save-docx-as-txt-export-word-math-to-latex-with-python/)
- [Convert docx to txt and export Word equations to LaTeX](/words/english/python-net/document-conversion/convert-docx-to-txt-and-export-word-equations-to-latex/)
- [Save Document as TXT – Export Word Math to LaTeX with Aspose.Words](/words/english/python-net/document-conversion/save-document-as-txt-export-word-math-to-latex-with-aspose-w/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}