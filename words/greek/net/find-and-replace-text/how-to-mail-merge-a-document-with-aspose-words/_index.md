---
category: general
date: 2026-11-28
description: Πώς να κάνετε συγχώνευση αλληλογραφίας ενός εγγράφου με το Aspose.Words
  και να δημιουργήσετε γρήγορα αρχεία συγχωνευμένων εγγράφων, να αντικαταστήσετε τα
  σύμβολα κράτησης θέσης και να χωρίσετε τις ενότητες του docx.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to mail merge
- create merged document
- how to use aspose
- how to split docx
- aspose words mail merge
language: el
lastmod: 2026-11-28
og_description: Πώς να κάνετε mail merge ενός εγγράφου με το Aspose.Words, να δημιουργήσετε
  συγχωνευμένο έγγραφο, να αντικαταστήσετε τα σύμβολα κράτησης θέσης και να χωρίσετε
  αρχεία docx αποδοτικά.
og_image_alt: Screenshot of Aspose.Words mail merge workflow in Visual Studio
og_title: Πώς να κάνετε συγχώνευση αλληλογραφίας ενός εγγράφου με το Aspose.Words
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to mail merge a document with Aspose.Words and create merged document
    files quickly, replace placeholders, and split docx sections.
  headline: How to mail merge a document with Aspose.Words
  type: TechArticle
- description: How to mail merge a document with Aspose.Words and create merged document
    files quickly, replace placeholders, and split docx sections.
  name: How to mail merge a document with Aspose.Words
  steps:
  - name: – Prepare the data source
    text: '```csharp // An anonymous type array represents the data rows. // Each
      property name must match a merge field in the template. var people = new[] {
      new { Name = "John", Age = 30 }, new { Name = "Anna", Age = 28 } }; ```'
  - name: – Execute the mail merge
    text: '```csharp using Aspose.Words.LowCode;'
  - name: – Define placeholder mappings
    text: '```csharp var placeholderMap = new Dictionary<string, string> { { "{{Company}}",
      "Acme Corp" }, { "{{LogoUrl}}", "https://example.com/logo.png" } }; ```'
  - name: – Run the replacer
    text: '```csharp var replacer = new Replacer();'
  - name: – Call the splitter
    text: '```csharp var splitter = new Splitter();'
  type: HowTo
tags:
- Aspose.Words
- mail merge
- document automation
title: Πώς να κάνετε συγχώνευση αλληλογραφίας ενός εγγράφου με το Aspose.Words
url: /el/net/find-and-replace-text/how-to-mail-merge-a-document-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να κάνετε mail merge ένα έγγραφο με το Aspose.Words

Αν χρειάζεστε **how to mail merge** δεδομένα σε ένα πρότυπο Word, αυτός ο οδηγός σας δείχνει μια πλήρη λύση από την αρχή μέχρι το τέλος. Θα μάθετε πώς να δημιουργείτε αρχεία συγχωνευμένων εγγράφων, να αντικαθιστάτε μαζικά placeholders και να χωρίζετε ένα μεγάλο DOCX ανά επικεφαλίδα — όλα με το Aspose.Words LowCode API.

Ο οδηγός καλύπτει τρία πραγματικά σενάρια:

1. Mail merge ενός απλού πίνακα αντικειμένων σε ένα πρότυπο.  
2. Εκτελέστε μαζική αντικατάσταση placeholders στο συγχωνευμένο αρχείο.  
3. Διαιρέστε ένα μεγάλο DOCX σε ξεχωριστά αρχεία βάσει επιπέδων επικεφαλίδας.  

Δεν απαιτείται εξωτερικό εργαλείο· η μόνη προαπαιτούμενη προϋπόθεση είναι ένα περιβάλλον ανάπτυξης .NET (Visual Studio 2022 ή νεότερο) και μια άδεια Aspose.Words για .NET.

![Aspose.Words mail merge workflow in Visual Studio](image.png)

---

## Πώς να κάνετε mail merge ένα έγγραφο με το Aspose.Words

Το mail merging εισάγει σειρές δεδομένων σε προ‑ορισμένα πεδία συγχώνευσης μέσα σε ένα πρότυπο Word. Η κλάση LowCode `MailMerger` αφαιρεί την χαμηλού επιπέδου διαχείριση του OpenXML, ώστε να μπορείτε να εστιάσετε στα δεδομένα.

### Βήμα 1 – Προετοιμάστε την πηγή δεδομένων

```csharp
// An anonymous type array represents the data rows.
// Each property name must match a merge field in the template.
var people = new[]
{
    new { Name = "John", Age = 30 },
    new { Name = "Anna", Age = 28 }
};
```

