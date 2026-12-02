---
category: general
date: 2026-12-01
description: Εισαγάγετε κουμπί εντολής σε ένα έγγραφο με ActiveX. Μάθετε πώς να προσθέσετε
  διαδραστικό κουμπί, να ορίσετε το κείμενο του κουμπιού και να προσθέσετε έλεγχο
  ActiveX σε λίγα βήματα.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: el
lastmod: 2026-12-01
og_description: Εισαγωγή κουμπιού εντολής χρησιμοποιώντας ελέγχους ActiveX. Αυτός
  ο οδηγός δείχνει πώς να προσθέσετε διαδραστικό κουμπί, να ορίσετε το κείμενο του
  κουμπιού και να προσθέσετε γρήγορα έλεγχο ActiveX.
og_image_alt: Diagram of a document with an inserted command button
og_title: Εισαγωγή κουμπιού εντολής με ActiveX – οδηγός βήμα‑προς‑βήμα
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Insert command button into a document with ActiveX. Learn how to add
    interactive button, set button text, and add activex control in a few steps.
  headline: Insert command button into a document using ActiveX controls
  type: TechArticle
tags:
- ActiveX
- OLE
- UI controls
- document automation
title: Εισαγωγή κουμπιού εντολής σε έγγραφο χρησιμοποιώντας ελέγχους ActiveX
url: /el/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Εισαγωγή κουμπιού εντολής σε έγγραφο χρησιμοποιώντας ελέγχους ActiveX

Αν χρειάζεστε **insert command button** σε ένα έγγραφο, αυτό το σεμινάριο δείχνει τη πλήρη διαδικασία. Θα δείτε πώς να προσθέσετε ένα διαδραστικό κουμπί, να ορίσετε τη λεζάντα του και να ενσωματώσετε τον έλεγχο ActiveX με λίγες μόνο γραμμές κώδικα.

Πολλοί προγραμματιστές αναρωτιούνται **how to add button** αντικείμενα σε διάταξη τύπου Word χωρίς να ανοίξουν το πλήρες UI. Στο τέλος αυτού του οδηγού θα έχετε ένα επαναχρησιμοποιήσιμο απόσπασμα κώδικα που λειτουργεί με οποιαδήποτε βιβλιοθήκη κατασκευής που υποστηρίζει OLE, και θα κατανοήσετε τις παγίδες του μεγέθους, της τοποθέτησης και της διαχείρισης της λεζάντας.

## Προαπαιτούμενα

* Ένα έργο .NET που στοχεύει στο .NET 6 ή νεότερο (ο κώδικας λειτουργεί επίσης στο .NET Framework 4.8).  
* Μια αναφορά στη βιβλιοθήκη δημιουργίας εγγράφων που εκθέτει `builder.insertForms2OleControl`.  
* Βασική εξοικείωση με C# και έννοιες OLE/ActiveX.

Δεν απαιτούνται πρόσθετα πακέτα NuGet πέρα από τη βιβλιοθήκη builder.

## Εισαγωγή κουμπιού εντολής με τον κατασκευαστή εγγράφου

Το πρώτο βήμα είναι να καλέσετε τη μέθοδο `insertForms2OleControl` του builder. Αυτή η μέθοδος δημιουργεί έναν έλεγχο OLE τύπου **CommandButton** και επιστρέφει ένα αντικείμενο `Forms2OleControl` που μπορείτε να διαμορφώσετε περαιτέρω.

```csharp
using System;
using MyDocBuilder;   // Replace with the actual namespace of your builder library

class Program
{
    static void Main()
    {
        // Create a new document builder (adjust the constructor to your library)
        var builder = new DocumentBuilder();

        // Insert a CommandButton OLE control into the document.
        // Parameters: progId, width (pt), height (pt), left (pt), top (pt)
        Forms2OleControl commandButton = builder.InsertForms2OleControl(
            progId: "CommandButton",   // ProgID of the ActiveX control
            width: 150,                // Width in points
            height: 50,                // Height in points
            left: 200,                 // Left position in points
            top: 100);                 // Top position in points

        // The control is now part of the document; you can manipulate it further.
        Console.WriteLine("Command button inserted successfully.");
    }
}
```

