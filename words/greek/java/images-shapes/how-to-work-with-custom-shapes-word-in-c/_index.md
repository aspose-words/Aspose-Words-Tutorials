---
category: general
date: 2026-12-01
description: Μάθετε πώς να χρησιμοποιείτε προσαρμοσμένα σχήματα Word σε C# για να
  εισάγετε ορθογώνιο σχήμα, να ομαδοποιήσετε πολλαπλά σχήματα και να κρύψετε το σχήμα
  Word σε ένα έγγραφο Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: el
lastmod: 2026-12-01
og_description: Τα προσαρμοσμένα σχήματα στο Word με C# σας επιτρέπουν να εισάγετε
  σχήμα ορθογωνίου, να ομαδοποιήσετε πολλαπλά σχήματα και να κρύψετε το σχήμα Word
  με λίγες γραμμές κώδικα.
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: Προσαρμοσμένα σχήματα Word σε C# – εισαγωγή, ομαδοποίηση και απόκρυψη σχημάτων
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  headline: How to work with custom shapes word in C#
  type: TechArticle
- description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  name: How to work with custom shapes word in C#
  steps:
  - name: Adding more than two shapes
    text: You can append any number of shapes to a `GroupShape`. Just call `groupShape.AppendChild`
      for each new shape. Keep in mind that each child must be created with the same
      `DocumentBuilder` instance; otherwise, you’ll receive an `ArgumentException`.
  - name: Changing visibility after saving
    text: If you need to reveal a hidden shape later, load the document, locate the
      group, and set `Hidden = false`.
  - name: Positioning shapes relative to text
    text: By default, inserted shapes are anchored to the paragraph where the builder
      is positioned. To anchor them to a specific page or margin, adjust the `RelativeHorizontalPosition`
      and `RelativeVerticalPosition` properties.
  - name: Compatibility with older Word versions
    text: Aspose.Words writes the modern Open XML format, which Word 2007 and later
      can read. If you need to support Word 2003, save the document as `.doc` instead
      of `.docx`. The shape APIs remain the same.
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Πώς να εργαστείτε με προσαρμοσμένα σχήματα Word σε C#
url: /el/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να εργαστείτε με προσαρμοσμένα σχήματα Word σε C#

Αν χρειάζεται να εργαστείτε με προσαρμοσμένα σχήματα Word σε ένα αρχείο .docx, αυτός ο οδηγός σας δείχνει τη διαδικασία από την αρχή μέχρι το τέλος. Θα μάθετε πώς να εισάγετε σχήμα ορθογωνίου, να ομαδοποιήσετε πολλαπλά σχήματα και να κρύψετε σχήμα Word χρησιμοποιώντας το Aspose.Words for .NET.

Η δημιουργία και η διαχείριση σχημάτων σε έγγραφα Word συχνά φαίνεται σαν ξεχωριστή εργασία UI, αλλά ο προγραμματιστικός έλεγχος προσφέρει επαναλήψιμα, αυτοματοποιημένα αποτελέσματα. Αυτό το tutorial καλύπτει όλα όσα χρειάζεστε, από τη ρύθμιση του έργου μέχρι ένα πλήρως εκτελέσιμο παράδειγμα.

## Προαπαιτούμενα

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

* .NET 6.0 SDK ή νεότερο εγκατεστημένο  
* Visual Studio 2022 (ή οποιοδήποτε IDE που υποστηρίζει .NET)  
* Άδεια Aspose.Words for .NET (η δωρεάν δοκιμή λειτουργεί για δοκιμές)  

Χρειάζεστε επίσης μια αναφορά στο πακέτο NuGet `Aspose.Words`:

```bash
dotnet add package Aspose.Words
```

## Δημιουργία προσαρμοσμένων σχημάτων στο Word με C#

