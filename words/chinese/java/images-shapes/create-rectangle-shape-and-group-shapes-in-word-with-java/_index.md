---
category: general
date: 2026-12-20
description: Create rectangle shape in a Word document using Java, then group shapes
  in Word, add line shape, set fill color, and set line color.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create rectangle shape
- group shapes in word
- add line shape
- set fill color
- set line color
language: zh
lastmod: 2026-12-20
og_description: 使用 Java 在 Word 文档中创建矩形形状，然后在 Word 中对形状进行分组，添加线形状，设置填充颜色，并设置线条颜色。
og_image_alt: Screenshot of a Word document containing a grouped rectangle and line
  shape created with Java
og_title: Create rectangle shape and group shapes in Word with Java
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
title: 使用 Java 在 Word 中创建矩形形状并对形状进行分组
url: /zh/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 使用 Java 在 Word 中创建矩形形状并对形状进行分组

如果您需要在 Word 文档中使用 Java **创建矩形形状**，本指南将准确演示操作方法。您还将学习 **在 Word 中对形状进行分组**、**添加线形状**、**设置填充颜色**以及**设置线条颜色**——全部在一个可运行的示例中完成。

以编程方式操作 Word 往往感觉像在处理许多微小对象。本教程通过逐步演示，从初始化文档到保存最终文件，消除猜测。完成后，您将拥有一个包含矩形和线条的 `.docx` 文件，两者都位于一个 `GroupShape` 中。

## 前置条件

* 已安装 Java 17（或任何近期的 JDK）。
* 已在项目中添加 Aspose.Words for Java 库（Maven Central 坐标：`com.aspose:aspose-words:23.12`）。
* 对 Java 语法和面向对象编程有基本了解。

无需其他工具；代码可在任何支持 Java 的平台上运行。

## 步骤 1：使用 DocumentBuilder 创建矩形形状

第一步是创建一个空白文档并插入矩形。该矩形随后会成为分组形状的一部分。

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

*此步骤的重要性：* `DocumentBuilder` 提供了一个高级 API，可直接将对象插入文档流。首先创建 `GroupShape` 可确保矩形和线条共享相同的坐标空间，从而使后续定位更可预测。

## 步骤 2：使用 GroupShape 在 Word 中对形状进行分组

`GroupShape` 类似于一个画布，可容纳多个子形状。将矩形添加到组中可保持组织有序，并允许整体变换（例如一起移动两个形状）。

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

*提示：* 调整 `setLeft` 和 `setTop` 可在组内精确定位矩形。

## 步骤 3：向组中添加线形状

现在我们插入一条与矩形共享相同坐标系的线条。这演示了如何 **添加线形状** 到分组集合中。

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

*此方法的原理：* 线条的视觉外观由宽度和 `LineFormat` 属性决定，而不是高度。将高度设为 `0`，线条即可保持完全水平。

## 步骤 4：为矩形设置填充颜色

没有填充的矩形在白页上不可见。使用 **set fill color** 使其突出显示。

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*实用提示：* `java.awt.Color` 提供了大量预定义颜色。您也可以使用 `new Color(r, g, b)` 创建自定义颜色。

## 步骤 5：为线条设置颜色

同样，线条需要描边颜色才能可见。本步骤演示 **set line color**。

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*提示：* `LineFormat` 不仅控制颜色，还控制虚线样式、粗细和端点形状。可随意探索 `setWeight`、`setDashStyle` 等，以获得更丰富的视觉效果。

## 步骤 6：保存包含分组形状的文档

最后，将文档写入磁盘。生成的文件包含矩形和线条，两者都位于同一个组中。

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**预期结果：** 在 Microsoft Word 中打开 `GroupShapeDemo.docx`，会看到一个浅灰色矩形和一条蓝色水平线，两者可作为单个分组对象一起选中。您可以一起移动、调整大小或旋转它们，这对于以编程方式创建复杂图表非常理想。

## 完整、可运行的示例

下面是完整的程序代码，没有任何省略。将其复制到 `InsertGroupShapeDemo.java` 文件中，添加 Aspose.Words 依赖后运行。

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

使用以下方式运行程序：

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

生成的 `GroupShapeDemo.docx` 将位于当前目录。

## 常见问题与边缘情况

| 问题 | 答案 |
|----------|--------|
| **我可以添加超过两个形状吗？** | 可以。对每个额外的形状调用 `group.appendChild(yourShape)`。 |
| **如果需要旋转整个组怎么办？** | 创建组后，使用 `group.setRotationAngle(angleInDegrees)` 旋转整个集合。 |
| **组的大小有限制吗？** | 组的大小由传递给 `insertGroupShape(width, height)` 的尺寸决定。如果形状超出当前边界，可增大这些数值。 |
| **如何更改矩形的边框？** | 使用 `rectangle.getLineFormat().setColor(Color.BLACK)` 和 `rectangle.getLineFormat().setWeight(1.0)` 设置边框颜色和粗细。 |
| **需要哪个版本的 Aspose.Words？** | 代码适用于 Aspose.Words for Java 23.12 及更高版本；早期版本可能有不同的方法签名。 |

## 结论

您已经学习了如何使用 Java 在 Word 文档中 **创建矩形形状**、**在 Word 中对形状进行分组**、**添加线形状**、**设置填充颜色**以及 **设置线条颜色**。这个端到端的示例为您以编程方式构建更丰富的 Word 文档奠定了坚实基础。

接下来，您可以探索：

* **向形状应用文本** (`Shape.setText`)。
* **使用 `ShapeType.OVAL` 或 `ShapeType.PICTURE`** 以获得更多视觉变化。
* **将文档导出为 PDF** (`doc.save("output.pdf", SaveFormat.PDF)`)。

欢迎尝试不同的颜色、尺寸和组变换，以满足您自己的报告或图表生成需求。祝编码愉快！

## 接下来您应该学习什么？

以下教程涵盖与本指南紧密相关的主题，基于所示技术进行扩展。每个资源都包含完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能并在项目中探索替代实现方案。

- [在 Java 中添加矩形形状并对形状进行分组](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [如何使用 Aspose.Words 在 Word 文档的组形状中创建并插入椭圆和矩形形状](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [创建 Word 文档 Java – 隐藏形状并设置填充颜色](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}