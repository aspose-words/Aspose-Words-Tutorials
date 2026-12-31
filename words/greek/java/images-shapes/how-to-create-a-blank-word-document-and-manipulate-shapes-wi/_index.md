---
category: general
date: 2026-12-31
description: Μάθετε πώς να δημιουργήσετε ένα κενό έγγραφο Word, να ομαδοποιήσετε σχήματα
  και να τα κρύψετε χρησιμοποιώντας Java. Αυτός ο οδηγός καλύπτει την ομαδοποίηση
  και την απόκρυψη σχημάτων στο Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to hide shapes
- how to group shapes
language: el
lastmod: 2026-12-31
og_description: Δημιουργήστε ένα κενό έγγραφο Word, ομαδοποιήστε σχήματα και κρύψτε
  τα με Java. Ακολουθήστε αυτό το πλήρες σεμινάριο για να κατακτήσετε τη διαχείριση
  σχημάτων στο Aspose.Words.
og_image_alt: Screenshot of a Java editor showing code that creates a blank Word document
  and groups hidden shapes
og_title: Δημιουργήστε ένα κενό έγγραφο Word και διαχειριστείτε σχήματα σε Java –
  οδηγός βήμα‑προς‑βήμα
schemas:
- author: Aspose
  dateModified: '2026-12-31'
  description: Learn how to create a blank Word document, group shapes, and hide them
    using Java. This guide covers shape grouping and hiding in Aspose.Words.
  headline: How to create a blank Word document and manipulate shapes with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Πώς να δημιουργήσετε ένα κενό έγγραφο Word και να χειριστείτε σχήματα με Java
url: /el/java/images-shapes/how-to-create-a-blank-word-document-and-manipulate-shapes-wi/
---

# Πώς να δημιουργήσετε ένα κενό έγγραφο Word και να χειριστείτε σχήματα με Java

Αν χρειάζεστε **να δημιουργήσετε ένα κενό έγγραφο Word** που αργότερα θα περιέχει προσαρμοσμένα γραφικά, αυτό το οδηγό σας δείχνει ακριβώς πώς. Θα δείτε πώς να ομαδοποιήσετε πολλά αντικείμενα σχεδίασης, να κρύψετε ολόκληρη την ομάδα και, τέλος, να αποθηκεύσετε το αποτέλεσμα ως αρχείο `.docx` — όλα με Java και Aspose.Words.

Εκτός από τον κύριο στόχο, θα καλύψουμε **πώς να ομαδοποιήσετε σχήματα** και **πώς να κρύψετε σχήματα** ώστε να μην εμφανίζονται όταν ανοίγει το έγγραφο. Στο τέλος αυτού του οδηγού θα έχετε ένα επαναχρησιμοποιήσιμο τμήμα κώδικα που μπορείτε να ενσωματώσετε σε οποιοδήποτε έργο Java.

## Προαπαιτούμενα

| Απαίτηση | Λόγος |
|-------------|--------|
| Java 17 or later | Τα πιο πρόσφατα χαρακτηριστικά της γλώσσας και καλύτερη απόδοση |
| Aspose.Words for Java 24.10 (or newer) | Παρέχει τα API `Document`, `DocumentBuilder`, `GroupShape` και `Shape` που χρησιμοποιούνται στο παράδειγμα |
| Maven or Gradle build tool | Απλοποιεί την προσθήκη της εξάρτησης Aspose.Words |
| An IDE such as IntelliJ IDEA or Eclipse | Ένα IDE όπως IntelliJ IDEA ή Eclipse για εύκολη μεταγλώττιση και αποσφαλμάτωση |

