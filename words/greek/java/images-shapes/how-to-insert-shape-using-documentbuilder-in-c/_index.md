---
category: general
date: 2026-11-28
description: Εισαγωγή σχήματος χρησιμοποιώντας το DocumentBuilder σε C# για τη δημιουργία
  ομαδοποιημένων σχημάτων σε αρχείο DOCX. Ακολουθήστε αυτόν τον οδηγό Aspose.Words
  βήμα‑βήμα με πλήρη κώδικα.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: el
lastmod: 2026-11-28
og_description: Εισαγωγή σχήματος χρησιμοποιώντας το DocumentBuilder σε C# για τη
  δημιουργία ομαδοποιημένων ορθογωνίων σχημάτων σε αρχείο DOCX. Μάθετε τον πλήρη κώδικα,
  γιατί κάθε βήμα είναι σημαντικό και πώς να το επεκτείνετε.
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: Εισαγωγή σχήματος με χρήση του DocumentBuilder σε C# – πλήρης οδηγός
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  headline: How to insert shape using DocumentBuilder in C#
  type: TechArticle
- description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  name: How to insert shape using DocumentBuilder in C#
  steps:
  - name: Expected output
    text: 'Running the program creates `GroupShape.docx`. Opening the file shows:'
  - name: Adding more shapes
    text: 'You can append additional shapes (e.g., `ShapeType.Ellipse`) to the same
      `GroupShape`:'
  - name: Changing group positioning
    text: 'After adding all child shapes, you might want to move the entire group:'
  - name: Using other shape types
    text: Aspose.Words supports many `ShapeType` values, such as `ShapeType.Line`,
      `ShapeType.Arrow`, `ShapeType.Picture`. Replace `ShapeType.Rectangle` with any
      other enum member to get different visuals.
  type: HowTo
tags:
- Aspose.Words
- C#
- DocumentBuilder
- Shapes
title: Πώς να εισάγετε σχήμα χρησιμοποιώντας το DocumentBuilder σε C#
url: /el/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να εισάγετε σχήμα χρησιμοποιώντας το DocumentBuilder σε C#

Αν χρειάζεστε **insert shape using DocumentBuilder** σε ένα αρχείο .docx, αυτό το tutorial σας δείχνει ακριβώς πώς να το κάνετε με το Aspose.Words for .NET. Είτε δημιουργείτε συμβόλαια, αναφορές ή προσαρμοσμένα διαγράμματα, θα μάθετε να δημιουργείτε ένα group shape, να προσθέτετε ένα rectangle και να αποθηκεύετε το αποτέλεσμα—όλα σε μερικές σύντομες γραμμές C#.

Η εργασία με σχήματα γίνεται απλή μόλις κατανοήσετε τη σχέση μεταξύ **DocumentBuilder**, **GroupShape** και των μεμονωμένων αντικειμένων **Rectangle shape**. Στο τέλος αυτού του οδηγού θα έχετε ένα επαναχρησιμοποιήσιμο απόσπασμα κώδικα, θα γνωρίζετε γιατί απαιτείται κάθε κλήση και θα είστε έτοιμοι να προσαρμόσετε το μοτίβο για άλλους τύπους σχημάτων.

## Προαπαιτούμενα

* .NET 6.0 (ή νεότερη) εγκατεστημένη.  
* Ένα έγκυρο άδεια Aspose.Words for .NET ή προσωρινή άδεια αξιολόγησης.  
* Βασική εξοικείωση με C# και Visual Studio (ή οποιοδήποτε IDE προτιμάτε).

Δεν απαιτούνται πρόσθετα πακέτα NuGet πέρα από το `Aspose.Words`.

## Τι καλύπτει το tutorial

* Δημιουργία ενός κεντρικού `Document` και ενός `DocumentBuilder`.  
* Εισαγωγή ενός **group shape** που λειτουργεί ως κοντέινερ.  
* Προσθήκη ενός **rectangle shape** στο κοντέινερ.  
* Αποθήκευση του εγγράφου στο δίσκο.  
* Επέκταση του μοτίβου σε άλλους τύπους σχημάτων.

Θα δείτε το πλήρες, εκτελέσιμο πρόγραμμα και μια σύντομη συζήτηση για το σκοπό κάθε βήματος.

## Βήμα 1: Ρύθμιση του έργου και εισαγωγή namespaces

Δημιουργήστε ένα νέο console project και προσθέστε την αναφορά Aspose.Words:

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

Στο `Program.cs` εισάγετε τα απαιτούμενα namespaces:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

