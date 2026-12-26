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
language: en
lastmod: 2026-12-20
og_description: Create rectangle shape in a Word document using Java, then group shapes
  in Word, add line shape, set fill color, and set line color.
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
title: Create rectangle shape and group shapes in Word with Java
url: /java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Create rectangle shape and group shapes in Word with Java

If you need to **create rectangle shape** in a Word document using Java, this guide shows you exactly how. You’ll also learn to **group shapes in Word**, **add line shape**, **set fill color**, and **set line color**—all in a single, runnable example.

Working with Word programmatically often feels like juggling many tiny objects. This tutorial removes the guesswork by walking you through every step, from initializing the document to saving the final file. By the end you’ll have a `.docx` file that contains a rectangle and a line, both wrapped inside a `GroupShape`.

## Prerequisites

Before you begin, make sure you have:

* Java 17 (or any recent JDK) installed.
* The Aspose.Words for Java library added to your project (Maven Central coordinates: `com.aspose:aspose-words:23.12`).
* Basic familiarity with Java syntax and object‑oriented programming.

No additional tools are required; the code runs on any platform that supports Java.

## Step 1: Create rectangle shape with DocumentBuilder

The first task is to create a blank document and insert a rectangle. The rectangle will later become part of a grouped shape.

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

*Why this step matters:* `DocumentBuilder` provides a high‑level API for inserting objects directly into the document flow. By creating a `GroupShape` first, you ensure both the rectangle and the line share the same coordinate space, making later positioning predictable.

## Step 2: Group shapes in Word using a GroupShape

A `GroupShape` acts like a canvas that can hold multiple child shapes. Adding the rectangle to the group keeps it organized and allows collective transformations (e.g., moving both shapes together).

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

*Tip:* Adjust `setLeft` and `setTop` to position the rectangle precisely where you need it inside the group.

## Step 3: Add line shape to the group

Now we insert a line that will share the same coordinate system as the rectangle. This demonstrates how to **add line shape** to a grouped collection.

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

*Why this works:* A line’s visual appearance is defined by its width and the `LineFormat` properties, not by height. By setting height to `0`, the line stays perfectly horizontal.

## Step 4: Set fill color for the rectangle

A rectangle without a fill is invisible against a white page. Use **set fill color** to make it stand out.

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*Practical note:* `java.awt.Color` provides a wide range of predefined colors. You can also create custom colors with `new Color(r, g, b)`.

## Step 5: Set line color for the line

Similarly, a line needs a stroke color to be visible. This step demonstrates **set line color**.

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*Tip:* `LineFormat` controls not only color but also dash style, weight, and end caps. Feel free to explore `setWeight`, `setDashStyle`, etc., for richer visuals.

## Step 6: Save the document with the grouped shapes

Finally, write the document to disk. The resulting file contains the rectangle and line, both inside a single group.

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**Expected result:** Opening `GroupShapeDemo.docx` in Microsoft Word shows a light‑gray rectangle and a blue horizontal line, both selectable as a single grouped object. You can move, resize, or rotate them together, which is ideal for creating complex diagrams programmatically.

## Full, runnable example

Below is the complete program without any omitted parts. Copy it into a `InsertGroupShapeDemo.java` file, add the Aspose.Words dependency, and run it.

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

Run the program with:

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

The generated `GroupShapeDemo.docx` will be located in the current directory.

## Common questions and edge cases

| Question | Answer |
|----------|--------|
| **Can I add more than two shapes?** | Yes. Call `group.appendChild(yourShape)` for every additional shape. |
| **What if I need a rotated group?** | After creating the group, use `group.setRotationAngle(angleInDegrees)` to rotate the entire collection. |
| **Is there a limit to the group size?** | The group size is defined by the dimensions you pass to `insertGroupShape(width, height)`. Increase these values if your shapes extend beyond the current bounds. |
| **How do I change the rectangle’s border?** | Use `rectangle.getLineFormat().setColor(Color.BLACK)` and `rectangle.getLineFormat().setWeight(1.0)` to set border color and thickness. |
| **What version of Aspose.Words is required?** | The code works with Aspose.Words for Java 23.12 and later; earlier versions may have different method signatures. |

## Conclusion

You've learned how to **create rectangle shape** in a Word document with Java, **group shapes in Word**, **add line shape**, **set fill color**, and **set line color**. This end‑to‑end example gives you a solid foundation for building richer Word documents programmatically.

Next, consider exploring:

* **Applying text to shapes** (`Shape.setText`).
* **Using `ShapeType.OVAL` or `ShapeType.PICTURE`** for more visual variety.
* **Exporting the document to PDF** (`doc.save("output.pdf", SaveFormat.PDF)`).

Feel free to experiment with different colors, sizes, and group transformations to suit your own reporting or diagram‑generation needs. Happy coding!


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Add rectangle shape and group shapes in Java](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [How to create and insert ellipse and rectangle shapes inside a group shape in a Word document using Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Create word document java – hide shape and set fill color](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}