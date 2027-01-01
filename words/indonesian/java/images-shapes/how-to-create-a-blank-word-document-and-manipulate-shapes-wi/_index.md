---
category: general
date: 2026-12-31
description: Pelajari cara membuat dokumen Word kosong, mengelompokkan bentuk, dan
  menyembunyikannya menggunakan Java. Panduan ini mencakup pengelompokan bentuk dan
  penyembunyian di Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to hide shapes
- how to group shapes
language: id
lastmod: 2026-12-31
og_description: Buat dokumen Word kosong, grupkan bentuk, dan sembunyikan dengan Java.
  Ikuti tutorial lengkap ini untuk menguasai penanganan bentuk di Aspose.Words.
og_image_alt: Screenshot of a Java editor showing code that creates a blank Word document
  and groups hidden shapes
og_title: Buat dokumen Word kosong dan kelola bentuk di Java – panduan langkah demi
  langkah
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
title: Cara membuat dokumen Word kosong dan memanipulasi bentuk dengan Java
url: /id/java/images-shapes/how-to-create-a-blank-word-document-and-manipulate-shapes-wi/
---

# Cara membuat dokumen Word kosong dan memanipulasi bentuk dengan Java

Jika Anda perlu **membuat dokumen word kosong** yang kemudian berisi grafik khusus, tutorial ini menunjukkan secara tepat cara melakukannya. Anda akan melihat cara mengelompokkan beberapa objek gambar, menyembunyikan seluruh grup, dan akhirnya menyimpan hasilnya sebagai file `.docx`—semua dengan Java dan Aspose.Words.

Selain tujuan utama, kami juga akan membahas **cara mengelompokkan shape** dan **cara menyembunyikan shape** sehingga tidak muncul saat dokumen dibuka. Pada akhir panduan ini Anda akan memiliki potongan kode yang dapat digunakan kembali dan dapat ditempatkan ke dalam proyek Java mana pun.

## Prerequisites

Sebelum Anda memulai, pastikan Anda memiliki:

| Requirement | Reason |
|-------------|--------|
| Java 17 atau lebih baru | Fitur bahasa terbaru dan kinerja yang lebih baik |
| Aspose.Words for Java 24.10 (or newer) | Menyediakan API `Document`, `DocumentBuilder`, `GroupShape`, dan `Shape` yang digunakan dalam contoh |
| Maven atau Gradle build tool | Menyederhanakan penambahan dependensi Aspose.Words |
| IDE seperti IntelliJ IDEA atau Eclipse | Untuk kompilasi dan debugging yang mudah |