Το πρώτο βήμα είναι να δημιουργήσετε ένα νέο αντικείμενο `Document` και ένα `DocumentBuilder`. Ο builder παρέχει μεθόδους για την τοποθέτηση σχημάτων οπουδήποτε στο έγγραφο.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // Step 1: Create a new document and a DocumentBuilder to edit it.
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);
```

Η κλάση `Document` αντιπροσωπεύει ολόκληρο το αρχείο .docx, ενώ το `DocumentBuilder` λειτουργεί σαν κέρσορας που σας επιτρέπει να προσθέτετε παραγράφους, πίνακες και σχήματα.

## Εισαγωγή σχήματος ορθογωνίου

Για να δείξετε **εισαγωγή σχήματος ορθογωνίου**, καλέστε `InsertShape` με `ShapeType.Rectangle`. Η μέθοδος δέχεται τον τύπο σχήματος και το πλάτος/ύψος του σε σημεία (1 pt = 1/72 inch).

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

Το ορθογώνιο τώρα βρίσκεται στην τρέχουσα σελίδα. Μπορείτε να το μετακινήσετε αργότερα ρυθμίζοντας τις ιδιότητες `Left` και `Top` αν χρειαστεί.

## Εισαγωγή σχήματος έλλειψης (προαιρετικό)

Ένας κοινός σύντροφος του ορθογωνίου είναι μια έλλειψη. Η προσθήκη έλλειψης ακολουθεί το ίδιο μοτίβο.

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

Και τα δύο σχήματα είναι ανεξάρτητα αντικείμενα που μπορείτε να χειριστείτε ξεχωριστά.

## Ομαδοποίηση πολλαπλών σχημάτων

Όταν θέλετε να αντιμετωπίσετε πολλά σχήματα ως μία ενότητα, **πώς να ομαδοποιήσετε σχήματα** δημιουργώντας ένα `GroupShape`. Η ομάδα λειτουργεί σαν κοντέινερ· οποιαδήποτε μετασχηματισμός εφαρμοστεί στην ομάδα επηρεάζει όλα τα παιδικά σχήματα.

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

Σε αυτό το σημείο το ορθογώνιο και η έλλειψη **ομαδοποιούνται πολλαπλά σχήματα** μαζί. Μπορείτε να περιστρέψετε, να αλλάξετε μέγεθος ή να μετακινήσετε την ομάδα ως σύνολο.

## Απόκρυψη σχήματος Word

Μερικές φορές χρειάζεται ένα σχήμα να υπάρχει στη δομή του εγγράφου αλλά να παραμένει αόρατο για τον αναγνώστη. Η ιδιότητα `Hidden` υλοποιεί **απόκρυψη σχήματος Word**.

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

Όταν το `Hidden` είναι `true`, το σχήμα δεν εμφανίζεται στο αποδοθέν έγγραφο, αλλά παραμένει στο XML. Αυτό είναι χρήσιμο για αποθήκευση μεταδεδομένων ή placeholders που θα αποκαλυφθούν αργότερα προγραμματιστικά.

## Αποθήκευση του εγγράφου που περιέχει τα ομαδοποιημένα σχήματα

Τέλος, γράψτε το έγγραφο στο δίσκο. Το αρχείο θα περιέχει την κρυφή ομάδα, την οποία μπορείτε να επαληθεύσετε ανοίγοντας το έγγραφο στο Microsoft Word και ενεργοποιώντας την επιλογή “Show hidden text” (File → Options → Display).

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

Η εκτέλεση του προγράμματος δημιουργεί το `GroupedShapes.docx` στον φάκελο εξόδου. Το άνοιγμα του αρχείου δεν εμφανίζει ορατά σχήματα επειδή η ομάδα είναι κρυφή, αλλά το XML εξακολουθεί να αναφέρει το ορθογώνιο και την έλλειψη.

![Παράδειγμα προσαρμοσμένων σχημάτων Word](https://example.com/images/custom-shapes-word.png "Παράδειγμα προσαρμοσμένων σχημάτων Word")

*Το στιγμιότυπο οθόνης απεικονίζει την κρυφή ομάδα (ορατή μόνο όταν είναι ενεργοποιημένο το κρυφό κείμενο).*

## Συνηθισμένες παραλλαγές και ειδικές περιπτώσεις

### Προσθήκη περισσότερων από δύο σχημάτων

Μπορείτε να προσθέσετε οποιονδήποτε αριθμό σχημάτων σε ένα `GroupShape`. Απλώς καλέστε `groupShape.AppendChild` για κάθε νέο σχήμα. Λάβετε υπόψη ότι κάθε παιδί πρέπει να δημιουργηθεί με το ίδιο στιγμιότυπο `DocumentBuilder`; διαφορετικά, θα λάβετε `ArgumentException`.

### Αλλαγή ορατότητας μετά την αποθήκευση

Αν χρειάζεται να αποκαλύψετε ένα κρυφό σχήμα αργότερα, φορτώστε το έγγραφο, εντοπίστε την ομάδα και ορίστε `Hidden = false`.

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### Τοποθέτηση σχημάτων σε σχέση με το κείμενο

Από προεπιλογή, τα εισαχθέντα σχήματα είναι αγκυροβολημένα στην παράγραφο όπου βρίσκεται ο builder. Για να τα αγκυροβολήσετε σε συγκεκριμένη σελίδα ή περιθώριο, ρυθμίστε τις ιδιότητες `RelativeHorizontalPosition` και `RelativeVerticalPosition`.

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### Συμβατότητα με παλαιότερες εκδόσεις του Word

Το Aspose.Words γράφει το σύγχρονο φορμά Open XML, το οποίο μπορεί να διαβαστεί από το Word 2007 και μεταγενέστερα. Αν χρειάζεται να υποστηρίξετε το Word 2003, αποθηκεύστε το έγγραφο ως `.doc` αντί για `.docx`. Τα API των σχημάτων παραμένουν τα ίδια.

## Πρακτικές συμβουλές

* **Pro tip:** Ορίστε `Shape.WrapType = WrapType.None` όταν θέλετε το σχήμα να «πλέει» πάνω από το κείμενο χωρίς να επηρεάζει τη διάταξη.  
* **Watch out for:** Η προσθήκη ενός σχήματος σε μια ομάδα που ήδη περιέχει το ίδιο στιγμιότυπο σχήματος θα προκαλέσει `InvalidOperationException`. Δημιουργήστε πάντα ένα νέο σχήμα πριν το προσθέσετε.  
* **Performance note:** Η ομαδοποίηση πολλών σχημάτων μπορεί να αυξήσει το μέγεθος του αρχείου επειδή η γεωμετρία κάθε σχήματος αποθηκεύεται ξεχωριστά. Αν χρειάζεστε μόνο ένα οπτικό σύνθετο, σκεφτείτε να σχεδιάσετε ένα ενιαίο σχήμα με πολύπλοκη διαδρομή αντί για ομάδα.

## Πλήρης λίστα κώδικα

Παρακάτω βρίσκεται το πλήρες, έτοιμο‑για‑εκτέλεση πρόγραμμα. Αντιγράψτε το σε ένα νέο έργο console, επαναφέρετε το πακέτο NuGet και εκτελέστε.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace CustomShapesWordDemo
{
    class Program
    {
        static void Main()
        {
            // Create a new document and a DocumentBuilder.
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // Insert a rectangle shape (100 pt × 50 pt).
            Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            rectangleShape.FillColor = System.Drawing.Color.LightBlue;
            rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;

            // Insert an ellipse shape (80 pt × 80 pt).
            Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
            ellipseShape.FillColor = System.Drawing.Color.LightCoral;
            ellipseShape.StrokeColor = System.Drawing.Color.Maroon;

            // Create a group shape and add both shapes to it.
            GroupShape groupShape = builder.InsertGroupShape();
            groupShape.AppendChild(rectangleShape);
            groupShape.AppendChild(ellipseShape);
            groupShape.Left = 100;
            groupShape.Top = 150;

            // Hide the entire group.
            groupShape.Hidden = true;

            // Save the document.
            doc.Save("GroupedShapes.docx");

            Console.WriteLine("Document created successfully.");
        }
    }
}
```

