---
category: general
date: 2026-12-20
description: Μετατρέψτε docx σε markdown χρησιμοποιώντας το Aspose.Words για Python.
  Αυτός ο οδηγός δείχνει πώς να αποθηκεύσετε το Word ως markdown και να εξάγετε εξισώσεις
  σε LaTeX σε μόλις τρία βήματα.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert docx to markdown
- save word as markdown
- how to convert docx
- save document as markdown
- convert word equations latex
language: el
lastmod: 2026-12-20
og_description: Μετατρέψτε το docx σε markdown άμεσα. Μάθετε πώς να αποθηκεύετε το
  Word ως markdown και να εξάγετε εξισώσεις ως LaTeX χρησιμοποιώντας το Aspose.Words
  για Python.
og_image_alt: Screenshot of Python code that converts a DOCX file to a Markdown file
og_title: Μετατροπή docx σε markdown με Python – πλήρης οδηγός Aspose.Words
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Convert docx to markdown using Aspose.Words for Python. This guide
    shows how to save word as markdown and export equations to LaTeX in just three
    steps.
  headline: Convert docx to markdown with Python and Aspose.Words
  type: TechArticle
- questions:
  - answer: Yes. Aspose.Words can load legacy `.doc` files; just change the file extension
      in the path.
    question: Does this work with .doc files?
  - answer: Wrap the conversion call in a loop that iterates over all `.docx` files
      in a directory.
    question: Can I convert multiple DOCX files at once?
  - answer: Set `options.office_math_export_mode = aw.saving.OfficeMathExportMode.MATHML`.
    question: What if I need MathML instead of LaTeX?
  - answer: A temporary evaluation license works for testing, but a full license removes
      the evaluation watermark and unlocks all features.
    question: Is a license required for production use?
  type: FAQPage
tags:
- Aspose.Words
- Python
- Markdown conversion
title: Μετατροπή docx σε markdown με Python και Aspose.Words
url: /el/python/document-conversion/convert-docx-to-markdown-with-python-and-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Μετατροπή docx σε markdown με Python και Aspose.Words

Αν χρειάζεστε **convert docx to markdown**, αυτό το tutorial σας παρέχει μια έτοιμη λύση. Θα δείτε πώς να **save word as markdown**, να ρυθμίσετε την εξαγωγή LaTeX για εξισώσεις, και να αποκτήσετε ένα καθαρό αρχείο `.md` σε μόνο τρία βήματα.

Θα καλύψουμε όλα όσα χρειάζεται να γνωρίζετε: απαιτούμενα πακέτα, το πλήρες script Python, γιατί κάθε επιλογή είναι σημαντική, και πώς να αντιμετωπίσετε κοινές περιπτώσεις άκρων όπως πίνακες, εικόνες και σύνθετα μαθηματικά. Στο τέλος θα μπορείτε να τρέξετε το script σε οποιοδήποτε έγγραφο Word και να λάβετε markdown που διατηρεί τη μορφοποίηση και τις εξισώσεις.

## Προαπαιτούμενα

- Python 3.8 ή νεότερο
- Ένα ενεργό license Aspose.Words for Python (ή δωρεάν δοκιμή)
- Βασική εξοικείωση με τη γραμμή εντολών
- Το αρχείο DOCX που θέλετε να μετατρέψετε (θα χρησιμοποιήσουμε το `input.docx` ως παράδειγμα)

> **Συμβουλή επαγγελματία:** Εγκαταστήστε το Aspose.Words σε ένα εικονικό περιβάλλον για να αποφύγετε συγκρούσεις εκδόσεων.

```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install aspose-words
```

## Βήμα 1 – Φόρτωση του πηγαίου εγγράφου

Η πρώτη ενέργεια είναι να δημιουργήσετε μια παρουσία `aw.Document` που δείχνει στο αρχείο Word σας. Αυτό το αντικείμενο αντιπροσωπεύει ολόκληρη τη δομή του DOCX (παράγραφοι, πίνακες, εικόνες και αντικείμενα Office Math).

```python
import aspose.words as aw

# Replace YOUR_DIRECTORY with the folder that contains your DOCX file
doc_path = "YOUR_DIRECTORY/input.docx"
doc = aw.Document(doc_path)
```

**Γιατί είναι σημαντικό:** Η φόρτωση του εγγράφου σας δίνει πρόσβαση στο εσωτερικό μοντέλο αντικειμένων, επιτρέποντάς σας να χειριστείτε ή να ελέγξετε στοιχεία πριν από τη μετατροπή. Αν το αρχείο δεν βρεθεί, το Aspose.Words ρίχνει ένα `FileNotFoundError`, το οποίο μπορείτε να πιάσετε για πιο ευγενικό χειρισμό σφαλμάτων.

## Βήμα 2 – Διαμόρφωση επιλογών αποθήκευσης Markdown

