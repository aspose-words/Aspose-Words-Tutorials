---
category: general
date: 2026-11-28
description: Δημιουργήστε γρήγορα ένα έγγραφο Word με έναν έλεγχο απλού κειμένου.
  Μάθετε βήμα‑βήμα πώς να εισάγετε ένα SDT απλού κειμένου σε ένα αρχείο Word χρησιμοποιώντας
  το Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create word document
- insert plain text control
language: el
lastmod: 2026-11-28
og_description: Δημιουργήστε έγγραφο Word με έλεγχο απλού κειμένου σε C#. Ακολουθήστε
  αυτόν τον πλήρη οδηγό για να προσθέσετε Structured Document Tags χρησιμοποιώντας
  το Aspose.Words.
og_image_alt: Screenshot showing a Word document with a plain‑text control inserted
og_title: Δημιουργήστε έγγραφο Word με έλεγχο απλού κειμένου – Οδηγός C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Create word document with a plain‑text control quickly. Learn step‑by‑step
    how to insert a plain text SDT in a Word file using Aspose.Words.
  headline: Create word document with a plain‑text control in C# using Aspose.Words
  type: TechArticle
- description: Create word document with a plain‑text control quickly. Learn step‑by‑step
    how to insert a plain text SDT in a Word file using Aspose.Words.
  name: Create word document with a plain‑text control in C# using Aspose.Words
  steps:
  - name: Why each part matters
    text: '| Line | Reason | |------|--------| | `new Document()` | Starts with a
      clean **create word document** canvas. | | `new DocumentBuilder(doc)` | Provides
      a fluent API for inserting nodes without manually managing the DOM. | | `new
      StructuredDocumentTag(..., SdtType.PlainText, ...)` | This is the core '
  - name: 4.1 Change the control type
    text: 'If you need a richer input (rich text, dropdown, checkbox), replace `SdtType.PlainText`
      with another enum value:'
  - name: 4.2 Set a default value instead of placeholder text
    text: '```csharp sdt.PlaceholderText = "Full name"; ```'
  - name: 4.3 Save to other formats
    text: 'Aspose.Words can export to PDF, HTML, and more:'
  - name: 4.4 Add the control inside an existing document
    text: 'If you already have a template (`Template.docx`), load it instead of creating
      a new `Document`:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
- Structured Document Tag
title: Δημιουργία εγγράφου Word με έλεγχο απλού κειμένου σε C# χρησιμοποιώντας το
  Aspose.Words
url: /el/net/programming-with-sdt/create-word-document-with-a-plain-text-control-in-c-using-as/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Δημιουργία εγγράφου Word με έλεγχο απλού κειμένου σε C# χρησιμοποιώντας το Aspose.Words

Αν χρειάζεστε **create word document** που περιέχει διαδραστικά πεδία, αυτός ο οδηγός σας δείχνει πώς να **insert plain text control** (ένα Structured Document Tag, ή SDT) χρησιμοποιώντας τη βιβλιοθήκη Aspose.Words. Στο τέλος του tutorial θα έχετε ένα πλήρως‑λειτουργικό αρχείο `.docx` με έναν τίτλο‑φορετικό έλεγχο απλού κειμένου έτοιμο για είσοδο χρήστη.

Η δημιουργία ενός εγγράφου Word με έλεγχο είναι μια κοινή απαίτηση για συμβόλαια, φόρμες και πρότυπα συλλογής δεδομένων. Τα παρακάτω βήματα καλύπτουν τη ρύθμιση του έργου, την εξήγηση του κώδικα και προαιρετικές παραλλαγές ώστε να προσαρμόσετε τη λύση στις δικές σας περιπτώσεις.

---

## Τι θα χρειαστείτε

