---
category: general
date: 2026-12-01
description: Pelajari cara menggunakan custom shapes di Word dengan C# untuk menyisipkan
  bentuk persegi panjang, mengelompokkan beberapa bentuk, dan menyembunyikan bentuk
  Word dalam dokumen Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: id
lastmod: 2026-12-01
og_description: Custom shapes word di C# memungkinkan Anda menyisipkan bentuk persegi
  panjang, mengelompokkan beberapa bentuk, dan menyembunyikan bentuk kata dengan beberapa
  baris kode.
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: Bentuk khusus Word di C# – sisipkan, grupkan, dan sembunyikan bentuk
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  headline: How to work with custom shapes word in C#
  type: TechArticle
- description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  name: How to work with custom shapes word in C#
  steps:
  - name: Adding more than two shapes
    text: You can append any number of shapes to a `GroupShape`. Just call `groupShape.AppendChild`
      for each new shape. Keep in mind that each child must be created with the same
      `DocumentBuilder` instance; otherwise, you’ll receive an `ArgumentException`.
  - name: Changing visibility after saving
    text: If you need to reveal a hidden shape later, load the document, locate the
      group, and set `Hidden = false`.
  - name: Positioning shapes relative to text
    text: By default, inserted shapes are anchored to the paragraph where the builder
      is positioned. To anchor them to a specific page or margin, adjust the `RelativeHorizontalPosition`
      and `RelativeVerticalPosition` properties.
  - name: Compatibility with older Word versions
    text: Aspose.Words writes the modern Open XML format, which Word 2007 and later
      can read. If you need to support Word 2003, save the document as `.doc` instead
      of `.docx`. The shape APIs remain the same.
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Cara bekerja dengan custom shapes Word di C#
url: /id/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara bekerja dengan custom shapes word di C#

Jika Anda perlu bekerja dengan custom shapes word dalam file .docx, panduan ini menunjukkan proses lengkapnya. Anda akan belajar cara menyisipkan bentuk persegi panjang, mengelompokkan beberapa bentuk, dan menyembunyikan bentuk word menggunakan Aspose.Words untuk .NET.

Membuat dan mengelola bentuk dalam dokumen Word sering terasa seperti tugas UI terpisah, tetapi kontrol programatik memberi Anda hasil yang dapat diulang dan otomatis. Tutorial ini mencakup semua yang Anda perlukan, mulai dari penyiapan proyek hingga contoh yang dapat dijalankan sepenuhnya.

## Prasyarat

* .NET 6.0 SDK atau yang lebih baru terinstal  
* Visual Studio 2022 (atau IDE apa pun yang mendukung .NET)  
* Lisensi Aspose.Words untuk .NET (versi percobaan gratis dapat digunakan untuk pengujian)  

Anda juga perlu referensi ke paket NuGet `Aspose.Words`:

```bash
dotnet add package Aspose.Words
```

## Membuat custom shapes di Word dengan C#

