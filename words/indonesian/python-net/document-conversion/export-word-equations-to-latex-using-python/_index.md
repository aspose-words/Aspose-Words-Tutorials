---
category: general
date: 2026-12-01
description: Ekspor persamaan Word ke LaTeX menggunakan Python. Panduan ini menunjukkan
  cara menyimpan Word sebagai txt dan mengonversi matematika Word ke LaTeX secara
  efisien.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export word equations latex
- save word as txt
- convert word math latex
- save document plain text
language: id
lastmod: 2026-12-01
og_description: Ekspor persamaan Word ke LaTeX dengan Python. Pelajari cara menyimpan
  Word sebagai txt dan mengonversi matematika Word ke LaTeX dalam hanya tiga langkah.
og_image_alt: Screenshot of Python code exporting Word equations to LaTeX
og_title: Ekspor persamaan Word ke LaTeX dengan Python – panduan singkat
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Export Word equations to LaTeX using Python. This guide shows how to
    save Word as txt and convert Word math LaTeX efficiently.
  headline: Export Word equations to LaTeX using Python
  type: TechArticle
tags:
- Aspose.Words
- Python
- LaTeX
title: Ekspor persamaan Word ke LaTeX menggunakan Python
url: /id/python/document-conversion/export-word-equations-to-latex-using-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Ekspor Persamaan Word ke LaTeX menggunakan Python

Jika Anda perlu **mengekspor persamaan Word ke LaTeX**, tutorial Python ini menunjukkan cara melakukannya dalam tiga langkah sederhana. Anda juga akan belajar cara **menyimpan Word sebagai txt** dan **mengonversi Word math LaTeX** tanpa meninggalkan lingkungan pengembangan Anda.

Panduan ini mencakup semua yang diperlukan untuk mengubah file `.docx` yang berisi objek Office Math menjadi file `.txt` teks‑biasa di mana setiap persamaan muncul sebagai kode LaTeX yang valid. Tanpa menyalin‑tempel manual, tanpa konverter eksternal—hanya pustaka Aspose.Words untuk Python.

## Apa yang Anda butuhkan

- Python 3.8 atau lebih baru  
- paket `aspose-words` (`pip install aspose-words`)  
- Dokumen Word (`.docx`) yang berisi setidaknya satu persamaan  
- Izin menulis ke direktori output  

Memiliki prasyarat ini memastikan skrip berjalan tanpa kesalahan izin atau pengecualian ketergantungan yang hilang.

## Ekspor Persamaan Word ke LaTeX – langkah 1: memuat dokumen

Operasi pertama adalah memuat file Word sumber. Aspose.Words membaca seluruh struktur dokumen, termasuk objek Office Math yang tersembunyi, sehingga langkah ekspor berikutnya dapat mengakses setiap persamaan.

```python
import aspose.words as aw

# Replace the path with the location of your .docx file
source_path = "YOUR_DIRECTORY/equations.docx"
doc = aw.Document(source_path)

print(f"Document loaded: {source_path}")
```

*Mengapa ini penting*: Memuat dokumen membuat representasi dalam memori (`aw.Document`) yang mempertahankan format asli dan metadata persamaan. Tanpa objek ini, pustaka tidak dapat menerjemahkan Office Math ke LaTeX.

## Simpan Word sebagai txt dengan persamaan berformat LaTeX

Selanjutnya, konfigurasikan `TxtSaveOptions` untuk memberi tahu Aspose.Words mengekspor setiap elemen `OfficeMath` sebagai LaTeX. Properti `office_math_export_mode` menerima beberapa nilai; `LATEX` menghasilkan sintaks tepat yang dibutuhkan oleh kebanyakan alur kerja penerbitan ilmiah.

```python
# Configure TXT save options
txt_opts = aw.saving.TxtSaveOptions()
txt_opts.office_math_export_mode = aw.saving.OfficeMathExportMode.LATEX

# Define the output file name
output_path = "YOUR_DIRECTORY/out.txt"

# Save the document as plain text; equations become LaTeX strings
doc.save(output_path, txt_opts)

print(f"File saved as plain text with LaTeX equations: {output_path}")
```

*Mengapa ini penting*: Menetapkan `office_math_export_mode` ke `LATEX` memastikan bahwa file `.txt` yang dihasilkan berisi markup LaTeX seperti `\frac{a}{b}` alih-alih representasi Unicode atau MathML default. Langkah ini secara langsung **menyimpan dokumen teks biasa** sambil mempertahankan makna matematis.

## Konversi Word math ke LaTeX dan verifikasi output

Setelah menyimpan, Anda mungkin ingin memeriksa file yang dihasilkan untuk memastikan bahwa persamaan telah diubah dengan benar. Potongan kode di bawah membaca file kembali dan mencetak beberapa baris pertama, yang berguna untuk men-debug dokumen besar.

```python
# Verify the output (optional but recommended)
with open(output_path, "r", encoding="utf-8") as f:
    lines = f.readlines()

print("\n--- First 10 lines of the exported file ---")
for line in lines[:10]:
    print(line.rstrip())
```

