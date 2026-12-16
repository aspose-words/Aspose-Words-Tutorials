---
category: general
date: 2026-11-28
description: Απόκρυψη λέξης εικόνας σε έγγραφο Word με Java – οδηγός βήμα‑βήμα που
  περιλαμβάνει κώδικα απόκρυψης εικόνας, πώς να κρύψετε την εικόνα, να αφαιρέσετε
  τη λέξη εικόνας και να κάνετε το σχήμα αόρατο.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- hide image word
- how to hide picture
- remove image word
- make shape invisible
- hide picture code
language: el
lastmod: 2026-11-28
og_description: Απόκρυψη εικόνας λέξης σε έγγραφο Word χρησιμοποιώντας Java. Ακολουθήστε
  αυτό το σεμινάριο για να μάθετε κώδικα απόκρυψης εικόνας, πώς να κρύψετε την εικόνα,
  να αφαιρέσετε τη λέξη εικόνας και να κάνετε το σχήμα αόρατο.
og_image_alt: Screenshot of a Word document after hide image word operation
og_title: Απόκρυψη λέξης εικόνας στο Word με Java – πλήρης οδηγός κώδικα
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: hide image word in a Word document with Java – step‑by‑step guide that
    includes hide picture code, how to hide picture, remove image word and make shape
    invisible.
  headline: How to hide image word in a Word document using Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Πώς να κρύψετε τη λέξη εικόνας σε ένα έγγραφο Word χρησιμοποιώντας Java
url: /el/java/images-shapes/how-to-hide-image-word-in-a-word-document-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να κρύψετε τη λέξη εικόνας σε ένα έγγραφο Word χρησιμοποιώντας Java

Αν χρειάζεστε να **hide image word** σε ένα έγγραφο Word, αυτός ο οδηγός σας δείχνει ακριβώς πώς να το κάνετε με Java. Θα μάθετε επίσης **how to hide picture** προγραμματιστικά, θα δείτε τον **hide picture code**, και θα καταλάβετε πώς να **remove image word** ή **make shape invisible** όταν απαιτείται.

Σε αυτό το tutorial θα:

* Φορτώσετε ένα αρχείο `.docx` με το Aspose.Words for Java.  
* Εντοπίσετε την πρώτη εικόνα (ή οποιοδήποτε σχήμα) στο έγγραφο.  
* Ορίσετε την ιδιότητα `hidden` του σχήματος ώστε η εικόνα να μην εμφανίζεται στη διεπαφή χρήστη.  
* Αποθηκεύσετε το τροποποιημένο αρχείο διατηρώντας όλο το υπόλοιπο περιεχόμενο.

Τα βήματα λειτουργούν με το Aspose.Words 23.12 (η πιο πρόσφατη έκδοση τη στιγμή της συγγραφής) και απαιτούν μόνο ένα Java runtime 8 ή νεότερο.

## Προαπαιτούμενα

* Java 8 ή νεότερο εγκατεστημένο.  
* Maven ή Gradle για διαχείριση εξαρτήσεων (το παράδειγμα χρησιμοποιεί Maven).  
* Βιβλιοθήκη Aspose.Words for Java – προσθέστε την ακόλουθη εξάρτηση στο `pom.xml` σας:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>23.12</version>
</dependency>
```

* Ένα έγγραφο Word (`input.docx`) που περιέχει τουλάχιστον μία εικόνα ή σχήμα που θέλετε να κρύψετε.

## Hide image word using Aspose.Words

Ο πυρήνας της λύσης είναι μερικές κλήσεις API που **hide image word** σηματοδοτώντας το σχήμα ως κρυφό. Η ίδια προσέγγιση ικανοποιεί επίσης την απαίτηση **make shape invisible**.

```java
import com.aspose.words.*;

