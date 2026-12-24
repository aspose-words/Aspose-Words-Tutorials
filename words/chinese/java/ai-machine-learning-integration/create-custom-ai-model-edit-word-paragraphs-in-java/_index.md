---
category: general
date: 2026-12-22
description: 了解如何在 Java 中使用 Aspose.Words 创建自定义 AI 模型，集成本地 LLM，并编辑 Word 段落，使文本更正式或替换段落文本。
draft: false
keywords:
- create custom ai model
- integrate local llm
- how to edit paragraph
- how to make text formal
- rewrite word paragraph
- replace paragraph text
lastmod: 2026-12-22
og_description: 了解如何在 Java 中使用 Aspose.Words 创建自定义 AI 模型，集成本地 LLM，并编辑 Word 段落，使文本更正式或替换段落文本。
og_image_alt: Diagram showing Java code editing a Word paragraph with a custom AI
  model
og_title: 在 Java 中创建自定义 AI 模型以编辑 Word 段落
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
title: 在 Java 中创建自定义 AI 模型以编辑 Word 段落
url: /zh/java/ai-machine-learning-integration/create-custom-ai-model-edit-word-paragraphs-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 创建自定义 AI 模型 – 在 Java 中编辑 Word 段落

是否曾经需要 **create custom AI model** 来润色 Word 文件中的段落？也许你有一批合同听起来有点太随意，你希望只用一行代码就让文本更正式。好消息是，你完全可以做到——无需外部服务，也无需庞大的 SDK，只需 Aspose.Words for Java 和一个兼容 OpenAI 的端点。

在本教程中，我们将逐步演示完成 **create custom AI model** 所需的每一步，将其连接到本地 LLM 服务器，然后使用它来 *replace paragraph text* 为更正式的版本。完成后，你将拥有一个可运行的 Java 程序，能够 **edit paragraph with AI**，重写 Word 段落，并将结果保存回磁盘。没有冗余，只提供一个可以直接复制粘贴到你项目中的实用方案。

> **您需要的条件**  
> • Java 17 或更高版本（代码在早期版本也能编译，但 17 是最佳选择）  
> • Aspose.Words for Java 23.9（或最新版本）  
> • 运行中的兼容 OpenAI 的 LLM 服务器（例如 Ollama、LocalAI），监听 `http://localhost:8000/v1`  
> • 一个放置在你控制的文件夹中的输入 Word 文档（`input.docx`）  

如果你在想 *why bother building a custom model* 而不是直接调用 OpenAI，答案是灵活性：你可以控制端点，能够在不修改代码的情况下切换模型，并且可以将所有 API 密钥从源码库中剔除。让我们开始吧。

## 快速答案

- **我可以使用本地 LLM 吗？** 是的，只需将 `AiModelEndpoint` 指向 `http://localhost:8000/v1`。  
- **我需要互联网连接吗？** 不需要，本地服务器启动后即可离线工作。  
- **需要哪个 Aspose.Words 版本？** Version 23.9 或更高版本。  
- **格式会被保留吗？** 段落样式保持不变，因为我们只替换文本运行。  
- **演示需要多长时间？** 在现代笔记本上，对典型的 200 字段落耗时不到一分钟。

## 什么是 create custom AI model？

`create custom AI model` 指配置 Aspose.Words 调用你自行托管的外部兼容 OpenAI 的语言模型。这使你能够在不将数据发送至第三方云服务的情况下进行 AI 驱动的编辑，全面掌控隐私、延迟和模型版本，同时保持集成的简洁。

## 为什么在编辑 Word 段落时使用本地 LLM？

使用本地 LLM 可让你全面掌控数据隐私、延迟和模型版本。Aspose.Words 能够与遵循 OpenAI 聊天模式的任何端点通信，因此只需更改一个 URL 和 API 密钥，即可在 Ollama 与 Azure OpenAI 之间切换。

## 创建自定义 AI 模型 – 设置与配置

首先我们需要告诉 Aspose.Words 我们的 LLM 位于何处。`AiModelEndpoint` 类保存 URL 和可选的 API 密钥。由于我们使用的是本地服务器，密钥可以为空字符串，但该参数是必需的。

**直接答案：** 使用本地服务器 URL 和空 API 密钥定义一个 `AiModelEndpoint`；该对象告诉 Aspose.Words 将所有 AI 请求发送到何处。

`AiModelEndpoint` 是一个简单的容器，用于存储 AI 服务的端点地址和认证令牌。  
```java
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required
```

