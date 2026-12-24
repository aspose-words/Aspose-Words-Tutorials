---
category: general
date: 2026-12-20
description: Create rectangle shape in a Word document using Java, then group shapes
  in Word, add line shape, set fill color, and set line color.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create rectangle shape
- group shapes in word
- add line shape
- set fill color
- set line color
language: el
lastmod: 2026-12-20
og_description: Δημιουργήστε σχήμα ορθογωνίου σε έγγραφο Word χρησιμοποιώντας Java,
  στη συνέχεια ομαδοποιήστε τα σχήματα στο Word, προσθέστε σχήμα γραμμής, ορίστε χρώμα
  γεμίσματος και χρώμα γραμμής.
og_image_alt: Screenshot of a Word document containing a grouped rectangle and line
  shape created with Java
og_title: Δημιουργήστε σχήμα ορθογωνίου και ομαδοποιήστε σχήματα στο Word με Java
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create rectangle shape in a Word document using Java, then group shapes
    in Word, add line shape, set fill color, and set line color.
  headline: Create rectangle shape and group shapes in Word with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Δημιουργία σχήματος ορθογωνίου και ομαδοποίηση σχημάτων στο Word με Java
url: /el/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Δημιουργία σχήματος ορθογωνίου και ομαδοποίηση σχημάτων στο Word με Java

Αν χρειάζεστε **να δημιουργήσετε σχήμα ορθογωνίου** σε ένα έγγραφο Word χρησιμοποιώντας Java, αυτός ο οδηγός σας δείχνει ακριβώς πώς. Θα μάθετε επίσης **να ομαδοποιείτε σχήματα στο Word**, **να προσθέτετε σχήμα γραμμής**, **να ορίζετε χρώμα γεμίσματος**, και **να ορίζετε χρώμα γραμμής**—όλα σε ένα ενιαίο, εκτελέσιμο παράδειγμα.

Η εργασία με το Word προγραμματιστικά συχνά μοιάζει με χειρισμό πολλών μικρών αντικειμένων. Αυτό το tutorial αφαιρεί τις εικασίες, οδηγώντας σας βήμα‑βήμα, από την αρχικοποίηση του εγγράφου μέχρι την αποθήκευση του τελικού αρχείου. Στο τέλος θα έχετε ένα αρχείο `.docx` που περιέχει ένα ορθογώνιο και μια γραμμή, και τα δύο ενσωματωμένα μέσα σε ένα `GroupShape`.

## Προαπαιτούμενα

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

* Java 17 (ή οποιοδήποτε πρόσφατο JDK) εγκατεστημένο.
* Τη βιβλιοθήκη Aspose.Words for Java προστεθειμένη στο έργο σας (συντεταγμένες Maven Central: `com.aspose:aspose-words:23.12`).
* Βασική εξοικείωση με τη σύνταξη της Java και τον αντικειμενοστραφή προγραμματισμό.

Δεν απαιτούνται επιπλέον εργαλεία· ο κώδικας εκτελείται σε οποιαδήποτε πλατφόρμα υποστηρίζει Java.

## Βήμα 1: Δημιουργία σχήματος ορθογωνίου με DocumentBuilder

Η πρώτη εργασία είναι η δημιουργία ενός κενού εγγράφου και η εισαγωγή ενός ορθογωνίου. Το ορθογώνιο θα γίνει αργότερα μέρος ενός ομαδοποιημένου σχήματος.

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Initialize a new empty document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Insert a rectangle shape (300 × 200 points) as a container
        // This container will later hold the rectangle and the line.
        GroupShape group = builder.insertGroupShape(300, 200);
