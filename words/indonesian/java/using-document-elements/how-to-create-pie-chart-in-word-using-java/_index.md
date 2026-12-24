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
language: id
lastmod: 2026-12-20
og_description: How to create pie chart in Word using Java. This tutorial walks you
  through inserting and formatting a pie chart with Aspose.Words, including exploding
  a slice.
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: Buat diagram lingkaran di Word dengan Java – panduan langkah demi langkah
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
title: Cara membuat diagram lingkaran di Word menggunakan Java
url: /id/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara membuat diagram lingkaran di Word menggunakan Java

Membuat diagram lingkaran di Word menggunakan Java adalah kebutuhan umum ketika Anda menghasilkan laporan atau dasbor secara programatis. Dalam tutorial ini Anda akan belajar cara menyisipkan diagram lingkaran ke dalam dokumen Word dengan **Aspose.Words for Java**, memformatnya, dan menekankan sebuah irisan dengan mengatur jarak ledakan.

Anda akan mendapatkan file `.docx` yang berisi diagram lingkaran yang sepenuhnya bergaya, siap dibuka di Microsoft Word atau penampil kompatibel lainnya. Tidak diperlukan penyuntingan manual setelah kode dijalankan. Panduan ini mengasumsikan Anda memiliki pengetahuan dasar Java dan versi terbaru Aspose.Words (24.10 atau lebih baru) terpasang.

## Apa yang Anda butuhkan

* Java 17 (atau JDK yang didukung)
* Aspose.Words for Java 24.10+ – metode `setExplosion` ditambahkan pada rilis ini
* IDE atau alat build (Maven/Gradle) untuk mengelola JAR Aspose.Words
* Izin menulis ke direktori output tempat file Word akan disimpan

## Langkah 1: Siapkan Aspose.Words untuk Java

Tambahkan dependensi Aspose.Words ke proyek Anda. Jika Anda menggunakan Maven, sertakan potongan berikut dalam `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

Untuk Gradle, tambahkan:

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

Setelah perpustakaan berada di classpath, Anda dapat mengimpor kelas yang diperlukan:

```java
import com.aspose.words.*;
```

> **Pro tip:** Simpan JAR Aspose.Words di classpath Anda saat runtime; jika tidak, kelas `DocumentBuilder` dan `Chart` tidak akan ditemukan.

## Langkah 2: Buat dokumen Word kosong

Objek `Document` mewakili seluruh paket `.docx`. Memulai dengan dokumen kosong memberi Anda kontrol penuh atas konten yang Anda tambahkan.

```java
// Create a new blank document
Document document = new Document();
```

Konstruktor `Document` membuat representasi dalam memori dari file Word. Tidak ada I/O file pada tahap ini, sehingga operasi cepat dan aman.

## Langkah 3: Dapatkan DocumentBuilder untuk menambahkan konten

`DocumentBuilder` adalah API utama untuk menyisipkan teks, tabel, dan diagram. Ia berfungsi seperti kursor yang melintasi dokumen.

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

Builder secara otomatis diposisikan di awal bagian pertama, siap untuk perintah penyisipan berikutnya.

## Langkah 4: Sisipkan diagram lingkaran dengan ukuran tertentu

Aspose.Words menyediakan metode `insertChart`, yang membuat diagram dengan `ChartType` yang diminta. Metode ini mengembalikan objek `Chart` yang dapat Anda sesuaikan lebih lanjut.

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*Mengapa ukuran ini?* Lebar 400 pt (~5,5 in) dan tinggi 300 pt (~4,2 in) menghasilkan diagram yang nyaman muat pada halaman A4 atau Letter standar tanpa memerlukan skala tambahan.

## Langkah 5: Tekankan sebuah irisan dengan mengatur jarak ledakannya

Properti `Explosion` menarik sebuah irisan menjauh dari pusat diagram, menarik perhatian pembaca ke segmen tersebut. Fitur ini diperkenalkan di Aspose.Words 24.10, jadi pastikan Anda menggunakan versi tersebut atau yang lebih baru.

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*Cara kerjanya:* `getSeries()` mengembalikan koleksi seri data; diagram lingkaran biasanya memiliki satu seri. `setExplosion(15)` memindahkan irisan sejauh 15 pt ke luar, menciptakan sorotan visual.

### Opsi pemformatan tambahan (opsional)

Anda dapat menyesuaikan diagram lebih lanjut dengan mengakses objek `ChartData` dan `ChartTitle`:

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

Pemanggilan ini tidak diperlukan untuk skenario dasar "cara membuat diagram lingkaran di word" tetapi menunjukkan fleksibilitas **API diagram dokumen Word**.

## Langkah 6: Simpan dokumen yang berisi diagram lingkaran yang diformat

Akhirnya, tulis dokumen ke disk. Pilih lokasi yang dapat ditulis oleh proses Java Anda.

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

Saat Anda membuka `PieChart.docx` di Microsoft Word, Anda akan melihat diagram lingkaran dengan irisan pertama meledak sebesar 15 pt, judul, dan label data jika Anda menambahkannya.

## Verifikasi hasil

1. Buka file yang dihasilkan di Word.  
2. Pastikan diagram muncul dengan ukuran yang diharapkan (≈5,5 × 4,2 inci).  
3. Periksa bahwa irisan pertama terpisah secara jelas dari yang lain (efek ledakan).  
4. Jika Anda menambahkan judul atau label data, verifikasi bahwa mereka ditampilkan dengan benar.

Jika diagram tidak muncul atau irisan tidak meledak, periksa kembali bahwa Anda menggunakan Aspose.Words 24.10+ dan bahwa pemanggilan `setExplosion` dijalankan setelah diagram dibuat.

## Kesalahan umum dan cara menghindarinya

| Masalah | Mengapa terjadi | Solusi |
|-------|----------------|-----|
| `NoSuchMethodError` for `setExplosion` | Menggunakan versi Aspose.Words yang lebih lama | Upgrade ke 24.10 atau lebih baru |
| Chart appears blank | Tidak ada seri data yang ditambahkan atau seri kosong | Isi seri dengan setidaknya satu titik data sebelum memanggil `setExplosion` |
| File not found on save | Direktori output tidak ada atau tidak memiliki izin menulis | Buat direktori (`new File("output").mkdirs()`) atau pilih jalur yang dapat ditulis |
| Chart size is too large for the page | Lebar/tinggi melebihi margin halaman | Kurangi dimensi (mis., 350 × 250 pt) atau sesuaikan margin halaman |

## Contoh lengkap yang dapat dijalankan



## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang terkait erat yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber daya mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Cara meledakkan irisan diagram lingkaran di Java – tutorial diagram Aspose.Words](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [Cara membuat diagram lingkaran di Word dan menyimpan docx sebagai PDF](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [Cara menyisipkan diagram lingkaran ke dalam dokumen Word menggunakan Java](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}