> **Γιατί είναι σημαντικό:** Τα ονόματα των ιδιοτήτων (`Name`, `Age`) αντιστοιχούν άμεσα σε πεδία συγχώνευσης όπως `{{Name}}` και `{{Age}}` στο `Template.docx`. Εάν λείπει κάποιο πεδίο, το Aspose.Words αφήνει το placeholder αμετάβλητο, κάτι που σας βοηθά να εντοπίσετε τις ασυμφωνίες νωρίς.

### Βήμα 2 – Εκτελέστε το mail merge

```csharp
using Aspose.Words.LowCode;

// Create the merger instance.
var mailMerger = new MailMerger();

// Perform the merge.
//   1️⃣ Input template path
//   2️⃣ Data source (people array)
//   3️⃣ Output path for the merged document
mailMerger.Execute(
    "YOUR_DIRECTORY/Template.docx",
    people,
    "YOUR_DIRECTORY/Result.docx");
```

> **Αποτέλεσμα:** Το `Result.docx` περιέχει πλέον μια ξεχωριστή σελίδα για κάθε άτομο, με τα πεδία συγχώνευσης να έχουν αντικατασταθεί από τις αντίστοιχες τιμές.

#### Συμβουλή επαγγελματία
Εάν το πρότυπό σας περιέχει επαναλαμβανόμενες ενότητες (π.χ., μια γραμμή πίνακα), τοποθετήστε τα πεδία συγχώνευσης μέσα σε έναν **repeatable content control**. Το Aspose.Words επεκτείνει αυτόματα τον έλεγχο για κάθε σειρά δεδομένων.

---

## Πώς να δημιουργήσετε συγχωνευμένο έγγραφο με μαζική αντικατάσταση placeholders

Μετά το mail merge μπορεί να χρειαστεί να ενσωματώσετε τιμές σε όλη την εταιρεία (URL λογότυπου, όνομα εταιρείας κ.λπ.) που δεν αποτελούν μέρος της πηγής δεδομένων. Η κλάση `Replacer` διαχειρίζεται αποτελεσματικά τη μαζική αντικατάσταση placeholders.

### Βήμα 3 – Ορίστε τους χάρτες των placeholders

```csharp
var placeholderMap = new Dictionary<string, string>
{
    { "{{Company}}", "Acme Corp" },
    { "{{LogoUrl}}", "https://example.com/logo.png" }
};
```

> **Γιατί να χρησιμοποιήσετε λεξικό:** Παρέχει χρόνο αναζήτησης O(1) για κάθε placeholder, κάνοντας τη διαδικασία αντικατάστασης γραμμική ως προς το μέγεθος του εγγράφου.

### Βήμα 4 – Εκτελέστε τον replacer

```csharp
var replacer = new Replacer();

replacer.Replace(
    "YOUR_DIRECTORY/Result.docx",   // source document (the merged file)
    placeholderMap,                // map of placeholders → values
    "YOUR_DIRECTORY/Replaced.docx" // output document with replacements
);
```

> **Αποτέλεσμα:** Το `Replaced.docx` περιέχει το όνομα της εταιρείας και το URL του λογότυπου σε κάθε εμφάνιση του `{{Company}}` και του `{{LogoUrl}}`.

#### Συνηθισμένο λάθος
Τα placeholders πρέπει να είναι **ακριβώς** όπως εμφανίζονται στο έγγραφο, συμπεριλαμβανομένων των άγκιστρων και της ευαισθησίας σε πεζά/κεφαλαία. Ένα μη αντιστοιχισμένο κλειδί αφήνει σιωπηλά το placeholder αμετάβλητο.

---

## Πώς να χωρίσετε αρχεία docx ανά επικεφαλίδα χρησιμοποιώντας το Aspose.Words

Μεγάλα συμβόλαια ή εκθέσεις συχνά οργανώνονται με στυλ επικεφαλίδων (Heading 1, Heading 2, …). Η διαίρεση ενός τέτοιου εγγράφου σε μεμονωμένες ενότητες απλοποιεί την επεξεργασία downstream.

### Βήμα 5 – Κλήση του splitter

```csharp
var splitter = new Splitter();

splitter.SplitByHeading(
    "YOUR_DIRECTORY/LargeDocument.docx", // document to split
    "YOUR_DIRECTORY/OutputFolder");      // folder where each split file is saved
```

> **Τι συμβαίνει:** Το API σαρώει το αρχείο προέλευσης για παραγράφους επικεφαλίδας. Για κάθε επικεφαλίδα, δημιουργεί ένα νέο DOCX που ξεκινά με αυτήν την επικεφαλίδα και περιλαμβάνει όλο το επόμενο περιεχόμενο μέχρι την επόμενη επικεφαλίδα του ίδιου επιπέδου.