Το Aspose.Words παρέχει `MarkdownSaveOptions` για να ελέγξετε πώς συμπεριφέρεται η μετατροπή. Η πιο σημαντική ρύθμιση για προγραμματιστές που χρειάζονται εξισώσεις LaTeX είναι `office_math_export_mode`.

```python
# Create save options for Markdown output
options = aw.saving.MarkdownSaveOptions()

# Export Office Math (equations) as LaTeX – essential for LaTeX‑compatible markdown
options.office_math_export_mode = aw.saving.OfficeMathExportMode.LATEX

# Optional: keep original line breaks for better readability
options.keep_line_breaks = True

# Optional: export images as Base64 strings (useful for single‑file markdown)
options.export_images_as_base64 = True
```

**Γιατί είναι σημαντικό:**  
- `office_math_export_mode = LATEX` μετατρέπει τις εξισώσεις Word (π.χ., `x = \frac{-b \pm \sqrt{b^2-4ac}}{2a}`) σε σύνταξη LaTeX που καταλαβαίνουν οι περισσότεροι markdown renderers.  
- `keep_line_breaks` διατηρεί την οπτική διάταξη των απλών κειμενικών παραγράφων.  
- `export_images_as_base64` ενσωματώνει τις εικόνες απευθείας στο markdown, εξαλείφοντας την ανάγκη ξεχωριστών αρχείων εικόνας.

## Βήμα 3 – Αποθήκευση του εγγράφου ως markdown

Τέλος, καλέστε `doc.save()` με το όνομα του αρχείου προορισμού και τις επιλογές που μόλις διαμορφώσατε.

```python
# Define the output markdown file path
output_path = "YOUR_DIRECTORY/output.md"

# Save the document using the configured options
doc.save(output_path, options)

print(f"✅ Conversion complete! Markdown saved to {output_path}")
```

Όταν το script ολοκληρωθεί, το `output.md` περιέχει:

- Τυπικές επικεφαλίδες markdown, λίστες και πίνακες που αντικατοπτρίζουν την αρχική διάταξη του Word.  
- Μπλοκ LaTeX για κάθε εξίσωση, περικλεισμένα σε `$...$` για ενσωματωμένο ή `$$...$$` για προβολή μαθηματικών.  
- Ενσωματωμένες εικόνες Base64 (αν ενεργοποιήσατε αυτή την επιλογή).

### Αναμενόμενη έξοδος (απόσπασμα)

```markdown
# Chapter 1 – Introduction

This is a paragraph from the original DOCX file.

## Equation example

Inline equation: $E = mc^2$

Display equation:

$$
\int_{a}^{b} f(x)\,dx = F(b) - F(a)
$$

![Embedded image](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...)
```

## Διαχείριση κοινών περιπτώσεων άκρων

| Κατάσταση | Τι πρέπει να προσέξετε | Συνιστώμενη ρύθμιση |
|-----------|------------------------|---------------------|
| **Complex tables** | Οι ένθετοι πίνακες μπορεί να χάσουν πληροφορίες για το πλάτος των κελιών. | Ορίστε `options.table_conversion = aw.saving.TableConversionMode.HTML` για να διατηρήσετε πίνακες σε στυλ HTML μέσα στο markdown. |
| **Large images** | Τα strings Base64 μπορούν να φουσκώσουν το αρχείο markdown. | Απενεργοποιήστε `export_images_as_base64` και αφήστε το Aspose.Words να γράψει ξεχωριστά αρχεία εικόνας· στη συνέχεια αναφερθείτε σε αυτά με σχετικές διαδρομές. |
| **Unsupported Word features** (π.χ., SmartArt) | Μετατρέπονται σε placeholders απλού κειμένου. | Μετα-επεξεργαστείτε το markdown ή αντικαταστήστε χειροκίνητα τα placeholders. |
| **Multiple languages** | Οι χαρακτήρες Unicode διατηρούνται, αλλά ορισμένοι renderers χρειάζονται UTF‑8. | Βεβαιωθείτε ότι το αρχείο markdown αποθηκεύεται με κωδικοποίηση UTF‑8 (προεπιλογή για Aspose.Words). |

## Πλήρες script – αντιγραφή, επικόλληση, εκτέλεση

Παρακάτω είναι το πλήρες, εκτελέσιμο πρόγραμμα που ενσωματώνει όλα τα βήματα και τις προαιρετικές ρυθμίσεις που συζητήθηκαν παραπάνω. Αποθηκεύστε το ως `convert_to_md.py` και εκτελέστε το από τη γραμμή εντολών.