**Γιατί αυτό λειτουργεί:**  
`InsertForms2OleControl` καταχωρεί τον έλεγχο ως αντικείμενο OLE, το οποίο το έγγραφο-ξενιστής αντιμετωπίζει όπως οποιοδήποτε άλλο ενσωματωμένο στοιχείο. Η μέθοδος επιστρέφει ένα ισχυρά τυποποιημένο wrapper (`Forms2OleControl`) που εκθέτει ιδιότητες όπως `Caption`, `Enabled` και συνδέσμους γεγονότων.

## Προσθήκη διαδραστικού κουμπιού στη διάταξη

Αφού ο έλεγχος υπάρχει στο έγγραφο, μπορεί να θέλετε να τον κάνετε οπτικά διακριτό ή να προσθέσετε επιπλέον συμπεριφορά UI. Ο builder συνήθως παρέχει μεθόδους για να ορίσετε ιδιότητες απευθείας στο επιστρεφόμενο αντικείμενο.

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**Συμβουλή:** Όταν σχεδιάζετε να διανείμετε το έγγραφο σε χρήστες που μπορεί να έχουν διαφορετικές ρυθμίσεις DPI οθόνης, προτιμήστε μονάδες σημείου (όπως φαίνεται) αντί για τιμές pixel. Αυτό εξασφαλίζει ότι το κουμπί κλιμακώνεται σωστά σε όλες τις συσκευές.

## Ορισμός κειμένου κουμπιού (λεζάντα)

Μία από τις πιο κοινές απαιτήσεις είναι να **set button text** ώστε οι χρήστες να γνωρίζουν τι κάνει ο έλεγχος. Η ιδιότητα `Caption` ελέγχει την ορατή ετικέτα στο CommandButton.

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

Αν αργότερα χρειαστεί να αλλάξετε τη λεζάντα βάσει συνθηκών χρόνου εκτέλεσης, απλώς εκχωρήστε μια νέα συμβολοσειρά στο `Caption`. Η αλλαγή αποθηκεύεται στο ρεύμα OLE, ώστε το έγγραφο να αντανακλά το νέο κείμενο την επόμενη φορά που ανοίγει.

## Προσθήκη ελέγχου ActiveX – τελικές παρατηρήσεις

Όταν **add activex control** αντικείμενα, λάβετε υπόψη τα παρακάτω:

| Consideration                | Recommendation                                            |
|------------------------------|-----------------------------------------------------------|
| Ρυθμίσεις ασφαλείας          | Βεβαιωθείτε ότι η εφαρμογή-ξενιστής εμπιστεύεται τον έλεγχο ActiveX. |
| Συμβατότητα                  | Δοκιμάστε στην παλαιότερη έκδοση του Office που σκοπεύετε να υποστηρίξετε. |
| Διαχείριση γεγονότων         | Οι περισσότεροι builders επιτρέπουν τη σύνδεση γεγονότων VBA ή .NET μετά την εισαγωγή. |
| Σειριοποίηση                 | Αποθηκεύστε το έγγραφο μετά από κάθε τροποποίηση για να αποφύγετε απώλεια δεδομένων. |

Παρακάτω υπάρχει μια συμπαγής έκδοση που συνδυάζει όλα τα βήματα σε μια ενιαία μέθοδο που μπορείτε να επαναχρησιμοποιήσετε σε όλο το έργο σας:

```csharp
public static Forms2OleControl InsertCommandButton(
    DocumentBuilder builder,
    double left = 200,
    double top = 100,
    double width = 150,
    double height = 50,
    string caption = "Click Me")
{
    // Insert the ActiveX CommandButton
    var btn = builder.InsertForms2OleControl(
        progId: "CommandButton",
        width: width,
        height: height,
        left: left,
        top: top);

    // Configure basic properties
    btn.Enabled = true;
    btn.Caption = caption;
    btn.ToolTip = $"Button at ({left},{top})";

    return btn;
}
```

