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
language: nl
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
title: Maak een rechthoekvorm en groepeer vormen in Word met Java
url: /nl/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Rechthoekvorm maken en shapes groeperen in Word met Java

Als je een **rectangle shape** in een Word‑document wilt maken met Java, laat deze gids je precies zien hoe. Je leert ook hoe je **group shapes in Word**, **add line shape**, **set fill color**, en **set line color** kunt gebruiken — allemaal in één uitvoerbaar voorbeeld.

Werken met Word via code voelt vaak als het jongleren met veel kleine objecten. Deze tutorial verwijdert het giswerk door je stap voor stap mee te nemen, van het initialiseren van het document tot het opslaan van het uiteindelijke bestand. Aan het einde heb je een `.docx`‑bestand dat een rechthoek en een lijn bevat, beide ingesloten in een `GroupShape`.

## Vereisten

* Java 17 (of een recente JDK) geïnstalleerd.
* De Aspose.Words for Java‑bibliotheek toegevoegd aan je project (Maven Central‑coördinaten: `com.aspose:aspose-words:23.12`).
* Basiskennis van Java‑syntaxis en objectgeoriënteerd programmeren.

Er zijn geen extra tools nodig; de code draait op elk platform dat Java ondersteunt.

## Stap 1: rectangle shape maken met DocumentBuilder

De eerste taak is een leeg document aanmaken en een rechthoek in te voegen. De rechthoek wordt later onderdeel van een gegroepeerde vorm.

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

*Waarom deze stap belangrijk is:* `DocumentBuilder` biedt een high‑level API voor het direct invoegen van objecten in de documentstroom. Door eerst een `GroupShape` te maken, zorg je ervoor dat zowel de rechthoek als de lijn dezelfde coördinatenruimte delen, waardoor latere positionering voorspelbaar wordt.

## Stap 2: group shapes in Word met een GroupShape

Een `GroupShape` functioneert als een canvas dat meerdere child‑shapes kan bevatten. Het toevoegen van de rechthoek aan de groep houdt deze georganiseerd en maakt collectieve transformaties mogelijk (bijv. beide shapes tegelijk verplaatsen).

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

*Tip:* Pas `setLeft` en `setTop` aan om de rechthoek precies te positioneren waar je deze binnen de groep nodig hebt.

## Stap 3: line shape toevoegen aan de groep

Nu voegen we een lijn in die hetzelfde coördinatensysteem deelt als de rechthoek. Dit toont hoe je **add line shape** kunt toevoegen aan een gegroepeerde collectie.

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

*Waarom dit werkt:* Het uiterlijk van een lijn wordt bepaald door de breedte en de `LineFormat`‑eigenschappen, niet door de hoogte. Door de hoogte op `0` te zetten, blijft de lijn perfect horizontaal.

## Stap 4: fill color instellen voor de rechthoek

Een rechthoek zonder vulling is onzichtbaar tegen een witte pagina. Gebruik **set fill color** om deze te laten opvallen.

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*Praktische opmerking:* `java.awt.Color` biedt een breed scala aan vooraf gedefinieerde kleuren. Je kunt ook aangepaste kleuren maken met `new Color(r, g, b)`.

## Stap 5: line color instellen voor de lijn

Evenzo heeft een lijn een streepkleur nodig om zichtbaar te zijn. Deze stap toont **set line color**.

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*Tip:* `LineFormat` regelt niet alleen de kleur, maar ook de streepstijl, dikte en eindpunten. Voel je vrij om `setWeight`, `setDashStyle`, enz. te verkennen voor rijkere visuals.

## Stap 6: Document opslaan met de gegroepeerde shapes

Tot slot schrijf je het document naar de schijf. Het resulterende bestand bevat de rechthoek en de lijn, beide binnen één enkele groep.

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**Verwacht resultaat:** Het openen van `GroupShapeDemo.docx` in Microsoft Word toont een lichtgrijze rechthoek en een blauwe horizontale lijn, beide selecteerbaar als één gegroepeerd object. Je kunt ze samen verplaatsen, van grootte wijzigen of roteren, wat ideaal is voor het programmatisch maken van complexe diagrammen.

## Volledig, uitvoerbaar voorbeeld

Hieronder staat het volledige programma zonder weggelaten delen. Kopieer het naar een `InsertGroupShapeDemo.java`‑bestand, voeg de Aspose.Words‑dependency toe en voer het uit.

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

Voer het programma uit met:

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

Het gegenereerde `GroupShapeDemo.docx` wordt geplaatst in de huidige map.

## Veelgestelde vragen en randgevallen

| Vraag | Antwoord |
|----------|--------|
| **Kan ik meer dan twee shapes toevoegen?** | Ja. Roep `group.appendChild(yourShape)` aan voor elke extra shape. |
| **Wat als ik een geroteerde groep nodig heb?** | Na het maken van de groep, gebruik `group.setRotationAngle(angleInDegrees)` om de hele collectie te roteren. |
| **Is er een limiet aan de groepsgrootte?** | De groepsgrootte wordt bepaald door de afmetingen die je doorgeeft aan `insertGroupShape(width, height)`. Verhoog deze waarden als je shapes buiten de huidige grenzen uitsteken. |
| **Hoe wijzig ik de rand van de rechthoek?** | Gebruik `rectangle.getLineFormat().setColor(Color.BLACK)` en `rectangle.getLineFormat().setWeight(1.0)` om de randkleur en -dikte in te stellen. |
| **Welke versie van Aspose.Words is vereist?** | De code werkt met Aspose.Words for Java 23.12 en later; eerdere versies kunnen andere methodesignatures hebben. |

## Conclusie

Je hebt geleerd hoe je **create rectangle shape** in een Word‑document met Java kunt maken, **group shapes in Word**, **add line shape**, **set fill color** en **set line color**. Dit end‑to‑end voorbeeld geeft je een stevige basis om rijkere Word‑documenten programmatisch te bouwen.

Vervolgens kun je overwegen om te verkennen:

* **Tekst toepassen op shapes** (`Shape.setText`).
* **Gebruik van `ShapeType.OVAL` of `ShapeType.PICTURE`** voor meer visuele variatie.
* **Het document exporteren naar PDF** (`doc.save("output.pdf", SaveFormat.PDF)`).

Voel je vrij om te experimenteren met verschillende kleuren, maten en groeps‑transformaties om aan je eigen rapportage‑ of diagramgeneratiebehoeften te voldoen. Veel plezier met coderen!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Rectangle shape toevoegen en group shapes in Java](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [Hoe ellips- en rectangle shapes te maken en in te voegen binnen een group shape in een Word‑document met Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Word‑document maken met Java – shape verbergen en fill color instellen](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}