Αυτά τα namespaces σας δίνουν πρόσβαση στα `Document`, `DocumentBuilder` και τις κλάσεις σχετικές με σχήματα που απαιτούνται για **C# shape insertion**.

## Βήμα 2: Αρχικοποίηση του εγγράφου και του DocumentBuilder

Το πρώτο πράγμα που κάνετε όταν θέλετε να **insert shape using DocumentBuilder** είναι να δημιουργήσετε ένα κενό `Document` και να το συνδέσετε με ένα `DocumentBuilder`. Ο builder παρέχει άνετες μεθόδους για την προσθήκη περιεχομένου, συμπεριλαμβανομένων σχημάτων.

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Γιατί είναι σημαντικό*: `Document` αντιπροσωπεύει ολόκληρο το αρχείο Word στη μνήμη. `DocumentBuilder` είναι το κύριο API για την πληρότητα του εγγράφου. Χωρίς έναν builder δεν μπορείτε να καλέσετε `InsertShape` ή `InsertGroupShape`.

## Βήμα 3: Εισαγωγή group shape ώστε να λειτουργεί ως κοντέινερ

Ένα **group shape** ομαδοποιεί πολλαπλά αντικείμενα σχεδίασης ώστε να κινούνται και να κλιμακώνονται μαζί. Αυτό είναι χρήσιμο για σύνθετα διαγράμματα ή όταν θέλετε να αντιμετωπίσετε πολλά σχήματα ως μία ενιαία μονάδα.

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` επιστρέφει ένα αντικείμενο `GroupShape` τοποθετημένο στην τρέχουσα θέση του κέρσορα. Μπορείτε αργότερα να προσαρμόσετε το μέγεθος, τη θέση ή την περιστροφή του.

## Βήμα 4: Εισαγωγή rectangle shape και προσθήκη του στην ομάδα

Τώρα προσθέτουμε ένα **rectangle shape**—έναν από τους πιο συνηθισμένους τύπους σχημάτων. Μπορείτε να αντικαταστήσετε το `ShapeType.RECTANGLE` με οποιοδήποτε άλλο `ShapeType` (π.χ., `ELLIPSE`, `POLYLINE`) για να δημιουργήσετε διαφορετικά γραφικά.

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*Γιατί χρησιμοποιούμε το `AppendChild`*: Το rectangle δημιουργείται στην κύρια ιστορία του εγγράφου, αλλά θέλουμε να ανήκει στην ομάδα. Το `AppendChild` μετακινεί το rectangle στη εσωτερική συλλογή της ομάδας, εξασφαλίζοντας ότι κληρονομεί τις μετασχηματισμούς της ομάδας.

Μπορείτε επίσης να ορίσετε χρώμα γεμίσματος, στυλ γραμμής ή κείμενο μέσα στο rectangle:

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

Αυτές οι προαιρετικές ρυθμίσεις δείχνουν πώς να προσαρμόσετε την εμφάνιση του σχήματος.

## Βήμα 5: Αποθήκευση του εγγράφου

Τέλος, αποθηκεύστε το έγγραφο στο δίσκο. Η μέθοδος `Save` γράφει αυτόματα το αρχείο DOCX, συμπεριλαμβανομένων όλων των ομαδοποιημένων σχημάτων.

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

Όταν ανοίξετε το παραγόμενο αρχείο στο Microsoft Word, θα δείτε ένα ενιαίο ομαδοποιημένο αντικείμενο που περιέχει ένα ανοιχτό-μπλε rectangle με την ετικέτα “Demo”.

## Πλήρες, εκτελέσιμο παράδειγμα

Παρακάτω είναι το πλήρες πρόγραμμα που μπορείτε να αντιγράψετε, επικολλήσετε και εκτελέσετε. Περιλαμβάνει όλα τα παραπάνω βήματα συν με μερικά χρήσιμα σχόλια.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ShapeDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Create a new blank document and a DocumentBuilder
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // 2️⃣ Insert a group shape that will serve as a container
            GroupShape groupShape = builder.InsertGroupShape();

            // 3️⃣ Insert a rectangle shape (100 pt wide, 50 pt tall)
            Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            // Optional styling
            rectangle.FillColor = System.Drawing.Color.LightBlue;
            rectangle.Line.Color = System.Drawing.Color.DarkBlue;
            rectangle.TextPath.Text = "Demo";
            rectangle.TextPath.FontFamily = "Arial";

            // 4️⃣ Add the rectangle to the group so it moves with the container
            groupShape.AppendChild(rectangle);

            // 5️⃣ Save the document to the output folder
            string outputPath = "GroupShape.docx";
            doc.Save(outputPath);
            Console.WriteLine($"Document saved as {outputPath}");
        }
    }
}
```

