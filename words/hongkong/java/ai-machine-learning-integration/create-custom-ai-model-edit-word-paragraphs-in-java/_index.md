---
category: general
date: 2026-12-22
description: 學習如何在 Java 中使用 Aspose.Words 建立自訂 AI 模型、整合本地 LLM，並編輯 Word 段落，使文字更正式或取代段落內容。
draft: false
keywords:
- create custom ai model
- integrate local llm
- how to edit paragraph
- how to make text formal
- rewrite word paragraph
- replace paragraph text
lastmod: 2026-12-22
og_description: 學習如何在 Java 中使用 Aspose.Words 建立自訂 AI 模型、整合本地 LLM，並編輯 Word 段落，使文字更正式或取代段落內容。
og_image_alt: Diagram showing Java code editing a Word paragraph with a custom AI
  model
og_title: 在 Java 中建立自訂 AI 模型以編輯 Word 段落
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to create a custom AI model in Java with Aspose.Words, integrate
    a local LLM, and edit Word paragraphs to make text more formal or replace paragraph
    text.
  headline: Create custom AI model to edit Word paragraphs in Java
  type: TechArticle
- questions:
  - answer: Yes, just point `AiModelEndpoint` at `http://localhost:8000/v1`.
    question: Can I use a local LLM?
  - answer: No, a local server works offline after it’s started.
    question: Do I need an internet connection?
  - answer: Version 23.9 or newer.
    question: Which Aspose.Words version is required?
  - answer: The paragraph style stays intact because we replace only the text runs.
    question: Will formatting be preserved?
  - answer: Under a minute for a typical 200‑word paragraph on a modern laptop.
    question: How long does the demo take?
  type: FAQPage
tags:
- custom AI model
- Aspose.Words
- Java AI integration
- Word paragraph editing
title: 在 Java 中建立自訂 AI 模型以編輯 Word 段落
url: /zh-hant/java/ai-machine-learning-integration/create-custom-ai-model-edit-word-paragraphs-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 建立自訂 AI 模型 – 在 Java 中編輯 Word 段落

是否曾需要 **create custom AI model** 來潤飾 Word 檔案中的段落？也許你有一批合約聽起來有點太隨意，你希望只用一行程式碼就能讓文字更正式。好消息是，你完全可以做到——不需要外部服務，也不需要龐大的 SDK，只要 Aspose.Words for Java 和一個相容 OpenAI 的端點。

在本教學中，我們將逐步說明如何 **create custom AI model**、將其連接到本機 LLM 伺服器，然後使用它將 *replace paragraph text* 為更正式的版本。完成後，你將擁有一個可執行的 Java 程式，能 **edit paragraph with AI**，重新寫入 Word 段落，並將結果儲存回磁碟。沒有多餘的說明，只有可直接複製貼上的實用解決方案。

> **需要的環境**  
> • Java 17 或更新版本（程式碼可在較舊版本編譯，但 17 為最佳選擇）  
> • Aspose.Words for Java 23.9（或最新版本）  
> • 執行中的 OpenAI‑compatible LLM 伺服器（例如 Ollama、LocalAI），監聽於 `http://localhost:8000/v1`  
> • 一個放在你可控制資料夾中的輸入 Word 文件（`input.docx`）  

如果你在想 *why bother building a custom model* 為何要自行建立模型而不是直接呼叫 OpenAI，答案是彈性：你可以自行控制端點，無需更改程式碼即可切換模型，且可將 API 金鑰保留在來源碼庫之外。讓我們開始吧。

## 快速回答

- **我可以使用本機 LLM 嗎？** 是的，只需將 `AiModelEndpoint` 指向 `http://localhost:8000/v1`。  
- **我需要網際網路連線嗎？** 不需要，本機伺服器啟動後即可離線運作。  
- **需要哪個版本的 Aspose.Words？** 版本 23.9 或更新。  
- **格式會被保留嗎？** 段落樣式會保持不變，因為我們只替換文字 run。  
- **示範需要多久？** 在現代筆記型電腦上，對於一般 200 字的段落，耗時不到一分鐘。  

## 什麼是 create custom AI model？

`create custom AI model` 指的是設定 Aspose.Words 呼叫你自行託管的外部 OpenAI‑compatible 語言模型。這讓你能在不將資料傳送至第三方雲端服務的情況下執行 AI 驅動的編輯，全面掌控隱私、延遲與模型版本，同時保持整合的簡易性。

## 為何使用本機 LLM 編輯 Word 段落？

使用本機 LLM 可讓你全面掌控資料隱私、延遲與模型版本。Aspose.Words 能與任何遵循 OpenAI chat schema 的端點通訊，因此只需更改一個 URL 與 API 金鑰，即可在 Ollama 與 Azure OpenAI 之間切換。

## 建立自訂 AI 模型 – 設定與配置

首先，我們需要告訴 Aspose.Words 我們的 LLM 位於何處。`AiModelEndpoint` 類別保存 URL 與可選的 API 金鑰。由於我們使用本機伺服器，金鑰可以是空字串，但此參數仍為必填。

