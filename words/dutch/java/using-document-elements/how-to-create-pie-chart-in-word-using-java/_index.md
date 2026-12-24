---
category: general
date: 2026-12-20
description: Hoe maak je een cirkeldiagram in Word met Java. Volg deze stapsgewijze
  handleiding om een cirkeldiagram in te voegen en op te maken met Aspose.Words, inclusief
  het exploderen van een segment.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to create pie chart in word
- Aspose.Words pie chart
- Java insertChart example
- Word document chart API
- chart explosion distance
- format pie chart in Word
language: nl
lastmod: 2026-12-20
og_description: How to create pie chart in Word using Java. This tutorial walks you
  through inserting and formatting a pie chart with Aspose.Words, including exploding
  a slice.
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: Maak een cirkeldiagram in Word met Java – stapsgewijze handleiding
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  headline: How to create pie chart in Word using Java
  type: TechArticle
- description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  name: How to create pie chart in Word using Java
  steps:
  - name: Open the generated file in Word.
    text: Open the generated file in Word.
  - name: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
    text: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
  - name: Check that the first slice is visibly separated from the rest (explosion
      effect).
    text: Check that the first slice is visibly separated from the rest (explosion
      effect).
  - name: If you added a title or data labels, verify they display correctly.
    text: If you added a title or data labels, verify they display correctly.
  type: HowTo
tags:
- Aspose.Words
- Java
- Word automation
title: Hoe maak je een cirkeldiagram in Word met Java
url: /nl/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe maak je een taartdiagram in Word met Java

Hoe maak je een taartdiagram in Word met Java is een veelvoorkomende eis wanneer je rapporten of dashboards programmatisch genereert. In deze tutorial leer je hoe je een taartdiagram in een Word‑document invoegt met **Aspose.Words for Java**, het formatteert en een partitie benadrukt door de explosie‑afstand in te stellen.

Je eindigt met een `.docx`‑bestand dat een volledig gestylede taartdiagram bevat, klaar om te openen in Microsoft Word of een compatibele viewer. Handmatige bewerking is niet nodig nadat de code is uitgevoerd. De gids gaat ervan uit dat je basiskennis van Java hebt en een recente versie van Aspose.Words (24.10 of later) geïnstalleerd is.

## Wat je nodig hebt

* Java 17 (of een ondersteunde JDK)
* Aspose.Words for Java 24.10+ – de `setExplosion`‑methode is toegevoegd in deze release
* Een IDE of build‑tool (Maven/Gradle) om de Aspose.Words‑JAR te beheren
* Schrijfrechten voor de uitvoermap waar het Word‑bestand wordt opgeslagen

## Stap 1: Installeer Aspose.Words for Java

