---
category: general
date: 2026-11-28
description: Sisipkan bentuk menggunakan DocumentBuilder di C# untuk membuat bentuk
  yang dikelompokkan dalam file DOCX. Ikuti panduan Aspose.Words langkah demi langkah
  dengan kode lengkap.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: id
lastmod: 2026-11-28
og_description: Masukkan bentuk menggunakan DocumentBuilder di C# untuk membuat bentuk
  persegi panjang yang dikelompokkan dalam file DOCX. Pelajari kode lengkapnya, mengapa
  setiap langkah penting, dan cara mengembangkannya.
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: Menyisipkan bentuk menggunakan DocumentBuilder di C# – panduan lengkap
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  headline: How to insert shape using DocumentBuilder in C#
  type: TechArticle
- description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  name: How to insert shape using DocumentBuilder in C#
  steps:
  - name: Expected output
    text: 'Running the program creates `GroupShape.docx`. Opening the file shows:'
  - name: Adding more shapes
    text: 'You can append additional shapes (e.g., `ShapeType.Ellipse`) to the same
      `GroupShape`:'
  - name: Changing group positioning
    text: 'After adding all child shapes, you might want to move the entire group:'
  - name: Using other shape types
    text: Aspose.Words supports many `ShapeType` values, such as `ShapeType.Line`,
      `ShapeType.Arrow`, `ShapeType.Picture`. Replace `ShapeType.Rectangle` with any
      other enum member to get different visuals.
  type: HowTo
tags:
- Aspose.Words
- C#
- DocumentBuilder
- Shapes
title: Cara menyisipkan bentuk menggunakan DocumentBuilder di C#
url: /id/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menyisipkan shape menggunakan DocumentBuilder di C#

Jika Anda perlu **menyisipkan shape menggunakan DocumentBuilder** dalam file .docx, tutorial ini menunjukkan secara tepat cara melakukannya dengan Aspose.Words untuk .NET. Baik Anda membuat kontrak, laporan, atau diagram khusus, Anda akan belajar membuat grup shape, menambahkan persegi panjang, dan menyimpan hasilnya—semua dalam beberapa baris kode C# yang singkat.

Bekerja dengan shape menjadi mudah setelah Anda memahami hubungan antara **DocumentBuilder**, **GroupShape**, dan objek **Rectangle shape** individu. Pada akhir panduan ini Anda akan memiliki potongan kode yang dapat digunakan kembali, mengetahui mengapa setiap pemanggilan diperlukan, dan siap menyesuaikan pola ini untuk tipe shape lainnya.

## Prasyarat

Sebelum memulai, pastikan Anda memiliki:

* .NET 6.0 (atau lebih baru) terpasang.
* Lisensi Aspose.Words untuk .NET yang valid atau lisensi evaluasi sementara.
* Pengetahuan dasar tentang C# dan Visual Studio (atau IDE lain yang Anda sukai).

Tidak ada paket NuGet tambahan yang diperlukan selain `Aspose.Words`.

## Apa yang dibahas dalam tutorial ini

* Membuat `Document` kosong dan `DocumentBuilder`.
* Menyisipkan **group shape** yang berfungsi sebagai kontainer.
* Menambahkan **rectangle shape** ke dalam kontainer.
* Menyimpan dokumen ke disk.
* Memperluas pola ke tipe shape lain.

Anda akan melihat program lengkap yang dapat dijalankan serta diskusi singkat tentang tujuan setiap langkah.

## Langkah 1: Siapkan proyek dan impor namespace

Buat proyek konsol baru dan tambahkan referensi Aspose.Words:

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

Di `Program.cs` impor namespace yang diperlukan:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

Namespace ini memberi Anda akses ke `Document`, `DocumentBuilder`, dan kelas‑kelas terkait shape yang dibutuhkan untuk **penyisipan shape C#**.

## Langkah 2: Inisialisasi dokumen dan DocumentBuilder

Hal pertama yang Anda lakukan ketika ingin **menyisipkan shape menggunakan DocumentBuilder** adalah membuat `Document` kosong dan mengaitkan `DocumentBuilder` padanya. Builder menyediakan metode fluently untuk menambahkan konten, termasuk shape.

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Mengapa ini penting*: `Document` mewakili seluruh file Word di memori. `DocumentBuilder` adalah API utama untuk mengisi dokumen tersebut. Tanpa builder Anda tidak dapat memanggil `InsertShape` atau `InsertGroupShape`.

## Langkah 3: Sisipkan group shape sebagai kontainer

