---
category: general
date: 2026-11-28
description: Μάθετε πώς να προσθέτετε ελέγχους ActiveX σε C# — εισάγετε έλεγχο ActiveX,
  προσθέστε κουμπί εντολής και αποθηκεύστε το έγγραφο ως DOCX. Οδηγός βήμα‑προς‑βήμα
  για διαδραστικά αρχεία Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: el
lastmod: 2026-11-28
og_description: Πώς να προσθέσετε ελέγχους ActiveX σε C# — εισαγωγή ελέγχου ActiveX,
  προσθήκη κουμπιού εντολής και αποθήκευση εγγράφου ως DOCX. Ακολουθήστε αυτόν τον
  πλήρη οδηγό για διαδραστικά αρχεία Word.
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: Πώς να προσθέσετε ελέγχους ActiveX σε ένα έγγραφο Word με C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  headline: How to add ActiveX controls to a Word document with C#
  type: TechArticle
- description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  name: How to add ActiveX controls to a Word document with C#
  steps:
  - name: Why use Forms2OleControl?
    text: '* **Compatibility** – ActiveX controls are fully supported by Microsoft
      Word on Windows. * **Interactivity** – Users can click the button to run a macro,
      launch a URL, or execute a COM object. * **Portability** – The control is stored
      inside the `.docx` package, so the file remains a single, self‑co'
  - name: Expected output
    text: 'Running the program prints:'
  - name: Next steps
    text: '* Explore **add interactive button** events by linking a VBA macro. * Replace
      the command button with other ActiveX types such as **insert activex control**
      → `Forms2OleControlType.CheckBox`. * Combine ActiveX controls with **Aspose.Words**
      content controls for richer user experiences. * Review the '
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Document automation
title: Πώς να προσθέσετε ελέγχους ActiveX σε ένα έγγραφο Word με C#
url: /el/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να προσθέσετε ελέγχους ActiveX σε ένα έγγραφο Word με C#

Αν χρειάζεστε **πώς να προσθέσετε activex** σε αρχείο Microsoft Word, αυτός ο οδηγός σας δείχνει τα ακριβή βήματα. Θα δείτε πώς να εισάγετε έναν έλεγχο ActiveX, να προσθέσετε ένα κουμπί εντολής και τελικά **να αποθηκεύσετε το έγγραφο ως docx** χωρίς να αφήσετε το IDE.

Η προσθήκη ενός διαδραστικού κουμπιού σε έγγραφο Word είναι συχνή απαίτηση όταν θέλετε οι χρήστες να ενεργοποιούν μακροεντολές ή εξωτερικές διαδικασίες απευθείας από το αρχείο. Στις παρακάτω ενότητες καλύπτουμε τα πάντα που χρειάζεστε — προαπαιτούμενα, πλήρη λίστα κώδικα και συμβουλές για αντιμετώπιση ειδικών περιπτώσεων.

## Προαπαιτούμενα

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

* .NET 6.0 ή νεότερο (το παράδειγμα λειτουργεί με .NET Core και .NET Framework)
* Άδεια για **Aspose.Words for .NET** (η δωρεάν δοκιμή λειτουργεί για αξιολόγηση)
* Visual Studio 2022 ή οποιονδήποτε επεξεργαστή συμβατό με C#
* Βασική εξοικείωση με C# και το μοντέλο αντικειμένων του Word

> **Pro tip:** Εγκαταστήστε το πακέτο NuGet Aspose.Words με `dotnet add package Aspose.Words` για να αποφύγετε χειροκίνητη διαχείριση DLL.

## Βήμα 1: Ρύθμιση του έργου και εισαγωγή namespaces

Δημιουργήστε μια νέα εφαρμογή κονσόλας και προσθέστε τις απαιτούμενες οδηγίες `using`. Αυτό το βήμα προετοιμάζει το περιβάλλον για εργασία με έγγραφα Word.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

Το namespace `Aspose.Words` παρέχει τις κλάσεις `Document`, `DocumentBuilder` και `Forms2OleControl` που θα χρησιμοποιήσουμε για **να εισάγουμε activex control**.

## Βήμα 2: Δημιουργία κενού εγγράφου Word

Η πρώτη ενεργή γραμμή του οδηγού δημιουργεί ένα νέο, κενό αντικείμενο εγγράφου. Αυτό το αντικείμενο αντιπροσωπεύει ολόκληρο το αρχείο `.docx` στη μνήμη.

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

Η δημιουργία ενός φρέσκου `Document` εξασφαλίζει ότι δεν υπάρχει κρυφή μορφοποίηση που να παρεμβαίνει στον έλεγχο ActiveX που θα προσθέσουμε αργότερα.

## Βήμα 3: Αρχικοποίηση του DocumentBuilder