*Mengapa ini penting*: Memverifikasi output membantu Anda menangkap kasus tepi—seperti persamaan yang berisi simbol tidak didukung atau makro khusus—lebih awal dalam siklus pengembangan. Jika sebuah persamaan tidak dirender dengan benar di kompiler LaTeX Anda, Anda dapat menyesuaikan konten Word sumber atau memproses terlebih dahulu file `.txt`.

### Menangani kasus tepi umum

| Situation | Recommended approach |
|-----------|----------------------|
| Dokumen tidak mengandung persamaan | Skrip tetap membuat file teks‑biasa; Anda dapat melewatkan langkah ekspor jika `doc.get_child_nodes(aw.NodeType.OFFICE_MATH, True).count == 0`. |
| Persamaan menggunakan simbol khusus yang tidak dikenali oleh LaTeX | Ganti simbol-simbol tersebut setelah ekspor menggunakan loop penggantian string sederhana (mis., `line.replace('α', r'\alpha')`). |
| Direktori output tidak ada | Buat direktori dengan `os.makedirs(os.path.dirname(output_path), exist_ok=True)` sebelum memanggil `doc.save`. |
| Anda membutuhkan MathML alih-alih LaTeX | Ubah `txt_opts.office_math_export_mode = aw.saving.OfficeMathExportMode.MATHML`. |

**Pro tip**: Jaga agar objek `TxtSaveOptions` dapat digunakan kembali jika Anda berencana memproses banyak dokumen secara batch. Menginstansiasinya sekali mengurangi beban dan menjamin pengaturan ekspor yang konsisten.

## Skrip lengkap – siap dijalankan

Berikut adalah program Python lengkap yang dapat dijalankan yang menggabungkan semua langkah di atas. Salin ke dalam file bernama `export_word_eq_to_latex.py` dan jalankan dengan `python export_word_eq_to_latex.py`.

```python
import os
import aspose.words as aw

def export_word_equations_to_latex(source_docx: str, output_txt: str) -> None:
    """
    Loads a Word document, exports all Office Math objects as LaTeX,
    and saves the result as a plain‑text file.
    """
    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_txt), exist_ok=True)

    # Step 1: Load the Word document containing equations
    doc = aw.Document(source_docx)
    print(f"Document loaded: {source_docx}")

    # Step 2: Set up TXT save options to export equations as LaTeX
    txt_opts = aw.saving.TxtSaveOptions()
    txt_opts.office_math_export_mode = aw.saving.OfficeMathExportMode.LATEX

    # Step 3: Save the document as a plain‑text file with LaTeX‑formatted equations
    doc.save(output_txt, txt_opts)
    print(f"File saved as plain text with LaTeX equations: {output_txt}")

    # Optional verification
    with open(output_txt, "r", encoding="utf-8") as f:
        lines = f.readlines()
    print("\n--- First 10 lines of the exported file ---")
    for line in lines[:10]:
        print(line.rstrip())

if __name__ == "__main__":
    # Update these paths to match your environment
    source_path = "YOUR_DIRECTORY/equations.docx"
    output_path = "YOUR_DIRECTORY/out.txt"

    export_word_equations_to_latex(source_path, output_path)
```

Menjalankan skrip menghasilkan file (`out.txt`) yang berisi teks Word asli plus setiap persamaan yang dirender sebagai LaTeX. Anda kini dapat memberi file ini langsung ke kompiler LaTeX, generator situs statis, atau pipeline pemrosesan lanjutan apa pun.

## Kesimpulan

Anda kini tahu cara **mengekspor persamaan Word ke LaTeX** menggunakan Python, cara **menyimpan Word sebagai txt**, dan cara **mengonversi Word math LaTeX** sambil **menyimpan dokumen teks biasa**. Alur kerja tiga langkah—memuat, mengonfigurasi, menyimpan—mencakup skenario paling umum dan menyertakan tip untuk menangani kasus tepi.

Selanjutnya, pertimbangkan untuk menjelajahi topik terkait berikut:

- **Pemrosesan batch banyak file Word** (`convert word math latex` dalam loop)  
- **Menyematkan LaTeX yang diekspor ke dalam proyek LaTeX yang lebih besar** (`save document plain text` sebagai bagian dari laporan)  
- **Menyesuaikan rendering persamaan** (mis., menambahkan paket LaTeX atau makro)  

Silakan bereksperimen dengan kode, menyesuaikan jalur, atau mengintegrasikan logika ke dalam pipeline otomasi yang lebih besar. Jika Anda menemukan panduan ini berguna, bagikan kepada rekan tim atau beri bintang pada repositori yang menyimpan contoh kode. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan menjelajahi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [simpan docx sebagai txt – Ekspor Word Math ke LaTeX dengan Python](/words/english/python-net/document-conversion/save-docx-as-txt-export-word-math-to-latex-with-python/)
- [Konversi docx ke txt dan ekspor persamaan Word ke LaTeX](/words/english/python-net/document-conversion/convert-docx-to-txt-and-export-word-equations-to-latex/)
- [Simpan Dokumen sebagai TXT – Ekspor Word Math ke LaTeX dengan Aspose.Words](/words/english/python-net/document-conversion/save-document-as-txt-export-word-math-to-latex-with-aspose-w/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}