```

*Γιατί είναι σημαντικό αυτό το βήμα:* Το `DocumentBuilder` παρέχει ένα υψηλού επιπέδου API για την εισαγωγή αντικειμένων απευθείας στη ροή του εγγράφου. Δημιουργώντας πρώτα ένα `GroupShape`, εξασφαλίζετε ότι τόσο το ορθογώνιο όσο και η γραμμή μοιράζονται τον ίδιο χώρο συντεταγμένων, καθιστώντας την επόμενη τοποθέτηση προβλέψιμη.

## Βήμα 2: Ομαδοποίηση σχημάτων στο Word χρησιμοποιώντας GroupShape

Ένα `GroupShape` λειτουργεί ως καμβάς που μπορεί να κρατήσει πολλαπλά παιδικά σχήματα. Η προσθήκη του ορθογωνίου στην ομάδα το διατηρεί οργανωμένο και επιτρέπει συλλογικούς μετασχηματισμούς (π.χ. μετακίνηση και των δύο σχημάτων μαζί).

```java
        // Create a rectangle shape
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);          // Width in points
        rectangle.setHeight(80);          // Height in points
        rectangle.setLeft(10);            // X‑offset inside the group
        rectangle.setTop(10);             // Y‑offset inside the group

        // Add the rectangle to the group
        group.appendChild(rectangle);
```

*Συμβουλή:* Προσαρμόστε τις μεθόδους `setLeft` και `setTop` για να τοποθετήσετε το ορθογώνιο ακριβώς εκεί που χρειάζεστε μέσα στην ομάδα.

## Βήμα 3: Προσθήκη σχήματος γραμμής στην ομάδα

Τώρα εισάγουμε μια γραμμή που θα μοιράζεται το ίδιο σύστημα συντεταγμένων με το ορθογώνιο. Αυτό δείχνει πώς να **προσθέσετε σχήμα γραμμής** σε μια ομαδοποιημένη συλλογή.

```java
        // Create a line shape
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);               // Length of the line
        line.setHeight(0);                // Height is zero for a straight line
        line.setLeft(120);                // Position it to the right of the rectangle
        line.setTop(40);                  // Align vertically with the rectangle

        // Add the line to the same group
        group.appendChild(line);
```

*Γιατί λειτουργεί:* Η οπτική εμφάνιση μιας γραμμής ορίζεται από το πλάτος της και τις ιδιότητες `LineFormat`, όχι από το ύψος. Ορίζοντας το ύψος σε `0`, η γραμμή παραμένει τέλεια οριζόντια.

## Βήμα 4: Ορισμός χρώματος γεμίσματος για το ορθογώνιο

Ένα ορθογώνιο χωρίς γέμισμα είναι αόρατο σε λευκή σελίδα. Χρησιμοποιήστε **set fill color** για να το κάνετε εμφανές.

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*Πρακτική σημείωση:* Η κλάση `java.awt.Color` παρέχει μια ευρεία γκάμα προορισμένων χρωμάτων. Μπορείτε επίσης να δημιουργήσετε προσαρμοσμένα χρώματα με `new Color(r, g, b)`.

## Βήμα 5: Ορισμός χρώματος γραμμής για τη γραμμή

Ανάλογα, μια γραμμή χρειάζεται χρώμα περιγράμματος για να είναι ορατή. Αυτό το βήμα δείχνει **set line color**.

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*Συμβουλή:* Το `LineFormat` ελέγχει όχι μόνο το χρώμα, αλλά και το στυλ παύλας, το βάρος και τα άκρα. Μη διστάσετε να εξερευνήσετε `setWeight`, `setDashStyle`, κ.λπ., για πιο πλούσιες εμφανίσεις.

## Βήμα 6: Αποθήκευση του εγγράφου με τα ομαδοποιημένα σχήματα

Τέλος, γράψτε το έγγραφο στο δίσκο. Το παραγόμενο αρχείο περιέχει το ορθογώνιο και τη γραμμή, και τα δύο μέσα σε μία ενιαία ομάδα.

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**Αναμενόμενο αποτέλεσμα:** Το άνοιγμα του `GroupShapeDemo.docx` στο Microsoft Word εμφανίζει ένα ανοιχτό‑γκρι ορθογώνιο και μια μπλε οριζόντια γραμμή, και τα δύο επιλέξιμα ως ένα ενιαίο ομαδοποιημένο αντικείμενο. Μπορείτε να τα μετακινήσετε, να αλλάξετε το μέγεθός τους ή να τα περιστρέψετε μαζί, κάτι ιδανικό για τη δημιουργία σύνθετων διαγραμμάτων προγραμματιστικά.

## Πλήρες, εκτελέσιμο παράδειγμα

Παρακάτω βρίσκεται το πλήρες πρόγραμμα χωρίς παραλείψεις. Αντιγράψτε το σε ένα αρχείο `InsertGroupShapeDemo.java`, προσθέστε την εξάρτηση Aspose.Words, και τρέξτε το.

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Step 2: Insert a GroupShape that will act as a container
        GroupShape group = builder.insertGroupShape(300, 200);

        // Step 3: Create a rectangle, configure its size, position and fill
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);
        rectangle.setHeight(80);
        rectangle.setLeft(10);
        rectangle.setTop(10);
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
        group.appendChild(rectangle);

        // Step 4: Create a line, set its dimensions, position and color
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);
        line.setHeight(0);
        line.setLeft(120);
        line.setTop(40);
        line.getLineFormat().setColor(java.awt.Color.BLUE);
        group.appendChild(line);

        // Step 5: Save the document
        doc.save("GroupShapeDemo.docx");
    }
}
```

