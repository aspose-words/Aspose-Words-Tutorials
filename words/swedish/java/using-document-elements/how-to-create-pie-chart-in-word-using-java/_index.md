---
category: general
date: 2026-12-20
description: Hur man skapar ett cirkeldiagram i Word med Java. Följ den här steg‑för‑steg‑guiden
  för att infoga och formatera ett cirkeldiagram med Aspose.Words, inklusive sektionsexplosion.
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
language: sv
lastmod: 2026-12-20
og_description: Hur man skapar ett cirkeldiagram i Word med Java. Denna handledning
  guidar dig genom att infoga och formatera ett cirkeldiagram med Aspose.Words, inklusive
  att explodera en sektor.
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: Skapa ett cirkeldiagram i Word med Java – steg‑för‑steg‑guide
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
title: How to create pie chart in Word using Java
url: /sv/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man skapar ett cirkeldiagram i Word med Java

Att skapa ett cirkeldiagram i Word med Java är ett vanligt krav när du genererar rapporter eller instrumentpaneler programmässigt. I den här handledningen kommer du att lära dig hur du infogar ett cirkeldiagram i ett Word‑dokument med **Aspose.Words for Java**, formaterar det och framhäver en del genom att ange dess explosionsavstånd.

Du får en `.docx`‑fil som innehåller ett fullt stylat cirkeldiagram, redo att öppnas i Microsoft Word eller någon kompatibel visare. Ingen manuell redigering behövs efter att koden har körts. Guiden förutsätter att du har grundläggande kunskaper i Java och en recent version of Aspose.Words (24.10 eller senare) installerad.

## Vad du behöver

* Java 17 (eller någon stödd JDK)
* Aspose.Words for Java 24.10+ – metoden `setExplosion` lades till i denna version
* En IDE eller byggverktyg (Maven/Gradle) för att hantera Aspose.Words‑JAR‑filen
* Skrivrättighet till den utmatningskatalog där Word‑filen kommer att sparas

## Steg 1: Installera Aspose.Words för Java

Lägg till Aspose.Words‑beroendet i ditt projekt. Om du använder Maven, inkludera följande kodsnutt i `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

För Gradle, lägg till:

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

När biblioteket finns på klassvägen kan du importera de nödvändiga klasserna:

```java
import com.aspose.words.*;
```

> **Proffstips:** Håll Aspose.Words‑JAR‑filen på din klassväg vid körning; annars kommer klasserna `DocumentBuilder` och `Chart` inte att hittas.

## Steg 2: Skapa ett tomt Word‑dokument

Ett `Document`‑objekt representerar hela `.docx`‑paketet. Att börja med ett tomt dokument ger dig full kontroll över det innehåll du lägger till.

```java
// Create a new blank document
Document document = new Document();
```

`Document`‑konstruktorn skapar en minnesrepresentation av en Word‑fil. Ingen fil‑I/O sker vid detta tillfälle, så operationen är snabb och säker.

## Steg 3: Hämta en DocumentBuilder för att lägga till innehåll

`DocumentBuilder` är det primära API‑et för att infoga text, tabeller och diagram. Det fungerar som en markör som går igenom dokumentet.

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

Buildern placeras automatiskt i början av den första sektionen, redo för nästa infogningskommando.

## Steg 4: Infoga ett cirkeldiagram med en specifik storlek

Aspose.Words tillhandahåller metoden `insertChart`, som skapar ett diagram av den begärda `ChartType`. Metoden returnerar ett `Chart`‑objekt som du kan anpassa ytterligare.

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*Varför denna storlek?* En bredd på 400 pt (~5,5 tum) och en höjd på 300 pt (~4,2 tum) ger ett diagram som passar bekvämt på en standard A4‑ eller Letter‑sida utan att behöva extra skalning.

## Steg 5: Framför en del genom att ange dess explosionsavstånd

`Explosion`‑egenskapen drar en del bort från cirkelns centrum, vilket drar läsarens blick till den delen. Denna funktion introducerades i Aspose.Words 24.10, så se till att du använder den versionen eller en nyare.

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*Hur det fungerar:* `getSeries()` returnerar en samling dataserier; ett cirkeldiagram har vanligtvis en enda serie. `setExplosion(15)` flyttar delen 15 pt utåt, vilket skapar en visuell markering.

### Ytterligare formateringsalternativ (valfritt)

Du kan anpassa diagrammet ytterligare genom att komma åt dess `ChartData`‑ och `ChartTitle`‑objekt:

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

Dessa anrop krävs inte för det grundläggande scenariot "hur man skapar ett cirkeldiagram i Word", men visar flexibiliteten i **Word‑dokument‑diagram‑API**.

## Steg 6: Spara dokumentet som innehåller det formaterade cirkeldiagrammet

Skriv slutligen dokumentet till disk. Välj en plats som din Java‑process kan skriva till.

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

När du öppnar `PieChart.docx` i Microsoft Word kommer du att se ett cirkeldiagram med den första delen exploderad med 15 pt, en titel och datamärkningar om du har lagt till dem.

## Verifiera resultatet

1. Öppna den genererade filen i Word.  
2. Bekräfta att diagrammet visas med förväntad storlek (≈5,5 × 4,2 tum).  
3. Kontrollera att den första delen är tydligt separerad från resten (explosioneffekt).  
4. Om du har lagt till en titel eller datamärkningar, verifiera att de visas korrekt.

Om diagrammet saknas eller delen inte är exploderad, dubbelkolla att du använder Aspose.Words 24.10+ och att anropet `setExplosion` utförs efter att diagrammet har skapats.

## Vanliga fallgropar och hur man undviker dem

| Problem | Varför det händer | Lösning |
|-------|----------------|-----|
| `NoSuchMethodError` for `setExplosion` | Använder en äldre Aspose.Words‑version | Uppgradera till 24.10 eller senare |
| Chart appears blank | Ingen dataserie har lagts till eller serien är tom | Fyll serien med minst en datapunkt innan du anropar `setExplosion` |
| File not found on save | Utdatamappen finns inte eller saknar skrivrättighet | Skapa mappen (`new File("output").mkdirs()`) eller välj en skrivbar sökväg |
| Chart size is too large for the page | Bredd/höjd överskrider sidmarginalerna | Minska dimensionerna (t.ex. 350 × 250 pt) eller justera sidmarginalerna |

## Fullständigt, körbart exempel



## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstreras i denna guide. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man exploderar en cirkelsektion i Java – Aspose.Words diagramhandledning](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [Hur man skapar ett cirkeldiagram i Word och sparar docx som PDF](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [Hur man infogar ett cirkeldiagram i ett Word‑dokument med Java](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}