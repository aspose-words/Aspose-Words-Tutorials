---
category: general
date: 2026-11-28
description: Skrýt obrázek ve Word dokumentu pomocí Javy – krok za krokem průvodce,
  který obsahuje kód pro skrytí obrázku, jak obrázek skrýt, odstranit slovo obrázek
  a učinit tvar neviditelným.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- hide image word
- how to hide picture
- remove image word
- make shape invisible
- hide picture code
language: cs
lastmod: 2026-11-28
og_description: Skrýt obrázek ve Wordu pomocí Javy. Sledujte tento tutoriál, abyste
  se naučili kód pro skrytí obrázku, jak obrázek skrýt, odstranit obrázek ve Wordu
  a učinit tvar neviditelným.
og_image_alt: Screenshot of a Word document after hide image word operation
og_title: Skrytí obrázku ve Wordu pomocí Javy – kompletní průvodce kódem
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: hide image word in a Word document with Java – step‑by‑step guide that
    includes hide picture code, how to hide picture, remove image word and make shape
    invisible.
  headline: How to hide image word in a Word document using Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Jak skrýt obrázek slova v dokumentu Word pomocí Javy
url: /cs/java/images-shapes/how-to-hide-image-word-in-a-word-document-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak skrýt obrázek ve Word dokumentu pomocí Javy

If you need to **hide image word** in a Word document, this guide shows you exactly how to do it with Java. You’ll also learn **how to hide picture** programmatically, see the **hide picture code**, and understand how to **remove image word** or **make shape invisible** when required.

In this tutorial you’ll:

* Load a `.docx` file with Aspose.Words for Java.  
* Locate the first picture (or any shape) in the document.  
* Set the shape’s `hidden` property so the image is not shown in the UI.  
* Save the modified file while preserving all other content.

The steps work with Aspose.Words 23.12 (the latest release at the time of writing) and require only a Java runtime 8 or newer.

## Požadavky

* Java 8 or newer installed.  
* Maven or Gradle for dependency management (the example uses Maven).  
* Aspose.Words for Java library – add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>23.12</version>
</dependency>
```

* A Word document (`input.docx`) that contains at least one picture or shape you want to hide.

## Skrýt obrázek ve Wordu pomocí Aspose.Words

The core of the solution is a few API calls that **hide image word** by marking the shape as hidden. The same approach also satisfies the **make shape invisible** requirement.

```java
import com.aspose.words.*;