`DocumentBuilder` είναι το fluent API του Aspose.Words για εισαγωγή περιεχομένου. Η αρχικοποίησή του συνδέει τον builder με το έγγραφο που μόλις δημιουργήσαμε.

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

Έχοντας έναν builder μπορούμε να τοποθετήσουμε τον κέρσορα, να προσθέσουμε παραγράφους και, το πιο σημαντικό, **να προσθέσουμε διαδραστικά κουμπιά**.

## Βήμα 4: Εισαγωγή κουμπιού εντολής ActiveX

Τώρα προσθέτουμε πραγματικά **κουμπί εντολής** — τον έλεγχο ActiveX που εμφανίζεται ως κλικαρίσιμο κουμπί μέσα στο Word. Η μέθοδος `InsertForms2OleControl` επιστρέφει ένα αντικείμενο `Forms2OleControl` που μπορούμε να ρυθμίσουμε.

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

Η τιμή του enum `Forms2OleControlType.CommandButton` λέει στο Aspose.Words να δημιουργήσει ένα τυπικό κουμπί εντολής των Windows. Αν χρειάζεστε διαφορετικό έλεγχο (π.χ. ένα checkbox), αντικαταστήστε το enum αναλόγως.

### Γιατί να χρησιμοποιήσετε Forms2OleControl;

* **Συμβατότητα** – Οι έλεγχοι ActiveX υποστηρίζονται πλήρως από το Microsoft Word στα Windows.
* **Διαδραστικότητα** – Οι χρήστες μπορούν να κάνουν κλικ στο κουμπί για να εκτελέσουν μακροεντολή, να ανοίξουν URL ή να εκτελέσουν αντικείμενο COM.
* **Φορητότητα** – Ο έλεγχος αποθηκεύεται μέσα στο πακέτο `.docx`, έτσι το αρχείο παραμένει ένα ενιαίο, αυτόνομο έγγραφο.

## Βήμα 5: Ρύθμιση της λεζάντας του κουμπιού

Ένα κουμπί χωρίς κείμενο είναι συγκεχυμένο. Η μέθοδος `SetCaption` ορίζει την ετικέτα που βλέπει ο τελικός χρήστης.

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

Μπορείτε επίσης να προσαρμόσετε άλλες ιδιότητες όπως μέγεθος, γραμματοσειρά ή όνομα μακροεντολής. Για μια γρήγορη επίδειξη, η λεζάντα “Click Me” είναι επαρκής.

## Βήμα 6: Αποθήκευση του εγγράφου ως αρχείο DOCX

Τέλος, **αποθηκεύουμε το έγγραφο ως docx**. Η μέθοδος `Save` γράφει την αναπαράσταση στη μνήμη στο δίσκο, ενσωματώνοντας τον έλεγχο ActiveX μέσα στο αρχείο.

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

Το αρχείο `ActiveXExample.docx` περιέχει τώρα ένα διαδραστικό κουμπί που λειτουργεί στο Microsoft Word (μόνο Windows). Ανοίγοντας το αρχείο στο Word θα εμφανιστεί ένα κλικαρίσιμο **add interactive button**.

> **Σημείωση:** Αν ανοίξετε το παραγόμενο αρχείο σε macOS ή στο Office Online, ο έλεγχος ActiveX θα εμφανιστεί απενεργοποιημένος επειδή αυτές οι πλατφόρμες δεν υποστηρίζουν ActiveX.

## Πλήρες, εκτελέσιμο παράδειγμα