Η εκτέλεση του προγράμματος παράγει το `GroupedShapes.docx`. Το άνοιγμα του αρχείου στο Word δεν εμφανίζει ορατά σχήματα εκτός αν εμφανιστεί το κρυφό κείμενο, επιβεβαιώνοντας ότι η **απόκρυψη σχήματος Word** λειτούργησε όπως αναμενόταν.

## Συμπέρασμα

Τώρα γνωρίζετε πώς να χρησιμοποιήσετε **προσαρμοσμένα σχήματα Word** σε C# για να εισάγετε ένα σχήμα ορθογωνίου, **να ομαδοποιήσετε πολλαπλά σχήματα**, και **να κρύψετε σχήμα Word** όταν χρειάζεται. Το πλήρες παράδειγμα δείχνει μια πρακτική ροή εργασίας που μπορείτε να προσαρμόσετε σε πιο σύνθετα σενάρια δημιουργίας εγγράφων, όπως δυναμικά διαγράμματα, placeholders για μελλοντικά δεδομένα ή διαδραστικά πρότυπα.

**Επόμενα βήματα**

* Εξερευνήστε άλλους τύπους σχημάτων όπως `ShapeType.Polygon` ή `ShapeType.Line`.  
* Συνδυάστε ομαδοποιημένα σχήματα με ελέγχους περιεχομένου για να δημιουργήσετε επαναχρησιμοποιήσιμα πρότυπα.  
* Μάθετε πώς να εξάγετε το έγγραφο σε PDF διατηρώντας τις ιδιότητες των σχημάτων.

Νιώστε ελεύθεροι να πειραματιστείτε με τον κώδικα, να προσαρμόσετε τις διαστάσεις ή να προσθέσετε κείμενο μέσα στα σχήματα. Η εξοικείωση με τα προσαρμοσμένα σχήματα Word ανοίγει το δρόμο για εξελιγμένο αυτοματισμό Word που υπερβαίνει το απλό κείμενο. Καλή προγραμματιστική δουλειά!

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που επεκτείνουν τις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικό κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κυριαρχήσετε επιπλέον δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create rectangle shape and group multiple shapes in C#](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [How to group shapes in Word using C# and Aspose.Words](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}