**Πώς να προσθέσετε κουμπί** χρησιμοποιώντας το βοηθητικό:

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

Η εκτέλεση του προγράμματος δημιουργεί ένα έγγραφο που περιέχει ένα πλήρως λειτουργικό CommandButton έτοιμο για αλληλεπίδραση με τον χρήστη.

## Αναμενόμενο αποτέλεσμα

Όταν ανοίξετε το παραγόμενο έγγραφο σε έναν συμβατό ξενιστή (π.χ., Microsoft Word), θα πρέπει να δείτε:

* Ένα ορθογώνιο κουμπί τοποθετημένο 200 pt από την αριστερή άκρη και 100 pt από την επάνω άκρη.  
* Το μέγεθος του κουμπιού είναι 150 pt × 50 pt.  
* Η ετικέτα γράφει **Click Me** (ή όποια λεζάντα έχετε δώσει).  

Κάνοντας κλικ στο κουμπί θα ενεργοποιηθεί η προεπιλεγμένη του ενέργεια (συνήθως ένας placeholder μακροεντολής) εκτός αν συνδέσετε προσαρμοσμένο κώδικα γεγονότος.

## Συνηθισμένες παγίδες και πώς να τις αποφύγετε

| Σύμπτωμα                              | Αιτία                              | Διόρθωση |
|--------------------------------------|------------------------------------|----------|
| Το κουμπί εμφανίζεται ως κενό πλαίσιο       | Η εφαρμογή-ξενιστής εμποδίζει το ActiveX   | Ρυθμίστε τις ρυθμίσεις ασφαλείας ή υπογράψτε τον έλεγχο. |
| Η λεζάντα δεν εμφανίζεται                | Λάθος ιδιότητα (`Text` αντί `Caption`) | Χρησιμοποιήστε `Caption` για ελέγχους CommandButton. |
| Το κουμπί είναι λανθασμένα ευθυγραμμισμένο                  | Ανάμειξη μονάδων pixel και point       | Μείνετε στις μονάδες point· ο builder αναμένει point. |

## Επόμενα βήματα

* **Add interactive button** ενέργειες συνδέοντας τον έλεγχο με μια μακροεντολή VBA ή έναν χειριστή γεγονότων .NET.  
* Εξερευνήστε άλλους ελέγχους ActiveX (π.χ., `CheckBox`, `ComboBox`) χρησιμοποιώντας το ίδιο μοτίβο `InsertForms2OleControl`.  
* Αν χρειάζεστε **add interactive button** σε πολλές σελίδες, ενσωματώστε τη λογική εισαγωγής σε μια βοηθητική κλάση όπως φαίνεται παραπάνω.

---

### Συμπέρασμα

Τώρα γνωρίζετε πώς να **insert command button** σε ένα έγγραφο, **add interactive button** λειτουργίες, **set button text**, και σωστά **add activex control** χρησιμοποιώντας ένα απλό απόσπασμα κώδικα C#. Πειραματιστείτε με διαφορετικά μεγέθη, λεζάντες και συνδέσεις γεγονότων για να προσαρμόσετε το κουμπί στη ροή εργασίας της εφαρμογής σας.

Καλό κώδικα, και μη διστάσετε να μοιραστείτε τις παραλλαγές σας στα σχόλια!

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω σεμινάρια καλύπτουν στενά σχετιζόμενα θέματα που βασίζονται στις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα-βήμα εξηγήσεις για να σας βοηθήσει να κατακτήσετε πρόσθετες δυνατότητες API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Πώς να εισαγάγετε κουμπί ActiveX στο Word – Ορισμός λεζάντας κουμπιού](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [Πώς να ορίσετε τη θέση του κουμπιού σε έγγραφο Word με Java](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [Δημιουργία κενό έγγραφο Word και προσθήκη κουμπιού ActiveX (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}