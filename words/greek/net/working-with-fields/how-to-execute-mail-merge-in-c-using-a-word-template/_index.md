---
category: general
date: 2026-12-20
description: Εκτελέστε τη συγχώνευση αλληλογραφίας σε C# γρήγορα – μάθετε πώς να φορτώνετε
  ένα πρότυπο Word, να το γεμίζετε με δεδομένα και να αυτοματοποιείτε τη συγχώνευση
  σε λίγα λεπτά.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- execute mail merge
- mail merge word document
- load word template
- fill word template
- automate word merge
language: el
lastmod: 2026-12-20
og_description: Εκτελέστε συγχώνευση αλληλογραφίας σε C# για να φορτώσετε ένα πρότυπο
  Word, να το γεμίσετε με δεδομένα και να αυτοματοποιήσετε τη συγχώνευση. Ακολουθήστε
  τον οδηγό βήμα‑βήμα για μια πλήρη, εκτελέσιμη λύση.
og_image_alt: Screenshot of a C# console app performing a Word mail merge
og_title: Εκτέλεση συγχώνευσης αλληλογραφίας σε C# – φόρτωση, συμπλήρωση και αυτοματοποίηση
  προτύπου Word
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  headline: How to execute mail merge in C# using a Word template
  type: TechArticle
- description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  name: How to execute mail merge in C# using a Word template
  steps:
  - name: Prerequisites
    text: '| Requirement | Reason | |-------------|--------| | .NET 6.0 or later |
      Provides modern language features and long‑term support. | | Aspose.Words for
      .NET (NuGet `Aspose.Words`) | Supplies the `Document` class and mail‑merge functionality.
      | | A Word template (`template.docx`) containing merge field'
  - name: – Load the Word template
    text: '```csharp using Aspose.Words; using System.IO;'
  - name: – Create and populate a `DataTable`
    text: '```csharp using System.Data;'
  - name: – Execute the mail‑merge
    text: '```csharp // Step 3: Perform the mail merge using the prepared DataTable
      doc.MailMerge.Execute(dataTable); ```'
  - name: – Save the merged result
    text: '```csharp // Step 4: Save the merged document to a new file string outputPath
      = Path.Combine(AppContext.BaseDirectory, "merged.docx"); doc.Save(outputPath);
      ```'
  - name: – Verify the operation
    text: '```csharp Console.WriteLine($"Merged document saved to: {outputPath}");
      ```'
  type: HowTo
tags:
- C#
- Aspose.Words
- Document Automation
title: Πώς να εκτελέσετε συγχώνευση αλληλογραφίας σε C# χρησιμοποιώντας πρότυπο Word
url: /el/net/working-with-fields/how-to-execute-mail-merge-in-c-using-a-word-template/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να εκτελέσετε mail merge σε C# χρησιμοποιώντας ένα πρότυπο Word

Αν χρειάζεστε να **execute mail merge** σε μια εφαρμογή .NET, αυτός ο οδηγός σας δείχνει πώς να **load a Word template**, να το γεμίσετε με ένα `DataTable`, και να **automate word merge** με λίγες μόνο γραμμές κώδικα. Είτε δημιουργείτε εξατομικευμένες επιστολές, τιμολόγια ή πιστοποιητικά, το μοτίβο που παρουσιάζεται εδώ λειτουργεί για οποιοδήποτε **mail merge word document**.

Θα ολοκληρώσετε τον οδηγό με ένα πλήρες, έτοιμο‑για‑εκτέλεση πρόγραμμα που δημιουργεί ένα συγχωνευμένο αρχείο `.docx` από ένα πρότυπο. Τα μόνα προαπαιτούμενα είναι ένα πρόσφατο .NET SDK και η βιβλιοθήκη Aspose.Words for .NET.

## Τι θα μάθετε

* Πώς να **load word template** αρχεία με ασφάλεια.  
* Πώς να **fill word template** πεδία χρησιμοποιώντας ένα `DataTable`.  
* Πώς να **execute mail merge** με το ενσωματωμένο `Document.MailMerge` API.  
* Πώς να **automate word merge** για επεξεργασία παρτίδας ή προγραμματισμένες εργασίες.  
* Συμβουλές για τη διαχείριση ειδικών περιπτώσεων όπως ελλιπή πεδία ή μεγάλα σύνολα δεδομένων.

### Προαπαιτούμενα

| Απαιτούμενο | Λόγος |
|-------------|--------|
| .NET 6.0 or later | Παρέχει σύγχρονα χαρακτηριστικά της γλώσσας και μακροπρόθεσμη υποστήριξη. |
| Aspose.Words for .NET (NuGet `Aspose.Words`) | Παρέχει την κλάση `Document` και τη λειτουργικότητα mail‑merge. |
| A Word template (`template.docx`) containing merge fields like `«FirstName»` and `«LastName»` | Η πηγή του **mail merge word document**. |
| Basic C# knowledge | Απαιτείται για την κατανόηση της ροής του κώδικα. |

> **Pro tip:** Κρατήστε το πρότυπό σας σε φάκελο που είναι μέρος του έργου και ορίστε την ιδιότητα *Copy to Output Directory* σε *Copy always*· αυτό εγγυάται ότι η διαδρομή λειτουργεί τόσο στο Visual Studio όσο και μετά τη δημοσίευση.

## Εκτέλεση mail merge με Aspose.Words

Ο πυρήνας της λύσης είναι μια ροή πέντε βημάτων που αντικατοπτρίζει το παρακάτω απόσπασμα κώδικα. Κάθε βήμα εξηγείται, ακολουθούμενο από ένα πλήρες, εκτελέσιμο πρόγραμμα.

### Βήμα 1 – Load the Word template

```csharp
using Aspose.Words;
using System.IO;

