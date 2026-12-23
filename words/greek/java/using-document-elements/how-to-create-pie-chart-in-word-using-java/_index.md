---
category: general
date: 2026-12-20
description: How to create pie chart in Word using Java. Follow this step‑by‑step
  guide to insert and format a pie chart with Aspose.Words, including slice explosion.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to create pie chart in word
- Aspose.Words pie chart
- Java insertChart example
- Word document chart API
- chart explosion distance
- format pie chart in Word
language: el
lastmod: 2026-12-20
og_description: Πώς να δημιουργήσετε διάγραμμα πίτας στο Word χρησιμοποιώντας Java.
  Αυτό το σεμινάριο σας καθοδηγεί στη εισαγωγή και μορφοποίηση ενός διαγράμματος πίτας
  με το Aspose.Words, συμπεριλαμβανομένης της αποκόλλησης ενός τμήματος.
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: Create a pie chart in Word with Java – step‑by‑step guide
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  headline: How to create pie chart in Word using Java
  type: TechArticle
- description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  name: How to create pie chart in Word using Java
  steps:
  - name: Open the generated file in Word.
    text: Open the generated file in Word.
  - name: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
    text: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
  - name: Check that the first slice is visibly separated from the rest (explosion
      effect).
    text: Check that the first slice is visibly separated from the rest (explosion
      effect).
  - name: If you added a title or data labels, verify they display correctly.
    text: If you added a title or data labels, verify they display correctly.
  type: HowTo
tags:
- Aspose.Words
- Java
- Word automation
title: Πώς να δημιουργήσετε διάγραμμα πίτας στο Word χρησιμοποιώντας τη Java
url: /el/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να δημιουργήσετε διάγραμμα πίτας στο Word χρησιμοποιώντας Java

Η δημιουργία διαγράμματος πίτας στο Word χρησιμοποιώντας Java είναι μια κοινή απαίτηση όταν δημιουργείτε αναφορές ή πίνακες ελέγχου προγραμματιστικά. Σε αυτό το tutorial θα μάθετε πώς να εισάγετε ένα διάγραμμα πίτας σε ένα έγγραφο Word με **Aspose.Words for Java**, να το μορφοποιήσετε και να τονίσετε ένα τμήμα ορίζοντας την απόσταση έκρηξης του.

Θα καταλήξετε με ένα αρχείο `.docx` που περιέχει ένα πλήρως μορφοποιημένο διάγραμμα πίτας, έτοιμο να ανοιχθεί στο Microsoft Word ή σε οποιονδήποτε συμβατό προβολέα. Δεν απαιτείται χειροκίνητη επεξεργασία μετά την εκτέλεση του κώδικα. Ο οδηγός υποθέτει ότι έχετε βασικές γνώσεις Java και μια πρόσφατη έκδοση του Aspose.Words (24.10 ή νεότερη) εγκατεστημένη.

## Τι θα χρειαστείτε

* Java 17 (ή οποιοδήποτε υποστηριζόμενο JDK)
* Aspose.Words for Java 24.10+ – η μέθοδος `setExplosion` προστέθηκε σε αυτή την έκδοση
* Ένα IDE ή εργαλείο κατασκευής (Maven/Gradle) για τη διαχείριση του Aspose.Words JAR
* Δικαίωμα εγγραφής στον φάκελο εξόδου όπου θα αποθηκευτεί το αρχείο Word

## Βήμα 1: Ρύθμιση του Aspose.Words για Java

