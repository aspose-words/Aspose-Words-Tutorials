---
category: general
date: 2026-11-28
description: Leer hoe je een cirkeldiagram maakt in Word met Aspose.Words, leidende
  lijnen aan het diagram toevoegt en een diagram volledig aanpast in een Word‑document.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: nl
lastmod: 2026-11-28
og_description: Maak snel een taartdiagram in Word met Aspose.Words. Deze gids laat
  zien hoe je leidende lijnen aan het diagram toevoegt en het resultaat in een Word‑document
  aanpast.
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: Maak een cirkeldiagram in Word met Aspose.Words
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  headline: Create pie chart in Word with Aspose.Words
  type: TechArticle
- description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  name: Create pie chart in Word with Aspose.Words
  steps:
  - name: – Create a new blank document
    text: First, instantiate a `Document` object and a `DocumentBuilder`. The builder
      gives you a fluent API for inserting content.
  - name: – Insert the pie chart into the Word document
    text: Aspose.Words provides `InsertChart` which creates a chart of the requested
      type and size. Here we ask for a **Pie** chart that is 400 × 300 points.
  - name: – Access the chart’s data series
    text: A pie chart contains a single data series by default. You retrieve it through
      the `Series` collection, which allows you to modify slice behavior and label
      options.
  - name: – Customize the series – explode slices and add leader lines
    text: 'Now we apply three common customizations:'
  - name: – Save the document containing the chart
    text: Finally, write the document to disk. The file can be opened in Microsoft
      Word, Google Docs, or any compatible viewer.
  - name: Add data to the pie series
    text: 'By default the chart contains placeholder data. Replace it with real values:'
  - name: Change chart size dynamically
    text: 'If the document layout requires a different size, adjust the dimensions
      when you call `InsertChart`:'
  - name: Use a doughnut chart instead of a pie
    text: 'Switch the chart type and keep the same series customizations:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Chart
- Word automation
title: Maak een cirkeldiagram in Word met Aspose.Words
url: /nl/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Maak een cirkeldiagram in Word met Aspose.Words

Als je een **cirkeldiagram in Word wilt maken**, laat deze gids je de exacte stappen zien om een professioneel uitziend diagram direct vanuit C# te genereren. Je leert ook hoe je **leidende lijnen aan het diagram kunt toevoegen**, wat de leesbaarheid van labels verbetert, en je ziet hoe je het diagram in een Word‑document kunt insluiten.

Het genereren van een diagram in een Word‑bestand voelt vaak als een meerstappig proces, maar Aspose.Words abstraheert de complexiteit. Aan het einde van deze tutorial kun je **een diagram in een Word‑document** programmatisch maken, het uiterlijk aanpassen en het resultaat opslaan als een .docx‑bestand dat klaar is voor distributie.

## Vereisten

* .NET 6.0 (of later) geïnstalleerd – Aspose.Words ondersteunt .NET Standard 2.0 en hoger.
* Een gelicentieerde kopie van **Aspose.Words for .NET** (de gratis proefversie werkt voor experimenten).
* Een IDE zoals Visual Studio 2022 of Visual Studio Code.

Er zijn geen extra NuGet‑pakketten vereist naast `Aspose.Words`.

## Hoe een cirkeldiagram in Word te maken

De kernworkflow bestaat uit vier logische stappen: een document maken, een cirkeldiagram invoegen, de serie opmaken en het bestand opslaan. Elke stap wordt hieronder uitgelegd.

### Stap 1 – Maak een nieuw leeg document

Instantieer eerst een `Document`‑object en een `DocumentBuilder`. De builder biedt een vloeiende API voor het invoegen van inhoud.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Waarom dit belangrijk is*: Het `Document` vertegenwoordigt de container die het diagram zal bevatten, terwijl de `DocumentBuilder` het invoegpunt bijhoudt. Beginnen met een leeg document zorgt ervoor dat het diagram op de eerste pagina verschijnt.

### Stap 2 – Voeg het cirkeldiagram toe aan het Word‑document

Aspose.Words biedt `InsertChart`, waarmee een diagram van het gevraagde type en formaat wordt gemaakt. Hier vragen we om een **Pie**‑diagram van 400 × 300 punten.

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Waarom dit belangrijk is*: `InsertChart` voegt automatisch een nieuwe alinea toe, plaatst het diagram erin en retourneert een `Chart`‑object dat je verder kunt aanpassen. Het diagram maakt nu deel uit van de tekenlaag van het Word‑document.

### Stap 3 – Toegang tot de gegevensreeks van het diagram

Een cirkeldiagram bevat standaard één gegevensreeks. Je haalt deze op via de `Series`‑collectie, waarmee je het gedrag van de segmenten en labelopties kunt aanpassen.

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Waarom dit belangrijk is*: Het `ChartSeries`‑object biedt eigenschappen die visuele aspecten regelen, zoals het exploderen van segmenten, de grootte van het donutgat en leidende lijnen. Het aanpassen van deze eigenschappen stemt het diagram af op jouw rapportagestijl.