Συνδυάζοντας όλα τα κομμάτια, εδώ είναι ένα πλήρες πρόγραμμα που μπορείτε να αντιγράψετε, επικολλήσετε και εκτελέσετε:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ActiveXDemo
{
    class Program
    {
        static void Main()
        {
            // 1. Create a new empty document
            Document document = new Document();

            // 2. Initialise a DocumentBuilder for the document
            DocumentBuilder builder = new DocumentBuilder(document);

            // 3. Insert a CommandButton ActiveX control
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                Forms2OleControlType.CommandButton);

            // 4. Set the button caption
            commandButton.SetCaption("Click Me");

            // 5. Save the document as DOCX
            document.Save("ActiveXExample.docx", SaveFormat.Docx);

            Console.WriteLine("Document created successfully: ActiveXExample.docx");
        }
    }
}
```

### Αναμενόμενη έξοδος

Η εκτέλεση του προγράμματος εκτυπώνει:

```
Document created successfully: ActiveXExample.docx
```

Όταν ανοίξετε το `ActiveXExample.docx` στο Microsoft Word (Windows), θα δείτε ένα κουμπί με την ετικέτα **Click Me**. Το κλικ στο κουμπί δεν κάνει τίποτα από προεπιλογή επειδή δεν έχει συνδεθεί μακροεντολή, αλλά ο έλεγχος είναι πλήρως λειτουργικός και μπορεί να συνδεθεί με μακροεντολή VBA αργότερα.

## Συνηθισμένες παραλλαγές και ειδικές περιπτώσεις

| Σενάριο | Πώς να το διαχειριστείτε |
|----------|------------------|
| **Προσθήκη μακροεντολής στο κουμπί** | Μετά την εισαγωγή του ελέγχου, χρησιμοποιήστε το μοντέλο αντικειμένων του Word (`Microsoft.Office.Interop.Word`) για να ορίσετε όνομα μακροεντολής μέσω `commandButton.MacroName = "MyMacro"` (απαιτεί COM interop). |
| **Αλλαγή μεγέθους κουμπιού** | Καλέστε `commandButton.SetSize(width, height)` όπου το πλάτος και το ύψος μετρώνται σε points. |
| **Εισαγωγή άλλων τύπων ActiveX** | Αντικαταστήστε `Forms2OleControlType.CommandButton` με `Forms2OleControlType.CheckBox`, `ComboBox`, κ.λπ. |
| **Στόχευση μη‑Windows πλατφορμών** | Το ActiveX είναι μόνο για Windows· εξετάστε τη χρήση ελέγχων περιεχομένου (`InsertContentControl`) για διαπλατφορμική διαδραστικότητα. |
| **Πολλαπλά κουμπιά σε ένα έγγραφο** | Επαναλάβετε τα βήματα 3‑5 για κάθε κουμπί, μετακινώντας τον κέρσορα του builder όπως χρειάζεται (`builder.Writeln();`). |

## Pro tips για μια αξιόπιστη υλοποίηση

* **Αποδέσμευση αντικειμένων** – Τυλίξτε τα `Document` και `DocumentBuilder` σε δηλώσεις `using` αν εργάζεστε μέσα σε μεγαλύτερη εφαρμογή για άμεση απελευθέρωση μη διαχειριζόμενων πόρων.
* **Συμβατότητα εκδόσεων** – Το Aspose.Words 24.10+ υποστηρίζει πλήρως την εισαγωγή ActiveX. Παλαιότερες εκδόσεις μπορεί να απαιτούν διαφορετική κλήση API.
* **Δοκιμή** – Πάντα δοκιμάζετε το παραγόμενο DOCX στην έκδοση του Word-στόχου, επειδή οι ρυθμίσεις ασφαλείας μπορούν να μπλοκάρουν τους ελέγχους ActiveX από προεπιλογή.
* **Ασφάλεια** – Αν διανέμετε το έγγραφο εξωτερικά, υπογράψτε τη μακροεντολή (αν υπάρχει) και ενημερώστε τους χρήστες ότι το αρχείο περιέχει στοιχεία ActiveX.

## Συμπέρασμα

Τώρα γνωρίζετε **πώς να προσθέσετε activex** ελέγχους σε έγγραφο Word χρησιμοποιώντας C#. Ο οδηγός κάλυψε τη δημιουργία εγγράφου, **την εισαγωγή activex control**, **την προσθήκη κουμπιού εντολής**, την προσαρμογή της λεζάντας του κουμπιού και **την αποθήκευση του εγγράφου ως docx**. Με τον πλήρη, εκτελέσιμο κώδικα μπορείτε να αρχίσετε να δημιουργείτε διαδραστικά αρχεία Word για εσωτερικά εργαλεία, αναφορές ή φόρμες εισαγωγής δεδομένων.

### Επόμενα βήματα

* Εξερευνήστε τα γεγονότα **add interactive button** συνδέοντας μια μακροεντολή VBA.
* Αντικαταστήστε το κουμπί εντολής με άλλους τύπους ActiveX όπως **insert activex control** → `Forms2OleControlType.CheckBox`.
* Συνδυάστε ελέγχους ActiveX με **Aspose.Words** ελέγχους περιεχομένου για πιο πλούσιες εμπειρίες χρήστη.
* Ανασκοπήστε την τεκμηρίωση του Aspose.Words στο [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) για πιο βαθιά προσαρμογή.

Μη διστάσετε να πειραματιστείτε με τον κώδικα, να τον προσαρμόσετε στη δική σας ροή εργασίας και να μοιραστείτε τα αποτελέσματά σας στα σχόλια!

## Τι πρέπει να μάθετε στη συνέχεια;

Οι παρακάτω οδηγίες καλύπτουν στενά σχετιζόμενα θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικά παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να κατακτήσετε πρόσθετες δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις στην υλοποίηση σας.

- [How to add an ActiveX control word in Word with C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [How to add a command button programmatically in a Word document](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [Create word document programmatically and add ActiveX button](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}