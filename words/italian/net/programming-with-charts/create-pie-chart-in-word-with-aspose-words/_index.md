---
category: general
date: 2026-11-28
description: Scopri come creare un grafico a torta in Word usando Aspose.Words, aggiungere
  linee di collegamento al grafico e personalizzare completamente un grafico in un
  documento Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: it
lastmod: 2026-11-28
og_description: Crea rapidamente un grafico a torta in Word con Aspose.Words. Questa
  guida ti mostra come aggiungere linee guida al grafico e personalizzare il risultato
  in un documento Word.
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: Crea un grafico a torta in Word con Aspose.Words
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
title: Crea un grafico a torta in Word con Aspose.Words
url: /it/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Creare un grafico a torta in Word con Aspose.Words

Se devi **creare un grafico a torta in Word**, questa guida ti mostra i passaggi esatti per generare un grafico dall’aspetto professionale direttamente da C#. Imparerai anche come **aggiungere linee guida al grafico**, migliorando la leggibilità delle etichette, e vedrai come incorporare il grafico all’interno di un documento Word.

Generare un grafico in un file Word spesso sembra un processo a più fasi, ma Aspose.Words astrae la complessità. Alla fine di questo tutorial sarai in grado di **creare un grafico in un documento Word** programmaticamente, personalizzarne l’aspetto e salvare il risultato come file .docx pronto per la distribuzione.

## Prerequisiti

Prima di iniziare, assicurati di avere:

* .NET 6.0 (o successivo) installato – Aspose.Words supporta .NET Standard 2.0 e versioni successive.
* Una copia con licenza di **Aspose.Words for .NET** (la versione di prova gratuita è sufficiente per sperimentare).
* Un IDE come Visual Studio 2022 o Visual Studio Code.

Non sono necessari pacchetti NuGet aggiuntivi oltre a `Aspose.Words`.

## Come creare un grafico a torta in Word

Il flusso di lavoro principale consiste in quattro passaggi logici: creare un documento, inserire un grafico a torta, formattare la serie e salvare il file. Ogni passaggio è spiegato di seguito.

### Passo 1 – Creare un nuovo documento vuoto

Per prima cosa, istanzia un oggetto `Document` e un `DocumentBuilder`. Il builder ti offre un’API fluida per inserire contenuti.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Perché è importante*: Il `Document` rappresenta il contenitore che conterrà il grafico, mentre il `DocumentBuilder` tiene traccia del punto di inserimento. Partire da un documento pulito garantisce che il grafico compaia nella prima pagina.

### Passo 2 – Inserire il grafico a torta nel documento Word

Aspose.Words fornisce `InsertChart` che crea un grafico del tipo e delle dimensioni richieste. Qui chiediamo un grafico **Pie** di 400 × 300 punti.

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Perché è importante*: `InsertChart` aggiunge automaticamente un nuovo paragrafo, posiziona il grafico al suo interno e restituisce un oggetto `Chart` che puoi ulteriormente personalizzare. Il grafico è ora parte del livello di disegno del documento Word.

### Passo 3 – Accedere alla serie di dati del grafico

Un grafico a torta contiene una singola serie di dati per impostazione predefinita. La recuperi tramite la collezione `Series`, che ti consente di modificare il comportamento delle fette e le opzioni delle etichette.

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Perché è importante*: L’oggetto `ChartSeries` espone proprietà che controllano aspetti visivi come l’esplosione delle fette, la dimensione del buco della ciambella e le linee guida. Regolare queste proprietà adatta il grafico al tuo stile di reporting.

### Passo 4 – Personalizzare la serie – esplodere le fette e aggiungere linee guida

Ora applichiamo tre personalizzazioni comuni:

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Perché è importante*:  

* **Esplodere le fette** attira l’attenzione su ciascun segmento, utile nelle presentazioni.  
* **DoughnutHoleSize** è rilevante solo per i grafici a ciambella, ma la proprietà è mantenuta per completezza.  
* **ShowLeaderLines** (il passaggio **add leader lines to chart**) rende visibili le linee delle etichette, evitando sovrapposizioni quando le etichette delle fette sono lunghe.

### Passo 5 – Salvare il documento contenente il grafico

Infine, scrivi il documento su disco. Il file può essere aperto in Microsoft Word, Google Docs o qualsiasi visualizzatore compatibile.

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

Quando apri `PieChart.docx`, vedrai un grafico a torta con fette esplose e linee guida chiare che collegano ogni etichetta alla sua fetta.

## Creare grafico in documento Word – scenari alternativi

Di seguito alcune variazioni che potresti incontrare quando **create chart in Word document** per diverse esigenze aziendali.

### Aggiungere dati alla serie a torta

Per impostazione predefinita il grafico contiene dati segnaposto. Sostituiscili con valori reali:

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### Modificare dinamicamente le dimensioni del grafico

Se il layout del documento richiede una dimensione diversa, regola le dimensioni quando chiami `InsertChart`:

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### Utilizzare un grafico a ciambella invece di una torta

Cambia il tipo di grafico e mantieni le stesse personalizzazioni della serie:

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

Anche se il focus principale di questo tutorial è **create pie chart in Word**, lo stesso schema funziona per altri tipi di grafico supportati da Aspose.Words.

## Output previsto

L’esecuzione del programma completo produce un file `PieChart.docx`. Aprendo il file si osserva:

* Una singola pagina contenente un grafico a torta centrato.
* Ogni fetta esplosa verso l’esterno del 15 %.
* Linee guida disegnate da ogni etichetta dati alla relativa fetta.
* Nessun buco a ciambella (perché il tipo di grafico è Pie).

Il risultato visivo corrisponde agli standard tipici dei report aziendali e può essere copiato, ridimensionato o ulteriormente stilizzato all’interno di Word.

## Codice sorgente completo

Di seguito trovi l’esempio completo, pronto per l’esecuzione, che incorpora tutti i passaggi descritti sopra.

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

> **Suggerimento:** Se incontri un’eccezione di licenza, assicurati di applicare la tua licenza Aspose.Words prima di creare l’oggetto `Document`:

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## Conclusione

Ora sai come **create pie chart in Word** programmaticamente con Aspose.Words, come **add leader lines to chart**, e come incorporare il risultato in un documento Word. Lo stesso approccio ti permette di **create chart in Word document** per altri tipi di grafico, modificare i dati e perfezionare le proprietà visive.

Da qui potresti esplorare:

* Aggiungere titoli e

## Cosa dovresti imparare dopo?

I tutorial seguenti coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità aggiuntive dell’API e a esplorare approcci alternativi di implementazione nei tuoi progetti.

- [How to create pie chart in a Word document with Aspose.Words](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [Create pie chart Word document with Aspose.Words](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [How to add a pie chart to a Word document using Java](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}