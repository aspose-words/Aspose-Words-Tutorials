---
category: general
date: 2026-11-28
description: verberg afbeelding in een Word‑document met Java – stapsgewijze handleiding
  met code om een afbeelding te verbergen, hoe je een afbeelding verbergt, het woord
  afbeelding verwijdert en de vorm onzichtbaar maakt.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- hide image word
- how to hide picture
- remove image word
- make shape invisible
- hide picture code
language: nl
lastmod: 2026-11-28
og_description: Verberg afbeelding in een Word‑document met Java. Volg deze tutorial
  om de code voor het verbergen van een afbeelding te leren, hoe je een afbeelding
  verbergt, een afbeelding verwijdert en een vorm onzichtbaar maakt.
og_image_alt: Screenshot of a Word document after hide image word operation
og_title: Afbeelding woord verbergen in Word met Java – volledige codegids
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
title: Hoe een afbeeldingwoord te verbergen in een Word‑document met Java
url: /nl/java/images-shapes/how-to-hide-image-word-in-a-word-document-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe een afbeelding te verbergen in een Word‑document met Java

Als je een **afbeelding** in een Word‑document moet **verbergen**, laat deze gids je precies zien hoe je dat doet met Java. Je leert ook **hoe je een afbeelding programmatically kunt verbergen**, bekijkt de **code om afbeelding te verbergen**, en begrijpt hoe je **een afbeelding kunt verwijderen** of **een vorm onzichtbaar kunt maken** wanneer dat nodig is.

In deze tutorial leer je:

* Laad een `.docx`‑bestand met Aspose.Words for Java.  
* Zoek de eerste afbeelding (of een willekeurige vorm) in het document.  
* Stel de `hidden`‑eigenschap van de vorm in zodat de afbeelding niet wordt weergegeven in de UI.  
* Sla het gewijzigde bestand op terwijl alle andere inhoud behouden blijft.

De stappen werken met Aspose.Words 23.12 (de nieuwste release op het moment van schrijven) en vereisen alleen een Java‑runtime 8 of hoger.

## Vereisten

* Java 8 of nieuwer geïnstalleerd.  
* Maven of Gradle voor afhankelijkheidsbeheer (het voorbeeld gebruikt Maven).  
* Aspose.Words for Java‑bibliotheek – voeg de volgende afhankelijkheid toe aan je `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>23.12</version>
</dependency>
```

* Een Word‑document (`input.docx`) dat minstens één afbeelding of vorm bevat die je wilt verbergen.

## Afbeelding verbergen met Aspose.Words

De kern van de oplossing bestaat uit een paar API‑aanroepen die **afbeelding verbergen** door de vorm als verborgen te markeren. Dezelfde aanpak voldoet ook aan de vereiste om **een vorm onzichtbaar te maken**.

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

### Waarom dit werkt

* `Document.getChild(NodeType.SHAPE, 0, true)` doorloopt de documentboom en retourneert de eerste `Shape`‑node, die afbeeldingen, tekeningen of elk grafisch object vertegenwoordigt.  
* `Shape.setHidden(true)` stelt het onderliggende Word‑*Hidden*‑attribuut in. Word‑processors behandelen verborgen objecten als onzichtbaar in de UI terwijl ze in de bestandsstructuur blijven, waardoor **een vorm onzichtbaar maken** wordt gerealiseerd.  
* Het opslaan van het document schrijft het bijgewerkte attribuut terug naar het `.docx`‑pakket, zodat elke toepassing die de verborgen‑vlag respecteert (bijv. Microsoft Word, LibreOffice) de afbeelding niet weergeeft.

## Hoe een afbeelding programmatically verbergen

Als je liever afbeeldingen target op naam, een ander afbeeldingstype, of een specifieke alinea, kun je over alle vormen itereren en alleen de overeenkomende verbergen. Dit toont het **hoe een afbeelding te verbergen**‑patroon en breidt de basis **code om afbeelding te verbergen** uit.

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

*De lus iterereert over elke vorm, controleert of het een afbeelding is, en verbergt deze vervolgens op basis van aangepaste criteria. Dit is handig wanneer je **afbeelding moet verwijderen** alleen onder bepaalde voorwaarden.*

## Afbeelding verwijderen uit het document

Soms wil je de afbeelding volledig verwijderen in plaats van alleen te verbergen. Het volgende fragment laat zien hoe je **afbeelding kunt verwijderen** terwijl de omliggende tekst intact blijft.

```java
// Remove the shape from its parent node
Node parent = picture.getParentNode();
if (parent != null) {
    parent.removeChild(picture);
}
```

