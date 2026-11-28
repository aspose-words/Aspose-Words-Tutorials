---
category: general
date: 2026-11-28
description: Apprenez à créer un graphique en secteurs dans Word en utilisant Aspose.Words,
  à ajouter des lignes de liaison au graphique et à personnaliser entièrement un graphique
  dans un document Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: fr
lastmod: 2026-11-28
og_description: Créez rapidement un diagramme circulaire dans Word avec Aspose.Words.
  Ce guide vous montre comment ajouter des lignes de repère au graphique et personnaliser
  le résultat dans un document Word.
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: Créer un diagramme circulaire dans Word avec Aspose.Words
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
title: Créer un diagramme circulaire dans Word avec Aspose.Words
url: /fr/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Créer un diagramme circulaire dans Word avec Aspose.Words

Si vous devez **créer un diagramme circulaire dans Word**, ce guide vous montre les étapes exactes pour générer un graphique au rendu professionnel directement depuis C#. Vous apprendrez également comment **ajouter des lignes de repère au graphique**, ce qui améliore la lisibilité des étiquettes, et vous verrez comment intégrer le graphique dans un document Word.

Générer un graphique dans un fichier Word semble souvent être un processus en plusieurs étapes, mais Aspose.Words abstrait la complexité. À la fin de ce tutoriel, vous serez capable de **créer un graphique dans un document Word** de façon programmatique, de personnaliser son apparence et d’enregistrer le résultat sous forme de fichier .docx prêt à être distribué.

## Prérequis

* .NET 6.0 (ou version ultérieure) installé – Aspose.Words prend en charge .NET Standard 2.0 et supérieur.
* Une copie sous licence de **Aspose.Words for .NET** (l’essai gratuit fonctionne pour l’expérimentation).
* Un IDE tel que Visual Studio 2022 ou Visual Studio Code.

Aucun package NuGet supplémentaire n’est requis au-delà de `Aspose.Words`.

## Comment créer un diagramme circulaire dans Word

Le flux de travail principal se compose de quatre étapes logiques : créer un document, insérer un diagramme circulaire, formater la série et enregistrer le fichier. Chaque étape est expliquée ci‑dessous.

### Étape 1 – Créer un nouveau document vierge

Tout d’abord, instanciez un objet `Document` et un `DocumentBuilder`. Le builder vous fournit une API fluide pour insérer du contenu.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Pourquoi c’est important* : le `Document` représente le conteneur qui contiendra le graphique, tandis que le `DocumentBuilder` suit le point d’insertion. Commencer avec un document vierge garantit que le graphique apparaît sur la première page.

### Étape 2 – Insérer le diagramme circulaire dans le document Word

Aspose.Words fournit `InsertChart` qui crée un graphique du type et de la taille demandés. Ici nous demandons un graphique **Pie** de 400 × 300 points.

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Pourquoi c’est important* : `InsertChart` ajoute automatiquement un nouveau paragraphe, place le graphique à l’intérieur et renvoie un objet `Chart` que vous pouvez personnaliser davantage. Le graphique fait désormais partie du calque de dessin du document Word.

### Étape 3 – Accéder à la série de données du graphique

Un diagramme circulaire contient une seule série de données par défaut. Vous la récupérez via la collection `Series`, qui vous permet de modifier le comportement des parts et les options d’étiquetage.

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Pourquoi c’est important* : l’objet `ChartSeries` expose des propriétés qui contrôlent des aspects visuels tels que l’explosion des parts, la taille du trou du donut et les lignes de repère. Ajuster ces propriétés adapte le graphique à votre style de reporting.

### Étape 4 – Personnaliser la série – exploser les parts et ajouter des lignes de repère

Nous appliquons maintenant trois personnalisations courantes :

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Pourquoi c’est important* :  

* **Exploding slices** attire l’attention sur chaque segment, ce qui est utile lors de présentations.  
* **DoughnutHoleSize** n’est pertinent que pour les graphiques en anneau, mais la propriété est conservée pour plus de complétude.  
* **ShowLeaderLines** (l’étape **add leader lines to chart**) rend les lignes d’étiquette visibles, évitant le chevauchement lorsque les étiquettes de parts sont longues.

### Étape 5 – Enregistrer le document contenant le graphique

Enfin, écrivez le document sur le disque. Le fichier peut être ouvert dans Microsoft Word, Google Docs ou tout visualiseur compatible.

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

Lorsque vous ouvrez `PieChart.docx`, vous verrez un diagramme circulaire avec des parts explosées et des lignes de repère claires reliant chaque étiquette à sa part.

## Créer un graphique dans un document Word – scénarios alternatifs

Voici quelques variantes que vous pourriez rencontrer lors de la **création d’un graphique dans un document Word** pour différents besoins métier.

### Ajouter des données à la série du diagramme circulaire

Par défaut, le graphique contient des données factices. Remplacez-les par de vraies valeurs :

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### Modifier la taille du graphique dynamiquement

Si la mise en page du document nécessite une taille différente, ajustez les dimensions lors de l’appel à `InsertChart` :

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### Utiliser un graphique en anneau au lieu d’un diagramme circulaire

Changez le type de graphique et conservez les mêmes personnalisations de série :

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

Même si le principal objectif de ce tutoriel est de **créer un diagramme circulaire dans Word**, le même modèle fonctionne pour d’autres types de graphiques pris en charge par Aspose.Words.

## Résultat attendu

L’exécution du programme complet génère un fichier `PieChart.docx`. L’ouverture du fichier montre :

* Une page unique contenant un diagramme circulaire centré.
* Chaque part explosée vers l’extérieur de 15 %.
* Des lignes de repère tracées de chaque étiquette de données à sa part.
* Aucun trou d’anneau (car le type de graphique est Pie).

Le résultat visuel correspond aux normes typiques des rapports d’entreprise et peut être copié, redimensionné ou stylisé davantage dans Word.

## Code source complet

Voici l’exemple complet, prêt à être exécuté, qui intègre chaque étape décrite ci‑dessus.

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

> **Astuce :** Si vous rencontrez une exception de licence, assurez‑vous d’appliquer votre licence Aspose.Words avant de créer l’objet `Document` :

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## Conclusion

Vous savez maintenant comment **créer un diagramme circulaire dans Word** de façon programmatique avec Aspose.Words, comment **ajouter des lignes de repère au graphique**, et comment intégrer le résultat dans un document Word. La même approche vous permet de **créer un graphique dans un document Word** pour d’autres types de graphiques, d’ajuster les données et d’affiner les propriétés visuelles.

À partir d’ici, vous pourriez explorer :

* Ajouter des titres et

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités supplémentaires de l’API et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [Comment créer un diagramme circulaire dans un document Word avec Aspose.Words](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [Créer un diagramme circulaire dans un document Word avec Aspose.Words](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [Comment ajouter un diagramme circulaire à un document Word en utilisant Java](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}