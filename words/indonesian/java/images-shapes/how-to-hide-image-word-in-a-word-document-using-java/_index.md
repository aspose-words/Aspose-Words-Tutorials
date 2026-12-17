---
category: general
date: 2026-11-28
description: menyembunyikan gambar di dokumen Word dengan Java – panduan langkah demi
  langkah yang mencakup kode menyembunyikan gambar, cara menyembunyikan gambar, menghapus
  gambar, dan membuat bentuk tidak terlihat.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- hide image word
- how to hide picture
- remove image word
- make shape invisible
- hide picture code
language: id
lastmod: 2026-11-28
og_description: sembunyikan gambar kata dalam dokumen Word menggunakan Java. Ikuti
  tutorial ini untuk mempelajari kode menyembunyikan gambar, cara menyembunyikan gambar,
  menghapus gambar kata, dan membuat bentuk tidak terlihat.
og_image_alt: Screenshot of a Word document after hide image word operation
og_title: Sembunyikan kata gambar di Word dengan Java – panduan kode lengkap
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
title: Cara menyembunyikan kata gambar dalam dokumen Word menggunakan Java
url: /id/java/images-shapes/how-to-hide-image-word-in-a-word-document-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menyembunyikan image word dalam dokumen Word menggunakan Java

Jika Anda perlu **hide image word** dalam dokumen Word, panduan ini menunjukkan secara tepat cara melakukannya dengan Java. Anda juga akan belajar **how to hide picture** secara programatis, melihat **hide picture code**, dan memahami cara **remove image word** atau **make shape invisible** bila diperlukan.

Dalam tutorial ini Anda akan:

* Memuat file `.docx` dengan Aspose.Words for Java.  
* Menemukan gambar pertama (atau shape apa pun) dalam dokumen.  
* Menetapkan properti `hidden` pada shape sehingga gambar tidak ditampilkan di UI.  
* Menyimpan file yang telah dimodifikasi sambil mempertahankan semua konten lainnya.

Langkah‑langkah ini bekerja dengan Aspose.Words 23.12 (rilis terbaru pada saat penulisan) dan hanya memerlukan runtime Java 8 atau yang lebih baru.

## Prasyarat

