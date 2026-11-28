---
category: general
date: 2026-11-28
description: Pelajari cara membuat diagram lingkaran di Word menggunakan Aspose.Words,
  menambahkan garis penghubung ke diagram, dan sepenuhnya menyesuaikan diagram dalam
  dokumen Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: id
lastmod: 2026-11-28
og_description: Buat diagram lingkaran di Word dengan cepat menggunakan Aspose.Words.
  Panduan ini menunjukkan cara menambahkan garis penunjuk ke diagram dan menyesuaikan
  hasilnya dalam dokumen Word.
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: Buat diagram lingkaran di Word dengan Aspose.Words
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  headline: Create pie chart in Word with Aspose.Words
  type: TechArticle
- description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  name: Create pie chart in Word with Aspose.Words
  steps:
  - name: – Create a new blank document
    text: First, instantiate a `Document` object and a `DocumentBuilder`. The builder
      gives you a fluent API for inserting content.
  - name: – Insert the pie chart into the Word document
    text: Aspose.Words provides `InsertChart` which creates a chart of the requested
      type and size. Here we ask for a **Pie** chart that is 400 × 300 points.
  - name: – Access the chart’s data series
    text: A pie chart contains a single data series by default. You retrieve it through
      the `Series` collection, which allows you to modify slice behavior and label
      options.
  - name: – Customize the series – explode slices and add leader lines
    text: 'Now we apply three common customizations:'
  - name: – Save the document containing the chart
    text: Finally, write the document to disk. The file can be opened in Microsoft
      Word, Google Docs, or any compatible viewer.
  - name: Add data to the pie series
    text: 'By default the chart contains placeholder data. Replace it with real values:'
  - name: Change chart size dynamically
    text: 'If the document layout requires a different size, adjust the dimensions
      when you call `InsertChart`:'
  - name: Use a doughnut chart instead of a pie
    text: 'Switch the chart type and keep the same series customizations:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Chart
- Word automation
title: Buat diagram lingkaran di Word dengan Aspose.Words
url: /id/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Membuat diagram lingkaran (pie chart) di Word dengan Aspose.Words

Jika Anda perlu **membuat diagram lingkaran di Word**, panduan ini menunjukkan langkah‑langkah tepat untuk menghasilkan diagram yang tampak profesional langsung dari C#. Anda juga akan belajar cara **menambahkan garis pemimpin ke diagram**, yang meningkatkan keterbacaan label, serta melihat cara menyematkan diagram ke dalam dokumen Word.

Membuat diagram dalam file Word sering terasa seperti proses multi‑langkah, tetapi Aspose.Words menyederhanakan kompleksitasnya. Pada akhir tutorial ini Anda akan dapat **membuat diagram di dokumen Word** secara programatis, menyesuaikan tampilannya, dan menyimpan hasilnya sebagai file .docx yang siap didistribusikan.

## Prasyarat

Sebelum Anda mulai, pastikan Anda memiliki:

* .NET 6.0 (atau lebih baru) terpasang – Aspose.Words mendukung .NET Standard 2.0 ke atas.
* Salinan berlisensi **Aspose.Words for .NET** (versi percobaan gratis dapat digunakan untuk percobaan).
* IDE seperti Visual Studio 2022 atau Visual Studio Code.

Tidak ada paket NuGet tambahan yang diperlukan selain `Aspose.Words`.

## Cara membuat diagram lingkaran di Word

Alur kerja inti terdiri dari empat langkah logis: membuat dokumen, menyisipkan diagram lingkaran, memformat seri, dan menyimpan file. Setiap langkah dijelaskan di bawah ini.

### Langkah 1 – Membuat dokumen kosong baru

Pertama, buat objek `Document` dan `DocumentBuilder`. Builder memberikan API yang fluida untuk menyisipkan konten.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Mengapa ini penting*: `Document` mewakili wadah yang akan menampung diagram, sementara `DocumentBuilder` melacak titik penyisipan. Memulai dengan dokumen bersih memastikan diagram muncul di halaman pertama.

### Langkah 2 – Menyisipkan diagram lingkaran ke dalam dokumen Word

Aspose.Words menyediakan `InsertChart` yang membuat diagram dengan tipe dan ukuran yang diminta. Di sini kita meminta diagram **Pie** dengan ukuran 400 × 300 poin.

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Mengapa ini penting*: `InsertChart` secara otomatis menambahkan paragraf baru, menempatkan diagram di dalamnya, dan mengembalikan objek `Chart` yang dapat Anda sesuaikan lebih lanjut. Diagram kini menjadi bagian dari lapisan gambar dokumen Word.

### Langkah 3 – Mengakses seri data diagram

Diagram lingkaran secara default berisi satu seri data. Anda dapat mengambilnya melalui koleksi `Series`, yang memungkinkan Anda memodifikasi perilaku irisan dan opsi label.

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Mengapa ini penting*: Objek `ChartSeries` mengekspos properti yang mengontrol aspek visual seperti ledakan irisan, ukuran lubang donat, dan garis pemimpin. Menyesuaikan properti ini menyesuaikan diagram dengan gaya pelaporan Anda.

