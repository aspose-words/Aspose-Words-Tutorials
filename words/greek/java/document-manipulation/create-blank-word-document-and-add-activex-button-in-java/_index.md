---
category: general
date: 2026-12-20
description: Δημιουργήστε κενό έγγραφο Word σε Java με το Aspose.Words και μάθετε
  πώς να εισάγετε ένα κουμπί εντολής ActiveX, να ορίσετε τις διαστάσεις του κουμπιού
  και να αποθηκεύσετε το αρχείο.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: el
lastmod: 2026-12-20
og_description: Δημιουργήστε κενό έγγραφο Word σε Java χρησιμοποιώντας το Aspose.Words,
  στη συνέχεια εισάγετε ένα κουμπί εντολής ActiveX, ορίστε τις διαστάσεις του και
  αποθηκεύστε το αποτέλεσμα.
og_image_alt: Blank Word document with an inserted ActiveX command button created
  using Java
og_title: Create blank Word document and add ActiveX button in Java
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create blank Word document in Java with Aspose.Words and learn how
    to insert an ActiveX command button, set button dimensions, and save the file.
  headline: Create blank Word document and add ActiveX button in Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- ActiveX
- Word automation
title: Create blank Word document and add ActiveX button in Java
url: /el/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Δημιουργία κενής εγγράφου Word και προσθήκη κουμπιού ActiveX σε Java

Αν χρειάζεστε **να δημιουργήσετε ένα κενό έγγραφο Word** σε Java, αυτός ο οδηγός σας δείχνει πώς να το κάνετε χρησιμοποιώντας το Aspose.Words. Θα μάθετε επίσης **πώς να εισάγετε ένα κουμπί ActiveX**, να ρυθμίσετε το μέγεθός του και να αποθηκεύσετε το τελικό αρχείο. Τα βήματα λειτουργούν με οποιοδήποτε πρόσφατο JDK και τη δωρεάν δοκιμαστική έκδοση του Aspose.Words for Java.

Η δημιουργία ενός αρχείου Word προγραμματιστικά σας εξοικονομεί το χειροκίνητο μορφοποίηση και επιτρέπει την αυτόματη δημιουργία αναφορών. Στο τέλος αυτού του tutorial θα έχετε ένα αρχείο `.docx` που περιέχει ένα κουμπί εντολής ActiveX με την ετικέτα “Click Me”.

## Προαπαιτούμενα

- Java 17 ή νεότερο εγκατεστημένο
- Maven ή Gradle για διαχείριση εξαρτήσεων
- Άδεια Aspose.Words for Java (ή η έκδοση αξιολόγησης)  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- Βασικές γνώσεις προγραμματισμού Java

> **Συμβουλή:** Όταν εκτελείτε το παράδειγμα για πρώτη φορά, το Aspose.Words γράφει ένα προσωρινό αρχείο άδειας. Κρατήστε το αρχείο δίπλα στο μεταγλωττισμένο JAR σας για να αποφύγετε προειδοποιήσεις αξιολόγησης.

## Δημιουργία κενής εγγράφου Word με Aspose.Words

Το πρώτο βήμα είναι η δημιουργία ενός αντικειμένου `Document`. Ένα κενό `Document` αντιπροσωπεύει ένα ολοκαίνουργιο αρχείο Word που δεν περιέχει παραγράφους, πίνακες ή άλλα στοιχεία.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` παρέχει μια ευέλικτη API για προσθήκη περιεχομένου, εισαγωγή ελέγχων και πλοήγηση στο δέντρο του εγγράφου. Σε αυτό το σημείο το αρχείο βρίσκεται ακόμη στη μνήμη· δεν έχει γραφτεί τίποτα στο δίσκο.

## Πώς να εισάγετε κουμπί ActiveX στο έγγραφο Word

Το Aspose.Words εκθέτει την κλάση `Forms2OleControl` για εργασία με παλαιότερους ελέγχους ActiveX. Η παρακάτω κλήση δημιουργεί έναν έλεγχο **CommandButton** και τοποθετεί τον κέρσορα στο σημείο εισαγωγής.

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

Η μέθοδος `insertForms2OleControl` επιστρέφει ένα χειριστήριο που μπορείτε να ρυθμίσετε πριν αποθηκευτεί το έγγραφο. Αυτό είναι το κεντρικό μέρος του **πώς να εισάγετε κουμπί activex** σε ένα αρχείο Word χρησιμοποιώντας Java.

## Πώς να ορίσετε τις διαστάσεις του κουμπιού

Ένα κουμπί που είναι πολύ μικρό ή κακώς ευθυγραμμισμένο φαίνεται μη επαγγελματικό. Μπορείτε να ρυθμίσετε το πλάτος, το ύψος και τις συντεταγμένες του μέσω των ιδιοτήτων του ελέγχου.

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

Αυτές οι τέσσερις γραμμές απαντούν αξιόπιστα στο **πώς να ορίσετε τις διαστάσεις του κουμπιού**. Οι τιμές εκφράζονται σε points (1 pt = 1/72 inch), που ταιριάζει με το εσωτερικό σύστημα μέτρησης του Word.

## Ορισμός της λεζάντας του κουμπιού

Το κείμενο που εμφανίζεται στο κουμπί ελέγχεται από την ιδιότητα `Caption`. Η ρύθμιση μιας σαφούς ετικέτας βελτιώνει τη χρηστικότητα.

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

Μπορείτε να αντικαταστήσετε το `"Click Me"` με οποιοδήποτε κείμενο ταιριάζει στην εφαρμογή σας, όπως `"Submit"` ή `"Generate Report"`.

## Αποθήκευση και επαλήθευση του αρχείου Word

Τέλος, αποθηκεύστε το έγγραφο στο δίσκο. Το αρχείο θα περιέχει τη κενή σελίδα και το νεοεισαγμένο κουμπί ActiveX.

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

Αφού εκτελέσετε το πρόγραμμα, ανοίξτε το `output/CommandButton.docx` στο Microsoft Word. Θα πρέπει να δείτε μία σελίδα με ένα κουμπί τοποθετημένο στις συντεταγμένες που καθορίσατε. Κάνοντας κλικ στο κουμπί στο Word θα ενεργοποιηθεί η προεπιλεγμένη συμπεριφορά του ActiveX (που συνήθως δεν κάνει τίποτα εκτός αν συνδέσετε μια μακροεντολή).

### Αναμενόμενο αποτέλεσμα

- Ένα αρχείο με όνομα `CommandButton.docx` στο φάκελο `output`.
- Το έγγραφο περιέχει μία κενή σελίδα.
- Ένα ActiveX **CommandButton** εμφανίζεται στο (100 pt, 150 pt) με μέγεθος 120 pt × 30 pt και τη λεζάντα “Click Me”.

## Πλήρες, εκτελέσιμο παράδειγμα

Παρακάτω βρίσκεται το πλήρες αρχείο πηγαίου κώδικα που μπορείτε να αντιγράψετε στο IDE σας. Όλες οι απαιτούμενες εισαγωγές περιλαμβάνονται και ο κώδικας ακολουθεί τη βήμα‑βήμα δομή που περιγράφηκε παραπάνω.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // 1. Create a new blank document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2. Insert an ActiveX CommandButton control
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);

        // 3. Set button dimensions and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin

        // 4. Define the button caption
        commandBtn.setCaption("Click Me");

        // 5. Save the document
        doc.save("output/CommandButton.docx");
    }
}
```