Langkah pertama adalah membuat objek `Document` baru dan sebuah `DocumentBuilder`. Builder memberikan Anda metode untuk menempatkan bentuk di mana saja dalam dokumen.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // Step 1: Create a new document and a DocumentBuilder to edit it.
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);
```

Kelas `Document` mewakili seluruh file .docx, sementara `DocumentBuilder` berfungsi seperti kursor yang memungkinkan Anda menambahkan paragraf, tabel, dan bentuk.

## Menyisipkan bentuk persegi panjang

Untuk mendemonstrasikan **insert rectangle shape**, panggil `InsertShape` dengan `ShapeType.Rectangle`. Metode ini menerima tipe bentuk dan lebar/tinggi dalam poin (1 pt = 1/72 inch).

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

Persegi panjang kini berada di halaman saat ini. Anda dapat memindahkannya nanti dengan menyesuaikan properti `Left` dan `Top` jika diperlukan.

## Menyisipkan bentuk elips (opsional)

Salah satu pasangan umum untuk persegi panjang adalah elips. Menambahkan elips mengikuti pola yang sama.

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

Kedua bentuk adalah objek independen yang dapat Anda manipulasi secara terpisah.

## Mengelompokkan beberapa bentuk

Ketika Anda ingin memperlakukan beberapa bentuk sebagai satu unit, Anda **bagaimana cara mengelompokkan bentuk** dengan membuat `GroupShape`. Grup berfungsi seperti wadah; setiap transformasi yang diterapkan pada grup memengaruhi semua bentuk anak.

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

Pada titik ini persegi panjang dan elips **mengelompokkan beberapa bentuk** bersama. Anda dapat memutar, mengubah ukuran, atau memindahkan grup secara keseluruhan.

## Menyembunyikan bentuk Word

Terkadang Anda memerlukan sebuah bentuk yang ada dalam struktur dokumen tetapi tetap tidak terlihat oleh pembaca. Properti `Hidden` mengimplementasikan **hide word shape**.

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

Ketika `Hidden` bernilai `true`, bentuk tidak muncul dalam dokumen yang dirender, namun tetap ada di XML. Ini berguna untuk menyimpan metadata atau placeholder yang nantinya Anda tampilkan secara programatik.

## Menyimpan dokumen yang berisi bentuk yang dikelompokkan

Akhirnya, tulis dokumen ke disk. File akan berisi grup tersembunyi, yang dapat Anda verifikasi dengan membuka dokumen di Microsoft Word dan mengaktifkan “Show hidden text” (File → Options → Display).

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

Menjalankan program membuat `GroupedShapes.docx` di folder output. Membuka file menunjukkan tidak ada bentuk yang terlihat karena grup tersembunyi, tetapi XML masih merujuk pada persegi panjang dan elips.

![Contoh custom shapes word](https://example.com/images/custom-shapes-word.png "Contoh custom shapes word")

*Screenshot menggambarkan grup tersembunyi (hanya terlihat ketika teks tersembunyi diaktifkan).*

## Variasi umum dan kasus tepi

### Menambahkan lebih dari dua bentuk

Anda dapat menambahkan sejumlah bentuk apa pun ke `GroupShape`. Cukup panggil `groupShape.AppendChild` untuk setiap bentuk baru. Perlu diingat bahwa setiap anak harus dibuat dengan instance `DocumentBuilder` yang sama; jika tidak, Anda akan menerima `ArgumentException`.

### Mengubah visibilitas setelah menyimpan

Jika Anda perlu menampilkan kembali bentuk tersembunyi nanti, muat dokumen, temukan grupnya, dan setel `Hidden = false`.

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### Menempatkan bentuk relatif terhadap teks

Secara default, bentuk yang disisipkan di-anchorkan ke paragraf tempat builder berada. Untuk meng-anchorkannya ke halaman atau margin tertentu, sesuaikan properti `RelativeHorizontalPosition` dan `RelativeVerticalPosition`.

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### Kompatibilitas dengan versi Word yang lebih lama

Aspose.Words menulis format Open XML modern, yang dapat dibaca oleh Word 2007 dan versi selanjutnya. Jika Anda perlu mendukung Word 2003, simpan dokumen sebagai `.doc` alih-alih `.docx`. API bentuk tetap sama.

## Tips praktis

* **Tip pro:** Atur `Shape.WrapType = WrapType.None` ketika Anda ingin bentuk melayang di atas teks tanpa memengaruhi tata letak.  
* **Waspadai:** Menambahkan bentuk ke grup yang sudah berisi instance bentuk yang sama akan menyebabkan `InvalidOperationException`. Selalu buat bentuk baru sebelum menambahkan.  
* **Catatan kinerja:** Mengelompokkan banyak bentuk dapat meningkatkan ukuran file karena geometri setiap bentuk disimpan secara terpisah. Jika Anda hanya membutuhkan komposit visual, pertimbangkan menggambar satu bentuk dengan jalur kompleks alih-alih grup.

## Daftar sumber lengkap

Berikut adalah program lengkap yang siap dijalankan. Salin ke proyek konsol baru, pulihkan paket NuGet, dan eksekusi.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace CustomShapesWordDemo
{
    class Program
    {
        static void Main()
        {
            // Create a new document and a DocumentBuilder.
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // Insert a rectangle shape (100 pt × 50 pt).
            Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            rectangleShape.FillColor = System.Drawing.Color.LightBlue;
            rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;

            // Insert an ellipse shape (80 pt × 80 pt).
            Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
            ellipseShape.FillColor = System.Drawing.Color.LightCoral;
            ellipseShape.StrokeColor = System.Drawing.Color.Maroon;

            // Create a group shape and add both shapes to it.
            GroupShape groupShape = builder.InsertGroupShape();
            groupShape.AppendChild(rectangleShape);
            groupShape.AppendChild(ellipseShape);
            groupShape.Left = 100;
            groupShape.Top = 150;

            // Hide the entire group.
            groupShape.Hidden = true;

            // Save the document.
            doc.Save("GroupedShapes.docx");

            Console.WriteLine("Document created successfully.");
        }
    }
}
```

Menjalankan program menghasilkan `GroupedShapes.docx`. Membuka file di Word menunjukkan tidak ada bentuk yang terlihat kecuali teks tersembunyi ditampilkan, mengonfirmasi bahwa **hide word shape** berfungsi sebagaimana mestinya.

## Kesimpulan

Anda kini tahu cara menggunakan **custom shapes word** di C# untuk menyisipkan bentuk persegi panjang, **mengelompokkan beberapa bentuk**, dan **menyembunyikan bentuk word** bila diperlukan. Contoh lengkap ini memperlihatkan alur kerja praktis yang dapat Anda adaptasi ke skenario pembuatan dokumen yang lebih kompleks, seperti diagram dinamis, placeholder untuk data selanjutnya, atau templat interaktif.

**Langkah selanjutnya**

* Jelajahi tipe bentuk lain seperti `ShapeType.Polygon` atau `ShapeType.Line`.  
* Gabungkan bentuk yang dikelompokkan dengan kontrol konten untuk membuat templat yang dapat digunakan kembali.  
* Pelajari cara mengekspor dokumen ke PDF sambil mempertahankan properti bentuk.

Silakan bereksperimen dengan kode, sesuaikan dimensi, atau tambahkan teks di dalam bentuk. Menguasai custom shapes word membuka pintu ke otomasi Word yang canggih melampaui teks biasa. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Cara menyisipkan bentuk dan mengelompokkan beberapa bentuk menggunakan Aspose.Words DocumentBuilder di C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Membuat bentuk persegi panjang dan mengelompokkan beberapa bentuk di C#](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [Cara mengelompokkan bentuk di Word menggunakan C# dan Aspose.Words](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}