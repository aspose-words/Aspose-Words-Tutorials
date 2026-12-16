---
category: general
date: 2026-11-28
description: Μάθετε πώς να δημιουργήσετε διάγραμμα πίτας στο Word χρησιμοποιώντας
  το Aspose.Words, να προσθέσετε γραμμές οδηγού στο διάγραμμα και να προσαρμόσετε
  πλήρως ένα διάγραμμα σε ένα έγγραφο Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: el
lastmod: 2026-11-28
og_description: Δημιουργήστε γρήγορα διάγραμμα πίτας στο Word με το Aspose.Words.
  Αυτός ο οδηγός σας δείχνει πώς να προσθέσετε γραμμές οδηγού στο διάγραμμα και να
  προσαρμόσετε το αποτέλεσμα σε ένα έγγραφο Word.
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: Δημιουργία διαγράμματος πίτας στο Word με το Aspose.Words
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
title: Δημιουργία διαγράμματος πίτας στο Word με το Aspose.Words
url: /el/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Δημιουργία διαγράμματος πίτας στο Word με το Aspose.Words

Αν χρειάζεστε **create pie chart in Word**, αυτός ο οδηγός σας δείχνει τα ακριβή βήματα για να δημιουργήσετε ένα επαγγελματικό διάγραμμα απευθείας από C#. Θα μάθετε επίσης πώς να **add leader lines to chart**, κάτι που βελτιώνει την αναγνωσιμότητα των ετικετών, και θα δείτε πώς να ενσωματώσετε το διάγραμμα μέσα σε ένα έγγραφο Word.

Η δημιουργία διαγράμματος σε αρχείο Word συχνά φαίνεται σαν μια διαδικασία πολλαπλών βημάτων, αλλά το Aspose.Words αφαιρεί την πολυπλοκότητα. Στο τέλος αυτού του tutorial θα μπορείτε να **create chart in Word document** προγραμματιστικά, να προσαρμόσετε την εμφάνισή του και να αποθηκεύσετε το αποτέλεσμα ως αρχείο .docx έτοιμο για διανομή.

## Prerequisites

Before you start, make sure you have:

* .NET 6.0 (ή νεότερο) εγκατεστημένο – Aspose.Words supports .NET Standard 2.0 and above.
* Μια αδειοδοτημένη έκδοση του **Aspose.Words for .NET** (η δωρεάν δοκιμή λειτουργεί για πειραματισμό).
* Ένα IDE όπως το Visual Studio 2022 ή το Visual Studio Code.

No additional NuGet packages are required beyond `Aspose.Words`.

## Πώς να δημιουργήσετε διάγραμμα πίτας στο Word

The core workflow consists of four logical steps: create a document, insert a pie chart, format the series, and save the file. Each step is explained below.

### Βήμα 1 – Δημιουργία νέου κεντρικού εγγράφου

First, instantiate a `Document` object and a `DocumentBuilder`. The builder gives you a fluent API for inserting content.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Γιατί είναι σημαντικό*: Το `Document` αντιπροσωπεύει το δοχείο που θα κρατήσει το διάγραμμα, ενώ το `DocumentBuilder` παρακολουθεί το σημείο εισαγωγής. Ξεκινώντας με ένα καθαρό έγγραφο εξασφαλίζει ότι το διάγραμμα θα εμφανιστεί στην πρώτη σελίδα.

### Βήμα 2 – Εισαγωγή του διαγράμματος πίτας στο έγγραφο Word

Aspose.Words provides `InsertChart` which creates a chart of the requested type and size. Here we ask for a **Pie** chart that is 400 × 300 points.

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Γιατί είναι σημαντικό*: Η `InsertChart` προσθέτει αυτόματα μια νέα παράγραφο, τοποθετεί το διάγραμμα μέσα σε αυτήν και επιστρέφει ένα αντικείμενο `Chart` που μπορείτε να προσαρμόσετε περαιτέρω. Το διάγραμμα είναι τώρα μέρος της στρώσης σχεδίασης του εγγράφου Word.