*Het verwijderen van de node elimineert de afbeeldingsgegevens uit het documentpakket, wat de bestandsgrootte kan verkleinen als er veel afbeeldingen worden verwijderd.*

## Vorm onzichtbaar maken – extra opties

Word ondersteunt ook een *Visible*‑eigenschap op vormen. Het instellen van `Visible` op `false` is een andere manier om het **vorm onzichtbaar maken**‑effect te bereiken, vooral voor oudere documenten die de verborgen‑vlag negeren.

```java
picture.setVisible(false);
```

*Gebruik deze eigenschap wanneer je een document tegenkomt dat verborgen afbeeldingen nog steeds toont in bepaalde viewers.*

## Code om afbeelding te verbergen regel voor regel uitgelegd

| Regel | Uitleg |
|------|--------|
| `Document doc = new Document("YOUR_DIRECTORY/input.docx");` | Laadt het bron‑`.docx`‑bestand in het geheugen. |
| `Shape picture = (Shape) doc.getChild(NodeType.SHAPE, 0, true);` | Haalt de eerste vorm op (meestal de eerste afbeelding). |
| `picture.setHidden(true);` | Markeert de vorm als verborgen, waardoor aan de **afbeelding verbergen**‑vereiste wordt voldaan. |
| `doc.save("YOUR_DIRECTORY/output.docx");` | Schrijft het gewijzigde document naar schijf, waarbij het verborgen attribuut behouden blijft. |

Het uitvoeren van het programma genereert `output.docx` waarin de oorspronkelijke afbeelding onzichtbaar is in de UI van Word, maar nog wel aanwezig in het bestand, zodat je deze later indien nodig kunt weer zichtbaar maken.

## Verwacht resultaat

Open `output.docx` in Microsoft Word:

* De afbeelding die oorspronkelijk zichtbaar was, wordt nu weggelaten in de paginaview.  
* Als je “Verborgen tekst weergeven” inschakelt (Word → Opties → Weergave), verschijnt de verborgen afbeelding opnieuw, wat bevestigt dat de vorm alleen verborgen was, niet verwijderd.

Dit gedrag komt overeen met de bedoeling van de **code om afbeelding te verbergen** en toont hoe je **een vorm onzichtbaar kunt maken** zonder de onderliggende gegevens te verliezen.

## Veelvoorkomende valkuilen en pro‑tips

* **Null‑controles** – Controleer altijd of `doc.getChild(NodeType.SHAPE, …)` een niet‑null object retourneert; anders krijg je een `NullPointerException`.  
* **Meerdere afbeeldingen** – Het voorbeeld verbergt alleen de eerste vorm. Gebruik het iteratie‑patroon uit de **hoe een afbeelding te verbergen**‑sectie wanneer documenten meerdere afbeeldingen bevatten.  
* **Prestaties** – Overweeg voor zeer grote documenten alleen de benodigde secties te laden met `LoadOptions` om het geheugenverbruik te verminderen.  
* **Compatibiliteit** – De verborgen‑vlag wordt gerespecteerd door Word 2010 en later. Oudere viewers kunnen de afbeelding nog steeds weergeven; gebruik in dat geval `setVisible(false)` als fallback.

## Conclusie

Je weet nu hoe je **een afbeelding kunt verbergen** in een Word‑document met Java, hoe je de **code om afbeelding te verbergen** schrijft, en hoe je **een afbeelding kunt verwijderen** of **een vorm onzichtbaar kunt maken** wanneer jouw scenario dat vereist. Door gebruik te maken van Aspose.Words for Java blijft de oplossing beknopt, betrouwbaar en eenvoudig te integreren in grotere automatiserings‑pipelines.

**Volgende stappen**

* Verken de Aspose.Words‑API om vormen conditioneel te verbergen of weer zichtbaar te maken op basis van aangepaste metadata.  
* Combineer deze techniek met documentconversie (bijv. DOCX → PDF) om schone PDF‑bestanden te produceren zonder verborgen grafische elementen.  
* Bekijk het **hoe een afbeelding te verbergen**‑patroon voor andere bestandstypen zoals Excel of PowerPoint met behulp van de bijbehorende Aspose‑bibliotheken.

Veel programmeerplezier!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Maak nieuw Word‑document met een verborgen afbeelding – stap‑voor‑stap gids](/words/english/java/images-shapes/create-new-word-document-with-a-hidden-picture-step-by-step/)
- [Maak Word‑document Java – Afbeeldingen invoegen en verbergen met Aspose.Words](/words/english/java/images-shapes/create-word-document-java-insert-and-hide-images-with-aspose/)
- [Hoe een vorm te verbergen in een Word‑document met Java](/words/english/java/images-shapes/how-to-hide-shape-in-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}