> **专业提示：** 如果你切换到托管模型（例如 Azure OpenAI），只需更改 URL 和密钥——无需其他代码更改。

## 加载 Word 文档

现在我们将源文件加载到内存中。`Document` 可以读取 `.docx`、`.doc`、`.rtf` 等多种格式，但在本例中我们仅使用 `.docx`。

**直接答案：** 使用指向 `input.docx` 的路径实例化一个 `Document` 对象；Aspose.Words 将文件加载为可操作的对象模型。

`Document` 是 Aspose.Words 的顶层对象，表示内存中的单个 Word 文件。  
```java
        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");
```

确保 `YOUR_DIRECTORY` 指向真实的文件夹；否则会抛出 `FileNotFoundException`。在实际应用中，你可能会将路径作为命令行参数传入或从配置文件读取。

## 初始化自定义 AI 模型

我们创建一个类型为 `CUSTOM` 的 `AiModel`，并将之前定义的端点传入。这告诉 Aspose.Words 将所有 AI 调用路由到我们自己的服务器。

**直接答案：** 使用 `AiModelType.CUSTOM` 和先前创建的 `AiModelEndpoint` 构建一个 `AiModel`；Aspose.Words 将在每次 `editText` 调用时使用此模型。

`AiModel` 封装了模型类型、端点和可选的模型名称，使 Aspose.Words 能够为 LLM 生成正确的 JSON 负载。  
```java
        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);
```

`AiModel` 表示 Aspose.Words 与语言服务通信时使用的 AI 模型配置。

## 检索并重写第一段

这里我们实际 **make text more formal**。我们获取第一段，将其原始文本连同提示发送给模型，并接收编辑后的版本。

**直接答案：** 对第一段的文本调用 `editText`，提示为 “Make it more formal”；该方法返回 LLM 生成的修订字符串。

`editText` 向配置的端点发送类似 `{ "model": "...", "messages": [{ "role":"user", "content":"<text>\nMake it more formal"}] }` 的 JSON 负载，并返回模型的回复。  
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

`editText` 将段落文本发送给 AI 模型，并以纯字符串形式返回修订内容。

**为什么有效：** LLM 看到了原始段落和指令，然后返回修订后的文本。

## 替换原始段落内容

现在我们在 Word 对象模型中 **replace paragraph text**。我们清除所有现有的 run（文本的低层片段），并插入一个包含 AI 生成字符串的新 `Run`。

**直接答案：** 删除段落中所有现有的 `Run` 对象，然后添加一个包含 AI 生成文本的新 `Run`，以保留段落的样式。

`Run` 表示具有相同格式的连续字符序列。通过在现有 `Paragraph` 中创建新的 `Run`，可以在更换文本的同时保留原始样式。  
```java
        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));
```

`Run` 是段落中具有统一格式的文本片段。

请注意不要调用 `firstParagraph.setText()`——该方法会去除所有格式。使用 `Run` 可以在更换实际字符的同时保留段落的样式（标题、项目符号等）。

## 保存编辑后的文档

最后，我们将修改后的文档写回磁盘。你可以覆盖原文件，或者像这里一样创建一个新副本。

**直接答案：** 调用 `document.save("output.docx")` 写入更改；Aspose.Words 会自动处理所有格式转换。

`Document.save` 根据文件扩展名确定输出格式，因此传入 “output.docx” 会生成 Word 文件。  
```java
        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

`Document.save` 将内存中的文档写入指定格式的文件。

打开 `output.docx` 时，你应该会看到第一段的语气明显更正式。如果 LLM 没有完全遵循指令，你可以微调提示或尝试不同的模型版本。

## 完整工作示例

下面是完整的程序——复制到 `LlmDemo.java`，调整路径后使用 `javac` + `java` 运行。

**直接答案：** 完整示例将端点配置、文档加载、AI 模型初始化、文本编辑和保存整合在一个 `main` 方法中。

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

**预期输出：** 打开 `output.docx`，你会看到原始段落已被转换。例如，随意的句子 “We’ll get the thing done soon.” 可能会变为 “We shall complete the task promptly.” 具体措辞取决于你使用的模型。

## 常见问题与边缘情况

### 如果我的文档有多个章节怎么办？

上述代码仅处理 *first* 章节的 *first* 段落。要在整个文件中 **edit paragraph with AI**，需要遍历 `document.getSections()`，然后遍历每个 `section.getBody().getParagraphs()`。记得跳过空段落，否则 LLM 会收到空字符串并返回空结果。

### 如何处理超出 token 限制的大段落？

大多数 LLM 将输入限制在约 4 000 token。如果段落异常长，需要在调用 `editText` 前将其拆分为更小的块。可以复用同一个 `AiModel` 实例，只需注意本地服务器的速率限制。拆分可确保每个请求都在模型的 token 窗口内，避免截断错误。

### 我可以使用不同的指令吗，例如 “summarize” 或 “translate to French”？

当然可以。`editText` 的第二个参数是自由文本。要进行摘要，可以传入 `"Summarize in one sentence"`。要翻译，可以使用 `"Translate to French, keep the tone formal"`。这种灵活性让你在无需更改代码的情况下 **replace paragraph text** 用于多种场景。

### 如果我的 LLM 服务器需要使用自签名证书的 HTTPS？

`AiModelEndpoint` 接受 `https://` 开头的 URL。如果证书不被信任，你需要配置 Java 的 SSL 上下文以信任该证书，或使用有效证书运行服务器。此设置超出本教程范围，但在 Java SSL 指南中有详细文档。