public class HideImageWordExample {
    public static void main(String[] args) throws Exception {
        // Step 1: Load the Word document
        Document doc = new Document("YOUR_DIRECTORY/input.docx");

        // Step 2: Retrieve the first shape (e.g., a picture) in the document
        Shape picture = (Shape) doc.getChild(NodeType.SHAPE, 0, true);
        if (picture == null) {
            System.out.println("No shape found – nothing to hide.");
            return;
        }

        // Step 3: Hide the shape so it will not be visible in the UI
        picture.setHidden(true);

        // Step 4: Save the modified document
        doc.save("YOUR_DIRECTORY/output.docx");
        System.out.println("Document saved. The image is now hidden.");
    }
}
```

### Proč to funguje

* `Document.getChild(NodeType.SHAPE, 0, true)` prochází strom dokumentu a vrací první uzel `Shape`, který představuje obrázky, kresby nebo jakýkoli grafický objekt.  
* `Shape.setHidden(true)` nastaví podkladový Word *Hidden* atribut. Textové procesory považují skryté objekty za neviditelné v uživatelském rozhraní, přičemž je zachovávají ve struktuře souboru, což splňuje **make shape invisible**.  
* Uložení dokumentu zapíše aktualizovaný atribut zpět do balíčku `.docx`, takže jakýkoli čtenář, který respektuje příznak hidden (např. Microsoft Word, LibreOffice), obrázek nezobrazí.

## Jak programově skrýt obrázek

If you prefer to target pictures by name, alternative image type, or a specific paragraph, you can iterate over all shapes and hide only the matching ones. This demonstrates the **how to hide picture** pattern and expands on the basic **hide picture code**.

```java
for (Shape shape : (Iterable<Shape>) doc.getChildNodes(NodeType.SHAPE, true)) {
    if (shape.getShapeType() == ShapeType.IMAGE) {
        // Optional: hide only pictures that contain a specific file name
        String fileName = shape.getImageData().getFileName();
        if (fileName != null && fileName.endsWith(".png")) {
            shape.setHidden(true);
        }
    }
}
```

*The loop iterates through every shape, checks whether it is an image, and then hides it based on custom criteria. This is useful when you need to **remove image word** only under certain conditions.*

## Odstranit obrázek z dokumentu

Sometimes you may want to delete the picture entirely rather than just hide it. The following snippet shows how to **remove image word** while keeping the surrounding text intact.

```java
// Remove the shape from its parent node
Node parent = picture.getParentNode();
if (parent != null) {
    parent.removeChild(picture);
}
```

*Removing the node eliminates the image data from the document package, which can reduce file size if many pictures are being stripped out.*

## Udělat tvar neviditelným – další možnosti

Word also supports a *Visible* property on shapes. Setting `Visible` to `false` is another way to achieve the **make shape invisible** effect, especially for legacy documents that ignore the hidden flag.

```java
picture.setVisible(false);
```

*Use this property when you encounter a document that still shows hidden images in certain viewers.*

## Kód pro skrytí obrázku vysvětlen řádek po řádku

| Line | Vysvětlení |
|------|-------------|
| `Document doc = new Document("YOUR_DIRECTORY/input.docx");` | Načte zdrojový `.docx` do paměti. |
| `Shape picture = (Shape) doc.getChild(NodeType.SHAPE, 0, true);` | Získá první tvar (obvykle první obrázek). |
| `picture.setHidden(true);` | Označí tvar jako skrytý, čímž splní požadavek **hide image word**. |
| `doc.save("YOUR_DIRECTORY/output.docx");` | Zapíše upravený dokument na disk, zachovávající atribut hidden. |

Running the program produces `output.docx` where the original picture is invisible in Word’s UI but still present in the file, allowing you to unhide it later if needed.

## Očekávaný výsledek

Open `output.docx` in Microsoft Word:

* The picture that was originally visible is now omitted from the page view.  
* If you enable “Show hidden text” (Word → Options → Display), the hidden picture will reappear, confirming that the shape was only hidden, not removed.  

This behavior matches the intent of **hide picture code** and demonstrates how to **make shape invisible** without losing the underlying data.

## Časté úskalí a tipy pro profesionály

* **Null checks** – Vždy ověřte, že `doc.getChild(NodeType.SHAPE, …)` vrací objekt, který není null; jinak získáte `NullPointerException`.  
* **Multiple images** – Příklad skryje pouze první tvar. Použijte iterační vzor z sekce **how to hide picture**, pokud dokumenty obsahují několik obrázků.  
* **Performance** – Pro velmi velké dokumenty zvažte načítání pouze potřebných částí pomocí `LoadOptions`, aby se snížila spotřeba paměti.  
* **Compatibility** – Příznak hidden je respektován ve Word 2010 a novějších. Starší prohlížeče mohou obrázek stále zobrazovat; v takovém případě použijte `setVisible(false)` jako záložní řešení.

## Závěr

You now know how to **hide image word** in a Word document using Java, how to write the **hide picture code**, and how to **remove image word** or **make shape invisible** when your scenario calls for it. By leveraging Aspose.Words for Java, the solution stays concise, reliable, and easy to integrate into larger automation pipelines.

**Další kroky**

* Explore the Aspose.Words API to hide or unhide shapes conditionally based on custom metadata.  
* Combine this technique with document conversion (e.g., DOCX → PDF) to produce clean PDFs without hidden graphics.  
* Look into the **how to hide picture** pattern for other file types such as Excel or PowerPoint using the corresponding Aspose libraries.

Happy coding!

## Co byste se měli naučit dál?

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Create new Word document with a hidden picture – step‑by‑step guide](/words/english/java/images-shapes/create-new-word-document-with-a-hidden-picture-step-by-step/)
- [Create Word Document Java – Insert and Hide Images with Aspose.Words](/words/english/java/images-shapes/create-word-document-java-insert-and-hide-images-with-aspose/)
- [How to hide shape in a Word document using Java](/words/english/java/images-shapes/how-to-hide-shape-in-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}