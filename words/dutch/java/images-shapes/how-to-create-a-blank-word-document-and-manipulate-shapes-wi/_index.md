---
category: general
date: 2026-12-31
description: Leer hoe u een leeg Word‑document maakt, vormen groepeert en ze verbergt
  met Java. Deze gids behandelt het groeperen en verbergen van vormen in Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to hide shapes
- how to group shapes
language: nl
lastmod: 2026-12-31
og_description: Maak een leeg Word‑document, groepeer vormen en verberg ze met Java.
  Volg deze volledige tutorial om het omgaan met vormen in Aspose.Words onder de knie
  te krijgen.
og_image_alt: Screenshot of a Java editor showing code that creates a blank Word document
  and groups hidden shapes
og_title: Maak een leeg Word‑document en beheer vormen in Java – stapsgewijze handleiding
schemas:
- author: Aspose
  dateModified: '2026-12-31'
  description: Learn how to create a blank Word document, group shapes, and hide them
    using Java. This guide covers shape grouping and hiding in Aspose.Words.
  headline: How to create a blank Word document and manipulate shapes with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Hoe maak je een leeg Word‑document en bewerk je vormen met Java
url: /nl/java/images-shapes/how-to-create-a-blank-word-document-and-manipulate-shapes-wi/
---

# Hoe een leeg Word‑document te maken en vormen te manipuleren met Java

Als je een **leeg Word‑document wilt maken** dat later aangepaste grafische elementen bevat, laat deze tutorial je precies zien hoe. Je ziet hoe je meerdere tekenobjecten kunt groeperen, de hele groep kunt verbergen en uiteindelijk het resultaat opslaat als een `.docx`‑bestand — allemaal met Java en Aspose.Words.

Naast het hoofddoel behandelen we **hoe je vormen groepeert** en **hoe je vormen verbergt** zodat ze niet verschijnen wanneer het document wordt geopend. Aan het einde van deze gids heb je een herbruikbaar code‑fragment dat je in elk Java‑project kunt plaatsen.

## Prerequisites

Before you start, make sure you have:

| Requirement | Reason |
|-------------|--------|
| Java 17 of later | De nieuwste taalfeatures en betere prestaties |
| Aspose.Words for Java 24.10 (of nieuwer) | Biedt de `Document`, `DocumentBuilder`, `GroupShape` en `Shape` API’s die in het voorbeeld worden gebruikt |
| Maven‑ of Gradle‑buildtool | Vereenvoudigt het toevoegen van de Aspose.Words‑dependency |
| Een IDE zoals IntelliJ IDEA of Eclipse | Voor eenvoudige compilatie en debugging |