```python
import aspose.words as aw
import os
import sys

def convert_docx_to_markdown(input_dir: str, output_dir: str,
                             export_images_as_base64: bool = True,
                             keep_line_breaks: bool = True,
                             table_as_html: bool = False):
    """
    Converts a DOCX file to Markdown, exporting equations as LaTeX.
    
    Parameters
    ----------
    input_dir : str
        Folder containing the source DOCX file (named input.docx).
    output_dir : str
        Folder where the resulting Markdown file will be written.
    export_images_as_base64 : bool, optional
        When True, embed images directly in the markdown as Base64 strings.
    keep_line_breaks : bool, optional
        Preserve original line breaks for better readability.
    table_as_html : bool, optional
        Export tables as HTML inside markdown to retain complex layouts.
    """
    # Build full paths
    doc_path = os.path.join(input_dir, "input.docx")
    md_path = os.path.join(output_dir, "output.md")

    # Load the DOCX document
    doc = aw.Document(doc_path)

    # Configure save options
    options = aw.saving.MarkdownSaveOptions()
    options.office_math_export_mode = aw.saving.OfficeMathExportMode.LATEX
    options.export_images_as_base64 = export_images_as_base64
    options.keep_line_breaks = keep_line_breaks

    if table_as_html:
        options.table_conversion = aw.saving.TableConversionMode.HTML

    # Perform the conversion
    doc.save(md_path, options)

    print(f"✅ Successfully saved markdown to: {md_path}")

if __name__ == "__main__":
    # Simple CLI usage: python convert_to_md.py <input_dir> <output_dir>
    if len(sys.argv) != 3:
        print("Usage: python convert_to_md.py <input_dir> <output_dir>")
        sys.exit(1)

    input_directory = sys.argv[1]
    output_directory = sys.argv[2]

    convert_docx_to_markdown(input_directory, output_directory)
```

**Εκτέλεση του script**

```bash
python convert_to_md.py "./my_docs" "./markdown_output"
```

Θα δείτε το μήνυμα επιβεβαίωσης και θα βρείτε το `output.md` μέσα στο `./markdown_output`.

## Συχνές ερωτήσεις

- **Does this work with .doc files?**  
  Ναι. Το Aspose.Words μπορεί να φορτώσει παλιά αρχεία `.doc`; απλώς αλλάξτε την επέκταση του αρχείου στη διαδρομή.

- **Can I convert multiple DOCX files at once?**  
  Τυλίξτε την κλήση μετατροπής σε έναν βρόχο που διατρέχει όλα τα αρχεία `.docx` σε έναν φάκελο.

- **What if I need MathML instead of LaTeX?**  
  Ορίστε `options.office_math_export_mode = aw.saving.OfficeMathExportMode.MATHML`.

- **Is a license required for production use?**  
  Μια προσωρινή άδεια αξιολόγησης λειτουργεί για δοκιμές, αλλά μια πλήρης άδεια αφαιρεί το υδατογράφημα αξιολόγησης και ξεκλειδώνει όλες τις λειτουργίες.

## Συμπέρασμα

Τώρα ξέρετε πώς να **convert docx to markdown** αποδοτικά με το Aspose.Words for Python. Ο οδηγός κάλυψε τη φόρτωση ενός εγγράφου Word, τη διαμόρφωση του `MarkdownSaveOptions` για **save word as markdown** ενώ εξάγει εξισώσεις ως LaTeX, και τη δημιουργία του τελικού αρχείου `.md`. Με το πλήρες script και τις συμβουλές για πίνακες, εικόνες και μεγάλα έγγραφα, μπορείτε να ενσωματώσετε αυτή τη μετατροπή σε οποιοδήποτε pipeline αυτοματοποίησης.

**Επόμενα βήματα**

- Εξερευνήστε τις επιλογές **save document as markdown** για προσαρμογή επιπέδων επικεφαλίδων ή στυλ κουκίδων.  
- Συνδυάστε αυτό το script με έναν static site generator (π.χ., MkDocs) για να δημιουργήσετε τεκμηρίωση απευθείας από πηγές Word.  
- Εμβαθύνετε στη λειτουργία **convert word equations latex** τροποποιώντας το `OfficeMathExportMode` για MathML ή απλό κείμενο.

Καλή προγραμματιστική δουλειά, και απολαύστε τη μετατροπή των αρχείων Word σε καθαρό, έτοιμο για κοινή χρήση markdown!

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετικές θεματικές που βασίζονται στις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικά παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κυριαρχήσετε πρόσθετες δυνατότητες API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Αποθήκευση docx ως markdown – Πλήρης Οδηγός για τη Μετατροπή Word σε Markdown](/words/english/python-net/document-conversion/save-docx-as-markdown-complete-guide-to-convert-word-to-mark/)
- [Πώς να αποθηκεύσετε Word ως PDF και να μετατρέψετε DOCX σε Markdown](/words/english/python-net/document-conversion/how-to-save-word-as-pdf-and-convert-docx-to-markdown/)
- [Πώς να αποθηκεύσετε Word ως Markdown με εξισώσεις LaTeX χρησιμοποιώντας Aspose.Words for Python](/words/english/python-net/document-conversion/how-to-save-word-as-markdown-with-latex-equations-using-aspo/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}