Add the Aspose.Words dependency to your `pom.xml` if you use Maven:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
</dependency>
```

Or to `build.gradle` for Gradle:

```gradle
implementation 'com.aspose:aspose-words:24.10'
```

## Step 1: Create a blank Word document

Langkah pertama adalah menginstansiasi objek `Document` yang kosong. Objek ini mewakili seluruh file Word dan dimulai tanpa konten apa pun.

```java
// Step 1: Create a new blank document and a builder to edit it
Document doc = new Document();                 // Empty .docx container
DocumentBuilder builder = new DocumentBuilder(doc); // Helper for inserting elements
```

*Mengapa ini penting*: Dokumen kosong memberi Anda kanvas yang bersih. `DocumentBuilder` menyederhanakan penyisipan shape, paragraf, dan node lainnya tanpa harus menavigasi pohon dokumen secara manual.

## Step 2: Insert a group shape to hold other drawing objects

Sebuah **group shape** berfungsi seperti wadah; setiap shape yang Anda tambahkan ke dalamnya akan bergerak dan diformat bersama. Inilah inti dari **cara mengelompokkan shape** di Aspose.Words.

```java
// Step 2: Insert a group shape that will contain other drawing objects
// Width = 400 points, Height = 300 points (1 point = 1/72 inch)
GroupShape group = builder.insertGroupShape(400, 300);
```

*Mengapa ini penting*: Mengelompokkan shape berguna ketika Anda perlu memperlakukan beberapa grafik sebagai satu unit—misalnya, memindahkan logo dan keterangan bersamanya.

## Step 3: Add a rectangle shape inside the group

Sekarang kita membuat sebuah persegi panjang, mengatur dimensinya, dan menempelkannya ke grup yang telah dibuat sebelumnya.

```java
// Step 3: Create a rectangle shape, set its size, and add it to the group
Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
rectangle.setWidth(200);   // 200 points ≈ 2.78 inches
rectangle.setHeight(100);  // 100 points ≈ 1.39 inches
group.appendChild(rectangle); // Place rectangle inside the group
```

*Mengapa ini penting*: Dengan menambahkan persegi panjang ke `GroupShape`, shape tersebut mewarisi visibilitas dan posisi grup. Anda dapat menambahkan sebanyak mungkin shape yang diperlukan—garis, gambar, kotak teks—dengan menggunakan metode `appendChild` yang sama.

## Step 4: Hide the entire group so it is not visible when the document opens

Kadang‑kadang Anda perlu menyimpan metadata atau grafik placeholder yang harus tetap tidak terlihat hingga langkah selanjutnya. Inilah esensi dari **cara menyembunyikan shape**.

```java
// Step 4: Hide the entire group so it is not visible when the document opens
group.setHidden(true);
```

*Mengapa ini penting*: Menetapkan `Hidden` ke `true` menandai grup sebagai tidak terlihat di UI Word. Data shape tetap berada dalam file, memungkinkan Anda menampilkannya kembali secara programatis nanti jika diperlukan.

## Step 5: Save the document to disk

Akhirnya, simpan dokumen ke lokasi pilihan Anda. File tersebut akan berisi grup shape yang tersembunyi.

```java
// Step 5: Save the document with the group shape
String outputPath = "output/GroupShapeExample.docx";
doc.save(outputPath);
System.out.println("Document saved to " + outputPath);
```

*Mengapa ini penting*: Menyimpan menyelesaikan semua perubahan. Folder `output` harus ada atau Anda dapat membuatnya secara programatis dengan `new File("output").mkdirs();`.

## Full, runnable example

Menggabungkan semuanya, berikut adalah program Java yang berdiri sendiri dan dapat Anda kompilasi serta jalankan langsung.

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

**Expected output**

Saat Anda membuka `GroupShapeExample.docx` di Microsoft Word, dokumen akan tampak sepenuhnya kosong karena grup shape disembunyikan. Jika Anda memeriksa file dengan “Selection Pane” Word (`Home → Editing → Select → Selection Pane…`), Anda akan melihat sebuah grup tersembunyi bernama “GroupShape”. Menghilangkan centang pada ikon mata akan menampilkan persegi panjang tersebut.

## Common questions and edge‑case handling

| Question | Answer |
|----------|--------|
| *Apakah saya dapat menampilkan kembali grup nanti?* | Ya. Ambil grup melalui `doc.getChildNodes(NodeType.GROUP_SHAPE, true)` dan panggil `setHidden(false)`. |
| *Bagaimana jika saya membutuhkan beberapa shape dalam grup yang sama?* | Panggil `group.appendChild(otherShape)` untuk setiap shape tambahan. Semua anak akan berbagi visibilitas dan transformasi grup. |
| *Apakah flag tersembunyi memengaruhi pencetakan?* | Shape yang disembunyikan **tidak** dicetak secara default, sesuai perilaku Word. |
| *Apakah ada dampak kinerja ketika banyak grup tersembunyi ada?* | Minimal. Node tersembunyi tetap menjadi bagian dari pohon dokumen, tetapi tidak meningkatkan waktu render secara signifikan. |
| *Bisakah saya mengatur properti lain (misalnya, rotasi) pada grup?* | Tentu saja. Gunakan `group.setRotation(double angle)` atau `group.setLeft(double x)`, `group.setTop(double y)` untuk memindahkan atau memutar seluruh grup. |

## Pro tips

- **Gunakan nama yang deskriptif**: Beri nama yang bermakna pada grup (`group.setName("LogoGroup")`) agar pengambilan kembali nanti lebih mudah.  
- **Sembunyikan/tampilkan secara batch**: Jika Anda perlu mengubah visibilitas beberapa grup, lakukan loop dan set `Hidden` dalam satu pass untuk mengurangi panggilan API.  
- **Kombinasikan dengan bookmark**: Pasangkan grup tersembunyi dengan bookmark untuk membuat templat interaktif yang dapat ditampilkan secara programatis berdasarkan input pengguna.  

## Next steps

Sekarang Anda telah menguasai **membuat dokumen word kosong**, **cara mengelompokkan shape**, dan **cara menyembunyikan shape**, Anda dapat menjelajahi:

- Menambahkan gambar ke grup shape (`ShapeType.IMAGE`).  
- Menerapkan border dan warna isi pada shape untuk visual yang lebih kaya.  
- Menggunakan **Selection Pane** secara programatis untuk menampilkan semua objek tersembunyi.  
- Mengonversi `.docx` yang dihasilkan ke PDF sambil mempertahankan elemen tersembunyi (gunakan `doc.save("output.pdf")`).  

Ekstensi ini memungkinkan Anda membangun templat dokumen yang canggih, generator laporan otomatis, dan komponen UI berbasis Word yang dinamis.

---

*Anda telah belajar cara membuat dokumen Word kosong, mengelompokkan objek gambar, menyembunyikannya, dan menyimpan file menggunakan Java. Silakan sesuaikan kode untuk skenario otomatisasi Anda sendiri, dan bagikan hasilnya di kolom komentar!*

## What Should You Learn Next?

Tutorial berikut mencakup topik yang sangat terkait dan membangun di atas teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Cara membuat dokumen Word kosong dan mengelompokkan shape di Java](/words/english/java/images-shapes/how-to-create-a-blank-word-document-and-group-shapes-in-java/)
- [Cara membuat dan menyisipkan shape elips dan persegi panjang di dalam grup shape dalam dokumen Word menggunakan Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Buat dokumen Word secara programatis, tambahkan dan sembunyikan shape di Java menggunakan Aspose.Words](/words/english/java/images-shapes/create-word-document-programmatically-and-add-a-shape-in-jav/)