### Αναμενόμενο αποτέλεσμα

Η εκτέλεση του προγράμματος δημιουργεί το `GroupShape.docx`. Το άνοιγμα του αρχείου δείχνει:

* Ένα ενιαίο **group shape** που περιέχει ένα **rectangle shape**.  
* Το rectangle έχει διαστάσεις 100 pt × 50 pt, γεμισμένο ανοιχτό-μπλε, με σκούρο‑μπλε περίγραμμα και το κείμενο “Demo”.  
* Η ομάδα μπορεί να επιλεγεί ολόκληρη και να αλλάξει μέγεθος ή να περιστραφεί, επηρεάζοντας το rectangle ομοιόμορφα.

## Επέκταση του μοτίβου

### Προσθήκη περισσότερων σχημάτων

Μπορείτε να προσθέσετε επιπλέον σχήματα (π.χ., `ShapeType.Ellipse`) στην ίδια `GroupShape`:

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### Αλλαγή θέσης ομάδας

Μετά την προσθήκη όλων των παιδικών σχημάτων, ίσως θέλετε να μετακινήσετε ολόκληρη την ομάδα:

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### Χρήση άλλων τύπων σχημάτων

Το Aspose.Words υποστηρίζει πολλές τιμές `ShapeType`, όπως `ShapeType.Line`, `ShapeType.Arrow`, `ShapeType.Picture`. Αντικαταστήστε το `ShapeType.Rectangle` με οποιοδήποτε άλλο μέλος του enum για να λάβετε διαφορετικά οπτικά στοιχεία.

## Συνηθισμένα προβλήματα και επαγγελματικές συμβουλές

| Πρόβλημα | Γιατί συμβαίνει | Διόρθωση |
|----------|----------------|----------|
| Τα σχήματα εμφανίζονται στη λάθος σελίδα | Ο κέρσορας του builder μετακινήθηκε πριν την εισαγωγή της ομάδας | Καλέστε `builder.MoveToDocumentEnd()` ή ορίστε `builder.CurrentParagraph` πριν το `InsertGroupShape`. |
| Η ομάδα δεν περιέχει το σχήμα | Κλήσατε `InsertShape` μετά την ομάδα αλλά ξέχασατε το `AppendChild` | Πάντα χρησιμοποιείτε `groupShape.AppendChild(shape)` για να συνδέσετε το σχήμα με την ομάδα. |
| Το αποθηκευμένο αρχείο είναι κατεστραμμένο | Η έλλειψη άδειας οδηγεί σε υδατογραφήματα αξιολόγησης που περικοπούν το αρχείο | Εφαρμόστε μια έγκυρη άδεια (`License license = new License(); license.SetLicense("Aspose.Words.lic");`). |

## Συμπέρασμα

Τώρα ξέρετε πώς να **insert shape using DocumentBuilder** για να δημιουργήσετε ομαδοποιημένα γραφικά σε ένα έγγραφο Word με C#. Η πλήρης λύση δημιουργεί ένα `GroupShape`, προσθέτει ένα `Rectangle shape`, προσαρμόζει την εμφάνισή του και αποθηκεύει το αρχείο. Από εδώ μπορείτε να πειραματιστείτε με άλλους τύπους σχημάτων, πολλαπλές ομάδες ή δυναμική τοποθέτηση ώστε να ταιριάζει στις ανάγκες δημιουργίας εγγράφων σας.

---

*Επόμενα βήματα*: Εξερευνήστε τις μετασχηματισμούς **group shape** (περιστροφή, κλιμάκωση), ενσωματώστε **pictures** μέσα σε ομάδες, ή δημιουργήστε διαγράμματα τύπου flow‑chart συνδυάζοντας πολλά σχήματα. Όλα αυτά βασίζονται στα ίδια θεμέλια **Aspose.Words DocumentBuilder** που παρουσιάζονται εδώ.

## Τι Θα Πρέπει Να Μάθετε Στη Σύντομη Επόμενη;

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που βασίζονται στις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κατακτήσετε πρόσθετες δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Πώς να εισάγετε σχήμα και να ομαδοποιήσετε πολλαπλά σχήματα χρησιμοποιώντας το Aspose.Words DocumentBuilder σε C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Δημιουργία Group Shape σε Έγγραφο Word Χρησιμοποιώντας το Aspose.Words για .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [Εισαγωγή Περιεχομένου Χρησιμοποιώντας το DocumentBuilder στο Aspose.Words για .NET](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}