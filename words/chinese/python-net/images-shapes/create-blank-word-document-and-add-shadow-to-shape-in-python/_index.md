---
category: general
date: 2026-12-01
description: 在 Python 中创建空白 Word 文档，然后学习如何为形状添加阴影、应用阴影效果，并更改阴影不透明度，以制作精美文档。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to add shadow
- add shadow to shape
- apply shadow effect
- change shadow opacity
language: zh
lastmod: 2026-12-01
og_description: 在 Python 中创建空白 Word 文档，然后为形状添加阴影，应用阴影效果，并更改阴影不透明度，以获得精致的文档。
og_image_alt: Illustration of create blank word document with a shape featuring a
  shadow effect
og_title: 在 Python 中创建空白 Word 文档并为形状添加阴影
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
title: 在 Python 中创建空白 Word 文档并为形状添加阴影
url: /zh/python/images-shapes/create-blank-word-document-and-add-shadow-to-shape-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 Python 中创建空白 Word 文档并为形状添加阴影

如果您需要使用 Aspose.Words for Python **创建空白 Word 文档**，本指南将向您展示具体步骤。您还将了解 **如何为形状添加阴影**、**应用阴影效果**以及 **更改阴影不透明度**，以获得专业外观。

空白文档是所有 Word 自动化任务的画布。完成本教程后，您将能够生成一个空的 `.docx`，插入形状，并自定义其阴影外观——只需几行 Python 代码。

## 您需要的条件

在开始之前，请确保您具备以下条件：

* Python 3.8 或更高版本。
* `aspose-words` 包（`pip install aspose-words`）。
* 基本的 Python 编程经验。
* 您喜欢的 IDE 或文本编辑器。

这些前置条件可确保代码在无需额外配置的情况下运行。

## 创建空白 Word 文档 – 初始设置

第一步是实例化一个空的 `Document` 对象。该对象代表一个完全空白的 Word 文件，您可以随后向其填充内容。

```python
import aspose.words as aw

# Step 1: Create a new blank document
doc = aw.Document()
```

`aw.Document()` 创建一个内存中的 `.docx` 文件表示，其中没有段落、表格或形状。从干净的状态开始可确保您添加的任何格式完全受您控制。

## 向文档添加形状

阴影只能应用于绘图对象。这里我们在第一页插入一个简单的矩形形状。

```python
# Step 2: Insert a rectangle shape
builder = aw.DocumentBuilder(doc)
builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)  # width=100pt, height=50pt
```

`DocumentBuilder` 提供了便捷的 API 用于插入对象。该形状成为文档节点树的第一个子节点，这对于后续检索形状的步骤是必需的。

## 如何为形状添加阴影

现在我们定位刚才添加的形状并启用其阴影。`ShadowFormat` 对象控制阴影的每一个视觉细节。

```python
# Step 3: Retrieve the first shape (index 0) and make the shadow visible
shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
shadow = shape.shadow_format
shadow.visible = True
```

将 `visible` 设置为 `True` 即可打开阴影。如果文档中没有形状，`get_child` 会抛出错误；因此，请确保在调用此方法前已有形状（正如我们在前一步所做的）。

## 应用阴影效果设置

阴影的外观由偏移量、模糊半径和颜色决定。调整这些数值可以模拟真实世界的光照效果。

```python
# Step 4: Configure shadow appearance
shadow.offset_x = 5          # Horizontal offset in points
shadow.offset_y = 5          # Vertical offset in points
shadow.blur = 3              # Blur radius – larger values create softer edges
shadow.color = aw.drawing.Color.black
```

* `offset_x` 和 `offset_y` 将阴影相对于形状移动。
* `blur` 决定阴影边缘的模糊程度。
* `color` 允许您选择任意 RGB 值；黑色是常见的默认值。

这些参数共同构成了大多数文档所需的 **apply shadow effect** 逻辑。

## 更改阴影不透明度以实现精细外观

不透明度控制阴影的透明程度。`0` 表示完全透明，`1` 表示完全不透明。

```python
# Step 5: Adjust shadow transparency
shadow.opacity = 0.5   # 50 % opacity – semi‑transparent shadow
```

通过微调 `opacity`，您可以创建微妙的深度提示或大胆、戏剧性的阴影。这完成了本教程的 **change shadow opacity** 部分。

## 保存文档

配置好阴影后，将文档写入磁盘。您可以在 Microsoft Word 中打开生成的文件以验证效果。

```python
# Step 6: Save the document
output_path = "ShadowShape.docx"
doc.save(output_path)
print(f"Document saved to {output_path}")
```

打开 *ShadowShape.docx* 时，您会看到一个空白页面，其中包含一个矩形，带有柔和的半透明阴影，水平和垂直方向均偏移 5 pt。

![创建空白 Word 文档并为形状添加阴影效果的结果](https://example.com/placeholder-image.png){: .center-image alt="创建空白 Word 文档并为形状添加阴影效果的结果"}

*上图显示了最终输出：一个带有可见阴影的矩形形状。*

## 完整可运行示例

将所有步骤组合在一起，即可得到一个可立即运行的独立脚本。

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

**预期输出：** 一个名为 *ShadowShape.docx* 的文件，包含单页内容，页面上有一个矩形，其投射出 50 % 不透明、模糊的阴影，偏移量为 5 pt。

## 常见陷阱与最佳实践提示

* **形状存在性**：在尝试访问其 `shadow_format` 之前，请始终先添加形状。尝试检索不存在的形状会引发 `ValueError`。
* **单位**：偏移量和模糊度以点为单位（1 pt = 1/72 英寸）。根据最终文档的布局调整这些数值。
* **性能**：在大量形状上启用阴影会增加文件大小。请在标题或标注图形中适度使用。
* **颜色一致性**：如果文档使用企业配色方案，请将 `shadow.color` 设置为匹配该配色，以获得统一的外观。

## 结论

您现在已经掌握了在 Python 中 **创建空白 Word 文档**、**为形状添加阴影**、**应用阴影效果**以及 **更改阴影不透明度** 的方法，从而实现精致的视觉风格。完整示例展示了一个最小但可运行的工作流，您可以基于此扩展到更复杂的场景，如多个形状、渐变阴影或根据用户输入动态调整不透明度。

### 接下来做什么？

* 探索使用不同 `ShapeType` 值（例如 `ELLIPSE`、`CLOUD`）的 **add shadow to shape**。
* 将阴影与其他格式选项（如斜角或反射）结合使用。
* 自动批量处理现有文档，为报告套件添加一致的阴影样式。

欢迎尝试不同参数，并将此技术集成到您自己的文档生成流水线中。祝编码愉快！

## 您接下来应该学习什么？

以下教程涵盖了与本指南技术密切相关的主题，每个资源都提供完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能并在项目中探索替代实现方式。

- [创建空白 Word 文档并添加阴影到形状 – 完整 Python 指南](/words/english/python-net/images-shapes/create-blank-word-document-and-add-shadow-to-shape-full-pyth/)
- [如何使用 Python 为 Word 形状添加阴影](/words/english/python-net/images-shapes/how-to-add-shadow-to-a-word-shape-using-python/)
- [使用 Python 在 Word 中为形状添加阴影 – 完整指南](/words/english/python-net/images-shapes/add-shadow-to-shape-in-word-with-python-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}