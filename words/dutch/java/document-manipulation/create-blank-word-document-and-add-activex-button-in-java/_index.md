---
category: general
date: 2026-12-20
description: Maak een leeg Word‑document in Java met Aspose.Words en leer hoe je een
  ActiveX‑opdrachtknop kunt invoegen, de afmetingen van de knop kunt instellen en
  het bestand kunt opslaan.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: nl
lastmod: 2026-12-20
og_description: Maak een leeg Word‑document in Java met Aspose.Words, voeg vervolgens
  een ActiveX‑opdrachtknop toe, stel de afmetingen in en sla het resultaat op.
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
title: Maak een leeg Word‑document en voeg een ActiveX‑knop toe in Java
url: /nl/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Maak een leeg Word‑document en voeg een ActiveX‑knop toe in Java

Als je een **leeg Word‑document** in Java moet maken, laat deze gids je zien hoe dat met Aspose.Words. Je leert ook **hoe je een ActiveX‑knop invoegt**, de grootte ervan configureert en het uiteindelijke bestand opslaat. De stappen werken met elke recente JDK en de gratis Aspose.Words for Java‑trial.

Een Word‑bestand programmatisch maken bespaart je handmatige opmaak en maakt geautomatiseerde rapportgeneratie mogelijk. Aan het einde van deze tutorial heb je een `.docx`‑bestand dat een ActiveX‑opdrachtknop bevat met het label “Click Me”.

## Vereisten

- Java 17 of later geïnstalleerd
- Maven of Gradle voor afhankelijkheidsbeheer
- Een Aspose.Words for Java‑licentie (of de evaluatieversie)  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- Basiskennis van Java‑programmeren

> **Pro tip:** Wanneer je het voorbeeld voor de eerste keer uitvoert, schrijft Aspose.Words een tijdelijk licentiebestand. Houd het bestand naast je gecompileerde JAR om evaluatiewaarschuwingen te vermijden.

## Maak een leeg Word‑document met Aspose.Words

De eerste stap is het instantieren van een `Document`‑object. Een leeg `Document` vertegenwoordigt een gloednieuw Word‑bestand dat geen alinea's, tabellen of andere elementen bevat.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` biedt een vloeiende API voor het toevoegen van inhoud, het invoegen van besturingselementen en het navigeren door de documentboom. Op dit moment bevindt het bestand zich nog in het geheugen; er is nog niets naar schijf geschreven.

## Hoe een ActiveX‑knop in het Word‑document in te voegen

Aspose.Words maakt de `Forms2OleControl`‑klasse beschikbaar om met legacy ActiveX‑besturingselementen te werken. De volgende aanroep maakt een **CommandButton**‑controle en plaatst de cursor op het invoegpunt.

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

De `insertForms2OleControl`‑methode retourneert een handle die je kunt configureren voordat het document wordt opgeslagen. Dit is de kern van **hoe je een activex‑knop invoegt** in een Word‑bestand met Java.

## Hoe de afmetingen van de knop in te stellen

Een knop die te klein of scheef staat, oogt onprofessioneel. Je kunt de breedte, hoogte en coördinaten aanpassen via de eigenschappen van de controle.

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

Deze vier regels beantwoorden **hoe je de afmetingen van de knop betrouwbaar instelt**. De waarden worden uitgedrukt in punten (1 pt = 1/72 inch), wat overeenkomt met het interne meetsysteem van Word.

## Stel de knopbijschrift in

De tekst die op de knop verschijnt, wordt geregeld door de `Caption`‑eigenschap. Het instellen van een duidelijke label verbetert de bruikbaarheid.

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

Je kunt `"Click Me"` vervangen door elke string die bij je toepassing past, zoals `"Submit"` of `"Generate Report"`.

## Sla het Word‑bestand op en verifieer het

Sla tenslotte het document op de schijf op. Het bestand zal de lege pagina en de nieuw ingevoegde ActiveX‑knop bevatten.

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

Na het uitvoeren van het programma, open `output/CommandButton.docx` in Microsoft Word. Je zou een enkele pagina moeten zien met een knop gepositioneerd op de door jou opgegeven coördinaten. Klikken op de knop in Word zal het standaard ActiveX‑gedrag activeren (wat meestal een no‑op is tenzij je een macro koppelt).

### Verwachte output

- Een bestand genaamd `CommandButton.docx` in de `output`‑map.
- Het document bevat één lege pagina.
- Een ActiveX **CommandButton** wordt weergegeven op (100 pt, 150 pt) met een grootte van 120 pt × 30 pt en het bijschrift “Click Me”.

## Volledig, uitvoerbaar voorbeeld

Hieronder staat het volledige bronbestand dat je kunt kopiëren naar je IDE. Alle benodigde imports zijn inbegrepen, en de code volgt de stap‑voor‑stap‑structuur zoals hierboven beschreven.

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

## Veelgestelde vragen en randgevallen

| Vraag | Antwoord |
|----------|--------|
| **Werkt de knop in alle versies van Word?** | De CommandButton is een legacy ActiveX‑controle die wordt ondersteund door desktop‑versies van Word op Windows. Hij verschijnt niet in Word voor macOS of Word Online. |
| **Kan ik een click‑handler macro programmatisch toevoegen?** | Aspose.Words embed geen VBA‑code. Je moet een macro handmatig of via het Word‑objectmodel toevoegen nadat het document is gegenereerd. |
| **Wat als ik een ander type controle nodig heb?** | Vervang `Forms2OleControlType.COMMAND_BUTTON` door een andere enum‑waarde, zoals `CHECK_BOX` of `OPTION_BUTTON`. |
| **Hoe de lettertype of kleur van de knop te wijzigen?** | Gebruik de methoden `setFontName`, `setFontSize` en `setForeColor` op het `Forms2OleControl`‑object. |
| **Is er een manier om de knop in een bestaand document in te voegen?** | Laad het bestaande bestand met `new Document("Existing.docx")` en volg vervolgens dezelfde invoegstappen. |

## Volgende stappen

- Verken **create word document java**‑technieken voor het toevoegen van tabellen, afbeeldingen en opgemaakte tekst.
- Combineer de knop met een VBA‑macro om aangepaste acties uit te voeren wanneer de gebruiker erop klikt.
- Gebruik de mail‑merge‑functie van Aspose.Words om gepersonaliseerde brieven te genereren die ActiveX‑besturingselementen bevatten.
- Voor cross‑platformoplossingen, overweeg het gebruik van Content Controls (`StructuredDocumentTag`) in plaats van ActiveX, die worden ondersteund in Word voor het web.

---

Door deze tutorial te volgen weet je nu hoe je **een leeg Word‑document maakt**, **een ActiveX‑opdrachtknop invoegt**, en **de afmetingen van de knop instelt** met Java. De aanpak werkt met elke recente JDK en geeft je volledige programmatische controle over Word‑bestanden, waardoor geautomatiseerde documentgeneratie voor rapporten, formulieren en interactieve sjablonen mogelijk wordt.

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap‑uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Maak een leeg Word‑document en voeg een ActiveX‑knop toe (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [Hoe een commandoknop in een Word‑document in te voegen met Java](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [Hoe een leeg Word‑document te maken met Aspose.Words voor Java](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}