---
category: general
date: 2026-12-01
description: Buat dokumen Word kosong dengan Python, lalu pelajari cara menambahkan
  bayangan pada bentuk, menerapkan efek bayangan, dan mengubah opasitas bayangan untuk
  dokumen yang tampak profesional.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to add shadow
- add shadow to shape
- apply shadow effect
- change shadow opacity
language: id
lastmod: 2026-12-01
og_description: Buat dokumen Word kosong dengan Python, lalu tambahkan bayangan pada
  sebuah bentuk, terapkan efek bayangan, dan ubah opasitas bayangan untuk dokumen
  yang halus.
og_image_alt: Illustration of create blank word document with a shape featuring a
  shadow effect
og_title: Buat dokumen Word kosong dan tambahkan bayangan pada bentuk di Python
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
title: Buat dokumen Word kosong dan tambahkan bayangan pada bentuk di Python
url: /id/python/images-shapes/create-blank-word-document-and-add-shadow-to-shape-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Buat dokumen Word kosong dan tambahkan bayangan ke bentuk di Python

Jika Anda perlu **membuat dokumen Word kosong** dengan Aspose.Words untuk Python, panduan ini menunjukkan langkah‑langkah tepatnya. Anda juga akan menemukan **cara menambahkan bayangan** ke sebuah bentuk, **menerapkan efek bayangan**, dan **mengubah opasitas bayangan** untuk tampilan profesional.

Dokumen kosong adalah kanvas untuk setiap tugas otomatisasi Word. Pada akhir tutorial ini Anda akan dapat menghasilkan file `.docx` kosong, menyisipkan sebuah bentuk, dan menyesuaikan tampilan bayangannya—semua dengan beberapa baris kode Python.

## Apa yang Anda perlukan

Sebelum memulai, pastikan Anda memiliki:

* Python 3.8 atau yang lebih baru.
* Paket `aspose-words` (`pip install aspose-words`).
* Familiaritas dasar dengan pemrograman Python.
* IDE atau editor teks pilihan Anda.

Prasyarat ini menjamin kode dapat dijalankan tanpa konfigurasi tambahan.

## Membuat dokumen Word kosong – pengaturan awal

Langkah pertama adalah menginstansiasi objek `Document` yang kosong. Objek ini mewakili file Word yang sepenuhnya kosong yang nantinya dapat Anda isi dengan konten.

```python
import aspose.words as aw

# Step 1: Create a new blank document
doc = aw.Document()
```

`aw.Document()` membuat representasi dalam memori dari file `.docx` tanpa paragraf, tabel, atau bentuk. Memulai dari kanvas bersih memastikan semua pemformatan yang Anda tambahkan berada di bawah kendali penuh Anda.

## Menambahkan bentuk ke dokumen

Bayangan hanya dapat diterapkan pada objek gambar. Di sini kita menyisipkan sebuah bentuk persegi panjang sederhana pada halaman pertama.

```python
# Step 2: Insert a rectangle shape
builder = aw.DocumentBuilder(doc)
builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)  # width=100pt, height=50pt
```

`DocumentBuilder` menyediakan API yang nyaman untuk menyisipkan objek. Bentuk tersebut menjadi anak pertama dari pohon node dokumen, yang diperlukan untuk langkah berikutnya yang mengambil bentuk tersebut.

## Cara menambahkan bayangan ke bentuk

Sekarang kita menemukan bentuk yang baru saja ditambahkan dan mengaktifkan bayangannya. Objek `ShadowFormat` mengontrol setiap aspek visual bayangan.

```python
# Step 3: Retrieve the first shape (index 0) and make the shadow visible
shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
shadow = shape.shadow_format
shadow.visible = True
```

Menetapkan `visible` ke `True` menghidupkan bayangan. Jika dokumen tidak memiliki bentuk, `get_child` akan menghasilkan error; oleh karena itu, pastikan sebuah bentuk ada sebelum memanggil metode ini (seperti yang kami lakukan pada langkah sebelumnya).

## Menerapkan pengaturan efek bayangan

Penampilan bayangan ditentukan oleh offset, radius blur, dan warna. Menyesuaikan nilai‑nilai ini memungkinkan Anda meniru pencahayaan dunia nyata.

```python
# Step 4: Configure shadow appearance
shadow.offset_x = 5          # Horizontal offset in points
shadow.offset_y = 5          # Vertical offset in points
shadow.blur = 3              # Blur radius – larger values create softer edges
shadow.color = aw.drawing.Color.black
```