Voeg de Aspose.Words‑dependency toe aan je project. Als je Maven gebruikt, voeg dan het volgende fragment toe aan `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

Voor Gradle, voeg toe:

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

Zodra de bibliotheek op het classpath staat, kun je de benodigde klassen importeren:

```java
import com.aspose.words.*;
```

> **Pro tip:** Houd de Aspose.Words‑JAR op je classpath tijdens runtime; anders worden de `DocumentBuilder`‑ en `Chart`‑klassen niet gevonden.

## Stap 2: Maak een leeg Word‑document

Een `Document`‑object vertegenwoordigt het volledige `.docx`‑pakket. Beginnen met een leeg document geeft je volledige controle over de inhoud die je toevoegt.

```java
// Create a new blank document
Document document = new Document();
```

De `Document`‑constructor maakt een in‑memory weergave van een Word‑bestand. Er vindt op dit moment geen bestands‑I/O plaats, waardoor de bewerking snel en veilig is.

## Stap 3: Verkrijg een DocumentBuilder om inhoud toe te voegen

`DocumentBuilder` is de primaire API voor het invoegen van tekst, tabellen en diagrammen. Het werkt als een cursor die door het document beweegt.

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

De builder wordt automatisch gepositioneerd aan het begin van de eerste sectie, klaar voor de volgende invoeropdracht.

## Stap 4: Voeg een taartdiagram toe met een specifieke grootte

Aspose.Words biedt de `insertChart`‑methode, die een diagram van het opgegeven `ChartType` maakt. De methode retourneert een `Chart`‑object dat je verder kunt aanpassen.

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*Waarom deze grootte?* Een breedte van 400 pt (~5,5 in) en een hoogte van 300 pt (~4,2 in) levert een diagram op dat comfortabel op een standaard A4‑ of Letter‑pagina past zonder extra schaling.

## Stap 5: Benadruk een partitie door de explosie‑afstand in te stellen

De eigenschap `Explosion` trekt een partitie weg van het midden van de taart, waardoor de lezer de aandacht op dat segment richt. Deze functie werd geïntroduceerd in Aspose.Words 24.10, zorg dus dat je die versie of nieuwer gebruikt.

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*Hoe het werkt:* `getSeries()` retourneert een collectie gegevensreeksen; een taartdiagram heeft meestal één reeks. `setExplosion(15)` verplaatst de partitie 15 pt naar buiten, waardoor een visuele highlight ontstaat.

### Extra opmaakopties (optioneel)

Je kunt het diagram verder aanpassen door de objecten `ChartData` en `ChartTitle` te benaderen:

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

Deze aanroepen zijn niet vereist voor het basis‑scenario “hoe maak je een taartdiagram in Word”, maar tonen de flexibiliteit van de **Word document chart API**.

## Stap 6: Sla het document met het opgemaakte taartdiagram op

Schrijf tenslotte het document naar schijf. Kies een locatie waar je Java‑proces schrijfrechten heeft.

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

Wanneer je `PieChart.docx` opent in Microsoft Word, zie je een taartdiagram waarvan de eerste partitie met 15 pt is geëxplodeerd, een titel heeft, en (indien toegevoegd) gegevenslabels.

## Controleer het resultaat

1. Open het gegenereerde bestand in Word.  
2. Bevestig dat het diagram de verwachte grootte heeft (≈5,5 × 4,2 inch).  
3. Controleer dat de eerste partitie duidelijk gescheiden is van de rest (explosie‑effect).  
4. Als je een titel of gegevenslabels hebt toegevoegd, controleer dan of deze correct worden weergegeven.

Als het diagram ontbreekt of de partitie niet geëxplodeerd is, controleer dan of je Aspose.Words 24.10+ gebruikt en of de `setExplosion`‑aanroep wordt uitgevoerd nadat het diagram is aangemaakt.

## Veelvoorkomende valkuilen en hoe ze te vermijden

| Probleem | Waarom het gebeurt | Oplossing |
|----------|--------------------|-----------|
| `NoSuchMethodError` voor `setExplosion` | Een oudere versie van Aspose.Words wordt gebruikt | Upgrade naar 24.10 of later |
| Diagram verschijnt leeg | Geen gegevensreeks toegevoegd of reeks is leeg | Voeg minimaal één gegevenspunt toe aan de reeks vóór het aanroepen van `setExplosion` |
| Bestand niet gevonden bij opslaan | Uitvoermap bestaat niet of er ontbreken schrijfrechten | Maak de map (`new File("output").mkdirs()`) of kies een pad met schrijfrechten |
| Diagram is te groot voor de pagina | Breedte/hoogte overschrijdt paginamarges | Verklein de afmetingen (bijv. 350 × 250 pt) of pas de paginamarges aan |

## Volledig, uitvoerbaar voorbeeld



## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat complete werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe een taartpartitie te laten exploderen in Java – Aspose.Words diagram‑tutorial](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [Hoe een taartdiagram in Word te maken en docx op te slaan als PDF](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [Hoe een taartdiagram in een Word‑document in te voegen met Java](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}