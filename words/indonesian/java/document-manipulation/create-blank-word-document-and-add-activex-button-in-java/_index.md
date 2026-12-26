---
category: general
date: 2026-12-20
description: Create blank Word document in Java with Aspose.Words and learn how to
  insert an ActiveX command button, set button dimensions, and save the file.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: id
lastmod: 2026-12-20
og_description: Buat dokumen Word kosong di Java menggunakan Aspose.Words, lalu sisipkan
  tombol perintah ActiveX, atur dimensinya, dan simpan hasilnya.
og_image_alt: Blank Word document with an inserted ActiveX command button created
  using Java
og_title: Buat dokumen Word kosong dan tambahkan tombol ActiveX dalam Java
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
url: /id/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Buat dokumen Word kosong dan tambahkan tombol ActiveX di Java

Jika Anda perlu **membuat dokumen Word kosong** di Java, panduan ini menunjukkan cara melakukannya menggunakan Aspose.Words. Anda juga akan belajar **cara menyisipkan tombol ActiveX**, mengonfigurasi ukurannya, dan menyimpan file akhir. Langkah-langkah ini bekerja dengan JDK terbaru apa pun dan versi percobaan gratis Aspose.Words untuk Java.

Membuat file Word secara programatis menyelamatkan Anda dari pemformatan manual dan memungkinkan pembuatan laporan otomatis. Pada akhir tutorial ini Anda akan memiliki file `.docx` yang berisi tombol perintah ActiveX berlabel “Click Me”.

## Prasyarat

- Java 17 atau yang lebih baru terpasang
- Maven atau Gradle untuk manajemen dependensi
- Lisensi Aspose.Words untuk Java (atau versi evaluasi)  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- Pengetahuan dasar pemrograman Java

> **Tip pro:** Saat Anda menjalankan contoh untuk pertama kalinya, Aspose.Words menulis file lisensi sementara. Simpan file tersebut di samping JAR yang telah Anda kompilasi untuk menghindari peringatan evaluasi.

## Buat dokumen Word kosong dengan Aspose.Words

Langkah pertama adalah menginstansiasi objek `Document`. `Document` kosong mewakili file Word baru yang tidak berisi paragraf, tabel, atau elemen lain.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` menyediakan API yang fluently untuk menambahkan konten, menyisipkan kontrol, dan menavigasi pohon dokumen. Pada titik ini file masih berada di memori; belum ada yang ditulis ke disk.

## Cara menyisipkan tombol ActiveX ke dalam dokumen Word

Aspose.Words mengekspos kelas `Forms2OleControl` untuk bekerja dengan kontrol ActiveX legacy. Pemanggilan berikut membuat kontrol **CommandButton** dan menempatkan kursor pada titik sisipan.

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

Metode `insertForms2OleControl` mengembalikan handle yang dapat Anda konfigurasikan sebelum dokumen disimpan. Inilah inti dari **cara menyisipkan tombol activex** ke dalam file Word menggunakan Java.

## Cara mengatur dimensi tombol

Tombol yang terlalu kecil atau tidak sejajar terlihat tidak profesional. Anda dapat menyesuaikan lebar, tinggi, dan koordinatnya melalui properti kontrol.

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

Keempat baris ini menjawab **cara mengatur dimensi tombol** secara andal. Nilai-nilai tersebut dinyatakan dalam poin (1 pt = 1/72 inci), yang sesuai dengan sistem pengukuran internal Word.

## Atur caption tombol

Teks yang muncul pada tombol dikendalikan oleh properti `Caption`. Menetapkan label yang jelas meningkatkan kegunaan.

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

Anda dapat mengganti `"Click Me"` dengan string apa pun yang sesuai dengan aplikasi Anda, seperti `"Submit"` atau `"Generate Report"`.

## Simpan dan verifikasi file Word

Akhirnya, simpan dokumen ke disk. File akan berisi halaman kosong dan tombol ActiveX yang baru disisipkan.

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

Setelah menjalankan program, buka `output/CommandButton.docx` di Microsoft Word. Anda akan melihat satu halaman dengan tombol yang diposisikan pada koordinat yang Anda tentukan. Mengklik tombol di Word akan memicu perilaku default ActiveX (yang biasanya tidak melakukan apa‑apa kecuali Anda melampirkan makro).

### Output yang diharapkan

- Sebuah file bernama `CommandButton.docx` yang terletak di folder `output`.
- Dokumen berisi satu halaman kosong.
- Sebuah **CommandButton** ActiveX ditampilkan pada (100 pt, 150 pt) dengan ukuran 120 pt × 30 pt dan caption “Click Me”.

## Contoh lengkap yang dapat dijalankan

Berikut adalah file sumber lengkap yang dapat Anda salin ke IDE Anda. Semua impor yang diperlukan sudah termasuk, dan kode mengikuti struktur langkah‑demi‑langkah yang dijelaskan di atas.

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

## Pertanyaan umum dan kasus tepi

| Pertanyaan | Jawaban |
|------------|---------|
| **Apakah tombol akan berfungsi di semua versi Word?** | CommandButton adalah kontrol ActiveX legacy yang didukung oleh versi desktop Word di Windows. Itu tidak muncul di Word untuk macOS atau Word Online. |
| **Bisakah saya menambahkan makro penangan klik secara programatis?** | Aspose.Words tidak menyematkan kode VBA. Anda harus menambahkan makro secara manual atau melalui model objek Word setelah dokumen dihasilkan. |
| **Bagaimana jika saya membutuhkan tipe kontrol yang berbeda?** | Ganti `Forms2OleControlType.COMMAND_BUTTON` dengan nilai enum lain, seperti `CHECK_BOX` atau `OPTION_BUTTON`. |
| **Bagaimana cara mengubah font atau warna tombol?** | Gunakan metode `setFontName`, `setFontSize`, dan `setForeColor` pada objek `Forms2OleControl`. |
| **Apakah ada cara untuk menyisipkan tombol ke dalam dokumen yang sudah ada?** | Muat file yang ada dengan `new Document("Existing.docx")` dan kemudian ikuti langkah penyisipan yang sama. |

## Langkah selanjutnya

- Jelajahi teknik **create word document java** untuk menambahkan tabel, gambar, dan teks bergaya.
- Gabungkan tombol dengan makro VBA untuk melakukan aksi khusus ketika pengguna mengkliknya.
- Gunakan fitur mail‑merge Aspose.Words untuk menghasilkan surat pribadi yang menyertakan kontrol ActiveX.
- Untuk solusi lintas‑platform, pertimbangkan menggunakan Content Controls (`StructuredDocumentTag`) alih-alih ActiveX, yang didukung di Word untuk web.

---

Dengan mengikuti tutorial ini Anda kini tahu cara **membuat dokumen Word kosong**, **menyisipkan tombol perintah ActiveX**, dan **mengatur dimensi tombol** menggunakan Java. Pendekatan ini bekerja dengan JDK terbaru apa pun dan memberi Anda kontrol programatik penuh atas file Word, memungkinkan pembuatan dokumen otomatis untuk laporan, formulir, dan templat interaktif.

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang terkait erat yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan menjelajahi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Buat dokumen Word kosong dan tambahkan tombol ActiveX (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [Cara menyisipkan tombol perintah dalam dokumen Word menggunakan Java](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [Cara membuat dokumen Word kosong dengan Aspose.Words untuk Java](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}