Τρέξτε το πρόγραμμα με:

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

Το παραγόμενο `GroupShapeDemo.docx` θα βρίσκεται στον τρέχοντα φάκελο.

## Συχνές ερωτήσεις και ειδικές περιπτώσεις

| Ερώτηση | Απάντηση |
|----------|--------|
| **Μπορώ να προσθέσω περισσότερα από δύο σχήματα;** | Ναι. Καλέστε `group.appendChild(yourShape)` για κάθε επιπλέον σχήμα. |
| **Τι γίνεται αν χρειαστώ μια περιστραμμένη ομάδα;** | Αφού δημιουργήσετε την ομάδα, χρησιμοποιήστε `group.setRotationAngle(angleInDegrees)` για να περιστρέψετε ολόκληρη τη συλλογή. |
| **Υπάρχει όριο στο μέγεθος της ομάδας;** | Το μέγεθος της ομάδας ορίζεται από τις διαστάσεις που περνάτε στο `insertGroupShape(width, height)`. Αυξήστε αυτές τις τιμές αν τα σχήματά σας ξεπερνούν τα τρέχοντα όρια. |
| **Πώς αλλάζω το περίγραμμα του ορθογωνίου;** | Χρησιμοποιήστε `rectangle.getLineFormat().setColor(Color.BLACK)` και `rectangle.getLineFormat().setWeight(1.0)` για να ορίσετε χρώμα και πάχος περιγράμματος. |
| **Ποια έκδοση του Aspose.Words απαιτείται;** | Ο κώδικας λειτουργεί με Aspose.Words for Java 23.12 και νεότερες εκδόσεις· παλαιότερες εκδόσεις μπορεί να έχουν διαφορετικές υπογραφές μεθόδων. |

## Συμπέρασμα

Μάθατε πώς να **δημιουργήσετε σχήμα ορθογωνίου** σε ένα έγγραφο Word με Java, **να ομαδοποιείτε σχήματα στο Word**, **να προσθέτετε σχήμα γραμμής**, **να ορίζετε χρώμα γεμίσματος**, και **να ορίζετε χρώμα γραμμής**. Αυτό το ολοκληρωμένο παράδειγμα σας παρέχει μια σταθερή βάση για την κατασκευή πιο πλούσιων εγγράφων Word προγραμματιστικά.

Στη συνέχεια, εξετάστε:

* **Εφαρμογή κειμένου σε σχήματα** (`Shape.setText`).
* **Χρήση `ShapeType.OVAL` ή `ShapeType.PICTURE`** για μεγαλύτερη ποικιλία οπτικών στοιχείων.
* **Εξαγωγή του εγγράφου σε PDF** (`doc.save("output.pdf", SaveFormat.PDF)`).

Νιώστε ελεύθεροι να πειραματιστείτε με διαφορετικά χρώματα, μεγέθη και μετασχηματισμούς ομάδας ώστε να ταιριάζουν στις ανάγκες αναφοράς ή δημιουργίας διαγραμμάτων σας. Καλή προγραμματιστική!

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά συναφή θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικό κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κυριαρχήσετε επιπλέον δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις στην υλοποίηση των δικών σας έργων.

- [Add rectangle shape and group shapes in Java](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [How to create and insert ellipse and rectangle shapes inside a group shape in a Word document using Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Create word document java – hide shape and set fill color](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}