// Step 1: Load the template document that contains merge fields
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

*Why this matters*: Η φόρτωση του προτύπου δημιουργεί ένα αντικείμενο `Document` στη μνήμη που αντιπροσωπεύει το **mail merge word document**. Εάν το αρχείο δεν βρεθεί, το Aspose.Words ρίχνει ένα `FileNotFoundException`, έτσι η χρήση του `Path.Combine` με το `AppContext.BaseDirectory` εξασφαλίζει αξιόπιστη διαδρομή.

### Βήμα 2 – Create and populate a `DataTable`

```csharp
using System.Data;

// Step 2: Build a DataTable that matches the merge fields
DataTable dataTable = new DataTable();
dataTable.Columns.Add("FirstName");
dataTable.Columns.Add("LastName");

// Add rows – each row becomes one merged document instance
dataTable.Rows.Add("John", "Doe");
dataTable.Rows.Add("Jane", "Smith");
```

*Why this matters*: Το `DataTable` λειτουργεί ως πηγή δεδομένων για τη λειτουργία **fill word template**. Τα ονόματα των στηλών πρέπει να ταιριάζουν ακριβώς με τα ονόματα των πεδίων συγχώνευσης στο πρότυπο· διαφορετικά, το πεδίο παραμένει αμετάβλητο στην έξοδο.

### Βήμα 3 – Execute the mail‑merge

```csharp
// Step 3: Perform the mail merge using the prepared DataTable
doc.MailMerge.Execute(dataTable);
```

Όταν **execute mail merge**, το Aspose.Words επαναλαμβάνει κάθε `DataRow`, αντικαθιστά τα αντίστοιχα πεδία συγχώνευσης και γράφει το αποτέλεσμα πίσω στο `doc`. Η μέθοδος ρίχνει ένα `ArgumentException` εάν κάποιο όνομα στήλης δεν υπάρχει στο πρότυπο, βοηθώντας σας να εντοπίσετε τις ασυμφωνίες νωρίς.

### Βήμα 4 – Save the merged result

```csharp
// Step 4: Save the merged document to a new file
string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
doc.Save(outputPath);
```

Η αποθήκευση του εγγράφου γράφει την έξοδο του **automate word merge** στο δίσκο. Το αρχείο που προκύπτει περιέχει ένα συνεχές έγγραφο με όλες τις γραμμές συγχωνευμένες διαδοχικά. Εάν χρειάζεστε ξεχωριστά αρχεία ανά γραμμή, μπορείτε να κάνετε βρόχο στις γραμμές και να κλωνοποιήσετε το πρότυπο για κάθε επανάληψη (δείτε την ενότητα «Advanced scenario» παρακάτω).