- .NET 6.0 SDK ή νεότερο (ο κώδικας λειτουργεί επίσης με .NET Framework 4.7+)
- Visual Studio 2022 (ή οποιοδήποτε IDE C#)
- Aspose.Words for .NET 23.11 ή νεότερο – μπορείτε να αποκτήσετε δωρεάν δοκιμαστική έκδοση ή αδειοδοτημένο αντίγραφο από το [Aspose website](https://products.aspose.com/words/net/).
- Βασική εξοικείωση με C# και την έννοια των Structured Document Tags (SDTs).

## Βήμα 1: Ρύθμιση νέου έργου console

Ξεκινήστε δημιουργώντας μια νέα εφαρμογή console. Αυτό απομονώνει το παράδειγμα και το κάνει εύκολο στην εκτέλεση.

```bash
dotnet new console -n WordSdtDemo
cd WordSdtDemo
dotnet add package Aspose.Words
```

Η εντολή `dotnet add package` κατεβάζει το πιο πρόσφατο πακέτο Aspose.Words NuGet, διασφαλίζοντας ότι έχετε τα API που απαιτούνται για **create word document** αρχεία.

## Βήμα 2: Γράψτε το πλήρες πρόγραμμα C#

Δημιουργήστε ένα αρχείο με όνομα `Program.cs` (ή αντικαταστήστε το αυτόματα δημιουργημένο) με το παρακάτω περιεχόμενο. Ο κώδικας είναι αυτόνομος, ώστε να μπορείτε να τον αντιγράψετε‑επικολλήσετε στο έργο σας και να τον εκτελέσετε αμέσως.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Markup;

namespace WordSdtDemo
{
    class Program
    {
        static void Main()
        {
            // ---------------------------------------------------------
            // 1️⃣ Initialize a blank Document object.
            // ---------------------------------------------------------
            Document doc = new Document();

            // ---------------------------------------------------------
            // 2️⃣ Create a DocumentBuilder to simplify node insertion.
            // ---------------------------------------------------------
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // 3️⃣ Build a plain‑text Structured Document Tag (SDT).
            // ---------------------------------------------------------
            // The SDT type PlainText creates a content control that
            // accepts only plain text. MarkupLevel.Block places it at
            // the paragraph level, which is ideal for form fields.
            StructuredDocumentTag sdt = new StructuredDocumentTag(
                doc,
                SdtType.PlainText,      // ← plain‑text control
                MarkupLevel.Block);     // ← block‑level tag

            // Give the control a meaningful title – this is the name
            // you’ll see in Word’s Content Controls pane.
            sdt.Title = "CustomerName";

            // Insert the SDT at the current cursor position.
            builder.InsertNode(sdt);

            // ---------------------------------------------------------
            // 4️⃣ Add placeholder text inside the control.
            // ---------------------------------------------------------
            // The placeholder helps end users understand what to type.
            builder.Writeln("Enter name here");

            // ---------------------------------------------------------
            // 5️⃣ Save the document to disk.
            // ---------------------------------------------------------
            string outputPath = "SDT.docx";
            doc.Save(outputPath);

            Console.WriteLine($"Word document saved to: {outputPath}");
        }
    }
}
```

### Γιατί κάθε μέρος είναι σημαντικό

| Line | Reason |
|------|--------|
| `new Document()` | Ξεκινά με έναν καθαρό καμβά **create word document**. |
| `new DocumentBuilder(doc)` | Παρέχει ένα ευέλικτο API για την εισαγωγή κόμβων χωρίς χειροκίνητη διαχείριση του DOM. |
| `new StructuredDocumentTag(..., SdtType.PlainText, ...)` | Αυτή είναι η βασική λειτουργία που **insert plain text control** στο αρχείο. |
| `sdt.Title = "CustomerName"` | Οι τίτλοι χρησιμοποιούνται από το Word για την προγραμματιστική αναγνώριση του ελέγχου και για προσβασιμότητα. |
| `builder.InsertNode(sdt)` | Τοποθετεί το έλεγχο στην επιθυμητή θέση στη ροή του εγγράφου. |
| `builder.Writeln("Enter name here")` | Παρέχει ένα χρήσιμο placeholder· μπορείτε να το αντικαταστήσετε με οποιαδήποτε προεπιλεγμένη τιμή. |
| `doc.Save(outputPath)` | Αποθηκεύει τη λειτουργία **create word document** σε ένα αρχείο `.docx` που μπορεί να ανοιχθεί στο Microsoft Word ή σε οποιονδήποτε συμβατό προβολέα. |

## Βήμα 3: Εκτελέστε το πρόγραμμα και επαληθεύστε το αποτέλεσμα

Execute the application:

```bash
dotnet run
```

You should see the console output:

```
Word document saved to: SDT.docx
```

Ανοίξτε το `SDT.docx` στο Microsoft Word. Θα παρατηρήσετε έναν έλεγχο περιεχομένου απλού κειμένου με τίτλο **CustomerName** που περιέχει το κείμενο **Enter name here**. Ο έλεγχος συμπεριφέρεται όπως ένα κανονικό πλαίσιο κειμένου αλλά αναγνωρίζεται από το Word ως Structured Document Tag, επιτρέποντας περαιτέρω αυτοματοποίηση (π.χ., σύνδεση δεδομένων ή υποβολή φόρμας).

## Βήμα 4: Προαιρετικές προσαρμογές

### 4.1 Αλλαγή τύπου ελέγχου

Αν χρειάζεστε πιο πλούσια είσοδο (πλούσιο κείμενο, αναπτυσσόμενο μενού, πλαίσιο ελέγχου), αντικαταστήστε το `SdtType.PlainText` με άλλη τιμή enum:

```csharp
// For a rich‑text control:
StructuredDocumentTag sdt = new StructuredDocumentTag(doc, SdtType.RichText, MarkupLevel.Block);
```

### 4.2 Ορισμός προεπιλεγμένης τιμής αντί για κείμενο placeholder

```csharp
sdt.PlaceholderText = "Full name";
```

### 4.3 Αποθήκευση σε άλλες μορφές

Aspose.Words μπορεί να εξάγει σε PDF, HTML και άλλα:

```csharp
doc.Save("SDT.pdf");   // PDF output
doc.Save("SDT.html");  // HTML output
```

### 4.4 Προσθήκη ελέγχου μέσα σε υπάρχον έγγραφο

Αν ήδη έχετε ένα πρότυπο (`Template.docx`), φορτώστε το αντί να δημιουργήσετε νέο `Document`:

```csharp
Document doc = new Document("Template.docx");
```

Όλα τα επόμενα βήματα παραμένουν τα ίδια, επιτρέποντας να **insert plain text control** σε οποιοδήποτε προ‑υπάρχον αρχείο Word.

## Συνηθισμένα προβλήματα και επαγγελματικές συμβουλές

- **Licensing** – Το Aspose.Words λειτουργεί σε δοκιμαστική λειτουργία με υδατογράφημα. Εφαρμόστε μια έγκυρη άδεια πριν διανείμετε κώδικα παραγωγής για να αποφύγετε το υδατογράφημα και να ξεκλειδώσετε την πλήρη απόδοση.  
  ```csharp
  var license = new License();
  license.SetLicense("Aspose.Words.lic");
  ```
- **Version compatibility** – Το παραπάνω API λειτουργεί με Aspose.Words 23.11+. Παλαιότερες εκδόσεις μπορεί να χρησιμοποιούν διαφορετικούς κατασκευαστές· συμβουλευτείτε τις σημειώσεις έκδοσης εάν αντιμετωπίσετε σφάλματα μεταγλώττισης.  
- **Thread safety** – Τα αντικείμενα `Document` δεν είναι ασφαλή για χρήση από πολλαπλά νήματα. Δημιουργήστε ξεχωριστό στιγμιότυπο ανά νήμα όταν δημιουργείτε πολλά έγγραφα παράλληλα.  
- **Naming conventions** – Χρησιμοποιήστε περιγραφικές τιμές `Title` για τα SDT· ο πίνακας ελέγχου περιεχομένου του Word εμφανίζει αυτούς τους τίτλους, καθιστώντας πιο εύκολη την επεξεργασία downstream (π.χ., συγχώνευση αλληλογραφίας).

## Αναμενόμενο αποτέλεσμα

| File | Description |
|------|-------------|
| `SDT.docx` | Ένα αρχείο Word που περιέχει έναν μοναδικό έλεγχο περιεχομένου απλού κειμένου με τίτλο **CustomerName** και το κείμενο placeholder **Enter name here**. |
| Console | Η κονσόλα εκτυπώνει τη διαδρομή αποθήκευσης, επιβεβαιώνοντας ότι η λειτουργία **create word document** ολοκληρώθηκε με επιτυχία. |

Παρακάτω υπάρχει ένα στιγμιότυπο οθόνης του τελικού εγγράφου (η εικόνα είναι για εικονογράφηση· ο πραγματικός έλεγχος είναι διαδραστικός).

![Δημιουργία εγγράφου Word με έλεγχο απλού κειμένου](/images/sdt-screenshot.png "Έγγραφο Word που εμφανίζει έναν έλεγχο περιεχομένου απλού κειμένου με τίτλο CustomerName")

*Κείμενο alt εικόνας: “Δημιουργία εγγράφου Word με έλεγχο απλού κειμένου εμφανιζόμενο στο Microsoft Word”.*

## Συμπέρασμα

Τώρα γνωρίζετε πώς να **create word document** προγραμματιστικά και να **insert plain text control** χρησιμοποιώντας το Aspose.Words για .NET. Το πλήρες παράδειγμα δείχνει τη ρύθμιση του έργου, τις βασικές κλήσεις API και πολλές επιλογές προσαρμογής που μπορείτε να αξιοποιήσετε για αυτοματοποίηση φορμών σε πραγματικό κόσμο.

## Επόμενα βήματα

- Εξερευνήστε άλλους τύπους SDT όπως `DropdownList` ή `DatePicker` για τη δημιουργία πιο πλούσιων φορμών.  
- Συνδυάστε αυτήν την προσέγγιση με το Aspose.Pdf για τη δημιουργία αναφορών πολλαπλών μορφών που μοιράζονται το ίδιο μοντέλο δεδομένων.  
- Διερευνήστε τη δομή XML του Word (`doc.MainDocumentPart`) εάν χρειάζεται να χειριστείτε ελέγχους πέρα από το υψηλού επιπέδου API.  

Μη διστάσετε να πειραματιστείτε με τον κώδικα, να προσαρμόσετε τους τίτλους και να ενσωματώσετε τη λύση σε μεγαλύτερες αλυσίδες παραγωγής εγγράφων. Καλή προγραμματιστική!

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετικά θέματα που επεκτείνουν τις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κατακτήσετε πρόσθετες δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Δημιουργία κενού εγγράφου Word και εισαγωγή ελέγχου περιεχομένου απλού κειμένου με Aspose.Words για .NET (C#)](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-a-plain-text-content/)
- [Πώς να εισαγάγετε έναν έλεγχο περιεχομένου απλού κειμένου σε έγγραφο Word χρησιμοποιώντας το Aspose.Words API για .NET (C#)](/words/english/java/document-manipulation/how-to-insert-plain-text-content-control-in-a-word-document/)
- [Πώς να προσθέσετε έλεγχο περιεχομένου και να δημιουργήσετε έγγραφο Word με το Aspose – Πλήρης οδηγός](/words/english/net/programming-with-sdt/how-to-add-content-control-and-create-word-document-with-asp/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}