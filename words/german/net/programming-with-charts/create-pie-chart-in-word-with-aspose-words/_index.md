---
category: general
date: 2026-11-28
description: Lernen Sie, wie Sie ein Kreisdiagramm in Word mit Aspose.Words erstellen,
  Führungslinien zum Diagramm hinzufügen und ein Diagramm in einem Word-Dokument vollständig
  anpassen.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: de
lastmod: 2026-11-28
og_description: Erstellen Sie schnell ein Kreisdiagramm in Word mit Aspose.Words.
  Dieser Leitfaden zeigt Ihnen, wie Sie Führungslinien zum Diagramm hinzufügen und
  das Ergebnis in einem Word‑Dokument anpassen.
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: Kreisdiagramm in Word mit Aspose.Words erstellen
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
title: Kreisdiagramm in Word mit Aspose.Words erstellen
url: /de/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Erstelle ein Kreisdiagramm in Word mit Aspose.Words

Wenn Sie **ein Kreisdiagramm in Word erstellen** müssen, zeigt Ihnen diese Anleitung die genauen Schritte, um ein professionell aussehendes Diagramm direkt aus C# zu erzeugen. Sie erfahren außerdem, wie Sie **Leitlinien zum Diagramm hinzufügen** können, was die Lesbarkeit der Beschriftungen verbessert, und sehen, wie Sie das Diagramm in ein Word‑Dokument einbetten.

Das Erzeugen eines Diagramms in einer Word‑Datei fühlt sich oft wie ein mehrstufiger Prozess an, aber Aspose.Words abstrahiert die Komplexität. Am Ende dieses Tutorials können Sie **ein Diagramm in einem Word‑Dokument** programmgesteuert erstellen, dessen Aussehen anpassen und das Ergebnis als .docx‑Datei speichern, die bereit für die Verteilung ist.

## Voraussetzungen

* .NET 6.0 (oder höher) installiert – Aspose.Words unterstützt .NET Standard 2.0 und höher.
* Eine lizenzierte Kopie von **Aspose.Words for .NET** (die kostenlose Testversion funktioniert für Experimente).
* Eine IDE wie Visual Studio 2022 oder Visual Studio Code.

Es werden keine zusätzlichen NuGet‑Pakete über `Aspose.Words` hinaus benötigt.

## So erstellen Sie ein Kreisdiagramm in Word

Der Kern‑Workflow besteht aus vier logischen Schritten: ein Dokument erstellen, ein Kreisdiagramm einfügen, die Datenreihe formatieren und die Datei speichern. Jeder Schritt wird unten erklärt.

### Schritt 1 – Erstelle ein neues leeres Dokument

Zuerst instanziieren Sie ein `Document`‑Objekt und einen `DocumentBuilder`. Der Builder stellt Ihnen eine fluente API zum Einfügen von Inhalten bereit.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Warum das wichtig ist*: Das `Document` stellt den Container dar, der das Diagramm hält, während der `DocumentBuilder` den Einfügepunkt verfolgt. Der Start mit einem leeren Dokument stellt sicher, dass das Diagramm auf der ersten Seite erscheint.

### Schritt 2 – Füge das Kreisdiagramm in das Word‑Dokument ein

Aspose.Words stellt `InsertChart` bereit, das ein Diagramm des gewünschten Typs und der gewünschten Größe erstellt. Hier fordern wir ein **Pie**‑Diagramm mit 400 × 300 Punkten an.

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Warum das wichtig ist*: `InsertChart` fügt automatisch einen neuen Absatz hinzu, platziert das Diagramm darin und gibt ein `Chart`‑Objekt zurück, das Sie weiter anpassen können. Das Diagramm ist nun Teil der Zeichenebene des Word‑Dokuments.

### Schritt 3 – Greife auf die Datenreihe des Diagramms zu

Ein Kreisdiagramm enthält standardmäßig eine einzige Datenreihe. Sie rufen sie über die `Series`‑Sammlung ab, die es Ihnen ermöglicht, das Verhalten der Segmente und die Beschriftungsoptionen zu ändern.

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Warum das wichtig ist*: Das `ChartSeries`‑Objekt stellt Eigenschaften bereit, die visuelle Aspekte wie Segmentexplosion, Donut‑Loch‑Größe und Leitlinien steuern. Das Anpassen dieser Eigenschaften passt das Diagramm an Ihren Berichtsstil an.