### Βήμα 5 – Verify the operation

```csharp
Console.WriteLine($"Merged document saved to: {outputPath}");
```

Το μήνυμα στην κονσόλα επιβεβαιώνει ότι η συγχώνευση ολοκληρώθηκε επιτυχώς και σας λέει πού βρίσκεται το αρχείο.

## Φόρτωση προτύπου Word – βέλτιστες πρακτικές

* **Absolute vs. relative paths** – Χρησιμοποιήστε `Path.Combine(AppContext.BaseDirectory, "template.docx")` για αξιόπιστη ανάπτυξη.  
* **Encoding** – Το πρότυπο πρέπει να είναι έγκυρο Open XML `.docx`. Τα δυαδικά αρχεία `.doc` υποστηρίζονται επίσης αλλά μπορεί να απαιτούν μετατροπή.  
* **Read‑only protection** – Εάν το πρότυπο είναι μόνο για ανάγνωση, το Aspose.Words το φορτώνει, αλλά βεβαιωθείτε ότι η διαδρομή εξόδου δείχνει σε θέση εγγραφής.

```csharp
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

## Συμπλήρωση προτύπου Word με δυναμικά δεδομένα

Πέρα από ένα απλό `DataTable`, μπορείτε να παρέχετε μια συλλογή από απλά αντικείμενα CLR. Το Aspose.Words αντιστοιχίζει αυτόματα τα ονόματα ιδιοτήτων στα πεδία συγχώνευσης.

```csharp
public class Person
{
    public string FirstName { get; set; }
    public string LastName  { get; set; }
}

// Example usage
var people = new List<Person>
{
    new Person { FirstName = "Alice", LastName = "Brown" },
    new Person { FirstName = "Bob",   LastName = "White" }
};

Document doc = new Document(templatePath);
doc.MailMerge.Execute(people);
doc.Save(Path.Combine(AppContext.BaseDirectory, "merged_people.docx"));
```

Αυτή η προσέγγιση φαίνεται πιο φυσική όταν τα δεδομένα σας προέρχονται από ένα ORM όπως το Entity Framework.

## Automate word merge για εργασίες παρτίδας

Όταν χρειάζεται να δημιουργήσετε χιλιάδες εξατομικευμένες επιστολές κάθε βράδυ, τυλίξτε τη λογική συγχώνευσης σε μια υπηρεσία παρασκηνίου ή μια προγραμματισμένη Azure Function. Κύρια σημεία:

* **Reuse the template** – Φορτώστε το μία φορά, στη συνέχεια κλωνοποιήστε το για κάθε επανάληψη ώστε να αποφύγετε επαναλαμβανόμενα I/O.  
* **Stream the output** – Χρησιμοποιήστε `MemoryStream` για να αποφύγετε I/O στο δίσκο όταν το αποτέλεσμα αποστέλλεται απευθείας σε email ή αποθήκευση στο cloud.  
* **Handle missing fields** – Ορίστε `doc.MailMerge.UseNonMergeFields = true` για να διατηρήσετε τα άγνωστα πεδία αμετάβλητα, ή καταγράψτε τα για μετέπειτα διόρθωση.

```csharp
foreach (var person in people)
{
    // Clone the original template to keep it pristine
    Document clone = (Document)doc.Clone();

    // Execute the merge for a single record
    clone.MailMerge.Execute(new[] { person });

    // Write to a memory stream instead of a file
    using var stream = new MemoryStream();
    clone.Save(stream, SaveFormat.Docx);
    // Send `stream` to an email service or upload to Azure Blob Storage
}
```

## Πλήρες εκτελέσιμο παράδειγμα

Αντιγράψτε τον παρακάτω κώδικα σε ένα νέο έργο κονσόλας `.NET 6`, προσθέστε το πακέτο NuGet `Aspose.Words` και τοποθετήστε ένα αρχείο `template.docx` στη ρίζα του έργου.

```csharp
using System;
using System.Data;
using System.IO;
using Aspose.Words;

