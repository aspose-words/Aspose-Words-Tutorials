---
category: general
date: 2026-12-01
description: Δημιουργήστε ένα κενό έγγραφο Word με Python, στη συνέχεια μάθετε πώς
  να προσθέσετε σκιά σε ένα σχήμα, να εφαρμόσετε το εφέ σκιάς και να αλλάξετε τη διαφάνεια
  της σκιάς για πιο επαγγελματικά έγγραφα.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to add shadow
- add shadow to shape
- apply shadow effect
- change shadow opacity
language: el
lastmod: 2026-12-01
og_description: Δημιουργήστε κενό έγγραφο Word σε Python, προσθέστε σκιά σε ένα σχήμα,
  εφαρμόστε το εφέ σκιάς και αλλάξτε τη διαφάνεια της σκιάς για πολυτελή έγγραφα.
og_image_alt: Illustration of create blank word document with a shape featuring a
  shadow effect
og_title: Δημιουργήστε κενό έγγραφο Word και προσθέστε σκιά στο σχήμα με Python
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Create blank word document in Python, then learn how to add shadow
    to a shape, apply shadow effect, and change shadow opacity for polished documents.
  headline: Create blank word document and add shadow to shape in Python
  type: TechArticle
tags:
- Aspose.Words
- Python
- Word automation
- Shadow effect
title: Δημιουργήστε κενό έγγραφο Word και προσθέστε σκιά σε σχήμα με Python
url: /el/python/images-shapes/create-blank-word-document-and-add-shadow-to-shape-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Δημιουργία κενής εγγράφου Word και προσθήκη σκιάς σε σχήμα με Python

Αν χρειάζεστε **να δημιουργήσετε κενό έγγραφο Word** με το Aspose.Words for Python, αυτός ο οδηγός σας δείχνει τα ακριβή βήματα. Θα ανακαλύψετε επίσης **πώς να προσθέσετε σκιά** σε ένα σχήμα, **να εφαρμόσετε το εφέ σκιάς**, και **να αλλάξετε τη διαφάνεια της σκιάς** για επαγγελματική εμφάνιση.

Ένα κενό έγγραφο είναι το καμβάς για κάθε εργασία αυτοματοποίησης Word. Στο τέλος αυτού του tutorial θα μπορείτε να δημιουργήσετε ένα κενό `.docx`, να εισάγετε ένα σχήμα και να προσαρμόσετε την εμφάνιση της σκιάς του — όλα με λίγες γραμμές κώδικα Python.

## Τι θα χρειαστείτε

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

* Python 3.8 ή νεότερη έκδοση.
* Το πακέτο `aspose-words` (`pip install aspose-words`).
* Βασική εξοικείωση με τον προγραμματισμό σε Python.
* Ένα IDE ή κειμενογράφο της επιλογής σας.

Αυτές οι προαπαιτήσεις εγγυώνται ότι ο κώδικας θα εκτελεστεί χωρίς πρόσθετη διαμόρφωση.

## Δημιουργία κενής εγγράφου Word – αρχική ρύθμιση

Το πρώτο βήμα είναι η δημιουργία ενός κενών αντικειμένου `Document`. Αυτό το αντικείμενο αντιπροσωπεύει ένα εντελώς κενό αρχείο Word που μπορείτε αργότερα να γεμίσετε με περιεχόμενο.

```python
import aspose.words as aw

# Step 1: Create a new blank document
doc = aw.Document()
```

`aw.Document()` δημιουργεί μια αναπαράσταση στη μνήμη ενός αρχείου `.docx` χωρίς παραγράφους, πίνακες ή σχήματα. Ξεκινώντας από ένα καθαρό φύλλο εξασφαλίζει ότι οποιαδήποτε μορφοποίηση προσθέτετε είναι πλήρως υπό τον έλεγχό σας.

## Προσθήκη σχήματος στο έγγραφο

Μια σκιά μπορεί να εφαρμοστεί μόνο σε αντικείμενο σχεδίασης. Εδώ εισάγουμε ένα απλό ορθογώνιο σχήμα στην πρώτη σελίδα.

```python
# Step 2: Insert a rectangle shape
builder = aw.DocumentBuilder(doc)
builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)  # width=100pt, height=50pt
```