* Java 8 atau yang lebih baru terpasang.  
* Maven atau Gradle untuk manajemen dependensi (contoh menggunakan Maven).  
* Perpustakaan Aspose.Words for Java – tambahkan dependensi berikut ke `pom.xml` Anda:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>23.12</version>
</dependency>
```

* Dokumen Word (`input.docx`) yang berisi setidaknya satu gambar atau shape yang ingin Anda sembunyikan.

## Hide image word menggunakan Aspose.Words

Inti solusi adalah beberapa panggilan API yang **hide image word** dengan menandai shape sebagai tersembunyi. Pendekatan yang sama juga memenuhi persyaratan **make shape invisible**.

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

### Mengapa ini berhasil

* `Document.getChild(NodeType.SHAPE, 0, true)` menelusuri pohon dokumen dan mengembalikan node `Shape` pertama, yang mewakili gambar, gambar gambar, atau objek grafis apa pun.  
* `Shape.setHidden(true)` menetapkan atribut *Hidden* pada Word. Pengolah kata memperlakukan objek tersembunyi sebagai tidak terlihat di UI sambil tetap menyimpannya dalam struktur file, sehingga memenuhi **make shape invisible**.  
* Menyimpan dokumen menuliskan atribut yang diperbarui kembali ke paket `.docx`, sehingga setiap aplikasi yang menghormati flag tersembunyi (misalnya Microsoft Word, LibreOffice) tidak akan menampilkan gambar.

## How to hide picture secara programatis

Jika Anda lebih suka menargetkan gambar berdasarkan nama, tipe gambar alternatif, atau paragraf tertentu, Anda dapat mengiterasi semua shape dan menyembunyikan hanya yang cocok. Ini mendemonstrasikan pola **how to hide picture** dan memperluas kode dasar **hide picture code**.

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

*Loop iterasi melalui setiap shape, memeriksa apakah itu gambar, dan kemudian menyembunyikannya berdasarkan kriteria khusus. Ini berguna ketika Anda perlu **remove image word** hanya dalam kondisi tertentu.*

## Remove image word dari dokumen

Kadang‑kadang Anda mungkin ingin menghapus gambar sepenuhnya, bukan hanya menyembunyikannya. Cuplikan berikut menunjukkan cara **remove image word** sambil mempertahankan teks di sekitarnya.

```java
// Remove the shape from its parent node
Node parent = picture.getParentNode();
if (parent != null) {
    parent.removeChild(picture);
}
```

*Menghapus node menghilangkan data gambar dari paket dokumen, yang dapat mengurangi ukuran file jika banyak gambar dihapus.*

## Make shape invisible – opsi tambahan

Word juga mendukung properti *Visible* pada shape. Menetapkan `Visible` ke `false` adalah cara lain untuk mencapai efek **make shape invisible**, terutama untuk dokumen lama yang mengabaikan flag tersembunyi.

```java
picture.setVisible(false);
```

*Gunakan properti ini ketika Anda menemukan dokumen yang masih menampilkan gambar tersembunyi di beberapa penampil.*

## Hide picture code dijelaskan baris demi baris

| Baris | Penjelasan |
|------|-------------|
| `Document doc = new Document("YOUR_DIRECTORY/input.docx");` | Memuat file `.docx` sumber ke memori. |
| `Shape picture = (Shape) doc.getChild(NodeType.SHAPE, 0, true);` | Mengambil shape pertama (biasanya gambar pertama). |
| `picture.setHidden(true);` | Menandai shape sebagai tersembunyi, memenuhi persyaratan **hide image word**. |
| `doc.save("YOUR_DIRECTORY/output.docx");` | Menulis dokumen yang telah dimodifikasi ke disk, mempertahankan atribut tersembunyi. |

Menjalankan program menghasilkan `output.docx` di mana gambar asli tidak terlihat di UI Word tetapi masih ada dalam file, memungkinkan Anda menampilkannya kembali nanti jika diperlukan.

## Hasil yang diharapkan

Buka `output.docx` di Microsoft Word:

* Gambar yang semula terlihat kini tidak muncul dalam tampilan halaman.  
* Jika Anda mengaktifkan “Show hidden text” (Word → Options → Display), gambar tersembunyi akan muncul kembali, mengonfirmasi bahwa shape hanya disembunyikan, bukan dihapus.  

Perilaku ini sesuai dengan maksud **hide picture code** dan menunjukkan cara **make shape invisible** tanpa kehilangan data yang mendasarinya.

## Kesalahan umum dan tips profesional

* **Pemeriksaan null** – Selalu pastikan bahwa `doc.getChild(NodeType.SHAPE, …)` mengembalikan objek yang tidak null; jika tidak, Anda akan mendapatkan `NullPointerException`.  
* **Beberapa gambar** – Contoh ini menyembunyikan hanya shape pertama. Gunakan pola iterasi dari bagian **how to hide picture** ketika dokumen berisi beberapa gambar.  
* **Kinerja** – Untuk dokumen yang sangat besar, pertimbangkan memuat hanya bagian yang diperlukan dengan `LoadOptions` untuk mengurangi konsumsi memori.  
* **Kompatibilitas** – Flag tersembunyi dihormati oleh Word 2010 ke atas. Penampil lama mungkin masih menampilkan gambar; dalam kasus tersebut, gunakan `setVisible(false)` sebagai alternatif.

## Kesimpulan

Anda kini tahu cara **hide image word** dalam dokumen Word menggunakan Java, cara menulis **hide picture code**, dan cara **remove image word** atau **make shape invisible** ketika skenario Anda memerlukannya. Dengan memanfaatkan Aspose.Words for Java, solusi tetap ringkas, andal, dan mudah diintegrasikan ke dalam pipeline otomasi yang lebih besar.

**Langkah selanjutnya**

* Jelajahi API Aspose.Words untuk menyembunyikan atau menampilkan kembali shape secara kondisional berdasarkan metadata khusus.  
* Gabungkan teknik ini dengan konversi dokumen (misalnya DOCX → PDF) untuk menghasilkan PDF bersih tanpa grafik tersembunyi.  
* Pelajari pola **how to hide picture** untuk tipe file lain seperti Excel atau PowerPoint menggunakan perpustakaan Aspose yang bersangkutan.

Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait dan membangun di atas teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Create new Word document with a hidden picture – step‑by‑step guide](/words/english/java/images-shapes/create-new-word-document-with-a-hidden-picture-step-by-step/)
- [Create Word Document Java – Insert and Hide Images with Aspose.Words](/words/english/java/images-shapes/create-word-document-java-insert-and-hide-images-with-aspose/)
- [How to hide shape in a Word document using Java](/words/english/java/images-shapes/how-to-hide-shape-in-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}