namespace MailMergeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // Step 1: Load the Word template that contains merge fields
            // -----------------------------------------------------------------
            string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
            Document doc = new Document(templatePath);

            // -----------------------------------------------------------------
            // Step 2: Build the data source (DataTable) for the merge fields
            // -----------------------------------------------------------------
            DataTable dataTable = new DataTable();
            dataTable.Columns.Add("FirstName");
            dataTable.Columns.Add("LastName");
            dataTable.Rows.Add("John", "Doe");
            dataTable.Rows.Add("Jane", "Smith");

            // -----------------------------------------------------------------
            // Step 3: Execute the mail‑merge – this is where we *execute mail merge*
            // -----------------------------------------------------------------
            doc.MailMerge.Execute(dataTable);

            // -----------------------------------------------------------------
            // Step 4: Save the merged document – the result of the *automate word merge* step
            // -----------------------------------------------------------------
            string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
            doc.Save(outputPath);

            // -----------------------------------------------------------------
            // Step 5: Verify the operation
            // -----------------------------------------------------------------
            Console.WriteLine($"Merged document saved to: {outputPath}");
        }
    }
}
```

**Αναμενόμενη έξοδος**

```
Merged document saved to: C:\YourProject\bin\Debug\net6.0\merged.docx
```

Ανοίξτε το `merged.docx` – θα δείτε δύο επιστολές, μία για τον **John Doe** και άλλη για τη **Jane Smith**, με τα πεδία συγχώνευσης αντικατεστημένα αναλόγως.

## Συχνές ερωτήσεις και διαχείριση ειδικών περιπτώσεων

| Ερώτηση | Απάντηση |
|----------|--------|
| *Τι γίνεται αν ένα πεδίο συγχώνευσης λείπει στο πρότυπο;* | `doc.MailMerge.Execute` ρίχνει ένα `ArgumentException`. Επικυρώστε πρώτα τα ονόματα των στηλών, ή ορίστε `doc.MailMerge.UseNonMergeFields = true` για να αγνοήσετε τα ελλιπή πεδία. |
| *Μπορώ να συγχωνεύσω εικόνες ή πλούσιο περιεχόμενο;* | Ναι. Υλοποιήστε το `doc.MailMerge.FieldMergingCallback` και καλέστε το `DocumentBuilder.InsertImage` μέσα στην κλήση. |
| *Πώς μπορώ να δημιουργήσω ξεχωριστά αρχεία ανά γραμμή;* | Κάντε βρόχο στις `DataTable.Rows`, κλωνοποιήστε το αρχικό `Document` για κάθε γραμμή, εκτελέστε τη συγχώνευση για αυτή τη μοναδική γραμμή, και καλέστε `Save` με μοναδικό όνομα αρχείου. |
| *Είναι η συγχώνευση thread‑safe;* | Η κλάση `Document` **δεν** είναι thread‑safe. Δημιουργήστε ξεχωριστό αντικείμενο `Document` ανά νήμα ή προστατέψτε τη συγχώνευση με κλείδωμα. |

## Συμπέρασμα

Τώρα ξέρετε πώς να **execute mail merge** σε C# φορτώνοντας ένα πρότυπο Word, γεμίζοντάς το με δεδομένα, και **automating word merge** για τόσο μονο‑έγγραφα όσο και σενάρια παρτίδας. Από εδώ μπορείτε να πειραματιστείτε με προσαρμοσμένες κλήσεις για εικόνες, να μεταφέρετε την έξοδο σε υπηρεσίες cloud, ή να ενσωματώσετε τη λογική σε εργαζόμενους παρασκηνίου για παραγωγή εγγράφων μεγάλης κλίμακας. Καλή προγραμματιστική!

## Τι Θα Μάθετε Στη Σειρά;

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που βασίζονται στις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κατακτήσετε πρόσθετες δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Πώς να κάνετε Mail Merge και να μετατρέψετε DOCX σε PDF σε C# – Πλήρης Οδηγός Aspose](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [Μετακίνηση σε πεδίο συγχώνευσης σε έγγραφο Word](/words/english/net/add-content-using-documentbuilder/move-to-merge-field/)
- [Εισαγωγή εγγράφου στο Mail Merge](/words/english/net/clone-and-combine-documents/insert-document-at-mail-merge/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}