**直接答案：** 定義一個 `AiModelEndpoint`，使用本機伺服器 URL 並將 API 金鑰設為空字串；此物件告訴 Aspose.Words 所有 AI 請求的發送位置。

`AiModelEndpoint` 是一個簡單的容器，用於儲存 AI 服務的端點位址與驗證令牌。  
```java
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required
```

> **小技巧：** 如果你改為使用託管模型（例如 Azure OpenAI），只需更改 URL 與金鑰——不需要其他程式碼變更。

## 載入 Word 文件

現在我們將來源檔案載入記憶體。`Document` 能讀取 `.docx`、`.doc`、`.rtf` 以及其他多種格式，但在此範例中我們僅使用 `.docx`。

**直接答案：** 建立一個指向 `input.docx` 路徑的 `Document` 物件；Aspose.Words 會將檔案載入可操作的物件模型。

`Document` 是 Aspose.Words 的最高層物件，代表記憶體中的單一 Word 檔案。  
```java
        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");
```

請確保 `YOUR_DIRECTORY` 指向真實的資料夾；否則會拋出 `FileNotFoundException`。在實務應用中，你可能會將路徑作為命令列參數傳入，或從設定檔讀取。

## 初始化自訂 AI 模型

我們建立一個類型為 `CUSTOM` 的 `AiModel`，並將先前定義的端點傳入。這告訴 Aspose.Words 所有 AI 呼叫皆透過我們自己的伺服器路由。

**直接答案：** 使用 `AiModelType.CUSTOM` 與先前建立的 `AiModelEndpoint` 來建構 `AiModel`；Aspose.Words 會在每次 `editText` 呼叫時使用此模型。

`AiModel` 封裝模型類型、端點與可選的模型名稱，讓 Aspose.Words 能產生正確的 JSON 載荷給 LLM。  
```java
        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);
```

`AiModel` 代表 Aspose.Words 與語言服務通訊時使用的 AI 模型設定。

## 取得並重新寫入第一段落

這裡就是實際 **make text more formal** 的地方。我們取得第一段落，將其原始文字與提示傳送給模型，並接收編輯後的版本。

**直接答案：** 使用提示 “Make it more formal” 呼叫 `editText` 處理第一段落的文字；此方法會回傳 LLM 的修訂字串。

`editText` 會將類似 `{ "model": "...", "messages": [{ "role":"user", "content":"<text>\nMake it more formal"}] }` 的 JSON 載荷傳送至設定的端點，並回傳模型的回覆。  
```java
        // Step 4: Retrieve the first paragraph and ask the model to rewrite it
        Paragraph firstParagraph = document.getFirstSection()
                                            .getBody()
                                            .getParagraphs()
                                            .get(0);
        String rewrittenText = llmModel.editText(
                firstParagraph.getText(),
                "Make it more formal");
```

`editText` 將段落文字傳送至 AI 模型，並以純文字字串回傳修訂內容。

> **為什麼會有效：** LLM 看到原始段落與指示，然後回傳修訂後的文字。

## 替換原始段落內容

現在我們在 Word 物件模型中 **replace paragraph text**。我們會清除所有現有的 run（低階文字片段），並插入包含 AI 產生字串的新 `Run`。

**直接答案：** 從段落中移除所有現有的 `Run` 物件，然後新增一個包含 AI 產生文字的 `Run`，以保留段落的樣式。

`Run` 代表具有相同格式的連續字元。透過在現有 `Paragraph` 內建立新 `Run`，即可在交換文字的同時保留原始樣式。  
```java
        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));
```

`Run` 是段落內具有統一格式的文字片段。

請小心不要呼叫 `firstParagraph.setText()`——此方法會剝除所有格式。使用 `Run` 可在交換實際字元時保留段落的樣式（標題、項目符號等）。

## 儲存編輯後的文件

最後，我們將修改後的文件寫回磁碟。你可以覆寫原始檔案，或如本例所示，建立全新副本。

**直接答案：** 呼叫 `document.save("output.docx")` 以寫入變更；Aspose.Words 會自動處理所有格式轉換。

`Document.save` 會根據檔案副檔名判斷輸出格式，因此傳入 “output.docx” 會寫出 Word 檔案。  
```java
        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

當你開啟 `output.docx` 時，應會看到第一段落的語氣已變得相當正式。如果 LLM 未完全遵循指示，你可以微調提示或嘗試不同的模型版本。

## 完整範例

以下是完整程式碼——將其複製到 `LlmDemo.java`，調整路徑後，以 `javac` + `java` 執行。

**直接答案：** 完整範例將端點設定、文件載入、AI 模型初始化、文字編輯與儲存整合於單一 `main` 方法中。

```java
import com.aspose.words.*;
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required

        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");

        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);

        // Step 4: Retrieve the first paragraph and ask the model to rewrite it
        Paragraph firstParagraph = document.getFirstSection()
                                            .getBody()
                                            .getParagraphs()
                                            .get(0);
        String rewrittenText = llmModel.editText(
                firstParagraph.getText(),
                "Make it more formal");

        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));

        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

