---
category: general
date: 2026-12-01
description: Create blank word document in Python, then learn how to add shadow to
  a shape, apply shadow effect, and change shadow opacity for polished documents.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to add shadow
- add shadow to shape
- apply shadow effect
- change shadow opacity
language: en
lastmod: 2026-12-01
og_description: Create blank word document in Python, then add shadow to a shape,
  apply shadow effect, and change shadow opacity for polished documents.
og_image_alt: Illustration of create blank word document with a shape featuring a
  shadow effect
og_title: Create blank word document and add shadow to shape in Python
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
title: Create blank word document and add shadow to shape in Python
url: /python/images-shapes/create-blank-word-document-and-add-shadow-to-shape-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Create blank word document and add shadow to shape in Python

If you need to **create blank word document** with Aspose.Words for Python, this guide shows you the exact steps. You’ll also discover **how to add shadow** to a shape, **apply shadow effect**, and **change shadow opacity** for a professional look.

A blank document is the canvas for every Word automation task. By the end of this tutorial you will be able to generate an empty `.docx`, insert a shape, and customize its shadow appearance—all with a few lines of Python code.

## What you’ll need

Before you start, make sure you have:

* Python 3.8 or newer.
* The `aspose-words` package (`pip install aspose-words`).
* Basic familiarity with Python programming.
* An IDE or text editor of your choice.

These prerequisites guarantee that the code runs without additional configuration.

## Create blank word document – initial setup

The first step is to instantiate an empty `Document` object. This object represents a completely blank Word file that you can later populate with content.

```python
import aspose.words as aw

# Step 1: Create a new blank document
doc = aw.Document()
```

`aw.Document()` creates an in‑memory representation of a `.docx` file with no paragraphs, tables, or shapes. Starting from a clean slate ensures that any formatting you add is fully under your control.

## Add a shape to the document

A shadow can only be applied to a drawing object. Here we insert a simple rectangle shape on the first page.

```python
# Step 2: Insert a rectangle shape
builder = aw.DocumentBuilder(doc)
builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)  # width=100pt, height=50pt
```

`DocumentBuilder` provides a convenient API for inserting objects. The shape becomes the first child of the document’s node tree, which is required for the next step that retrieves the shape.

## How to add shadow to a shape

Now we locate the shape we just added and enable its shadow. The `ShadowFormat` object controls every visual aspect of the shadow.

```python
# Step 3: Retrieve the first shape (index 0) and make the shadow visible
shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
shadow = shape.shadow_format
shadow.visible = True
```

Setting `visible` to `True` turns the shadow on. If the document contains no shapes, `get_child` would raise an error; therefore, ensure that a shape exists before calling this method (as we did in the previous step).

## Apply shadow effect settings

A shadow’s appearance is defined by offset, blur radius, and color. Adjusting these values lets you mimic real‑world lighting.

```python
# Step 4: Configure shadow appearance
shadow.offset_x = 5          # Horizontal offset in points
shadow.offset_y = 5          # Vertical offset in points
shadow.blur = 3              # Blur radius – larger values create softer edges
shadow.color = aw.drawing.Color.black
```

* `offset_x` and `offset_y` move the shadow relative to the shape.
* `blur` determines how fuzzy the shadow edge appears.
* `color` lets you choose any RGB value; black is a common default.

These parameters together constitute the **apply shadow effect** logic you need for most documents.

## Change shadow opacity for fine‑tuned appearance

Opacity controls how transparent the shadow looks. A value of `0` is fully transparent, while `1` is completely opaque.

```python
# Step 5: Adjust shadow transparency
shadow.opacity = 0.5   # 50 % opacity – semi‑transparent shadow
```

By tweaking `opacity`, you can create subtle depth cues or bold, dramatic shadows. This completes the **change shadow opacity** part of the tutorial.

## Save the document

After configuring the shadow, write the document to disk. You can open the resulting file in Microsoft Word to verify the effect.

```python
# Step 6: Save the document
output_path = "ShadowShape.docx"
doc.save(output_path)
print(f"Document saved to {output_path}")
```

When you open *ShadowShape.docx*, you will see a blank page containing a rectangle with a soft, semi‑transparent shadow offset by 5 pt in both directions.

![Result of create blank word document with a shape featuring a shadow effect](https://example.com/placeholder-image.png){: .center-image alt="Result of create blank word document with a shape featuring a shadow effect"}

*The image above shows the final output: a rectangle shape with a visible shadow applied.*

## Full runnable example

Putting all steps together gives you a self‑contained script you can run immediately.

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

**Expected output:** A file named *ShadowShape.docx* containing a single page with a rectangle that casts a 50 % opaque, blurred shadow offset by 5 pt.

## Common pitfalls and best‑practice tips

* **Shape existence:** Always add a shape before trying to access its `shadow_format`. Attempting to retrieve a non‑existent shape raises a `ValueError`.
* **Units:** Offsets and blur are measured in points (1 pt = 1/72 in). Adjust these numbers based on the final document’s layout.
* **Performance:** Enabling shadows on many shapes can increase file size. Use them sparingly for headings or call‑out graphics.
* **Color consistency:** If your document uses a corporate color palette, set `shadow.color` to match the palette for a cohesive look.

## Conclusion

You now know how to **create blank word document** in Python, **add shadow to shape**, **apply shadow effect**, and **change shadow opacity** to achieve a polished visual style. The complete example demonstrates a minimal yet functional workflow that can be expanded for more complex scenarios such as multiple shapes, gradient shadows, or dynamic opacity based on user input.

### What’s next?

* Explore **add shadow to shape** with different `ShapeType` values (e.g., `ELLIPSE`, `CLOUD`).
* Combine shadows with other formatting options like bevels or reflections.
* Automate bulk processing of existing documents to add consistent shadow styling across a report suite.

Feel free to experiment with the parameters and integrate this technique into your own document‑generation pipelines. Happy coding!


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Create Blank Word Document and Add Shadow to Shape – Full Python Guide](/words/english/python-net/images-shapes/create-blank-word-document-and-add-shadow-to-shape-full-pyth/)
- [How to add shadow to a Word shape using Python](/words/english/python-net/images-shapes/how-to-add-shadow-to-a-word-shape-using-python/)
- [Add Shadow to Shape in Word with Python – Complete Guide](/words/english/python-net/images-shapes/add-shadow-to-shape-in-word-with-python-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}