### Stap 4 – Pas de reeks aan – explodeer segmenten en voeg leidende lijnen toe

Nu passen we drie veelvoorkomende aanpassingen toe:

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Waarom dit belangrijk is*:  

* **Exploding slices** trekt de aandacht naar elk segment, wat nuttig is tijdens presentaties.  
* **DoughnutHoleSize** is alleen relevant voor donut‑diagrammen, maar de eigenschap wordt behouden voor de volledigheid.  
* **ShowLeaderLines** (de stap **add leader lines to chart**) maakt label‑lijnen zichtbaar, waardoor overlapping wordt voorkomen wanneer segmentlabels lang zijn.

### Stap 5 – Sla het document met het diagram op

Schrijf tenslotte het document naar schijf. Het bestand kan worden geopend in Microsoft Word, Google Docs of een andere compatibele viewer.

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

Wanneer je `PieChart.docx` opent, zie je een cirkeldiagram met geëxplodeerde segmenten en duidelijke leidende lijnen die elk label met zijn segment verbinden.

## Diagram in Word‑document maken – alternatieve scenario's

Hieronder staan enkele variaties die je kunt tegenkomen bij het **maken van een diagram in een Word‑document** voor verschillende zakelijke behoeften.

### Voeg gegevens toe aan de cirkelreeks

Standaard bevat het diagram placeholder‑gegevens. Vervang deze door echte waarden:

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### Pas de diagramgrootte dynamisch aan

Als de documentlay-out een andere grootte vereist, pas dan de afmetingen aan wanneer je `InsertChart` aanroept:

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### Gebruik een donut‑diagram in plaats van een cirkel

Verander het diagramtype en behoud dezelfde aanpassingen van de reeks:

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

Hoewel de primaire focus van deze tutorial **een cirkeldiagram in Word maken** is, werkt hetzelfde patroon voor andere diagramtypen die door Aspose.Words worden ondersteund.

## Verwachte output

Het uitvoeren van het volledige programma genereert een bestand `PieChart.docx`. Het openen van het bestand toont:

* Een enkele pagina met een gecentreerd cirkeldiagram.
* Elk segment is met 15 % naar buiten geëxplodeerd.
* Leidende lijnen getekend van elk datalabel naar het bijbehorende segment.
* Geen donutgat (omdat het diagramtype Pie is).

Het visuele resultaat voldoet aan de gangbare normen voor bedrijfsrapporten en kan in Word verder worden gekopieerd, vergroot of gestyled.

## Volledige broncode

Hieronder staat het volledige, kant‑klaar voorbeeld dat elke stap hierboven beschrijft.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

class Program
{
    static void Main()
    {
        // 1️⃣ Create a new blank document and a DocumentBuilder
        Document document = new Document();
        DocumentBuilder builder = new DocumentBuilder(document);

        // 2️⃣ Insert a Pie chart with the desired size
        Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);

        // 3️⃣ Access the first series of the chart (the data series)
        ChartSeries pieSeries = pieChart.Series[0];

        // 4️⃣ Apply formatting to the series
        pieSeries.PieSliceExplosion = 15;   // explode each slice by 15 %
        pieSeries.DoughnutHoleSize = 30;    // ignored for Pie, kept for completeness
        pieSeries.ShowLeaderLines = true;   // **add leader lines to chart**

        // Optional: replace placeholder data with real values
        pieSeries.DataLabelCollection.ShowCategoryName = true;
        pieSeries.DataLabelCollection.ShowValue = true;
        pieSeries.Clear();
        pieSeries.Add(40, "Apples");
        pieSeries.Add(30, "Bananas");
        pieSeries.Add(30, "Cherries");

        // 5️⃣ Save the document containing the chart
        document.Save("PieChart.docx");
    }
}
```

> **Tip:** Als je een licentie‑exception tegenkomt, zorg er dan voor dat je je Aspose.Words‑licentie toepast voordat je het `Document`‑object maakt:

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## Conclusie

Je weet nu hoe je **een cirkeldiagram in Word** programmatisch kunt maken met Aspose.Words, hoe je **leidende lijnen aan het diagram kunt toevoegen**, en hoe je het resultaat in een Word‑document kunt insluiten. Met dezelfde aanpak kun je **een diagram in een Word‑document** maken voor andere diagramtypen, gegevens aanpassen en visuele eigenschappen fijn afstemmen.

Vanaf hier kun je het volgende verkennen:

* Titels toevoegen en

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stapsgewijze uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe een cirkeldiagram in een Word‑document te maken met Aspose.Words](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [Cirkeldiagram Word‑document maken met Aspose.Words](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [Hoe een cirkeldiagram aan een Word‑document toe te voegen met Java](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}