**預期輸出：** 開啟 `output.docx` 後，你會看到原始段落已被轉換。例如，隨意的句子 “We’ll get the thing done soon.” 可能會變成 “We shall complete the task promptly.” 具體用詞取決於你使用的模型。

## 常見問題與邊緣案例

### 如果我的文件有多個節？

上述程式碼僅處理 *first* 節的 *first* 段落。若要在整個檔案中 **edit paragraph with AI**，請遍歷 `document.getSections()`，再遍歷每個 `section.getBody().getParagraphs()`。記得跳過空段落，否則 LLM 會收到空字串而無回應。

### 如何處理超過 token 限制的大段落？

大多數 LLM 的輸入上限約為 4 000 token。若段落異常長，請在呼叫 `editText` 前將其切分為較小的區塊。你可以重複使用相同的 `AiModel` 實例；只需注意本機伺服器的速率限制。切分可確保每個請求皆在模型的 token 窗口內，避免截斷錯誤。

### 我可以使用不同的指示，例如 “summarize” 或 “translate to French” 嗎？

絕對可以。`editText` 的第二個參數是自由文字。若要摘要，你可以傳入 `"Summarize in one sentence"`。若要翻譯，傳入 `"Translate to French, keep the tone formal"` 亦可。此彈性讓你在多種情境下 **replace paragraph text**，且無需更改任何程式碼。

### 如果我的 LLM 伺服器需要使用自簽憑證的 HTTPS？

`AiModelEndpoint` 接受 `https://` 的 URL。若憑證未被信任，你需要設定 Java 的 SSL context 以信任該憑證，或以有效憑證執行伺服器。此設定超出本教學範圍，但在 Java SSL 指南中有詳細說明。

## 生產環境整合技巧

| Tip | Why it matters |
|-----|----------------|
| **快取端點** | 在每次請求時重新建立 `AiModelEndpoint` 會增加額外負擔。 |
| **批次編輯** | 若有大量段落，請將它們合併於單一請求（例如 JSON 陣列）以降低延遲。 |
| **驗證 LLM 輸出** | 在插入前，務必檢查回傳字串是否為 null 或空值。 |
| **記錄提示與回應** | 在重新撰寫法律文本時，有助於除錯與合規性。 |
| **優雅備援** | 若 LLM 無法使用，請回退至原始段落或使用簡易啟發式重寫。 |

## 常見問答

**Q: 我可以將此方法與雲端託管的 LLM（如 Azure OpenAI）一起使用嗎？**  
可以。將端點 URL 替換為 Azure OpenAI 的端點，並在 `AiModelEndpoint` 中提供 Azure API 金鑰。其餘程式碼——包括模型初始化、`editText` 呼叫與文件處理——保持不變，讓你能以最小的工作量在本機與雲端服務之間切換。

**Q: 使用 Aspose.Words 是否需要商業授權？**  
在正式部署時需要有效的 Aspose.Words 授權；若未授權，會看到評估水印且功能受限。開發與測試階段可使用免費評估授權，提供完整功能但僅限於有限時間。

**Q: 大型文件的效能表現如何？**  
由於我們一次只編輯單一段落且僅載入文件一次，即使是 500 頁的檔案記憶體使用量仍保持低。主要瓶頸在於每次 LLM 請求的延遲，因此批次處理或使用更快的本機模型可顯著提升整體吞吐量。

**Q: 若 LLM 回傳標記或 HTML 該怎麼辦？**  
`editText` 方法回傳純文字。若模型設定為輸出 HTML，你需要在將字串插入 `Run` 前移除標籤（例如使用 Jsoup）。這可確保 Word 文件保持乾淨且不含不必要的標記。

**Q: 我可以針對其他檔案格式（如 PDF）嗎？**  
可以。Aspose.Words 能將 PDF 載入為文件，但直接編輯 PDF 文字受限；先轉為 DOCX 可獲得最佳結果。編輯完成後，可使用 `document.save("output.pdf")` 再儲存為 PDF。

## 結論

我們示範了如何使用 Aspose.Words **create custom AI model**，連接相容 OpenAI 的端點，並透過 **edit paragraph with AI** 使 **make text more formal**。遵循六個步驟——定義端點、載入文件、初始化模型、取得並重新寫入段落、替換原始內容、儲存檔案——你現在擁有一套可重複使用的 Java AI 驅動 Word 處理模式。將此模式擴展至批次處理、多語言翻譯或自動合約審查，即可在不離開 Java 程式碼的情況下解鎖強大的文件自動化。

---

**最後更新：** 2026-12-22  
**測試環境：** Aspose.Words for Java 23.9  
**作者：** Aspose

## 相關教學

- [Create Word Document Java With Custom Llm Grammar Check](/words/java/ai-machine-learning-integration/create-word-document-java-with-custom-llm-grammar-check/)
- [Integrate AI with Aspose.Words for Java API to Automate DOCX and PDF Document Processing – AI & ML](/words/java/ai-machine-learning-integration/)
- [Java Aspose Words Text Processing](/words/java/ai-machine-learning-integration/java-aspose-words-text-processing/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}