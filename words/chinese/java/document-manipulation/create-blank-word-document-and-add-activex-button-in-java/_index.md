---
category: general
date: 2026-12-20
description: 使用 Aspose.Words 在 Java 中创建空白 Word 文档，并学习如何插入 ActiveX 命令按钮、设置按钮尺寸以及保存文件。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: zh
lastmod: 2026-12-20
og_description: Create blank Word document in Java using Aspose.Words, then insert
  an ActiveX command button, set its dimensions, and save the result.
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
title: 在 Java 中创建空白 Word 文档并添加 ActiveX 按钮
url: /zh/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 Java 中创建空白 Word 文档并添加 ActiveX 按钮

如果您需要在 Java 中**创建一个空白的 Word 文档**，本指南将展示如何使用 Aspose.Words。您还将学习**如何插入 ActiveX 按钮**、配置其大小并保存最终文件。这些步骤适用于任何近期的 JDK 和免费 Aspose.Words for Java 试用版。

以编程方式创建 Word 文件可以让您免于手动格式化，并实现自动化报告生成。完成本教程后，您将拥有一个包含标注为“Click Me”的 ActiveX 命令按钮的 `.docx` 文件。

## 前提条件

- 已安装 Java 17 或更高版本
- 用于依赖管理的 Maven 或 Gradle
- Aspose.Words for Java 许可证（或评估版）  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- 基本的 Java 编程知识

> **技巧提示：** 第一次运行示例时，Aspose.Words 会写入一个临时许可证文件。请将该文件放在编译后的 JAR 旁边，以避免评估警告。

## 使用 Aspose.Words 创建空白 Word 文档

第一步是实例化一个 `Document` 对象。空的 `Document` 代表一个全新的 Word 文件，其中不包含段落、表格或其他元素。

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` 提供了用于添加内容、插入控件和遍历文档树的流畅 API。此时文件仍在内存中，尚未写入磁盘。

## 如何在 Word 文档中插入 ActiveX 按钮

Aspose.Words 提供了 `Forms2OleControl` 类来处理传统的 ActiveX 控件。以下调用会创建一个 **CommandButton** 控件并将光标置于插入点。

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

`insertForms2OleControl` 方法返回一个句柄，您可以在保存文档之前对其进行配置。这就是使用 Java 在 Word 文件中**插入 activex 按钮**的核心。

## 如何设置按钮尺寸

尺寸过小或位置不正的按钮会显得不专业。您可以通过控件的属性调整其宽度、高度和坐标。

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

这四行代码可靠地回答了**如何设置按钮尺寸**的问题。数值以点为单位（1 pt = 1/72 英寸），这与 Word 的内部测量系统相匹配。

## 设置按钮标题

按钮上显示的文本由 `Caption` 属性控制。设置清晰的标签可提升可用性。

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

您可以将 `"Click Me"` 替换为适合您应用的任意字符串，例如 `"Submit"` 或 `"Generate Report"`。

## 保存并验证 Word 文件

最后，将文档持久化到磁盘。文件将包含空白页以及新插入的 ActiveX 按钮。

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

运行程序后，在 Microsoft Word 中打开 `output/CommandButton.docx`。您应看到一页，其中的按钮位于您指定的坐标。点击 Word 中的按钮将触发默认的 ActiveX 行为（通常是无操作，除非您附加宏）。

### 预期输出

- 一个名为 `CommandButton.docx` 的文件，位于 `output` 文件夹中。
- 文档包含一页空白页。
- 在 (100 pt, 150 pt) 位置显示一个大小为 120 pt × 30 pt、标题为 “Click Me” 的 ActiveX **CommandButton**。

## 完整、可运行的示例

下面是完整的源文件，您可以将其复制到 IDE 中。已包含所有必需的导入，代码遵循上述逐步结构。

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

## 常见问题与边缘情况

| Question | Answer |
|----------|--------|
| **按钮在所有版本的 Word 上都能工作吗？** | CommandButton 是一种传统的 ActiveX 控件，受 Windows 桌面版 Word 支持。它不会出现在 macOS 版 Word 或 Word Online 中。 |
| **我可以以编程方式添加点击处理宏吗？** | Aspose.Words 不会嵌入 VBA 代码。您必须在文档生成后手动或通过 Word 对象模型添加宏。 |
| **如果我需要不同的控件类型怎么办？** | 将 `Forms2OleControlType.COMMAND_BUTTON` 替换为其他枚举值，例如 `CHECK_BOX` 或 `OPTION_BUTTON`。 |
| **如何更改按钮的字体或颜色？** | 在 `Forms2OleControl` 对象上使用 `setFontName`、`setFontSize` 和 `setForeColor` 方法。 |
| **有没有办法将按钮插入到已有文档中？** | 使用 `new Document("Existing.docx")` 加载已有文件，然后遵循相同的插入步骤。 |

## 后续步骤

- 探索 **create word document java** 技术，以添加表格、图像和样式化文本。
- 将按钮与 VBA 宏结合，在用户点击时执行自定义操作。
- 使用 Aspose.Words 的邮件合并功能生成包含 ActiveX 控件的个性化信函。
- 对于跨平台解决方案，考虑使用内容控件（`StructuredDocumentTag`）而非 ActiveX，后者在 Word 在线版中受支持。

---

通过本教程，您现在了解了如何使用 Java **创建空白 Word 文档**、**插入 ActiveX 命令按钮**以及**设置按钮尺寸**。该方法适用于任何近期的 JDK，并为您提供对 Word 文件的完整编程控制，支持报告、表单和交互式模板的自动化文档生成。

## 接下来您应该学习什么？

以下教程涵盖与本指南技术密切相关的主题。每个资源都包含完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能并在项目中探索替代实现方案。

- [创建空白 Word 文档并添加 ActiveX 按钮（Java）](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [如何在 Word 文档中使用 Java 插入命令按钮](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [如何使用 Aspose.Words for Java 创建空白 Word 文档](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}