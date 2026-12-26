---
category: general
date: 2026-12-20
description: Create blank Word document in Java with Aspose.Words and learn how to
  insert an ActiveX command button, set button dimensions, and save the file.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: en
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
title: Create blank Word document and add ActiveX button in Java
url: /java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Create blank Word document and add ActiveX button in Java

If you need to **create a blank Word document** in Java, this guide shows you how using Aspose.Words. You will also learn **how to insert an ActiveX button**, configure its size, and save the final file. The steps work with any recent JDK and the free Aspose.Words for Java trial.

Creating a Word file programmatically saves you from manual formatting and enables automated report generation. By the end of this tutorial you will have a `.docx` file that contains an ActiveX command button labeled “Click Me”.

## Prerequisites

- Java 17 or later installed
- Maven or Gradle for dependency management
- An Aspose.Words for Java license (or the evaluation version)  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- Basic knowledge of Java programming

> **Pro tip:** When you run the example for the first time, Aspose.Words writes a temporary license file. Keep the file beside your compiled JAR to avoid evaluation warnings.

## Create blank Word document with Aspose.Words

The first step is to instantiate a `Document` object. An empty `Document` represents a brand‑new Word file that contains no paragraphs, tables, or other elements.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` provides a fluent API for adding content, inserting controls, and navigating the document tree. At this point the file is still in memory; nothing has been written to disk.

## How to insert ActiveX button into the Word document

Aspose.Words exposes the `Forms2OleControl` class to work with legacy ActiveX controls. The following call creates a **CommandButton** control and places the cursor at the insertion point.

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

The `insertForms2OleControl` method returns a handle that you can configure before the document is saved. This is the core of **how to insert activex button** into a Word file using Java.

## How to set button dimensions

A button that is too small or misaligned looks unprofessional. You can adjust its width, height, and coordinates via the control’s properties.

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

These four lines answer **how to set button dimensions** reliably. The values are expressed in points (1 pt = 1/72 inch), which matches Word’s internal measurement system.

## Set the button caption

The text that appears on the button is controlled by the `Caption` property. Setting a clear label improves usability.

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

You can replace `"Click Me"` with any string that suits your application, such as `"Submit"` or `"Generate Report"`.

## Save and verify the Word file

Finally, persist the document to disk. The file will contain the blank page and the newly inserted ActiveX button.

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

After running the program, open `output/CommandButton.docx` in Microsoft Word. You should see a single page with a button positioned at the coordinates you specified. Clicking the button in Word will trigger the default ActiveX behavior (which is typically a no‑op unless you attach a macro).

### Expected output

- A file named `CommandButton.docx` located in the `output` folder.
- The document contains one blank page.
- An ActiveX **CommandButton** is displayed at (100 pt, 150 pt) with a size of 120 pt × 30 pt and the caption “Click Me”.

## Full, runnable example

Below is the complete source file you can copy into your IDE. All required imports are included, and the code follows the step‑by‑step structure described above.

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

## Common questions and edge cases

| Question | Answer |
|----------|--------|
| **Will the button work on all versions of Word?** | The CommandButton is a legacy ActiveX control supported by desktop versions of Word on Windows. It does not appear in Word for macOS or Word Online. |
| **Can I add a click‑handler macro programmatically?** | Aspose.Words does not embed VBA code. You must add a macro manually or via the Word object model after the document is generated. |
| **What if I need a different control type?** | Replace `Forms2OleControlType.COMMAND_BUTTON` with any other enum value, such as `CHECK_BOX` or `OPTION_BUTTON`. |
| **How to change the button’s font or color?** | Use the `setFontName`, `setFontSize`, and `setForeColor` methods on the `Forms2OleControl` object. |
| **Is there a way to insert the button into an existing document?** | Load the existing file with `new Document("Existing.docx")` and then follow the same insertion steps. |

## Next steps

- Explore **create word document java** techniques for adding tables, images, and styled text.
- Combine the button with a VBA macro to perform custom actions when the user clicks it.
- Use Aspose.Words’ mail‑merge feature to generate personalized letters that include ActiveX controls.
- For cross‑platform solutions, consider using Content Controls (`StructuredDocumentTag`) instead of ActiveX, which are supported in Word for the web.

---

By following this tutorial you now know how to **create a blank Word document**, **insert an ActiveX command button**, and **set button dimensions** using Java. The approach works with any recent JDK and gives you full programmatic control over Word files, enabling automated document generation for reports, forms, and interactive templates.


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Create a blank Word document and add an ActiveX button (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [How to insert command button in a Word document using Java](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [How to create blank word document with Aspose.Words for Java](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}