---
category: general
date: 2026-11-28
description: Pelajari cara menyisipkan tombol perintah ActiveX dalam dokumen Word
  menggunakan C#. Tambahkan tombol perintah, atur caption tombol, dan buat tombol
  interaktif dengan Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: id
lastmod: 2026-11-28
og_description: Cara menyisipkan tombol perintah ActiveX dalam dokumen Word menggunakan
  C#. Ikuti panduan langkah demi langkah untuk menambahkan tombol, mengatur caption‑nya,
  dan membuat tombol interaktif.
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: Cara menyisipkan tombol ActiveX dalam dokumen Word (C#) – panduan lengkap
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  headline: How to insert ActiveX button in a Word document (C#)
  type: TechArticle
- description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  name: How to insert ActiveX button in a Word document (C#)
  steps:
  - name: 'Create a new console project:'
    text: 'Create a new console project:'
  - name: 'Add the Aspose.Words package:'
    text: 'Add the Aspose.Words package:'
  - name: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
    text: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
  - name: Open the saved file in Microsoft Word.
    text: Open the saved file in Microsoft Word.
  - name: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
    text: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
  - name: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
    text: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Word automation
title: Cara menyisipkan tombol ActiveX dalam dokumen Word (C#)
url: /id/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menyisipkan tombol ActiveX dalam dokumen Word (C#)

Jika Anda perlu mengetahui **cara menyisipkan ActiveX** ke dalam file Word, panduan ini menunjukkan langkah‑langkah tepat dengan Aspose.Words untuk .NET. Anda akan **menambahkan tombol perintah**, **mengatur caption tombol**, dan **menghasilkan tombol interaktif** yang berfungsi saat dokumen dibuka.

Membuat tombol interaktif dalam dokumen Word berguna untuk formulir, templat, atau skenario apa pun di mana pengguna akhir harus memicu makro atau aksi eksternal. Bagian‑bagian berikut akan memandu Anda melalui setiap detail, mulai dari penyiapan proyek hingga pengujian file *.docx* akhir.

## Prasyarat

Sebelum memulai, pastikan Anda memiliki:

- .NET 6.0 SDK atau yang lebih baru terpasang  
- Visual Studio 2022 (atau IDE apa pun yang mendukung C#)  
- Lisensi aktif Aspose.Words untuk .NET (versi percobaan gratis dapat dipakai untuk evaluasi)  
- Familiaritas dasar dengan C# dan konsep dokumen Word  

Tidak ada paket NuGet tambahan yang diperlukan selain **Aspose.Words**.

## Langkah 1: Siapkan Aspose.Words dalam proyek Anda

1. Buat proyek konsol baru:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. Tambahkan paket Aspose.Words:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. Buka file `Program.cs` yang dihasilkan; Anda akan menulis semua kode di sana untuk kesederhanaan.

> **Tip pro:** Jika Anda memiliki lisensi berbayar, panggil `License license = new License(); license.SetLicense("Aspose.Words.lic");` di awal `Main` untuk menghindari watermark evaluasi.

## Langkah 2: Buat dokumen kosong baru

Bagian pertama dari **cara menyisipkan ActiveX** adalah memiliki objek `Document` untuk bekerja.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;          // for RectangleF

// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder provides a convenient API for editing the document
DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` memposisikan kursor, menyisipkan teks, gambar, dan, yang penting bagi kami, kontrol ActiveX.

## Langkah 3: Tambahkan tombol perintah (langkah “tambahkan tombol perintah”)

Kontrol ActiveX disisipkan melalui metode `InsertForms2OleControl`. Di sini kami menempatkan **tombol perintah** pada lokasi tertentu di halaman.

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

Nilai enum `OleControlType.CommandButton` memberi tahu Aspose.Words untuk membuat tombol yang dapat memicu peristiwa klik ketika dokumen dibuka di Word.

## Langkah 4: Atur caption tombol (langkah “atur caption tombol”)

Tombol tanpa label membingungkan. Gunakan properti `Caption` untuk menentukan teks yang dilihat pengguna.

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

Anda juga dapat menyesuaikan properti visual lain seperti `ForeColor`, `BackColor`, atau `Font`. Properti tersebut merupakan bagian dari kelas `Forms2OleControl` dan berperilaku seperti kontrol WinForms standar.

## Langkah 5: Simpan dokumen yang berisi tombol

Sekarang tombol sudah dikonfigurasi, simpan dokumen ke disk.

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

Saat Anda membuka `CommandButton.docx` di Microsoft Word, Anda akan melihat tombol yang dapat diklik dengan label **Click Me!**. Jika keamanan makro mengizinkan, mengklik tombol akan memicu Aksi default (yang kemudian dapat Anda hubungkan ke makro VBA).

## Langkah 6: Hasilkan tombol interaktif – menguji hasilnya

Untuk memastikan tombol benar‑benar interaktif:

1. Buka file yang disimpan di Microsoft Word.  
2. Jika **Design Mode** dimatikan, Anda akan melihat tombol normal yang dapat diklik.  
3. Beralih ke **Design Mode** (Developer → Design Mode) untuk mengedit propertinya atau menetapkan makro.

> **Mengapa ini berhasil:** Kontrol ActiveX disimpan sebagai objek OLE di dalam paket *.docx*. Word menafsirkan data OLE dan merender kontrol pada waktu berjalan, memberikan Anda elemen UI yang hidup dan interaktif.

## Masalah umum saat belajar cara menyisipkan ActiveX

| Gejala | Penyebab | Solusi |
|---------|----------|--------|
| Tombol tidak muncul di Word | Koordinat persegi panjang berada di luar margin halaman | Gunakan `builder.PageSetup` untuk mengambil dimensi halaman dan pastikan persegi panjang berada di dalamnya |
| Caption kosong | Properti `Caption` diatur setelah menyimpan dokumen | Selalu atur `Caption` **sebelum** memanggil `doc.Save` |
| Peringatan keamanan saat membuka | Pengaturan keamanan makro/ActiveX Word | Instruksikan pengguna untuk mengaktifkan kontrol ActiveX untuk lokasi dokumen, atau tanda tangani dokumen secara digital |
| Kontrol tampak terdistorsi | Rasio lebar/tinggi tidak tepat | Sesuaikan nilai `RectangleF` untuk mempertahankan rasio aspek yang tepat (mis., 120 × 30 poin) |

## Kode sumber lengkap – membuat tombol dokumen Word dalam satu file

Berikut adalah program lengkap yang dapat dijalankan yang mendemonstrasikan **cara menyisipkan ActiveX**, **menambahkan tombol perintah**, **mengatur caption tombol**, dan **menghasilkan tombol interaktif**. Simpan sebagai `Program.cs` dan jalankan `dotnet run`.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;   // Provides RectangleF

namespace WordActiveXDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // ---------------------------------------------------------
            // Step 1: Initialize the document and builder
            // ---------------------------------------------------------
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // Step 2: Define where the button will be placed
            // ---------------------------------------------------------
            RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

            // ---------------------------------------------------------
            // Step 3: Insert the ActiveX CommandButton control
            // ---------------------------------------------------------
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                OleControlType.CommandButton,
                buttonRect);

            // ---------------------------------------------------------
            // Step 4: Set the button's visible properties
            // ---------------------------------------------------------
            commandButton.Caption = "Click Me!";
            commandButton.Name = "myCmdBtn";

            // ---------------------------------------------------------
            // Step 5: Save the document to disk
            // ---------------------------------------------------------
            string outputPath = @"C:\Temp\CommandButton.docx";
            doc.Save(outputPath);

            System.Console.WriteLine($"Document saved to {outputPath}");
        }
    }
}
```

**Output yang diharapkan:** Setelah menjalankan program, konsol mencetak path file, dan membuka `CommandButton.docx` yang dihasilkan menampilkan tombol berlabel **Click Me!** yang diposisikan 100 pt dari tepi kiri dan atas halaman.

## Perluas solusi – langkah selanjutnya

Sekarang Anda tahu **cara menyisipkan ActiveX** dan memiliki contoh **membuat tombol dokumen Word** yang berfungsi, Anda dapat mengeksplorasi:

- Menetapkan makro VBA ke tombol (`commandButton.OnClick = "MyMacro"` melalui editor makro Word)  
- Menambahkan kontrol ActiveX lain seperti `CheckBox`, `ComboBox`, atau `TextBox` (ubah enum `OleControlType`)  
- Menyetel gaya tombol


## Apa yang Harus Anda Pelajari Selanjutnya?


Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Cara menambahkan tombol ActiveX dalam dokumen Word dengan Aspose.Words](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [Buat Dokumen Word dengan Tombol ActiveX – Panduan C#](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}