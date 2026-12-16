---
category: general
date: 2026-11-28
description: Μάθετε πώς να εισάγετε κουμπί εντολής ActiveX σε ένα έγγραφο Word χρησιμοποιώντας
  C#. Προσθέστε κουμπί εντολής, ορίστε τη λεζάντα του κουμπιού και δημιουργήστε διαδραστικό
  κουμπί με το Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: el
lastmod: 2026-11-28
og_description: Πώς να εισαγάγετε κουμπί εντολής ActiveX σε έγγραφο Word χρησιμοποιώντας
  C#. Ακολουθήστε τον οδηγό βήμα‑βήμα για να προσθέσετε ένα κουμπί, να ορίσετε τη
  λεζάντα του και να δημιουργήσετε ένα διαδραστικό κουμπί.
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: Πώς να εισάγετε κουμπί ActiveX σε έγγραφο Word (C#) – πλήρης οδηγός
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  headline: How to insert ActiveX button in a Word document (C#)
  type: TechArticle
- description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  name: How to insert ActiveX button in a Word document (C#)
  steps:
  - name: 'Create a new console project:'
    text: 'Create a new console project:'
  - name: 'Add the Aspose.Words package:'
    text: 'Add the Aspose.Words package:'
  - name: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
    text: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
  - name: Open the saved file in Microsoft Word.
    text: Open the saved file in Microsoft Word.
  - name: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
    text: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
  - name: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
    text: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Word automation
title: Πώς να εισάγετε κουμπί ActiveX σε έγγραφο Word (C#)
url: /el/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να εισάγετε κουμπί ActiveX σε έγγραφο Word (C#)

Αν χρειάζεστε να μάθετε **πώς να εισάγετε ActiveX** ελέγχους σε ένα αρχείο Word, αυτός ο οδηγός σας δείχνει τα ακριβή βήματα με το Aspose.Words for .NET. Θα **προσθέσετε κουμπί εντολής**, **ορίσετε την λεζάντα του κουμπιού**, και **δημιουργήσετε διαδραστικό κουμπί** που λειτουργεί όταν ανοίγεται το έγγραφο.

Η δημιουργία ενός διαδραστικού κουμπιού σε έγγραφο Word είναι χρήσιμη για φόρμες, πρότυπα ή οποιοδήποτε σενάριο όπου οι τελικοί χρήστες πρέπει να ενεργοποιήσουν μια μακροεντολή ή εξωτερική ενέργεια. Οι παρακάτω ενότητες σας καθοδηγούν βήμα‑βήμα, από τη ρύθμιση του έργου μέχρι τη δοκιμή του τελικού αρχείου *.docx*.

## Προαπαιτούμενα

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

- .NET 6.0 SDK ή νεότερη έκδοση εγκατεστημένη  
- Visual Studio 2022 (ή οποιοδήποτε IDE που υποστηρίζει C#)  
- Ένα ενεργό license του Aspose.Words for .NET (η δωρεάν δοκιμή λειτουργεί για αξιολόγηση)  
- Βασική εξοικείωση με C# και έννοιες εγγράφων Word  

Δεν απαιτούνται πρόσθετα πακέτα NuGet εκτός του **Aspose.Words**.

## Βήμα 1: Ρύθμιση του Aspose.Words στο έργο σας

1. Δημιουργήστε ένα νέο κονσολικό έργο:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. Προσθέστε το πακέτο Aspose.Words:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. Ανοίξτε το παραγόμενο αρχείο `Program.cs`; θα γράψετε όλο τον κώδικα εκεί για απλότητα.

> **Συμβουλή:** Αν έχετε πληρωμένο license, καλέστε `License license = new License(); license.SetLicense("Aspose.Words.lic");` στην αρχή του `Main` για να αποφύγετε τα υδατογραφήματα αξιολόγησης.

## Βήμα 2: Δημιουργία νέου κεντρικού εγγράφου

Το πρώτο μέρος του **πώς να εισάγετε ActiveX** είναι να έχετε ένα αντικείμενο `Document` με το οποίο θα εργαστείτε.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;          // for RectangleF

// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder provides a convenient API for editing the document
DocumentBuilder builder = new DocumentBuilder(doc);
```

Το `DocumentBuilder` τοποθετεί τον κέρσορα, εισάγει κείμενο, εικόνες και, κυρίως για εμάς, ελέγχους ActiveX.

## Βήμα 3: Προσθήκη κουμπιού εντολής (βήμα “add command button”)

Οι έλεγχοι ActiveX εισάγονται μέσω της μεθόδου `InsertForms2OleControl`. Εδώ τοποθετούμε ένα **κουμπί εντολής** σε συγκεκριμένη θέση στη σελίδα.

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

Η τιμή του enum `OleControlType.CommandButton` λέει στο Aspose.Words να δημιουργήσει ένα κουμπί που μπορεί να ενεργοποιήσει γεγονότα κλικ όταν το έγγραφο ανοίγει στο Word.

## Βήμα 4: Ορισμός λεζάντας κουμπιού (βήμα “set button caption”)

Ένα κουμπί χωρίς ετικέτα είναι συγκεχυμένο. Χρησιμοποιήστε την ιδιότητα `Caption` για να ορίσετε το κείμενο που βλέπουν οι χρήστες.

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

Μπορείτε επίσης να προσαρμόσετε άλλες οπτικές ιδιότητες όπως `ForeColor`, `BackColor` ή `Font`. Αυτές οι ιδιότητες ανήκουν στην κλάση `Forms2OleControl` και συμπεριφέρονται όπως τα τυπικά στοιχεία WinForms.

## Βήμα 5: Αποθήκευση του εγγράφου που περιέχει το κουμπί

Τώρα που το κουμπί είναι ρυθμισμένο, αποθηκεύστε το έγγραφο στο δίσκο.

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

Όταν ανοίξετε το `CommandButton.docx` στο Microsoft Word, θα δείτε ένα κλικ‑με δυνατό κουμπί με την ετικέτα **Click Me!**. Αν η ασφάλεια των μακροεντολών το επιτρέπει, το κλικ στο κουμπί θα ενεργοποιήσει την προεπιλεγμένη Action (που μπορείτε αργότερα να συνδέσετε με μια μακροεντολή VBA).

## Βήμα 6: Δημιουργία διαδραστικού κουμπιού – δοκιμή του αποτελέσματος

Για να επιβεβαιώσετε ότι το κουμπί είναι πραγματικά διαδραστικό:

1. Ανοίξτε το αποθηκευμένο αρχείο στο Microsoft Word.  
2. Αν η **Λειτουργία Σχεδίασης** (Design Mode) είναι απενεργοποιημένη, θα δείτε ένα κανονικό κουμπί που μπορεί να κλικαριστεί.  
3. Ενεργοποιήστε τη **Λειτουργία Σχεδίασης** (Developer → Design Mode) για να επεξεργαστείτε τις ιδιότητές του ή να του αναθέσετε μια μακροεντολή.

> **Γιατί λειτουργεί:** Ο έλεγχος ActiveX αποθηκεύεται ως αντικείμενο OLE μέσα στο πακέτο *.docx*. Το Word ερμηνεύει τα δεδομένα OLE και αποδίδει τον έλεγχο κατά την εκτέλεση, παρέχοντάς σας ένα ζωντανό, διαδραστικό στοιχείο UI.

## Συνηθισμένα προβλήματα κατά την εκμάθηση του πώς να εισάγετε ActiveX

| Συμπτωμα | Αιτία | Διόρθωση |
|----------|-------|----------|
| Το κουμπί δεν εμφανίζεται στο Word | Οι συντεταγμένες του ορθογωνίου είναι εκτός των περιθωρίων της σελίδας | Χρησιμοποιήστε `builder.PageSetup` για να λάβετε τις διαστάσεις της σελίδας και κρατήστε το ορθογώνιο εντός αυτών |
| Η λεζάντα είναι κενή | Η ιδιότητα `Caption` ορίστηκε μετά την αποθήκευση του εγγράφου | Πάντα ορίστε `Caption` **πριν** καλέσετε `doc.Save` |
| Προειδοποίηση ασφαλείας κατά το άνοιγμα | Ρυθμίσεις ασφαλείας μακροεντολών/ActiveX του Word | Οδηγείστε τους χρήστες να ενεργοποιήσουν τα ActiveX controls για τη θέση του εγγράφου, ή υπογράψτε ψηφιακά το έγγραφο |
| Ο έλεγχος εμφανίζεται παραμορφωμένος | Λανθασμένη αναλογία πλάτους/ύψους | Προσαρμόστε τις τιμές του `RectangleF` ώστε να διατηρείται σωστή αναλογία (π.χ. 120 × 30 points) |

## Πλήρης κώδικας – δημιουργία κουμπιού σε έγγραφο Word σε ένα αρχείο

Παρακάτω βρίσκεται το πλήρες, εκτελέσιμο πρόγραμμα που δείχνει **πώς να εισάγετε ActiveX**, **να προσθέσετε κουμπί εντολής**, **να ορίσετε τη λεζάντα του κουμπιού**, και **να δημιουργήσετε διαδραστικό κουμπί**. Αποθηκεύστε το ως `Program.cs` και εκτελέστε `dotnet run`.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;   // Provides RectangleF

namespace WordActiveXDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // ---------------------------------------------------------
            // Step 1: Initialize the document and builder
            // ---------------------------------------------------------
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // Step 2: Define where the button will be placed
            // ---------------------------------------------------------
            RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

            // ---------------------------------------------------------
            // Step 3: Insert the ActiveX CommandButton control
            // ---------------------------------------------------------
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                OleControlType.CommandButton,
                buttonRect);

            // ---------------------------------------------------------
            // Step 4: Set the button's visible properties
            // ---------------------------------------------------------
            commandButton.Caption = "Click Me!";
            commandButton.Name = "myCmdBtn";

            // ---------------------------------------------------------
            // Step 5: Save the document to disk
            // ---------------------------------------------------------
            string outputPath = @"C:\Temp\CommandButton.docx";
            doc.Save(outputPath);

            System.Console.WriteLine($"Document saved to {outputPath}");
        }
    }
}
```

**Αναμενόμενο αποτέλεσμα:** Μετά την εκτέλεση του προγράμματος, η κονσόλα εκτυπώνει τη διαδρομή του αρχείου, και το άνοιγμα του παραγόμενου `CommandButton.docx` εμφανίζει ένα κουμπί με την ετικέτα **Click Me!** τοποθετημένο 100 pt από τις αριστερές και άνω άκρες της σελίδας.

## Επέκταση της λύσης – επόμενα βήματα

Τώρα που γνωρίζετε **πώς να εισάγετε ActiveX** και έχετε ένα λειτουργικό παράδειγμα **δημιουργίας κουμπιού σε έγγραφο Word**, μπορείτε να εξερευνήσετε:

- **Ανάθεση μακροεντολής VBA** στο κουμπί (`commandButton.OnClick = "MyMacro"` μέσω του επεξεργαστή μακροεντολών του Word)  
- **Προσθήκη άλλων ελέγχων ActiveX** όπως `CheckBox`, `ComboBox`, ή `TextBox` (αλλάξτε το enum `OleControlType`)  
- **Στυλιζάρισμα του κουμπιού**  

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετικές θεματικές που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικό κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κυριαρχήσετε πρόσθετες δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις στα δικά σας έργα.

- [How to add ActiveX button in a Word document with Aspose.Words](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [Create Word Document with ActiveX Button – C# Guide](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}