#### Διαχείριση ειδικών περιπτώσεων
* **Nested headings:** Εάν έχετε Heading 2 κάτω από Heading 1, το splitter δημιουργεί ξεχωριστά αρχεία για κάθε Heading 2 διατηρώντας την ιεραρχία μέσα σε κάθε αρχείο.
* **Empty sections:** Το splitter παραλείπει τις επικεφαλίδες που δεν έχουν περιεχόμενο μετά από αυτές, αποτρέποντας αρχεία μηδενικού μεγέθους.

---

## Πώς να χρησιμοποιήσετε το Aspose.Words LowCode API σε ένα πραγματικό έργο

Παρακάτω υπάρχει μια ελάχιστη, **εκτελέσιμη** εφαρμογή κονσόλας που συνδέει τα τρία βήματα. Αντιγράψτε τον κώδικα σε ένα νέο .NET 6 project κονσόλας, αντικαταστήστε το `YOUR_DIRECTORY` με απόλυτη ή σχετική διαδρομή και τρέξτε.

```csharp
using System;
using System.Collections.Generic;
using Aspose.Words.LowCode;

namespace AsposeMailMergeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Mail merge
            var people = new[]
            {
                new { Name = "John", Age = 30 },
                new { Name = "Anna", Age = 28 }
            };

            var mailMerger = new MailMerger();
            mailMerger.Execute(
                "Docs/Template.docx",
                people,
                "Docs/Result.docx");

            // 2️⃣ Bulk placeholder replacement
            var placeholderMap = new Dictionary<string, string>
            {
                { "{{Company}}", "Acme Corp" },
                { "{{LogoUrl}}", "https://example.com/logo.png" }
            };

            var replacer = new Replacer();
            replacer.Replace(
                "Docs/Result.docx",
                placeholderMap,
                "Docs/Replaced.docx");

            // 3️⃣ Split large document by heading
            var splitter = new Splitter();
            splitter.SplitByHeading(
                "Docs/LargeDocument.docx",
                "Docs/SplitOutput");

            Console.WriteLine("All operations completed successfully.");
        }
    }
}
```

**Αναμενόμενη έξοδος**

```
All operations completed successfully.
```

Η κονσόλα επιβεβαιώνει ότι οι τρεις λειτουργίες ολοκληρώθηκαν χωρίς εξαιρέσεις. Ανοίξτε το φάκελο `Docs` για να επαληθεύσετε:

* `Result.docx` – μόνο τα συγχωνευμένα δεδομένα.  
* `Replaced.docx` – συγχωνευμένα δεδομένα + placeholders εταιρείας.  
* `SplitOutput\*.docx` – ένα αρχείο ανά επικεφαλίδα από το `LargeDocument.docx`.

---

## Συμπέρασμα

Τώρα γνωρίζετε **πώς να κάνετε mail merge** δεδομένα με το Aspose.Words, **πώς να δημιουργείτε συγχωνευμένα έγγραφα**, να αντικαθιστάτε μαζικά placeholders, και **πώς να χωρίζετε αρχεία docx** ανά επικεφαλίδα. Το LowCode API αφαιρεί το boilerplate του OpenXML ενώ διατηρεί τον κώδικα ευανάγνωστο και συντηρήσιμο.

**Επόμενα βήματα**

* Εξερευνήστε το **how to use aspose** για προχωρημένα χαρακτηριστικά όπως πεδία υπό όρους, εισαγωγή εικόνων ή μετατροπή σε PDF.  
* Συνδυάστε το splitter με μια υπηρεσία παρασκηνίου για αυτόματη επεξεργασία εισερχόμενων συμβολαίων.  
* Πειραματιστείτε με προσαρμοσμένες πηγές δεδομένων (π.χ., `DataTable` ή JSON) για να διευρύνετε τα σενάρια **create merged document**.

Νιώστε ελεύθεροι να προσαρμόσετε το παράδειγμα στα δικά σας πρότυπα, μοντέλα δεδομένων και δομές φακέλων. Καλή αυτοματοποίηση!

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά συναφή θέματα που βασίζονται στις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κυριαρχήσετε σε πρόσθετα χαρακτηριστικά του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Πώς να αντικαταστήσετε placeholders σε αρχεία docx με το Aspose.Words](/words/english/net/find-and-replace-text/how-to-replace-placeholders-in-docx-files-with-aspose-words/)
- [Πώς να κάνετε Mail Merge και να μετατρέψετε DOCX σε PDF σε C# – Πλήρης οδηγός Aspose](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [Πώς να συγχωνεύσετε πολλά αρχεία DOCX χρησιμοποιώντας το Aspose.Words για Java](/words/english/java/document-merging/using-document-merging/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}