public class HideImageWordExample {
    public static void main(String[] args) throws Exception {
        // Step 1: Load the Word document
        Document doc = new Document("YOUR_DIRECTORY/input.docx");

        // Step 2: Retrieve the first shape (e.g., a picture) in the document
        Shape picture = (Shape) doc.getChild(NodeType.SHAPE, 0, true);
        if (picture == null) {
            System.out.println("No shape found – nothing to hide.");
            return;
        }

        // Step 3: Hide the shape so it will not be visible in the UI
        picture.setHidden(true);

        // Step 4: Save the modified document
        doc.save("YOUR_DIRECTORY/output.docx");
        System.out.println("Document saved. The image is now hidden.");
    }
}
```

### Γιατί λειτουργεί αυτό

* `Document.getChild(NodeType.SHAPE, 0, true)` διασχίζει το δέντρο του εγγράφου και επιστρέφει τον πρώτο κόμβο `Shape`, ο οποίος αντιπροσωπεύει εικόνες, σχέδια ή οποιοδήποτε γραφικό αντικείμενο.  
* `Shape.setHidden(true)` ορίζει το υποκείμενο χαρακτηριστικό *Hidden* του Word. Οι επεξεργαστές κειμένου αντιμετωπίζουν τα κρυφά αντικείμενα ως αόρατα στη διεπαφή, διατηρώντας τα στη δομή του αρχείου, ικανοποιώντας το **make shape invisible**.  
* Η αποθήκευση του εγγράφου γράφει το ενημερωμένο χαρακτηριστικό πίσω στο πακέτο `.docx`, ώστε οποιοσδήποτε καταναλωτής που σέβεται τη σημαία hidden (π.χ., Microsoft Word, LibreOffice) να μην εμφανίζει την εικόνα.

## How to hide picture programmatically

Αν προτιμάτε να στοχεύετε εικόνες με όνομα, εναλλακτικό τύπο εικόνας ή συγκεκριμένη παράγραφο, μπορείτε να επαναλάβετε όλα τα σχήματα και να κρύψετε μόνο εκείνα που ταιριάζουν. Αυτό επιδεικνύει το πρότυπο **how to hide picture** και επεκτείνει τον βασικό **hide picture code**.

```java
for (Shape shape : (Iterable<Shape>) doc.getChildNodes(NodeType.SHAPE, true)) {
    if (shape.getShapeType() == ShapeType.IMAGE) {
        // Optional: hide only pictures that contain a specific file name
        String fileName = shape.getImageData().getFileName();
        if (fileName != null && fileName.endsWith(".png")) {
            shape.setHidden(true);
        }
    }
}
```

*Ο βρόχος επαναλαμβάνει κάθε σχήμα, ελέγχει αν είναι εικόνα και στη συνέχεια το κρύβει βάσει προσαρμοσμένων κριτηρίων. Αυτό είναι χρήσιμο όταν χρειάζεται να **remove image word** μόνο υπό ορισμένες συνθήκες.*

## Remove image word from the document

Μερικές φορές μπορεί να θέλετε να διαγράψετε εντελώς την εικόνα αντί να την κρύψετε. Το παρακάτω απόσπασμα δείχνει πώς να **remove image word** διατηρώντας το περιβάλλον κείμενο αμετάβλητο.

```java
// Remove the shape from its parent node
Node parent = picture.getParentNode();
if (parent != null) {
    parent.removeChild(picture);
}
```

*Η αφαίρεση του κόμβου εξαλείφει τα δεδομένα της εικόνας από το πακέτο του εγγράφου, κάτι που μπορεί να μειώσει το μέγεθος του αρχείου εάν αφαιρούνται πολλές εικόνες.*

## Make shape invisible – additional options

Το Word υποστηρίζει επίσης μια ιδιότητα *Visible* στα σχήματα. Ορίζοντας το `Visible` σε `false` είναι ένας άλλος τρόπος για να επιτευχθεί το αποτέλεσμα **make shape invisible**, ειδικά για παλαιά έγγραφα που αγνοούν τη σημαία hidden.

```java
picture.setVisible(false);
```

*Χρησιμοποιήστε αυτήν την ιδιότητα όταν αντιμετωπίζετε ένα έγγραφο που εξακολουθεί να εμφανίζει κρυφές εικόνες σε ορισμένους προβολείς.*

## Hide picture code explained line by line

| Γραμμή | Εξήγηση |
|------|-------------|
| `Document doc = new Document("YOUR_DIRECTORY/input.docx");` | Φορτώνει το πηγαίο `.docx` στη μνήμη. |
| `Shape picture = (Shape) doc.getChild(NodeType.SHAPE, 0, true);` | Ανακτά το πρώτο shape (συνήθως η πρώτη εικόνα). |
| `picture.setHidden(true);` | Σημαδεύει το shape ως κρυφό, ικανοποιώντας την απαίτηση **hide image word**. |
| `doc.save("YOUR_DIRECTORY/output.docx");` | Γράφει το τροποποιημένο έγγραφο στο δίσκο, διατηρώντας το κρυφό χαρακτηριστικό. |

Η εκτέλεση του προγράμματος παράγει το `output.docx` όπου η αρχική εικόνα είναι αόρατη στη διεπαφή του Word αλλά παραμένει στο αρχείο, επιτρέποντάς σας να την εμφανίσετε ξανά αργότερα αν χρειαστεί.

## Expected result

Ανοίξτε το `output.docx` στο Microsoft Word:

* Η εικόνα που ήταν αρχικά ορατή τώρα λείπει από την προβολή της σελίδας.  
* Αν ενεργοποιήσετε την επιλογή “Show hidden text” (Word → Options → Display), η κρυφή εικόνα θα εμφανιστεί ξανά, επιβεβαιώνοντας ότι το σχήμα ήταν μόνο κρυφό, όχι αφαιρεμένο.  

Αυτή η συμπεριφορά ταιριάζει με την πρόθεση του **hide picture code** και δείχνει πώς να **make shape invisible** χωρίς να χάσετε τα υποκείμενα δεδομένα.

## Common pitfalls and pro tips

* **Null checks** – Πάντα βεβαιωθείτε ότι το `doc.getChild(NodeType.SHAPE, …)` επιστρέφει ένα μη‑null αντικείμενο· διαφορετικά θα προκύψει `NullPointerException`.  
* **Multiple images** – Το παράδειγμα κρύβει μόνο το πρώτο σχήμα. Χρησιμοποιήστε το μοτίβο επανάληψης από την ενότητα **how to hide picture** όταν τα έγγραφα περιέχουν πολλές εικόνες.  
* **Performance** – Για πολύ μεγάλα έγγραφα, σκεφτείτε να φορτώσετε μόνο τις απαιτούμενες ενότητες με `LoadOptions` ώστε να μειώσετε την κατανάλωση μνήμης.  
* **Compatibility** – Η σημαία hidden υποστηρίζεται από το Word 2010 και μεταγενέστερα. Παλαιότεροι προβολείς μπορεί να εμφανίζουν ακόμα την εικόνα· σε αυτήν την περίπτωση, χρησιμοποιήστε `setVisible(false)` ως εναλλακτική λύση.

## Conclusion

Τώρα ξέρετε πώς να **hide image word** σε ένα έγγραφο Word χρησιμοποιώντας Java, πώς να γράψετε τον **hide picture code**, και πώς να **remove image word** ή **make shape invisible** όταν η κατάσταση το απαιτεί. Εκμεταλλευόμενοι το Aspose.Words for Java, η λύση παραμένει σύντομη, αξιόπιστη και εύκολη στην ενσωμάτωση σε μεγαλύτερα αυτοματοποιημένα ροές εργασίας.

**Next steps**

* Εξερευνήστε το API του Aspose.Words για να κρύψετε ή να εμφανίσετε σχήματα υπό όρους βάσει προσαρμοσμένων μεταδεδομένων.  
* Συνδυάστε αυτήν την τεχνική με μετατροπή εγγράφων (π.χ., DOCX → PDF) για να παράγετε καθαρά PDF χωρίς κρυφά γραφικά.  
* Εξετάστε το πρότυπο **how to hide picture** για άλλους τύπους αρχείων όπως Excel ή PowerPoint χρησιμοποιώντας τις αντίστοιχες βιβλιοθήκες Aspose.

Καλή προγραμματιστική διασκέδαση!

## What Should You Learn Next?

Τα παρακάτω tutorials καλύπτουν στενά σχετικές θεματικές που επεκτείνουν τις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικά παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κυριαρχήσετε επιπλέον δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Δημιουργία νέου εγγράφου Word με κρυφή εικόνα – οδηγός βήμα‑βήμα](/words/english/java/images-shapes/create-new-word-document-with-a-hidden-picture-step-by-step/)
- [Δημιουργία εγγράφου Word Java – Εισαγωγή και απόκρυψη εικόνων με Aspose.Words](/words/english/java/images-shapes/create-word-document-java-insert-and-hide-images-with-aspose/)
- [Πώς να κρύψετε σχήμα σε έγγραφο Word χρησιμοποιώντας Java](/words/english/java/images-shapes/how-to-hide-shape-in-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}