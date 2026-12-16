---
category: general
date: 2026-11-28
description: Lär dig hur du skapar ett cirkeldiagram i Word med Aspose.Words, lägger
  till ledlinjer till diagrammet och anpassar ett diagram fullt ut i ett Word-dokument.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: sv
lastmod: 2026-11-28
og_description: Skapa pajdiagram i Word snabbt med Aspose.Words. Den här guiden visar
  hur du lägger till ledlinjer i diagrammet och anpassar resultatet i ett Word‑dokument.
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: Skapa cirkeldiagram i Word med Aspose.Words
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
title: Skapa cirkeldiagram i Word med Aspose.Words
url: /sv/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Skapa cirkeldiagram i Word med Aspose.Words

Om du behöver **skapa cirkeldiagram i Word**, visar den här guiden de exakta stegen för att generera ett professionellt diagram direkt från C#. Du får också lära dig hur du **lägger till ledarlinjer till diagrammet**, vilket förbättrar läsbarheten för etiketter, och ser hur du bäddar in diagrammet i ett Word‑dokument.

Att generera ett diagram i en Word‑fil känns ofta som en flerstegsprocess, men Aspose.Words döljer komplexiteten. I slutet av den här handledningen kommer du att kunna **skapa diagram i Word‑dokument** programatiskt, anpassa dess utseende och spara resultatet som en .docx‑fil klar för distribution.

## Förutsättningar

Innan du börjar, se till att du har:

* .NET 6.0 (eller senare) installerat – Aspose.Words stödjer .NET Standard 2.0 och senare.
* En licensierad kopia av **Aspose.Words for .NET** (gratis provversion fungerar för experiment).
* En IDE såsom Visual Studio 2022 eller Visual Studio Code.

Inga ytterligare NuGet‑paket krävs utöver `Aspose.Words`.

## Så här skapar du cirkeldiagram i Word

Det grundläggande arbetsflödet består av fyra logiska steg: skapa ett dokument, infoga ett cirkeldiagram, formatera serien och spara filen. Varje steg förklaras nedan.

### Steg 1 – Skapa ett nytt tomt dokument

Först instansierar du ett `Document`‑objekt och en `DocumentBuilder`. Buildern ger dig ett flytande API för att infoga innehåll.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Varför detta är viktigt*: `Document` representerar behållaren som kommer att hålla diagrammet, medan `DocumentBuilder` spårar infogningspunkten. Att börja med ett rent dokument säkerställer att diagrammet visas på första sidan.

### Steg 2 – Infoga cirkeldiagrammet i Word‑dokumentet

Aspose.Words tillhandahåller `InsertChart` som skapar ett diagram av den begärda typen och storleken. Här begär vi ett **Pie**‑diagram som är 400 × 300 punkter.

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Varför detta är viktigt*: `InsertChart` lägger automatiskt till ett nytt stycke, placerar diagrammet i det och returnerar ett `Chart`‑objekt som du kan anpassa vidare. Diagrammet är nu en del av Word‑dokumentets ritningslager.

### Steg 3 – Åtkomst till diagrammets dataserie

Ett cirkeldiagram innehåller som standard en enda dataserie. Du hämtar den via `Series`‑samlingen, vilket låter dig ändra segmentbeteende och etikettalternativ.

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Varför detta är viktigt*: `ChartSeries`‑objektet exponerar egenskaper som styr visuella aspekter såsom segmentexplosion, storlek på doughnut‑hål och ledarlinjer. Att justera dessa egenskaper anpassar diagrammet efter din rapporteringsstil.

### Steg 4 – Anpassa serien – explodera segment och lägg till ledarlinjer

Nu applicerar vi tre vanliga anpassningar:

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Varför detta är viktigt*:  

* **Explodera segment** drar uppmärksamhet till varje del, vilket är användbart i presentationer.  
* **DoughnutHoleSize** är bara relevant för doughnut‑diagram, men egenskapen behålls för fullständighet.  
* **ShowLeaderLines** (steg **lägg till ledarlinjer till diagrammet**) gör etikettlinjer synliga och förhindrar överlappning när segmentetiketterna är långa.

### Steg 5 – Spara dokumentet som innehåller diagrammet

Slutligen skriver du dokumentet till disk. Filen kan öppnas i Microsoft Word, Google Docs eller någon kompatibel visare.

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

När du öppnar `PieChart.docx` ser du ett cirkeldiagram med exploderade segment och tydliga ledarlinjer som kopplar varje etikett till sitt segment.

## Skapa diagram i Word‑dokument – alternativa scenarier

Nedan följer några variationer du kan stöta på när du **skapar diagram i Word‑dokument** för olika affärsbehov.

### Lägg till data i cirkelseriesen

Som standard innehåller diagrammet platshållardata. Ersätt dem med faktiska värden:

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### Ändra diagramstorlek dynamiskt

Om dokumentlayouten kräver en annan storlek, justera dimensionerna när du anropar `InsertChart`:

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### Använd ett doughnut‑diagram istället för ett cirkeldiagram

Byt diagramtyp och behåll samma seriekonfigurationer:

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

Även om huvudfokus i den här handledningen är **skapa cirkeldiagram i Word**, fungerar samma mönster för andra diagramtyper som stöds av Aspose.Words.

## Förväntat resultat

När programmet körs färdigt skapas filen `PieChart.docx`. När du öppnar filen visas:

* En enda sida med ett centrerat cirkeldiagram.
* Varje segment exploderat utåt med 15 %.
* Ledarlinjer ritade från varje datalabel till dess segment.
* Inget doughnut‑hål (eftersom diagramtypen är Pie).

Det visuella resultatet motsvarar vanliga affärsrapportstandarder och kan kopieras, skalas eller stylas ytterligare i Word.

## Komplett källkod

Nedan finns det fullständiga, körklara exemplet som innehåller alla steg som beskrivits ovan.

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

> **Tips:** Om du får ett licensundantag, se till att applicera din Aspose.Words‑licens innan du skapar `Document`‑objektet:

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## Slutsats

Du vet nu hur du **skapar cirkeldiagram i Word** programatiskt med Aspose.Words, hur du **lägger till ledarlinjer till diagrammet**, och hur du bäddar in resultatet i ett Word‑dokument. Samma tillvägagångssätt låter dig **skapa diagram i Word‑dokument** för andra diagramtyper, justera data och finjustera visuella egenskaper.

Härifrån kan du utforska:

* Att lägga till titlar och


## Vad bör du lära dig härnäst?


Följande handledningar täcker närliggande ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [How to create pie chart in a Word document with Aspose.Words](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [Create pie chart Word document with Aspose.Words](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [How to add a pie chart to a Word document using Java](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}