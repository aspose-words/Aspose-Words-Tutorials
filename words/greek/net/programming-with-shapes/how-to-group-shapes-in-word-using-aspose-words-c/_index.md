---
category: general
date: 2026-12-01
description: Μάθετε πώς να ομαδοποιείτε σχήματα στο Word με το Aspose.Words C#. Αυτός
  ο οδηγός βήμα‑βήμα καλύπτει τη δημιουργία σχημάτων, την ομαδοποίηση και την αποθήκευση
  του εγγράφου.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: el
lastmod: 2026-12-01
og_description: Πώς να ομαδοποιήσετε σχήματα στο Word χρησιμοποιώντας το Aspose.Words
  C#. Ακολουθήστε αυτό το σεμινάριο για να δημιουργήσετε ορθογώνια, κύκλους και να
  τα ομαδοποιήσετε προγραμματιστικά.
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: Πώς να ομαδοποιήσετε σχήματα στο Word με το Aspose.Words – πλήρης οδηγός
  C#
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  headline: How to group shapes in Word using Aspose.Words C#
  type: TechArticle
- description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  name: How to group shapes in Word using Aspose.Words C#
  steps:
  - name: 3.1 Rectangle shape
    text: '```csharp // Create a rectangle with explicit size Shape rectangle = new
      Shape(doc, ShapeType.Rectangle) { Width = 200, // points; 1 point = 1/72 inch
      Height = 100, // Optional: give it a visible border and fill color StrokeColor
      = System.Drawing.Color.Black, FillColor = System.Drawing.Color.LightGr'
  - name: 3.2 Circle (ellipse) shape
    text: '```csharp // Create an ellipse that will look like a perfect circle because
      width == height Shape circle = new Shape(doc, ShapeType.Ellipse) { Width = 100,
      Height = 100, Left = 50, // Horizontal offset relative to the rectangle StrokeColor
      = System.Drawing.Color.DarkBlue, FillColor = System.Drawing.'
  - name: What the group does
    text: '* All child shapes move together when you drag the group in Word. * Resizing
      the group proportionally scales each child. * You can still access individual
      members via `group.GetChildNodes(NodeType.Shape, true)` if you need fine‑grained
      control later.'
  - name: Expected output
    text: 'Running the program prints a confirmation line such as:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Πώς να ομαδοποιήσετε σχήματα στο Word χρησιμοποιώντας το Aspose.Words C#
url: /el/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να ομαδοποιήσετε σχήματα στο Word χρησιμοποιώντας Aspose.Words C#

Αν χρειάζεστε **πώς να ομαδοποιήσετε σχήματα στο Word** για μια αναφορά, φυλλάδιο ή αυτοματοποιημένο έγγραφο, αυτός ο οδηγός σας παρέχει μια έτοιμη προς εκτέλεση λύση. Χρησιμοποιώντας το Aspose.Words C# API μπορείτε να δημιουργήσετε οποιονδήποτε συνδυασμό ορθογωνίων, ελλειπτικών ή προσαρμοσμένων σχεδίων και στη συνέχεια να τα συγκεντρώσετε σε ένα ενιαίο σχήμα ομάδας που λειτουργεί ως μία μονάδα.

Η ομαδοποίηση σχημάτων απλοποιεί τη θέση, το μέγεθος και την εφαρμογή συλλογικής μορφοποίησης—ακριβώς ό,τι θα περιμένατε όταν επιλέγετε χειροκίνητα πολλαπλά αντικείμενα στη διεπαφή του Word. Στις παρακάτω ενότητες θα περάσουμε βήμα‑βήμα από κάθε στάδιο, θα εξηγήσουμε γιατί κάθε κλήση είναι σημαντική και θα δείξουμε τον πλήρη, εκτελέσιμο κώδικα.

Θα δείτε επίσης πώς η δυνατότητα **ομαδοποίησης σχημάτων Aspose.Words** ενσωματώνεται με το **C# Word shape API**, πώς να χρησιμοποιήσετε τη **μέθοδο InsertGroupShape**, και τι πρέπει να λάβετε υπόψη για ειδικές περιπτώσεις όπως ένθετες ομάδες ή διαφορετικές μορφές εγγράφων.

## Προαπαιτούμενα

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

* .NET 6.0 (ή νεότερη) εγκατεστημένη – το Aspose.Words υποστηρίζει .NET Standard 2.0+.
* Ένα έγκυρο άδεια χρήσης Aspose.Words (ή ένα δωρεάν κλειδί αξιολόγησης) για να αποφύγετε τα υδατογραφήματα.
* Visual Studio 2022 (ή οποιοδήποτε IDE C#) για τη δημιουργία και εκτέλεση του παραδείγματος.
* Βασική εξοικείωση με τη σύνταξη C# και το μοντέλο αντικειμένων του Word.

Δεν απαιτούνται πρόσθετα πακέτα NuGet πέρα από το `Aspose.Words`.

## Βήμα 1: Ρύθμιση του έργου και εισαγωγή χώρων ονομάτων

Δημιουργήστε ένα νέο έργο κονσόλας και προσθέστε το πακέτο Aspose.Words:

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

Στη συνέχεια ανοίξτε το `Program.cs` και προσθέστε τις απαιτούμενες οδηγίες `using`:

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

Αυτοί οι χώροι ονομάτων εκθέτουν το **C# Word shape API** που σας επιτρέπει να δημιουργείτε, να τοποθετείτε και να ομαδοποιείτε σχήματα.

## Βήμα 2: Δημιουργία κενού εγγράφου και DocumentBuilder

Ένα `Document` αντιπροσωπεύει το αρχείο Word, ενώ ένας `DocumentBuilder` παρέχει μια ρευστή διεπαφή για την εισαγωγή περιεχομένου.

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Γιατί είναι σημαντικό*: Ο builder παρακολουθεί το σημείο εισαγωγής, έτσι οποιοδήποτε σχήμα προσθέσετε θα εμφανιστεί εκεί που βρίσκεται ο κέρσορας αυτή τη στιγμή.

## Βήμα 3: Ορισμός των μεμονωμένων σχημάτων

### 3.1 Σχήμα ορθογωνίου

```csharp
// Create a rectangle with explicit size
Shape rectangle = new Shape(doc, ShapeType.Rectangle)
{
    Width = 200,   // points; 1 point = 1/72 inch
    Height = 100,
    // Optional: give it a visible border and fill color
    StrokeColor = System.Drawing.Color.Black,
    FillColor = System.Drawing.Color.LightGray
};
```

### 3.2 Σχήμα κύκλου (έλλειψη)

```csharp
// Create an ellipse that will look like a perfect circle because width == height
Shape circle = new Shape(doc, ShapeType.Ellipse)
{
    Width = 100,
    Height = 100,
    Left = 50,                 // Horizontal offset relative to the rectangle
    StrokeColor = System.Drawing.Color.DarkBlue,
    FillColor = System.Drawing.Color.LightBlue
};
```

*Γιατί είναι σημαντικό*: Η ρύθμιση του `Left` τοποθετεί τον κύκλο σε σχέση με το αρχικό σημείο του ορθογωνίου, το οποίο καθορίζει πώς θα επικαλύπτονται τα δύο σχήματα όταν ομαδοποιηθούν.

## Βήμα 4: Ομαδοποίηση των σχημάτων μαζί

Το Aspose.Words παρέχει τη μέθοδο `InsertGroupShape`, η οποία δέχεται έναν πίνακα αντικειμένων `Shape` και επιστρέφει ένα νέο γονικό `Shape` που τα περιέχει.

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### Τι κάνει η ομάδα

* Όλα τα παιδικά σχήματα μετακινούνται μαζί όταν σύρετε την ομάδα στο Word.  
* Η αλλαγή μεγέθους της ομάδας κλιμακώνει αναλογικά κάθε παιδί.  
* Μπορείτε ακόμη να έχετε πρόσβαση σε μεμονωμένα μέλη μέσω του `group.GetChildNodes(NodeType.Shape, true)` εάν χρειάζεστε λεπτομερή έλεγχο αργότερα.

## Βήμα 5: Αποθήκευση του εγγράφου

Τέλος, γράψτε το έγγραφο στο δίσκο. Μπορείτε να επιλέξετε οποιαδήποτε υποστηριζόμενη μορφή (`.docx`, `.pdf`, `.html`, κ.λπ.). Εδώ αποθηκεύουμε ως έγγραφο Word:

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

Όταν ανοίξετε το `GroupShapeExample.docx` στο Microsoft Word, θα δείτε ένα ορθογώνιο με έναν κύκλο που επικαλύπτεται μερικώς, και τα δύο κλειδωμένα μέσα σε μία ενιαία ομάδα.

## Πλήρες, εκτελέσιμο παράδειγμα

Παρακάτω βρίσκεται το πλήρες πρόγραμμα που μπορείτε να αντιγράψετε, να επικολλήσετε και να εκτελέσετε χωρίς τροποποίηση (εκτός από την άδεια εάν έχετε μία).

```csharp
using System;
using System.IO;
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize document and builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Create rectangle
        Shape rectangle = new Shape(doc, ShapeType.Rectangle)
        {
            Width = 200,
            Height = 100,
            StrokeColor = System.Drawing.Color.Black,
            FillColor = System.Drawing.Color.LightGray
        };

        // 3️⃣ Create circle (ellipse)
        Shape circle = new Shape(doc, ShapeType.Ellipse)
        {
            Width = 100,
            Height = 100,
            Left = 50,
            StrokeColor = System.Drawing.Color.DarkBlue,
            FillColor = System.Drawing.Color.LightBlue
        };

        // 4️⃣ Group them together
        Shape group = builder.InsertGroupShape(new[] { rectangle, circle });
        group.Title = "MyGroup";
        group.StrokeColor = System.Drawing.Color.DarkRed; // optional styling

        // 5️⃣ Save the file
        string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
        doc.Save(outputPath);
        Console.WriteLine($"Document saved to {outputPath}");
    }
}
```

### Αναμενόμενη έξοδος

Η εκτέλεση του προγράμματος εκτυπώνει μια γραμμή επιβεβαίωσης όπως:

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

Το άνοιγμα του παραγόμενου `.docx` εμφανίζει τα ομαδοποιημένα σχήματα ακριβώς όπως περιγράφηκαν.

## Συχνές ερωτήσεις και διαχείριση ειδικών περιπτώσεων

| Ερώτηση | Απάντηση |
|----------|--------|
| **Μπορώ να ομαδοποιήσω περισσότερα από δύο σχήματα;** | Ναι. Περνάτε οποιονδήποτε αριθμό αντικειμένων `Shape` στη `InsertGroupShape`. |
| **Τι γίνεται αν χρειάζομαι ένθετες ομάδες;** | Δημιουργήστε μια ομάδα, στη συνέχεια αντιμετωπίστε αυτήν την ομάδα ως σχήμα και περάστε την σε άλλη κλήση `InsertGroupShape`. |
| **Θα λειτουργεί η ομάδα σε παλαιότερες εκδόσεις του Word (π.χ., Word 2003);** | Το Aspose.Words αποθηκεύει την ομάδα χρησιμοποιώντας το σχήμα Office Open XML, το οποίο υποστηρίζεται από το Word 2007+. Για παλαιά αρχεία `.doc` πρέπει πρώτα να μετατρέψετε το έγγραφο στη νεότερη μορφή. |
| **Πώς μπορώ να αποομαδοποιήσω προγραμματιστικά;** | Επανάληψη μέσω `group.GetChildNodes(NodeType.Shape, true)` και εισαγωγή κάθε παιδικού πίσω στο έγγραφο, στη συνέχεια αφαίρεση του σχήματος ομάδας. |
| **Υπάρχει αντίκτυπος στην απόδοση με πολλές ομάδες;** | Η ομαδοποίηση από μόνη της είναι φθηνή· τα ζητήματα απόδοσης προκύπτουν μόνο όταν διαχειρίζεστε χιλιάδες σχήματα, οπότε θα πρέπει να εξετάσετε την απλοποίηση της διάταξης. |

## Pro tips για αξιόπιστη ομαδοποίηση σχημάτων

* **Ορίστε `WrapType`** σε κάθε παιδικό σχήμα εάν χρειάζεστε συγκεκριμένη συμπεριφορά αναδίπλωσης κειμένου μετά την ομαδοποίηση.  
* **Χρησιμοποιήστε `RelativeHorizontalPosition`** και `RelativeVerticalPosition` για να κάνετε την ομάδα ευαίσθητη στα περιθώρια ή τις στήλες της σελίδας.  
* **Εφαρμόστε διαφανή γέμιση** (`FillColor = System.Drawing.Color.Transparent`) στην ομάδα εάν δεν θέλετε κανένα χρώμα φόντου να επηρεάζει το υποκείμενο περιεχόμενο.  
* **Άδεια νωρίς**: Κλήση `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");` πριν δημιουργήσετε οποιοδήποτε έγγραφο για να αποφύγετε τα υδατογραφήματα αξιολόγησης.

## Συμπέρασμα

Σε αυτόν τον οδηγό μάθατε **πώς να ομαδοποιήσετε σχήματα στο Word** χρησιμοποιώντας τη βιβλιοθήκη Aspose.Words C#. Καλύψαμε τη δημιουργία μεμονωμένων σχημάτων, τη θέση τους, τη χρήση της **μεθόδου InsertGroupShape** και την αποθήκευση του αποτελέσματος. Με τον παρεχόμενο κώδικα μπορείτε τώρα να αυτοματοποιήσετε τη δημιουργία σύνθετων διαγραμμάτων, να παράγετε προσαρμοσμένα πρότυπα ή να δημιουργήσετε δυναμικές αναφορές που διατηρούν τα σχετικά γραφικά μαζί.

Στη συνέχεια, εξερευνήστε σχετικά θέματα όπως **προσθήκη κειμένου σε ομαδοποιημένο σχήμα**, **εφαρμογή εφέ κίνησης**, ή **εξαγωγή του ομαδοποιημένου εγγράφου σε PDF**—όλα εφικτά με το ίδιο **Aspose.Words shape grouping** API.

Καλή προγραμματιστική δουλειά, και μη διστάσετε να πειραματιστείτε με διαφορετικά σχήματα, χρώματα και ιεραρχίες ομάδων για να ταιριάζουν στις ανάγκες αυτοματοποίησης εγγράφων σας!

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά συνδεδεμένα θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικό κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κυριαρχήσετε πρόσθετες δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις στα δικά σας έργα.

- [Δημιουργία Group Shape σε έγγραφο Word χρησιμοποιώντας Aspose.Words για .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [Πώς να εισάγετε σχήμα και να ομαδοποιήσετε πολλαπλά σχήματα χρησιμοποιώντας Aspose.Words DocumentBuilder σε C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Ομαδοποίηση Σχημάτων στο Word με Aspose.Words – Πλήρης Οδηγός C#](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}