### Langkah 4 – Menyesuaikan seri – meledakkan irisan dan menambahkan garis pemimpin

Sekarang kami menerapkan tiga penyesuaian umum:

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Mengapa ini penting*:  

* **Melebarkan irisan** menarik perhatian ke setiap segmen, berguna dalam presentasi.  
* **DoughnutHoleSize** hanya relevan untuk diagram donat, tetapi properti ini dipertahankan untuk kelengkapan.  
* **ShowLeaderLines** (langkah **menambahkan garis pemimpin ke diagram**) membuat garis label terlihat, mencegah tumpang tindih ketika label irisan panjang.

### Langkah 5 – Menyimpan dokumen yang berisi diagram

Akhirnya, tulis dokumen ke disk. File dapat dibuka di Microsoft Word, Google Docs, atau penampil kompatibel lainnya.

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

Saat Anda membuka `PieChart.docx`, Anda akan melihat diagram lingkaran dengan irisan yang meledak dan garis pemimpin yang jelas menghubungkan setiap label ke irisan masing‑masing.

## Membuat diagram di dokumen Word – skenario alternatif

Berikut beberapa variasi yang mungkin Anda temui saat **membuat diagram di dokumen Word** untuk kebutuhan bisnis yang berbeda.

### Menambahkan data ke seri lingkaran

Secara default diagram berisi data placeholder. Ganti dengan nilai nyata:

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### Mengubah ukuran diagram secara dinamis

Jika tata letak dokumen memerlukan ukuran berbeda, sesuaikan dimensi saat memanggil `InsertChart`:

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### Menggunakan diagram donat alih‑alih lingkaran

Ubah tipe diagram dan pertahankan penyesuaian seri yang sama:

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

Meskipun fokus utama tutorial ini adalah **membuat diagram lingkaran di Word**, pola yang sama berlaku untuk tipe diagram lain yang didukung oleh Aspose.Words.

## Output yang diharapkan

Menjalankan program lengkap menghasilkan file `PieChart.docx`. Membuka file tersebut menampilkan:

* Satu halaman berisi diagram lingkaran yang terpusat.
* Setiap irisan meledak ke luar sebesar 15 %.
* Garis pemimpin digambar dari setiap label data ke irisan masing‑masing.
* Tidak ada lubang donat (karena tipe diagram adalah Pie).

Hasil visual ini sesuai dengan standar laporan bisnis umum dan dapat disalin, diubah ukurannya, atau ditata lebih lanjut di dalam Word.

## Kode sumber lengkap

Berikut contoh lengkap yang siap dijalankan dan mencakup setiap langkah yang dijelaskan di atas.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

class Program
{
    static void Main()
    {
        // 1️⃣ Create a new blank document and a DocumentBuilder
        Document document = new Document();
        DocumentBuilder builder = new DocumentBuilder(document);

        // 2️⃣ Insert a Pie chart with the desired size
        Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);

        // 3️⃣ Access the first series of the chart (the data series)
        ChartSeries pieSeries = pieChart.Series[0];

        // 4️⃣ Apply formatting to the series
        pieSeries.PieSliceExplosion = 15;   // explode each slice by 15 %
        pieSeries.DoughnutHoleSize = 30;    // ignored for Pie, kept for completeness
        pieSeries.ShowLeaderLines = true;   // **add leader lines to chart**

        // Optional: replace placeholder data with real values
        pieSeries.DataLabelCollection.ShowCategoryName = true;
        pieSeries.DataLabelCollection.ShowValue = true;
        pieSeries.Clear();
        pieSeries.Add(40, "Apples");
        pieSeries.Add(30, "Bananas");
        pieSeries.Add(30, "Cherries");

        // 5️⃣ Save the document containing the chart
        document.Save("PieChart.docx");
    }
}
```

> **Tip:** Jika Anda menemukan pengecualian lisensi, pastikan untuk menerapkan lisensi Aspose.Words Anda sebelum membuat objek `Document`:

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## Kesimpulan

Anda kini tahu cara **membuat diagram lingkaran di Word** secara programatis dengan Aspose.Words, cara **menambahkan garis pemimpin ke diagram**, dan cara menyematkan hasilnya ke dalam dokumen Word. Pendekatan yang sama memungkinkan Anda **membuat diagram di dokumen Word** untuk tipe diagram lain, menyesuaikan data, dan menyempurnakan properti visual.

Dari sini Anda dapat mengeksplorasi:

* Menambahkan judul dan


## Apa yang Harus Anda Pelajari Selanjutnya?


Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [How to create pie chart in a Word document with Aspose.Words](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [Create pie chart Word document with Aspose.Words](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [How to add a pie chart to a Word document using Java](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}