Sebuah **group shape** mengelompokkan beberapa objek gambar sehingga mereka bergerak dan berskala bersama. Ini berguna untuk diagram komposit atau ketika Anda ingin memperlakukan beberapa shape sebagai satu unit.

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` mengembalikan objek `GroupShape` yang ditempatkan pada lokasi kursor saat ini. Anda dapat menyesuaikan ukuran, posisi, atau rotasinya kemudian.

## Langkah 4: Sisipkan rectangle shape dan tambahkan ke grup

Sekarang kita menambahkan **rectangle shape**—salah satu tipe shape paling umum. Anda dapat mengganti `ShapeType.RECTANGLE` dengan `ShapeType` lain (misalnya `ELLIPSE`, `POLYLINE`) untuk membuat grafik yang berbeda.

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*Mengapa kita menggunakan `AppendChild`*: Persegi panjang dibuat di story utama dokumen, tetapi kita ingin shape tersebut menjadi bagian dari grup. `AppendChild` memindahkan persegi panjang ke dalam koleksi internal grup, memastikan ia mewarisi transformasi grup.

Anda juga dapat mengatur warna isi, gaya garis, atau teks di dalam persegi panjang:

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

Pengaturan opsional ini memperlihatkan cara menyesuaikan tampilan shape.

## Langkah 5: Simpan dokumen

Akhirnya, persistenkan dokumen ke disk. Metode `Save` secara otomatis menulis file DOCX, termasuk semua shape yang dikelompokkan.

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

Saat Anda membuka file yang dihasilkan di Microsoft Word, Anda akan melihat satu objek grup yang berisi persegi panjang biru muda berlabel “Demo”.

## Contoh lengkap yang dapat dijalankan

Berikut adalah program lengkap yang dapat Anda salin, tempel, dan jalankan. Program ini mencakup semua langkah di atas serta beberapa komentar berguna.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ShapeDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Create a new blank document and a DocumentBuilder
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // 2️⃣ Insert a group shape that will serve as a container
            GroupShape groupShape = builder.InsertGroupShape();

            // 3️⃣ Insert a rectangle shape (100 pt wide, 50 pt tall)
            Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            // Optional styling
            rectangle.FillColor = System.Drawing.Color.LightBlue;
            rectangle.Line.Color = System.Drawing.Color.DarkBlue;
            rectangle.TextPath.Text = "Demo";
            rectangle.TextPath.FontFamily = "Arial";

            // 4️⃣ Add the rectangle to the group so it moves with the container
            groupShape.AppendChild(rectangle);

            // 5️⃣ Save the document to the output folder
            string outputPath = "GroupShape.docx";
            doc.Save(outputPath);
            Console.WriteLine($"Document saved as {outputPath}");
        }
    }
}
```

### Output yang diharapkan

Menjalankan program akan membuat `GroupShape.docx`. Membuka file tersebut menampilkan:

* Satu **group shape** yang berisi satu **rectangle shape**.
* Persegi panjang berukuran 100 pt × 50 pt, berisi warna biru muda, dengan batas biru tua dan teks “Demo”.
* Grup dapat dipilih secara keseluruhan dan diubah ukurannya atau diputar, yang memengaruhi persegi panjang secara seragam.

## Memperluas pola

### Menambahkan lebih banyak shape

Anda dapat menambahkan shape tambahan (misalnya `ShapeType.Ellipse`) ke `GroupShape` yang sama:

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### Mengubah posisi grup

Setelah menambahkan semua shape anak, Anda mungkin ingin memindahkan seluruh grup:

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### Menggunakan tipe shape lain

Aspose.Words mendukung banyak nilai `ShapeType`, seperti `ShapeType.Line`, `ShapeType.Arrow`, `ShapeType.Picture`. Ganti `ShapeType.Rectangle` dengan anggota enum lain untuk mendapatkan visual yang berbeda.

## Kesalahan umum dan tips profesional

| Masalah | Mengapa terjadi | Solusi |
|---------|-----------------|--------|
| Shape muncul di halaman yang salah | Kursor builder dipindahkan sebelum menyisipkan grup | Panggil `builder.MoveToDocumentEnd()` atau atur `builder.CurrentParagraph` sebelum `InsertGroupShape`. |
| Grup tidak berisi shape | Anda memanggil `InsertShape` setelah grup tetapi lupa `AppendChild` | Selalu gunakan `groupShape.AppendChild(shape)` untuk melampirkan shape ke grup. |
| File yang disimpan rusak | Lisensi tidak diterapkan sehingga watermark evaluasi memotong file | Terapkan lisensi yang valid (`License license = new License(); license.SetLicense("Aspose.Words.lic");`). |

## Kesimpulan

Anda kini tahu cara **menyisipkan shape menggunakan DocumentBuilder** untuk membangun grafik bergrup dalam dokumen Word dengan C#. Solusi lengkap membuat `GroupShape`, menambahkan `Rectangle shape`, menyesuaikan tampilannya, dan menyimpan file. Dari sini Anda dapat bereksperimen dengan tipe shape lain, beberapa grup, atau penempatan dinamis sesuai kebutuhan pembuatan dokumen Anda.

---

*Langkah selanjutnya*: Jelajahi transformasi **group shape** (rotasi, skala), sematkan **gambar** di dalam grup, atau buat diagram alur dengan menggabungkan beberapa shape. Semua ini dibangun di atas dasar **Aspose.Words DocumentBuilder** yang sama seperti yang ditunjukkan di sini.

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang dapat dijalankan dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [Insert Content Using DocumentBuilder in Aspose.Words for .NET](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}