`DocumentBuilder` παρέχει ένα βολικό API για την εισαγωγή αντικειμένων. Το σχήμα γίνεται το πρώτο παιδί του δέντρου κόμβων του εγγράφου, κάτι που απαιτείται για το επόμενο βήμα που ανακτά το σχήμα.

## Πώς να προσθέσετε σκιά σε σχήμα

Τώρα εντοπίζουμε το σχήμα που μόλις προσθέσαμε και ενεργοποιούμε τη σκιά του. Το αντικείμενο `ShadowFormat` ελέγχει κάθε οπτικό στοιχείο της σκιάς.

```python
# Step 3: Retrieve the first shape (index 0) and make the shadow visible
shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
shadow = shape.shadow_format
shadow.visible = True
```

Ορίζοντας το `visible` σε `True` ενεργοποιείται η σκιά. Εάν το έγγραφο δεν περιέχει σχήματα, το `get_child` θα προκαλέσει σφάλμα· γι' αυτό βεβαιωθείτε ότι υπάρχει σχήμα πριν καλέσετε αυτή τη μέθοδο (όπως κάναμε στο προηγούμενο βήμα).

## Ρυθμίσεις εφέ σκιάς

Η εμφάνιση μιας σκιάς ορίζεται από την απόσταση, την ακτίνα θολώματος και το χρώμα. Η προσαρμογή αυτών των τιμών σας επιτρέπει να μιμηθείτε πραγματικό φωτισμό.

```python
# Step 4: Configure shadow appearance
shadow.offset_x = 5          # Horizontal offset in points
shadow.offset_y = 5          # Vertical offset in points
shadow.blur = 3              # Blur radius – larger values create softer edges
shadow.color = aw.drawing.Color.black
```

* `offset_x` και `offset_y` μετακινούν τη σκιά σε σχέση με το σχήμα.
* `blur` καθορίζει πόσο θολή φαίνεται η άκρη της σκιάς.
* `color` σας επιτρέπει να επιλέξετε οποιαδήποτε τιμή RGB· το μαύρο είναι μια κοινή προεπιλογή.

Αυτές οι παράμετροι μαζί αποτελούν τη λογική **εφαρμογής εφέ σκιάς** που χρειάζεστε για τα περισσότερα έγγραφα.

## Αλλαγή διαφάνειας σκιάς για λεπτομερή εμφάνιση

Η διαφάνεια ελέγχει πόσο διαυγής φαίνεται η σκιά. Μια τιμή `0` είναι πλήρως διαφανής, ενώ το `1` είναι εντελώς αδιαφανές.

```python
# Step 5: Adjust shadow transparency
shadow.opacity = 0.5   # 50 % opacity – semi‑transparent shadow
```

Με την προσαρμογή του `opacity`, μπορείτε να δημιουργήσετε ήπια βάθη ή έντονες, δραματικές σκιές. Αυτό ολοκληρώνει το τμήμα **αλλαγής διαφάνειας σκιάς** του tutorial.

## Αποθήκευση του εγγράφου

Αφού διαμορφώσετε τη σκιά, γράψτε το έγγραφο στο δίσκο. Μπορείτε να ανοίξετε το παραγόμενο αρχείο στο Microsoft Word για να επαληθεύσετε το αποτέλεσμα.

```python
# Step 6: Save the document
output_path = "ShadowShape.docx"
doc.save(output_path)
print(f"Document saved to {output_path}")
```

Όταν ανοίξετε το *ShadowShape.docx*, θα δείτε μια κενή σελίδα που περιέχει ένα ορθογώνιο σχήμα με μια ήπια, ημιδιαφανή σκιά που έχει μετατοπιστεί κατά 5 pt και στις δύο κατευθύνσεις.