* `offset_x` dan `offset_y` memindahkan bayangan relatif terhadap bentuk.
* `blur` menentukan seberapa kabur tepi bayangan terlihat.
* `color` memungkinkan Anda memilih nilai RGB apa pun; hitam adalah nilai default yang umum.

Parameter‑parameter ini bersama‑sama membentuk logika **apply shadow effect** yang Anda perlukan untuk kebanyakan dokumen.

## Mengubah opasitas bayangan untuk tampilan yang disesuaikan

Opasitas mengontrol seberapa transparan bayangan terlihat. Nilai `0` berarti sepenuhnya transparan, sedangkan `1` berarti sepenuhnya opak.

```python
# Step 5: Adjust shadow transparency
shadow.opacity = 0.5   # 50 % opacity – semi‑transparent shadow
```

Dengan mengatur `opacity`, Anda dapat menciptakan kedalaman halus atau bayangan yang tegas dan dramatis. Ini menyelesaikan bagian **change shadow opacity** dalam tutorial.

## Menyimpan dokumen

Setelah mengonfigurasi bayangan, tulis dokumen ke disk. Anda dapat membuka file yang dihasilkan di Microsoft Word untuk memverifikasi efeknya.

```python
# Step 6: Save the document
output_path = "ShadowShape.docx"
doc.save(output_path)
print(f"Document saved to {output_path}")
```

Saat Anda membuka *ShadowShape.docx*, Anda akan melihat halaman kosong yang berisi persegi panjang dengan bayangan lembut, semi‑transparan yang bergeser 5 pt ke kedua arah.

![Hasil pembuatan dokumen Word kosong dengan bentuk yang memiliki efek bayangan](https://example.com/placeholder-image.png){: .center-image alt="Hasil pembuatan dokumen Word kosong dengan bentuk yang memiliki efek bayangan"}

*Gambar di atas menunjukkan output akhir: sebuah bentuk persegi panjang dengan bayangan yang terlihat.*

## Contoh lengkap yang dapat dijalankan

Menggabungkan semua langkah menghasilkan skrip mandiri yang dapat Anda jalankan langsung.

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

**Output yang diharapkan:** Sebuah file bernama *ShadowShape.docx* yang berisi satu halaman dengan persegi panjang yang memancarkan bayangan 50 % opak, blur, dan bergeser 5 pt.

## Kesalahan umum dan tips praktik terbaik

* **Keberadaan bentuk:** Selalu tambahkan bentuk sebelum mencoba mengakses `shadow_format`‑nya. Mencoba mengambil bentuk yang tidak ada akan menghasilkan `ValueError`.
* **Satuan:** Offset dan blur diukur dalam poin (1 pt = 1/72 in). Sesuaikan angka‑angka ini berdasarkan tata letak akhir dokumen.
* **Kinerja:** Mengaktifkan bayangan pada banyak bentuk dapat meningkatkan ukuran file. Gunakan secara hemat untuk judul atau grafik penekanan.
* **Konsistensi warna:** Jika dokumen Anda menggunakan palet warna perusahaan, atur `shadow.color` agar sesuai dengan palet untuk tampilan yang serasi.

## Kesimpulan

Anda kini tahu cara **membuat dokumen Word kosong** di Python, **menambahkan bayangan ke bentuk**, **menerapkan efek bayangan**, dan **mengubah opasitas bayangan** untuk mencapai gaya visual yang halus. Contoh lengkap menunjukkan alur kerja minimal namun fungsional yang dapat diperluas untuk skenario yang lebih kompleks seperti banyak bentuk, bayangan gradien, atau opasitas dinamis berdasarkan input pengguna.

### Apa selanjutnya?

* Jelajahi **add shadow to shape** dengan nilai `ShapeType` yang berbeda (misalnya, `ELLIPSE`, `CLOUD`).
* Gabungkan bayangan dengan opsi pemformatan lain seperti bevel atau refleksi.
* Otomatiskan pemrosesan massal dokumen yang ada untuk menambahkan gaya bayangan konsisten di seluruh rangkaian laporan.

Silakan bereksperimen dengan parameter‑parameter tersebut dan integrasikan teknik ini ke dalam pipeline pembuatan dokumen Anda sendiri. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Create Blank Word Document and Add Shadow to Shape – Full Python Guide](/words/english/python-net/images-shapes/create-blank-word-document-and-add-shadow-to-shape-full-pyth/)
- [How to add shadow to a Word shape using Python](/words/english/python-net/images-shapes/how-to-add-shadow-to-a-word-shape-using-python/)
- [Add Shadow to Shape in Word with Python – Complete Guide](/words/english/python-net/images-shapes/add-shadow-to-shape-in-word-with-python-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}