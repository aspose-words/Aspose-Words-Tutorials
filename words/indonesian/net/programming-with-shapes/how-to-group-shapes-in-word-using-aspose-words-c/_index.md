---
category: general
date: 2026-12-01
description: Pelajari cara mengelompokkan bentuk di Word dengan Aspose.Words C#. Panduan
  langkah demi langkah ini mencakup pembuatan bentuk, pengelompokan, dan penyimpanan
  dokumen.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: id
lastmod: 2026-12-01
og_description: Cara mengelompokkan bentuk di Word menggunakan Aspose.Words C#. Ikuti
  tutorial ini untuk membuat persegi panjang, lingkaran, dan mengelompokkannya secara
  programatis.
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: Cara mengelompokkan bentuk di Word dengan Aspose.Words – panduan lengkap
  C#
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  headline: How to group shapes in Word using Aspose.Words C#
  type: TechArticle
- description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  name: How to group shapes in Word using Aspose.Words C#
  steps:
  - name: 3.1 Rectangle shape
    text: '```csharp // Create a rectangle with explicit size Shape rectangle = new
      Shape(doc, ShapeType.Rectangle) { Width = 200, // points; 1 point = 1/72 inch
      Height = 100, // Optional: give it a visible border and fill color StrokeColor
      = System.Drawing.Color.Black, FillColor = System.Drawing.Color.LightGr'
  - name: 3.2 Circle (ellipse) shape
    text: '```csharp // Create an ellipse that will look like a perfect circle because
      width == height Shape circle = new Shape(doc, ShapeType.Ellipse) { Width = 100,
      Height = 100, Left = 50, // Horizontal offset relative to the rectangle StrokeColor
      = System.Drawing.Color.DarkBlue, FillColor = System.Drawing.'
  - name: What the group does
    text: '* All child shapes move together when you drag the group in Word. * Resizing
      the group proportionally scales each child. * You can still access individual
      members via `group.GetChildNodes(NodeType.Shape, true)` if you need fine‑grained
      control later.'
  - name: Expected output
    text: 'Running the program prints a confirmation line such as:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Cara mengelompokkan bentuk di Word menggunakan Aspose.Words C#
url: /id/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara mengelompokkan bentuk di Word menggunakan Aspose.Words C#

Jika Anda perlu **cara mengelompokkan bentuk di Word** untuk laporan, selebaran, atau dokumen otomatis, panduan ini memberikan solusi siap‑jalankan. Menggunakan API Aspose.Words C# Anda dapat membuat kombinasi persegi panjang, elips, atau gambar khusus apa pun dan kemudian menggabungkannya menjadi satu bentuk grup yang berperilaku seperti satu unit.

Mengelompokkan bentuk menyederhanakan penempatan, pengubahan ukuran, dan penerapan format kolektif—tepat seperti yang Anda harapkan ketika secara manual memilih beberapa objek di UI Word. Pada bagian berikut kami akan menelusuri setiap langkah, menjelaskan mengapa setiap pemanggilan penting, dan menampilkan kode lengkap yang dapat dijalankan.

Anda juga akan melihat bagaimana fitur **pengelompokan bentuk Aspose.Words** terintegrasi dengan **API bentuk Word C#**, cara menggunakan **metode InsertGroupShape**, dan hal‑hal yang perlu dipertimbangkan untuk kasus tepi seperti grup bersarang atau format dokumen yang berbeda.

## Prasyarat

Sebelum memulai, pastikan Anda memiliki:

* .NET 6.0 (atau lebih baru) terpasang – Aspose.Words mendukung .NET Standard 2.0+.
* Lisensi Aspose.Words yang valid (atau kunci evaluasi gratis) untuk menghindari watermark.
* Visual Studio 2022 (atau IDE C# apa pun) untuk membangun dan menjalankan contoh.
* Familiaritas dasar dengan sintaks C# dan model objek Word.

Tidak ada paket NuGet tambahan yang diperlukan selain `Aspose.Words`.

## Langkah 1: Siapkan proyek dan impor namespace

Buat proyek konsol baru dan tambahkan paket Aspose.Words:

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

Kemudian buka `Program.cs` dan tambahkan direktif `using` yang diperlukan:

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

Namespace ini mengekspos **API bentuk Word C#** yang memungkinkan Anda membangun, menempatkan, dan mengelompokkan bentuk.

## Langkah 2: Buat dokumen kosong dan DocumentBuilder

`Document` mewakili file Word, sementara `DocumentBuilder` menyediakan antarmuka fluida untuk menyisipkan konten.

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Mengapa ini penting*: Builder melacak titik sisipan, sehingga bentuk apa pun yang Anda tambahkan akan muncul di posisi kursor saat ini.

## Langkah 3: Definisikan bentuk‑bentuk individual

### 3.1 Bentuk persegi panjang

```csharp
// Create a rectangle with explicit size
Shape rectangle = new Shape(doc, ShapeType.Rectangle)
{
    Width = 200,   // points; 1 point = 1/72 inch
    Height = 100,
    // Optional: give it a visible border and fill color
    StrokeColor = System.Drawing.Color.Black,
    FillColor = System.Drawing.Color.LightGray
};
```

### 3.2 Bentuk lingkaran (elips)

```csharp
// Create an ellipse that will look like a perfect circle because width == height
Shape circle = new Shape(doc, ShapeType.Ellipse)
{
    Width = 100,
    Height = 100,
    Left = 50,                 // Horizontal offset relative to the rectangle
    StrokeColor = System.Drawing.Color.DarkBlue,
    FillColor = System.Drawing.Color.LightBlue
};
```

*Mengapa ini penting*: Menetapkan `Left` memposisikan lingkaran relatif terhadap asal persegi panjang, yang menentukan bagaimana kedua bentuk saling tumpang tindih setelah dikelompokkan.

## Langkah 4: Kelompokkan bentuk‑bentuk bersama

Aspose.Words menyediakan metode `InsertGroupShape`, yang menerima array objek `Shape` dan mengembalikan `Shape` induk baru yang berisi mereka.

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### Apa yang dilakukan grup

* Semua bentuk anak bergerak bersama ketika Anda menyeret grup di Word.
* Mengubah ukuran grup secara proporsional memperbesar atau memperkecil setiap anak.
* Anda masih dapat mengakses anggota individual melalui `group.GetChildNodes(NodeType.Shape, true)` jika memerlukan kontrol detail nanti.

## Langkah 5: Simpan dokumen

Akhirnya, tulis dokumen ke disk. Anda dapat memilih format apa pun yang didukung (`.docx`, `.pdf`, `.html`, dll.). Di sini kami menyimpan sebagai dokumen Word:

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

Saat Anda membuka `GroupShapeExample.docx` di Microsoft Word, Anda akan melihat sebuah persegi panjang dengan lingkaran yang sebagian tumpang tindih, keduanya terkunci dalam satu grup.

## Contoh lengkap yang dapat dijalankan

Berikut adalah program lengkap yang dapat Anda salin, tempel, dan jalankan tanpa modifikasi (kecuali lisensi jika Anda memilikinya).

```csharp
using System;
using System.IO;
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize document and builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Create rectangle
        Shape rectangle = new Shape(doc, ShapeType.Rectangle)
        {
            Width = 200,
            Height = 100,
            StrokeColor = System.Drawing.Color.Black,
            FillColor = System.Drawing.Color.LightGray
        };

        // 3️⃣ Create circle (ellipse)
        Shape circle = new Shape(doc, ShapeType.Ellipse)
        {
            Width = 100,
            Height = 100,
            Left = 50,
            StrokeColor = System.Drawing.Color.DarkBlue,
            FillColor = System.Drawing.Color.LightBlue
        };

        // 4️⃣ Group them together
        Shape group = builder.InsertGroupShape(new[] { rectangle, circle });
        group.Title = "MyGroup";
        group.StrokeColor = System.Drawing.Color.DarkRed; // optional styling

        // 5️⃣ Save the file
        string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
        doc.Save(outputPath);
        Console.WriteLine($"Document saved to {outputPath}");
    }
}
```

### Output yang diharapkan

Menjalankan program mencetak baris konfirmasi seperti:

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

Membuka file `.docx` yang dihasilkan menampilkan bentuk‑bentuk yang dikelompokkan persis seperti yang dijelaskan.

## Pertanyaan umum dan penanganan kasus tepi

| Pertanyaan | Jawaban |
|----------|--------|
| **Apakah saya dapat mengelompokkan lebih dari dua bentuk?** | Ya. Berikan sebanyak apa pun objek `Shape` ke `InsertGroupShape`. |
| **Bagaimana jika saya memerlukan grup bersarang?** | Buat sebuah grup, lalu perlakukan grup tersebut sebagai bentuk dan berikan ke pemanggilan `InsertGroupShape` lainnya. |
| **Apakah grup akan berfungsi di versi Word lama (misalnya Word 2003)?** | Aspose.Words menyimpan grup menggunakan skema Office Open XML, yang didukung oleh Word 2007+. Untuk file `.doc` lama Anda harus terlebih dahulu mengonversi dokumen ke format yang lebih baru. |
| **Bagaimana cara membongkar grup secara programatis?** | Iterasi melalui `group.GetChildNodes(NodeType.Shape, true)` dan sisipkan setiap anak kembali ke dokumen, lalu hapus bentuk grup. |
| **Apakah ada dampak performa dengan banyak grup?** | Pengelompokan sendiri ringan; masalah performa muncul hanya ketika menangani ribuan bentuk, pada titik itu Anda harus mempertimbangkan menyederhanakan tata letak. |

## Tips pro untuk pengelompokan bentuk yang kuat

* **Setel `WrapType`** pada setiap bentuk anak jika Anda memerlukan perilaku pembungkus teks tertentu setelah pengelompokan.
* **Gunakan `RelativeHorizontalPosition`** dan `RelativeVerticalPosition` untuk membuat grup responsif terhadap margin halaman atau kolom.
* **Terapkan isian transparan** (`FillColor = System.Drawing.Color.Transparent`) pada grup jika Anda tidak menginginkan warna latar belakang mengganggu konten di bawahnya.
* **Lisensi lebih awal**: Panggil `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");` sebelum membuat dokumen apa pun untuk menghindari watermark evaluasi.

## Kesimpulan

Dalam tutorial ini Anda mempelajari **cara mengelompokkan bentuk di Word** menggunakan perpustakaan Aspose.Words C#. Kami membahas pembuatan bentuk individual, penempatannya, penggunaan **metode InsertGroupShape**, dan penyimpanan hasilnya. Dengan kode yang disediakan, Anda kini dapat mengotomatisasi pembuatan diagram kompleks, menghasilkan templat bermerk, atau membangun laporan dinamis yang menjaga grafik terkait tetap bersama.

Selanjutnya, jelajahi topik terkait seperti **menambahkan teks ke bentuk yang dikelompokkan**, **menerapkan efek animasi**, atau **mengekspor dokumen yang dikelompokkan ke PDF**—semua dapat dicapai dengan API **pengelompokan bentuk Aspose.Words** yang sama.

Selamat coding, dan jangan ragu bereksperimen dengan bentuk, warna, serta hierarki grup yang berbeda untuk memenuhi kebutuhan otomasi dokumen Anda!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait dan membangun di atas teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang dapat dijalankan dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Group Shapes in Word with Aspose.Words – Complete C# Guide](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}