## 生产就绪集成技巧

| Tip | Why it matters |
|-----|----------------|
| **缓存端点** | 在每次请求时重新创建 `AiModelEndpoint` 会增加开销。 |
| **批量编辑** | 如果有许多段落，使用单个请求（例如 JSON 数组）发送，以降低延迟。 |
| **验证 LLM 输出** | 在插入之前始终检查返回的字符串是否为 null 或空值。 |
| **记录提示和响应** | 在调试以及在重写法律文本时有助于合规。 |
| **优雅回退** | 如果 LLM 宕机，回退到原始段落或使用简单的启发式重写。 |

## 常见问答

**问：我可以将此方法用于云托管的 LLM（如 Azure OpenAI）吗？**  
是的。将端点 URL 替换为 Azure OpenAI 的端点，并在 `AiModelEndpoint` 中提供 Azure API 密钥。其余代码——包括模型初始化、`editText` 调用和文档处理——保持不变，因而可以轻松在本地和云服务之间切换。

**问：使用 Aspose.Words 是否需要商业许可证？**  
在生产部署中需要有效的 Aspose.Words 许可证；没有许可证会出现评估水印并限制功能。开发和测试时可以使用免费评估许可证，提供完整功能的有限期限访问。

**问：性能在处理大文档时如何扩展？**  
由于我们一次只编辑一个段落且仅加载文档一次，即使是 500 页的文件内存使用也保持低水平。主要瓶颈是每次 LLM 请求的延迟，因此批处理或使用更快的本地模型可以显著提升整体吞吐量。

**问：如果 LLM 返回标记或 HTML 怎么办？**  
`editText` 方法返回纯文本。如果模型配置为输出 HTML，需要在将字符串插入 `Run` 前去除标签（例如使用 Jsoup）。这可确保 Word 文档保持干净，不含意外的标记。

**问：我可以针对其他文件格式如 PDF 吗？**  
可以。Aspose.Words 可以将 PDF 加载为文档，但直接编辑 PDF 文本受限；先转换为 DOCX 能获得最佳效果。编辑后，可使用 `document.save("output.pdf")` 将文档保存回 PDF。

## 结论

我们已经演示了如何使用 Aspose.Words **create custom AI model**，将其连接到兼容 OpenAI 的端点，然后 **edit paragraph with AI** 以 **make text more formal**。通过遵循六个步骤——定义端点、加载文档、初始化模型、检索并重写段落、替换原始内容以及保存文件，你现在拥有一个可复用的 Java 中 AI 驱动的 Word 处理模式。将此模式扩展到批量处理、多语言翻译或自动合同审查，你将实现强大的文档自动化，而无需离开 Java 代码库。

---

**最后更新：** 2026-12-22  
**测试环境：** Aspose.Words for Java 23.9  
**作者：** Aspose

## 相关教程

- [使用自定义 LLM 语法检查创建 Word 文档（Java）](/words/java/ai-machine-learning-integration/create-word-document-java-with-custom-llm-grammar-check/)
- [使用 Aspose.Words for Java API 集成 AI，实现 DOCX 和 PDF 文档处理自动化 – AI 与机器学习](/words/java/ai-machine-learning-integration/)
- [Java Aspose Words 文本处理](/words/java/ai-machine-learning-integration/java-aspose-words-text-processing/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}