### Βήμα 3 – Πρόσβαση στη σειρά δεδομένων του διαγράμματος

A pie chart contains a single data series by default. You retrieve it through the `Series` collection, which allows you to modify slice behavior and label options.

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Γιατί είναι σημαντικό*: Το αντικείμενο `ChartSeries` εκθέτει ιδιότητες που ελέγχουν οπτικές πτυχές όπως η έκρηξη φέτας, το μέγεθος της τρύπας doughnut και οι γραμμές οδηγού. Η προσαρμογή αυτών των ιδιοτήτων προσαρμόζει το διάγραμμα στο στυλ αναφοράς σας.

### Βήμα 4 – Προσαρμογή της σειράς – έκρηξη φετών και προσθήκη γραμμών οδηγού

Now we apply three common customizations:

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Γιατί είναι σημαντικό*:  

* **Exploding slices** τραβά την προσοχή σε κάθε τμήμα, κάτι που είναι χρήσιμο σε παρουσιάσεις.  
* **DoughnutHoleSize** έχει σημασία μόνο για διαγράμματα doughnut, αλλά η ιδιότητα διατηρείται για πληρότητα.  
* **ShowLeaderLines** (το βήμα **add leader lines to chart**) κάνει τις γραμμές ετικετών ορατές, αποτρέποντας την επικάλυψη όταν οι ετικέτες των φετών είναι μεγάλες.

### Βήμα 5 – Αποθήκευση του εγγράφου που περιέχει το διάγραμμα

Finally, write the document to disk. The file can be opened in Microsoft Word, Google Docs, or any compatible viewer.

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

When you open `PieChart.docx`, you’ll see a pie chart with exploded slices and clear leader lines connecting each label to its slice.

## Δημιουργία διαγράμματος σε έγγραφο Word – εναλλακτικά σενάρια

Below are a few variations you might encounter when **create chart in Word document** for different business needs.

### Προσθήκη δεδομένων στη σειρά πίτας

By default the chart contains placeholder data. Replace it with real values:

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### Αλλαγή μεγέθους διαγράμματος δυναμικά

If the document layout requires a different size, adjust the dimensions when you call `InsertChart`:

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### Χρήση διαγράμματος doughnut αντί για πίτα

Switch the chart type and keep the same series customizations:

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

Even though the primary focus of this tutorial is **create pie chart in Word**, the same pattern works for other chart types supported by Aspose.Words.

## Αναμενόμενο αποτέλεσμα

Running the complete program produces a file `PieChart.docx`. Opening the file shows:

* Μία σελίδα που περιέχει ένα κεντραρισμένο διάγραμμα πίτας.
* Κάθε φέτα εκραγμένη προς τα έξω κατά 15 %.
* Γραμμές οδηγού σχεδιασμένες από κάθε ετικέτα δεδομένων στη φέτα της.
* Χωρίς τρύπα doughnut (επειδή ο τύπος διαγράμματος είναι Pie).

The visual result matches typical business‑report standards and can be copied, resized, or styled further within Word.

## Πλήρης κώδικας πηγής

Below is the full, ready‑to‑run example that incorporates every step described above.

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

> **Συμβουλή:** If you encounter a licensing exception, make sure to apply your Aspose.Words license before creating the `Document` object:

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## Συμπέρασμα

You now know how to **create pie chart in Word** programmatically with Aspose.Words, how to **add leader lines to chart**, and how to embed the result in a Word document. The same approach lets you **create chart in Word document** for other chart types, adjust data, and fine‑tune visual properties.

From here you might explore:

* Adding titles and

## Τι Θα Πρέπει Να Μάθετε Στη Σύντομη Μελλοντική;

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to create pie chart in a Word document with Aspose.Words](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [Create pie chart Word document with Aspose.Words](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [How to add a pie chart to a Word document using Java](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}