Προσθέστε την εξάρτηση Aspose.Words στο `pom.xml` εάν χρησιμοποιείτε Maven:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
</dependency>
```

Ή στο `build.gradle` για Gradle:

```gradle
implementation 'com.aspose:aspose-words:24.10'
```

## Βήμα 1: Δημιουργία ενός κενού εγγράφου Word

Το πρώτο βήμα είναι η δημιουργία ενός κενό αντικειμένου `Document`. Αυτό το αντικείμενο αντιπροσωπεύει ολόκληρο το αρχείο Word και ξεκινά χωρίς περιεχόμενο.

```java
// Step 1: Create a new blank document and a builder to edit it
Document doc = new Document();                 // Empty .docx container
DocumentBuilder builder = new DocumentBuilder(doc); // Helper for inserting elements
```

*Γιατί είναι σημαντικό*: Ένα κενό έγγραφο σας παρέχει έναν καθαρό καμβά. Το `DocumentBuilder` απλοποιεί την εισαγωγή σχημάτων, παραγράφων και άλλων κόμβων χωρίς να χρειάζεται να περιηγηθείτε χειροκίνητα στο δέντρο του εγγράφου.

## Βήμα 2: Εισαγωγή ενός group shape για να κρατήσει άλλα αντικείμενα σχεδίασης

Ένα **group shape** λειτουργεί ως κοντέινερ· οποιοδήποτε σχήμα προσθέτετε σε αυτό κινείται και μορφοποιείται μαζί. Αυτό αποτελεί τον πυρήνα του **πώς να ομαδοποιήσετε σχήματα** στο Aspose.Words.

```java
// Step 2: Insert a group shape that will contain other drawing objects
// Width = 400 points, Height = 300 points (1 point = 1/72 inch)
GroupShape group = builder.insertGroupShape(400, 300);
```

*Γιατί είναι σημαντικό*: Η ομαδοποίηση σχημάτων είναι χρήσιμη όταν χρειάζεται να αντιμετωπίσετε πολλά γραφικά ως μία ενιαία μονάδα—π.χ., να μετακινήσετε ένα λογότυπο και τη λεζάντα του μαζί.

## Βήμα 3: Προσθήκη ενός ορθογωνίου σχήματος μέσα στην ομάδα

Τώρα δημιουργούμε ένα ορθογώνιο, ορίζουμε τις διαστάσεις του και το συνδέουμε με την προηγουμένως δημιουργημένη ομάδα.

```java
// Step 3: Create a rectangle shape, set its size, and add it to the group
Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
rectangle.setWidth(200);   // 200 points ≈ 2.78 inches
rectangle.setHeight(100);  // 100 points ≈ 1.39 inches
group.appendChild(rectangle); // Place rectangle inside the group
```

*Γιατί είναι σημαντικό*: Προσθέτοντας το ορθογώνιο στο `GroupShape`, κληρονομεί την ορατότητα και τη θέση της ομάδας. Μπορείτε να προσθέσετε όσα σχήματα χρειάζεστε—γραμμές, εικόνες, πλαίσια κειμένου—χρησιμοποιώντας την ίδια μέθοδο `appendChild`.

## Βήμα 4: Απόκρυψη ολόκληρης της ομάδας ώστε να μην είναι ορατή όταν ανοίγει το έγγραφο

Μερικές φορές χρειάζεται να αποθηκεύσετε μεταδεδομένα ή γραφικά placeholder που πρέπει να παραμείνουν αόρατα μέχρι ένα μεταγενέστερο βήμα. Αυτό αποτελεί την ουσία του **πώς να κρύψετε σχήματα**.

```java
// Step 4: Hide the entire group so it is not visible when the document opens
group.setHidden(true);
```

*Γιατί είναι σημαντικό*: Ορίζοντας το `Hidden` σε `true` σηματοδοτεί την ομάδα ως αόρατη στη διεπαφή του Word. Τα δεδομένα του σχήματος παραμένουν στο αρχείο, επιτρέποντάς σας να το εμφανίσετε ξανά προγραμματιστικά αργότερα αν χρειαστεί.

## Βήμα 5: Αποθήκευση του εγγράφου στο δίσκο

Τέλος, αποθηκεύστε το έγγραφο σε μια τοποθεσία της επιλογής σας. Το αρχείο θα περιέχει το κρυφό group shape.

```java
// Step 5: Save the document with the group shape
String outputPath = "output/GroupShapeExample.docx";
doc.save(outputPath);
System.out.println("Document saved to " + outputPath);
```

*Γιατί είναι σημαντικό*: Η αποθήκευση ολοκληρώνει όλες τις αλλαγές. Ο φάκελος `output` πρέπει να υπάρχει ή μπορείτε να τον δημιουργήσετε προγραμματιστικά με `new File("output").mkdirs();`.

## Πλήρες, εκτελέσιμο παράδειγμα

Συνδυάζοντας όλα, εδώ είναι ένα αυτόνομο πρόγραμμα Java που μπορείτε να μεταγλωττίσετε και να εκτελέσετε άμεσα.

```java
import com.aspose.words.*;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class GroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Ensure output directory exists
        Path outDir = Path.of("output");
        if (!Files.exists(outDir)) {
            Files.createDirectory(outDir);
        }

        // 1️⃣ Create a blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Insert a group shape (400x300 points)
        GroupShape group = builder.insertGroupShape(400, 300);

        // 3️⃣ Create a rectangle (200x100 points) and add it to the group
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(200);
        rectangle.setHeight(100);
        group.appendChild(rectangle);

        // 4️⃣ Hide the whole group
        group.setHidden(true);

        // 5️⃣ Save the file
        String outputFile = outDir.resolve("GroupShapeExample.docx").toString();
        doc.save(outputFile);
        System.out.println("Document successfully created at: " + outputFile);
    }
}
```

**Αναμενόμενο αποτέλεσμα**

Όταν ανοίξετε το `GroupShapeExample.docx` στο Microsoft Word, το έγγραφο φαίνεται εντελώς κενό επειδή το group shape είναι κρυφό. Εάν εξετάσετε το αρχείο με το “Selection Pane” του Word (`Home → Editing → Select → Selection Pane…`), θα δείτε μια κρυφή ομάδα με όνομα “GroupShape”. Αποεπιλέγοντας το εικονίδιο του ματιού θα εμφανιστεί το ορθογώνιο.

## Συχνές ερωτήσεις και αντιμετώπιση ειδικών περιπτώσεων

| Ερώτηση | Απάντηση |
|----------|--------|
| *Μπορώ να εμφανίσω ξανά την ομάδα αργότερα;* | Ναι. Ανακτήστε την ομάδα μέσω `doc.getChildNodes(NodeType.GROUP_SHAPE, true)` και καλέστε `setHidden(false)`. |
| *Τι γίνεται αν χρειάζομαι πολλά σχήματα στην ίδια ομάδα;* | Καλέστε `group.appendChild(otherShape)` για κάθε επιπλέον σχήμα. Όλα τα παιδιά μοιράζονται την ορατότητα και τη μετασχηματισμό της ομάδας. |
| *Επηρεάζει η σημαία hidden την εκτύπωση;* | Τα κρυφά σχήματα **δεν** εκτυπώνονται από προεπιλογή, σύμφωνα με τη συμπεριφορά του Word. |
| *Υπάρχει αντίκτυπος στην απόδοση όταν υπάρχουν πολλές κρυφές ομάδες;* | Ελάχιστος. Τα κρυφά κόμβοι παραμένουν μέρος του δέντρου του εγγράφου, αλλά δεν αυξάνουν αισθητά το χρόνο απόδοσης. |
| *Μπορώ να ορίσω άλλες ιδιότητες (π.χ., περιστροφή) στην ομάδα;* | Απόλυτα. Χρησιμοποιήστε `group.setRotation(double angle)` ή `group.setLeft(double x)`, `group.setTop(double y)` για να μετατοπίσετε ή να περιστρέψετε ολόκληρη την ομάδα. |

## Επαγγελματικές συμβουλές

- **Χρησιμοποιήστε περιγραφικά ονόματα**: Αναθέστε ένα σημασιολογικό όνομα στην ομάδα (`group.setName("LogoGroup")`) ώστε η μετέπειτα ανάκτηση να είναι πιο εύκολη.
- **Ομαδική απόκρυψη/εμφάνιση**: Εάν χρειάζεται να εναλλάξετε την ορατότητα για πολλές ομάδες, κάντε βρόχο πάνω τους και ορίστε το `Hidden` σε μία διεργασία για να μειώσετε τις κλήσεις API.
- **Συνδυάστε με σελιδοδείκτες**: Συνδυάστε κρυφές ομάδες με σελιδοδείκτες για να δημιουργήσετε διαδραστικά πρότυπα που μπορούν να αποκαλυφθούν προγραμματιστικά βάσει της εισόδου του χρήστη.

## Επόμενα βήματα

Τώρα που έχετε κατακτήσει **τη δημιουργία κενού εγγράφου Word**, **το πώς να ομαδοποιείτε σχήματα**, και **το πώς να κρύβετε σχήματα**, μπορείτε να εξερευνήσετε:

- Προσθήκη εικόνων σε ένα group shape (`ShapeType.IMAGE`).
- Εφαρμογή περιγραμμάτων και χρωμάτων γεμίσματος σε σχήματα για πιο πλούσια οπτική παρουσίαση.
- Χρήση του **Selection Pane** προγραμματιστικά για την καταγραφή όλων των κρυφών αντικειμένων.
- Μετατροπή του παραγόμενου `.docx` σε PDF διατηρώντας τα κρυφά στοιχεία (χρησιμοποιήστε `doc.save("output.pdf")`).

Αυτές οι επεκτάσεις σας επιτρέπουν να δημιουργήσετε εξελιγμένα πρότυπα εγγράφων, αυτοματοποιημένους δημιουργούς αναφορών και δυναμικά UI στοιχεία βασισμένα στο Word.

---

*Έχετε μάθει πώς να δημιουργήσετε ένα κενό έγγραφο Word, να ομαδοποιήσετε αντικείμενα σχεδίασης, να τα κρύψετε και να αποθηκεύσετε το αρχείο χρησιμοποιώντας Java. Μη διστάσετε να προσαρμόσετε τον κώδικα για τα δικά σας σενάρια αυτοματοποίησης και να μοιραστείτε τα αποτελέσματά σας στα σχόλια!*

## Τι θα πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που επεκτείνουν τις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κατακτήσετε πρόσθετες δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Πώς να δημιουργήσετε ένα κενό έγγραφο Word και να ομαδοποιήσετε σχήματα σε Java](/words/english/java/images-shapes/how-to-create-a-blank-word-document-and-group-shapes-in-java/)
- [Πώς να δημιουργήσετε και να εισάγετε σχήματα έλλειψης και ορθογωνίου μέσα σε ένα group shape σε έγγραφο Word χρησιμοποιώντας Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Δημιουργία εγγράφου Word προγραμματιστικά, προσθήκη και απόκρυψη σχήματος σε Java χρησιμοποιώντας Aspose.Words](/words/english/java/images-shapes/create-word-document-programmatically-and-add-a-shape-in-jav/)