![Αποτέλεσμα δημιουργίας κενής εγγράφου Word με σχήμα που διαθέτει εφέ σκιάς](https://example.com/placeholder-image.png){: .center-image alt="Αποτέλεσμα δημιουργίας κενής εγγράφου Word με σχήμα που διαθέτει εφέ σκιάς"}

*Η παραπάνω εικόνα δείχνει το τελικό αποτέλεσμα: ένα ορθογώνιο σχήμα με ορατή σκιά εφαρμοσμένη.*

## Πλήρες εκτελέσιμο παράδειγμα

Συνδυάζοντας όλα τα βήματα παίρνετε ένα αυτόνομο script που μπορείτε να τρέξετε αμέσως.

```python
import aspose.words as aw

def create_document_with_shadow(output_path: str):
    # Create a blank document
    doc = aw.Document()

    # Insert a rectangle shape
    builder = aw.DocumentBuilder(doc)
    builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)

    # Retrieve the shape and enable shadow
    shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
    shadow = shape.shadow_format
    shadow.visible = True

    # Configure shadow appearance
    shadow.offset_x = 5
    shadow.offset_y = 5
    shadow.blur = 3
    shadow.color = aw.drawing.Color.black

    # Change shadow opacity
    shadow.opacity = 0.5

    # Save the document
    doc.save(output_path)
    print(f"Document saved to {output_path}")

if __name__ == "__main__":
    create_document_with_shadow("ShadowShape.docx")
```

**Αναμενόμενο αποτέλεσμα:** Ένα αρχείο με όνομα *ShadowShape.docx* που περιέχει μια σελίδα με ένα ορθογώνιο που ρίχνει σκιά 50 % αδιαφανούς, θολής, μετατοπισμένης κατά 5 pt.

## Συνηθισμένα προβλήματα και συμβουλές βέλτιστων πρακτικών

* **Υπάρχον σχήμα:** Πάντα προσθέτετε ένα σχήμα πριν προσπαθήσετε να προσπελάσετε το `shadow_format`. Η προσπάθεια ανάκτησης ενός μη‑υπάρχοντος σχήματος προκαλεί `ValueError`.
* **Μονάδες:** Οι αποστάσεις και το θόλωμα μετρώνται σε σημεία (1 pt = 1/72 in). Προσαρμόστε αυτές τις τιμές ανάλογα με τη διάταξη του τελικού εγγράφου.
* **Απόδοση:** Η ενεργοποίηση σκιών σε πολλά σχήματα μπορεί να αυξήσει το μέγεθος του αρχείου. Χρησιμοποιήστε τις με μέτρο για τίτλους ή γραφικά επισήμανσης.
* **Συνέπεια χρωμάτων:** Εάν το έγγραφό σας χρησιμοποιεί εταιρική παλέτα χρωμάτων, ορίστε το `shadow.color` ώστε να ταιριάζει με την παλέτα για ενιαία εμφάνιση.

## Συμπέρασμα

Τώρα ξέρετε πώς να **δημιουργήσετε κενό έγγραφο Word** σε Python, **προσθέσετε σκιά σε σχήμα**, **εφαρμόσετε εφέ σκιάς**, και **αλλάξετε τη διαφάνεια της σκιάς** για να πετύχετε ένα επαγγελματικό οπτικό στυλ. Το πλήρες παράδειγμα δείχνει μια ελάχιστη αλλά λειτουργική ροή εργασίας που μπορεί να επεκταθεί για πιο σύνθετα σενάρια, όπως πολλαπλά σχήματα, διαβαθμισμένες σκιές ή δυναμική διαφάνεια βάσει εισόδου χρήστη.

### Τι ακολουθεί;

* Εξερευνήστε το **προσθήκη σκιάς σε σχήμα** με διαφορετικές τιμές `ShapeType` (π.χ., `ELLIPSE`, `CLOUD`).
* Συνδυάστε σκιές με άλλες επιλογές μορφοποίησης όπως λοξές ή αντανακλάσεις.
* Αυτοματοποιήστε την μαζική επεξεργασία υφιστάμενων εγγράφων για να προσθέσετε συνεπή στυλ σκιάς σε μια σειρά αναφορών.

Πειραματιστείτε με τις παραμέτρους και ενσωματώστε αυτήν την τεχνική στις δικές σας διαδικασίες δημιουργίας εγγράφων. Καλή προγραμματιστική!

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετικές θεματικές που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κατακτήσετε πρόσθετες δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις στην υλοποίηση των δικών σας έργων.

- [Δημιουργία κενής εγγράφου Word και προσθήκη σκιάς σε σχήμα – Πλήρης Οδηγός Python](/words/english/python-net/images-shapes/create-blank-word-document-and-add-shadow-to-shape-full-pyth/)
- [Πώς να προσθέσετε σκιά σε σχήμα Word χρησιμοποιώντας Python](/words/english/python-net/images-shapes/how-to-add-shadow-to-a-word-shape-using-python/)
- [Προσθήκη σκιάς σε σχήμα στο Word με Python – Πλήρης Οδηγός](/words/english/python-net/images-shapes/add-shadow-to-shape-in-word-with-python-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}