### Schritt 4 – Passe die Datenreihe an – Segmente explodieren und Leitlinien hinzufügen

Jetzt wenden wir drei gängige Anpassungen an:

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Warum das wichtig ist*:  

* **Exploding slices** (Segmente explodieren) lenkt die Aufmerksamkeit auf jedes Segment, was in Präsentationen nützlich ist.  
* **DoughnutHoleSize** ist nur für Donut‑Diagramme relevant, wird aber aus Vollständigkeit beibehalten.  
* **ShowLeaderLines** (der Schritt **add leader lines to chart**) macht Beschriftungslinien sichtbar und verhindert Überlappungen, wenn Segmentbeschriftungen lang sind.

### Schritt 5 – Speichere das Dokument mit dem Diagramm

Zum Schluss schreiben Sie das Dokument auf die Festplatte. Die Datei kann in Microsoft Word, Google Docs oder einem anderen kompatiblen Viewer geöffnet werden.

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

Wenn Sie `PieChart.docx` öffnen, sehen Sie ein Kreisdiagramm mit explodierten Segmenten und klaren Leitlinien, die jede Beschriftung mit ihrem Segment verbinden.

## Diagramm in Word‑Dokument erstellen – alternative Szenarien

Im Folgenden finden Sie einige Varianten, denen Sie begegnen können, wenn Sie **ein Diagramm in einem Word‑Dokument erstellen** für unterschiedliche geschäftliche Anforderungen.

### Daten zur Kreisdiagramm‑Reihe hinzufügen

Standardmäßig enthält das Diagramm Platzhalterdaten. Ersetzen Sie diese durch echte Werte:

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### Diagrammgröße dynamisch ändern

Wenn das Dokumentlayout eine andere Größe erfordert, passen Sie die Abmessungen beim Aufruf von `InsertChart` an:

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### Verwenden Sie ein Donut‑Diagramm anstelle eines Kreisdiagramms

Wechseln Sie den Diagrammtyp und behalten Sie dieselben Datenreihen‑Anpassungen bei:

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

Obwohl der Hauptfokus dieses Tutorials **ein Kreisdiagramm in Word erstellen** ist, funktioniert das gleiche Muster für andere von Aspose.Words unterstützte Diagrammtypen.

## Erwartete Ausgabe

Das Ausführen des vollständigen Programms erzeugt die Datei `PieChart.docx`. Beim Öffnen der Datei wird angezeigt:

* Eine einzelne Seite, die ein zentriertes Kreisdiagramm enthält.
* Jedes Segment ist um 15 % nach außen explodiert.
* Leitlinien, die von jeder Datenbeschriftung zu ihrem Segment gezeichnet werden.
* Kein Donut‑Loch (weil der Diagrammtyp Pie ist).

Das visuelle Ergebnis entspricht den üblichen Standards für Geschäftsberichte und kann in Word weiter kopiert, skaliert oder gestaltet werden.

## Vollständiger Quellcode

Unten finden Sie das vollständige, sofort ausführbare Beispiel, das jeden oben beschriebenen Schritt integriert.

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

> **Tipp:** Wenn Sie eine Lizenzierungs‑Ausnahme erhalten, stellen Sie sicher, dass Sie Ihre Aspose.Words‑Lizenz anwenden, bevor Sie das `Document`‑Objekt erstellen:

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## Fazit

Sie wissen jetzt, wie Sie **ein Kreisdiagramm in Word** programmgesteuert mit Aspose.Words **erstellen**, wie Sie **Leitlinien zum Diagramm hinzufügen** und das Ergebnis in ein Word‑Dokument einbetten. Der gleiche Ansatz ermöglicht es Ihnen, **ein Diagramm in einem Word‑Dokument zu erstellen** für andere Diagrammtypen, Daten anzupassen und visuelle Eigenschaften fein abzustimmen.

Von hier aus können Sie folgendes erkunden:

* Adding titles and

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, zusätzliche API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Wie man ein Kreisdiagramm in einem Word‑Dokument mit Aspose.Words erstellt](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [Kreisdiagramm‑Word‑Dokument mit Aspose.Words erstellen](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [Wie man ein Kreisdiagramm zu einem Word‑Dokument mit Java hinzufügt](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}