Add the Aspose.Words dependency to your `pom.xml` if you use Maven:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
</dependency>
```

Or to `build.gradle` for Gradle:

```gradle
implementation 'com.aspose:aspose-words:24.10'
```

## Step 1: Create a blank Word document

The first step is to instantiate an empty `Document` object. This object represents the entire Word file and starts out with no content.

```java
// Step 1: Create a new blank document and a builder to edit it
Document doc = new Document();                 // Empty .docx container
DocumentBuilder builder = new DocumentBuilder(doc); // Helper for inserting elements
```

*Why this matters*: A blank document gives you a clean canvas. The `DocumentBuilder` simplifies inserting shapes, paragraphs, and other nodes without manually navigating the document tree.

*Waarom dit belangrijk is*: Een leeg document biedt je een schoon canvas. De `DocumentBuilder` vereenvoudigt het invoegen van vormen, alinea’s en andere knooppunten zonder handmatig door de documentboom te navigeren.

## Step 2: Insert a group shape to hold other drawing objects

A **group shape** acts like a container; any shape you add to it moves and formats together. This is the core of **how to group shapes** in Aspose.Words.

```java
// Step 2: Insert a group shape that will contain other drawing objects
// Width = 400 points, Height = 300 points (1 point = 1/72 inch)
GroupShape group = builder.insertGroupShape(400, 300);
```

*Why this matters*: Grouping shapes is useful when you need to treat several graphics as a single unit—e.g., moving a logo and its caption together.

*Waarom dit belangrijk is*: Het groeperen van vormen is handig wanneer je meerdere grafische elementen als één eenheid wilt behandelen — bijvoorbeeld een logo en de bijbehorende bijschrift samen verplaatsen.

## Step 3: Add a rectangle shape inside the group

Now we create a rectangle, set its dimensions, and attach it to the previously created group.

```java
// Step 3: Create a rectangle shape, set its size, and add it to the group
Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
rectangle.setWidth(200);   // 200 points ≈ 2.78 inches
rectangle.setHeight(100);  // 100 points ≈ 1.39 inches
group.appendChild(rectangle); // Place rectangle inside the group
```

*Why this matters*: By appending the rectangle to the `GroupShape`, it inherits the group's visibility and positioning. You can add as many shapes as needed—lines, images, text boxes—using the same `appendChild` method.

*Waarom dit belangrijk is*: Door de rechthoek toe te voegen aan de `GroupShape` erft hij de zichtbaarheid en positionering van de groep. Je kunt zoveel vormen toevoegen als nodig — lijnen, afbeeldingen, tekstvakken — met dezelfde `appendChild`‑methode.

## Step 4: Hide the entire group so it is not visible when the document opens

Sometimes you need to store metadata or placeholder graphics that should stay invisible until a later step. This is the essence of **how to hide shapes**.

```java
// Step 4: Hide the entire group so it is not visible when the document opens
group.setHidden(true);
```

*Why this matters*: Setting `Hidden` to `true` marks the group as invisible in the Word UI. The shape data remains in the file, allowing you to unhide it programmatically later if required.

*Waarom dit belangrijk is*: Het instellen van `Hidden` op `true` markeert de groep als onzichtbaar in de Word‑interface. De vormgegevens blijven in het bestand, zodat je ze later programmatisch kunt weergeven indien nodig.

## Step 5: Save the document to disk

Finally, persist the document to a location of your choice. The file will contain the hidden group shape.

```java
// Step 5: Save the document with the group shape
String outputPath = "output/GroupShapeExample.docx";
doc.save(outputPath);
System.out.println("Document saved to " + outputPath);
```

*Why this matters*: Saving finalizes all changes. The `output` folder should exist or you can create it programmatically with `new File("output").mkdirs();`.

*Waarom dit belangrijk is*: Opslaan maakt alle wijzigingen definitief. De map `output` moet bestaan of je kunt deze programmatisch aanmaken met `new File("output").mkdirs();`.

## Full, runnable example

Putting everything together, here is a self‑contained Java program you can compile and run directly.

```java
import com.aspose.words.*;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class GroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Ensure output directory exists
        Path outDir = Path.of("output");
        if (!Files.exists(outDir)) {
            Files.createDirectory(outDir);
        }

        // 1️⃣ Create a blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Insert a group shape (400x300 points)
        GroupShape group = builder.insertGroupShape(400, 300);

        // 3️⃣ Create a rectangle (200x100 points) and add it to the group
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(200);
        rectangle.setHeight(100);
        group.appendChild(rectangle);

        // 4️⃣ Hide the whole group
        group.setHidden(true);

        // 5️⃣ Save the file
        String outputFile = outDir.resolve("GroupShapeExample.docx").toString();
        doc.save(outputFile);
        System.out.println("Document successfully created at: " + outputFile);
    }
}
```

**Expected output**

When you open `GroupShapeExample.docx` in Microsoft Word, the document appears completely empty because the group shape is hidden. If you inspect the file with the Word “Selection Pane” (`Home → Editing → Select → Selection Pane…`), you’ll see a hidden group named “GroupShape”. Unchecking the eye icon will reveal the rectangle.

**Verwachte output**

Wanneer je `GroupShapeExample.docx` opent in Microsoft Word, lijkt het document volledig leeg omdat de groepsvorm verborgen is. Als je het bestand inspecteert met het Word‑“Selectiepaneel” (`Home → Editing → Select → Selection Pane…`), zie je een verborgen groep met de naam “GroupShape”. Het deselecteren van het oog‑icoon maakt de rechthoek zichtbaar.

## Common questions and edge‑case handling

| Question | Answer |
|----------|--------|
| *Can I unhide the group later?* | Yes. Retrieve the group via `doc.getChildNodes(NodeType.GROUP_SHAPE, true)` and call `setHidden(false)`. |
| *What if I need multiple shapes in the same group?* | Call `group.appendChild(otherShape)` for each additional shape. All children share the group's visibility and transformation. |
| *Does the hidden flag affect printing?* | Hidden shapes are **not** printed by default, matching Word’s behavior. |
| *Is there a performance impact when many hidden groups exist?* | Minimal. Hidden nodes are still part of the document tree, but they don’t increase rendering time noticeably. |
| *Can I set other properties (e.g., rotation) on the group?* | Absolutely. Use `group.setRotation(double angle)` or `group.setLeft(double x)`, `group.setTop(double y)` to reposition or rotate the entire group. |

| Vraag | Antwoord |
|-------|----------|
| *Kan ik de groep later weer zichtbaar maken?* | Ja. Haal de groep op via `doc.getChildNodes(NodeType.GROUP_SHAPE, true)` en roep `setHidden(false)` aan. |
| *Wat als ik meerdere vormen in dezelfde groep nodig heb?* | Roep `group.appendChild(otherShape)` aan voor elke extra vorm. Alle kinderen delen de zichtbaarheid en transformatie van de groep. |
| *Heeft de verborgen‑vlag invloed op afdrukken?* | Verborgen vormen worden standaard **niet** afgedrukt, overeenkomstig het gedrag van Word. |
| *Is er een prestatie‑impact wanneer er veel verborgen groepen bestaan?* | Minimaal. Verborgen knooppunten maken nog steeds deel uit van de documentboom, maar ze verhogen de render‑tijd niet merkbaar. |
| *Kan ik andere eigenschappen (bijv. rotatie) op de groep instellen?* | Zeker. Gebruik `group.setRotation(double angle)` of `group.setLeft(double x)`, `group.setTop(double y)` om de hele groep te verplaatsen of te roteren. |

## Pro tips

- **Use descriptive names**: Assign a meaningful name to the group (`group.setName("LogoGroup")`) to make later retrieval easier.  
  **Gebruik beschrijvende namen**: Geef de groep een betekenisvolle naam (`group.setName("LogoGroup")`) zodat later ophalen eenvoudiger wordt.
- **Batch hide/unhide**: If you need to toggle visibility for several groups, loop through them and set `Hidden` in one pass to reduce API calls.  
  **Batch verbergen/tonen**: Als je de zichtbaarheid van meerdere groepen wilt schakelen, loop er dan doorheen en stel `Hidden` in één keer in om API‑aanroepen te verminderen.
- **Combine with bookmarks**: Pair hidden groups with bookmarks to create interactive templates that can be programmatically revealed based on user input.  
  **Combineer met bladwijzers**: Koppel verborgen groepen aan bladwijzers om interactieve sjablonen te maken die programmatisch kunnen worden onthuld op basis van gebruikersinvoer.

## Next steps

Now that you’ve mastered **create blank word document**, **how to group shapes**, and **how to hide shapes**, you might explore:

- Adding images to a group shape (`ShapeType.IMAGE`).  
- Applying borders and fill colors to shapes for richer visuals.  
- Using the **Selection Pane** programmatically to list all hidden objects.  
- Converting the resulting `.docx` to PDF while preserving hidden elements (use `doc.save("output.pdf")`).

These extensions let you build sophisticated document templates, automated report generators, and dynamic Word‑based UI components.

---

*You’ve learned how to create a blank Word document, group drawing objects, hide them, and save the file using Java. Feel free to adapt the code for your own automation scenarios, and share your results in the comments!*

## What Should You Learn Next?

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step‑by‑step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Hoe een leeg Word‑document te maken en vormen te groeperen in Java](/words/english/java/images-shapes/how-to-create-a-blank-word-document-and-group-shapes-in-java/)
- [Hoe ellips‑ en rechthoek‑vormen in een groepsvorm in een Word‑document in te voegen met Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Een Word‑document programmatically maken, een vorm toevoegen en verbergen in Java met Aspose.Words](/words/english/java/images-shapes/create-word-document-programmatically-and-add-a-shape-in-jav/)