Προσθέστε την εξάρτηση Aspose.Words στο έργο σας. Εάν χρησιμοποιείτε Maven, συμπεριλάβετε το παρακάτω απόσπασμα στο `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

Για Gradle, προσθέστε:

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

Αφού η βιβλιοθήκη βρίσκεται στο classpath, μπορείτε να εισάγετε τις απαιτούμενες κλάσεις:

```java
import com.aspose.words.*;
```

> **Συμβουλή:** Διατηρήστε το Aspose.Words JAR στο classpath κατά την εκτέλεση· διαφορετικά οι κλάσεις `DocumentBuilder` και `Chart` δεν θα βρεθούν.

## Βήμα 2: Δημιουργία κενού εγγράφου Word

Ένα αντικείμενο `Document` αντιπροσωπεύει ολόκληρο το πακέτο `.docx`. Ξεκινώντας με ένα κενό έγγραφο έχετε πλήρη έλεγχο του περιεχομένου που προσθέτετε.

```java
// Create a new blank document
Document document = new Document();
```

Ο κατασκευαστής `Document` δημιουργεί μια αναπαράσταση σε μνήμη ενός αρχείου Word. Δεν εκτελείται καμία λειτουργία I/O αρχείου σε αυτό το σημείο, έτσι η λειτουργία είναι γρήγορη και ασφαλής.

## Βήμα 3: Απόκτηση DocumentBuilder για προσθήκη περιεχομένου

`DocumentBuilder` είναι το κύριο API για εισαγωγή κειμένου, πινάκων και διαγραμμάτων. Λειτουργεί όπως ένας κέρσορας που διασχίζει το έγγραφο.

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

Ο builder τοποθετείται αυτόματα στην αρχή της πρώτης ενότητας, έτοιμος για την επόμενη εντολή εισαγωγής.

## Βήμα 4: Εισαγωγή διαγράμματος πίτας με συγκεκριμένο μέγεθος

Το Aspose.Words παρέχει τη μέθοδο `insertChart`, η οποία δημιουργεί ένα διάγραμμα του ζητούμενου `ChartType`. Η μέθοδος επιστρέφει ένα αντικείμενο `Chart` που μπορείτε να προσαρμόσετε περαιτέρω.

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*Γιατί αυτό το μέγεθος;* Πλάτος 400 pt (~5,5 ίντσες) και ύψος 300 pt (~4,2 ίντσες) δημιουργούν ένα διάγραμμα που χωράει άνετα σε μια τυπική σελίδα A4 ή Letter χωρίς ανάγκη επιπλέον κλιμάκωσης.

## Βήμα 5: Τονίστε ένα τμήμα ορίζοντας την απόσταση έκρηξής του

Η ιδιότητα `Explosion` απομακρύνει ένα τμήμα από το κέντρο της πίτας, προσελκύοντας το βλέμμα του αναγνώστη σε αυτό το τμήμα. Αυτή η δυνατότητα εισήχθη στο Aspose.Words 24.10, οπότε βεβαιωθείτε ότι χρησιμοποιείτε αυτήν την έκδοση ή νεότερη.

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*Πώς λειτουργεί:* Η `getSeries()` επιστρέφει μια συλλογή σειρών δεδομένων· ένα διάγραμμα πίτας συνήθως έχει μία σειρά. Η `setExplosion(15)` μετακινεί το τμήμα 15 pt προς τα έξω, δημιουργώντας μια οπτική επισήμανση.

### Πρόσθετες επιλογές μορφοποίησης (προαιρετικό)

Μπορείτε να προσαρμόσετε περαιτέρω το διάγραμμα προσπελάζοντας τα αντικείμενα `ChartData` και `ChartTitle`:

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

Αυτές οι κλήσεις δεν απαιτούνται για το βασικό σενάριο «πώς να δημιουργήσετε διάγραμμα πίτας στο Word», αλλά δείχνουν την ευελιξία του **Word document chart API**.

## Βήμα 6: Αποθήκευση του εγγράφου που περιέχει το μορφοποιημένο διάγραμμα πίτας

Τέλος, γράψτε το έγγραφο στο δίσκο. Επιλέξτε μια τοποθεσία στην οποία η διαδικασία Java μπορεί να γράψει.

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

Όταν ανοίξετε το `PieChart.docx` στο Microsoft Word, θα δείτε ένα διάγραμμα πίτας με το πρώτο τμήμα εκραγμένο κατά 15 pts, έναν τίτλο και ετικέτες δεδομένων εάν τις προσθέσατε.

## Επαλήθευση του αποτελέσματος

1. Ανοίξτε το παραγόμενο αρχείο στο Word.  
2. Επιβεβαιώστε ότι το διάγραμμα εμφανίζεται με το αναμενόμενο μέγεθος (≈5,5 × 4,2 ίντσες).  
3. Ελέγξτε ότι το πρώτο τμήμα είναι ορατά διαχωρισμένο από τα υπόλοιπα (εφέ έκρηξης).  
4. Εάν προσθέσατε τίτλο ή ετικέτες δεδομένων, βεβαιωθείτε ότι εμφανίζονται σωστά.

Εάν το διάγραμμα λείπει ή το τμήμα δεν είναι εκραγμένο, ελέγξτε ξανά ότι χρησιμοποιείτε Aspose.Words 24.10+ και ότι η κλήση `setExplosion` εκτελείται μετά τη δημιουργία του διαγράμματος.

## Συνηθισμένα προβλήματα και πώς να τα αποφύγετε

| Πρόβλημα | Γιατί συμβαίνει | Διόρθωση |
|----------|----------------|----------|
| `NoSuchMethodError` for `setExplosion` | Χρήση παλαιότερης έκδοσης του Aspose.Words | Αναβάθμιση στην 24.10 ή νεότερη |
| Chart appears blank | Δεν προστέθηκε σειρά δεδομένων ή η σειρά είναι κενή | Συμπληρώστε τη σειρά με τουλάχιστον ένα σημείο δεδομένων πριν καλέσετε `setExplosion` |
| File not found on save | Ο φάκελος εξόδου δεν υπάρχει ή δεν έχει δικαίωμα εγγραφής | Δημιουργήστε το φάκελο (`new File("output").mkdirs()`) ή επιλέξτε διαδρομή με δικαίωμα εγγραφής |
| Chart size is too large for the page | Το πλάτος/ύψος υπερβαίνει τα περιθώρια της σελίδας | Μειώστε τις διαστάσεις (π.χ., 350 × 250 pt) ή προσαρμόστε τα περιθώρια της σελίδας |

## Πλήρες, εκτελέσιμο παράδειγμα



## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετικά θέματα που βασίζονται στις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κατακτήσετε πρόσθετες δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [How to explode pie slice in Java – Aspose.Words chart tutorial](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [How to create pie chart in Word and save docx as PDF](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [How to insert a pie chart into a Word document using Java](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}