## Συχνές ερωτήσεις και ειδικές περιπτώσεις

| Ερώτηση | Απάντηση |
|----------|--------|
| **Θα λειτουργήσει το κουμπί σε όλες τις εκδόσεις του Word;** | Το CommandButton είναι ένας παλαιότερος έλεγχος ActiveX που υποστηρίζεται από τις εκδόσεις του Word για υπολογιστές με Windows. Δεν εμφανίζεται στο Word για macOS ή στο Word Online. |
| **Μπορώ να προσθέσω μακροεντολή χειριστή κλικ προγραμματιστικά;** | Το Aspose.Words δεν ενσωματώνει κώδικα VBA. Πρέπει να προσθέσετε μια μακροεντολή χειροκίνητα ή μέσω του μοντέλου αντικειμένων του Word μετά τη δημιουργία του εγγράφου. |
| **Τι αν χρειάζομαι διαφορετικό τύπο ελέγχου;** | Αντικαταστήστε το `Forms2OleControlType.COMMAND_BUTTON` με οποιαδήποτε άλλη τιμή enum, όπως `CHECK_BOX` ή `OPTION_BUTTON`. |
| **Πώς να αλλάξω τη γραμματοσειρά ή το χρώμα του κουμπιού;** | Χρησιμοποιήστε τις μεθόδους `setFontName`, `setFontSize` και `setForeColor` στο αντικείμενο `Forms2OleControl`. |
| **Υπάρχει τρόπος να εισάγω το κουμπί σε υπάρχον έγγραφο;** | Φορτώστε το υπάρχον αρχείο με `new Document("Existing.docx")` και, στη συνέχεια, ακολουθήστε τα ίδια βήματα εισαγωγής. |

## Επόμενα βήματα

- Εξερευνήστε τεχνικές **create word document java** για προσθήκη πινάκων, εικόνων και μορφοποιημένου κειμένου.
- Συνδυάστε το κουμπί με μια μακροεντολή VBA για να εκτελεί προσαρμοσμένες ενέργειες όταν ο χρήστης κάνει κλικ.
- Χρησιμοποιήστε τη λειτουργία mail‑merge του Aspose.Words για να δημιουργήσετε προσωποποιημένες επιστολές που περιλαμβάνουν ελέγχους ActiveX.
- Για λύσεις πολλαπλών πλατφορμών, σκεφτείτε τη χρήση Content Controls (`StructuredDocumentTag`) αντί για ActiveX, τα οποία υποστηρίζονται στο Word για το web.

---

Ακολουθώντας αυτόν τον οδηγό, τώρα ξέρετε πώς να **δημιουργήσετε ένα κενό έγγραφο Word**, **εισάγετε ένα κουμπί εντολής ActiveX**, και **ορίσετε τις διαστάσεις του κουμπιού** χρησιμοποιώντας Java. Η προσέγγιση λειτουργεί με οποιοδήποτε πρόσφατο JDK και σας παρέχει πλήρη προγραμματιστικό έλεγχο πάνω σε αρχεία Word, επιτρέποντας την αυτόματη δημιουργία εγγράφων για αναφορές, φόρμες και διαδραστικά πρότυπα.

## Τι Θα Πρέπει Να Μάθετε Στη Σειρά;

Τα παρακάτω tutorials καλύπτουν στενά συναφή θέματα που βασίζονται στις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κατακτήσετε πρόσθετες δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Δημιουργία κενής εγγράφου Word και προσθήκη κουμπιού ActiveX (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [Πώς να εισάγετε κουμπί εντολής σε έγγραφο Word χρησιμοποιώντας Java](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [Πώς να δημιουργήσετε κενό έγγραφο Word με Aspose.Words for Java](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}