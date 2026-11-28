---
category: general
date: 2026-11-28
description: Buat dokumen Word dengan kontrol teks biasa secara cepat. Pelajari langkah
  demi langkah cara menyisipkan SDT teks biasa dalam file Word menggunakan Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create word document
- insert plain text control
language: id
lastmod: 2026-11-28
og_description: Buat dokumen Word dengan kontrol teks biasa di C#. Ikuti panduan lengkap
  ini untuk menambahkan Structured Document Tags menggunakan Aspose.Words.
og_image_alt: Screenshot showing a Word document with a plain‑text control inserted
og_title: Buat dokumen Word dengan kontrol teks biasa – Panduan C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Create word document with a plain‑text control quickly. Learn step‑by‑step
    how to insert a plain text SDT in a Word file using Aspose.Words.
  headline: Create word document with a plain‑text control in C# using Aspose.Words
  type: TechArticle
- description: Create word document with a plain‑text control quickly. Learn step‑by‑step
    how to insert a plain text SDT in a Word file using Aspose.Words.
  name: Create word document with a plain‑text control in C# using Aspose.Words
  steps:
  - name: Why each part matters
    text: '| Line | Reason | |------|--------| | `new Document()` | Starts with a
      clean **create word document** canvas. | | `new DocumentBuilder(doc)` | Provides
      a fluent API for inserting nodes without manually managing the DOM. | | `new
      StructuredDocumentTag(..., SdtType.PlainText, ...)` | This is the core '
  - name: 4.1 Change the control type
    text: 'If you need a richer input (rich text, dropdown, checkbox), replace `SdtType.PlainText`
      with another enum value:'
  - name: 4.2 Set a default value instead of placeholder text
    text: '```csharp sdt.PlaceholderText = "Full name"; ```'
  - name: 4.3 Save to other formats
    text: 'Aspose.Words can export to PDF, HTML, and more:'
  - name: 4.4 Add the control inside an existing document
    text: 'If you already have a template (`Template.docx`), load it instead of creating
      a new `Document`:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
- Structured Document Tag
title: Buat dokumen Word dengan kontrol teks biasa di C# menggunakan Aspose.Words
url: /id/net/programming-with-sdt/create-word-document-with-a-plain-text-control-in-c-using-as/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Membuat dokumen Word dengan kontrol teks biasa di C# menggunakan Aspose.Words

Jika Anda perlu **membuat dokumen Word** yang berisi bidang interaktif, panduan ini menunjukkan cara **menyisipkan kontrol teks biasa** (Structured Document Tag, atau SDT) menggunakan pustaka Aspose.Words. Pada akhir tutorial Anda akan memiliki file `.docx` yang berfungsi penuh dengan kontrol konten teks biasa yang memiliki judul dan siap untuk input pengguna.

Membuat dokumen Word dengan kontrol adalah kebutuhan umum untuk kontrak, formulir, dan templat penangkap data. Langkah‑langkah di bawah ini mencakup penyiapan proyek, penjelasan kode, dan variasi opsional sehingga Anda dapat menyesuaikan solusi dengan skenario Anda sendiri.

---

## Apa yang Anda butuhkan

- .NET 6.0 SDK atau yang lebih baru (kode ini juga berfungsi dengan .NET Framework 4.7+)
- Visual Studio 2022 (atau IDE C# apa saja)
- Aspose.Words untuk .NET 23.11 atau yang lebih baru – Anda dapat memperoleh versi percobaan gratis atau salinan berlisensi dari [situs Aspose](https://products.aspose.com/words/net/).
- Pengetahuan dasar tentang C# dan konsep Structured Document Tags (SDT).

---

## Langkah 1: Siapkan proyek konsol baru

Mulailah dengan membuat aplikasi konsol baru. Ini mengisolasi contoh dan memudahkan eksekusi.

```bash
dotnet new console -n WordSdtDemo
cd WordSdtDemo
dotnet add package Aspose.Words
```

Perintah `dotnet add package` mengambil paket NuGet Aspose.Words terbaru, memastikan Anda memiliki API yang diperlukan untuk **membuat dokumen Word**.

---

## Langkah 2: Tulis program C# lengkap

Buat file bernama `Program.cs` (atau ganti yang otomatis dibuat) dengan konten berikut. Kode ini berdiri sendiri, sehingga Anda dapat menyalin‑tempelnya ke proyek Anda dan menjalankannya segera.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Markup;

namespace WordSdtDemo
{
    class Program
    {
        static void Main()
        {
            // ---------------------------------------------------------
            // 1️⃣ Initialize a blank Document object.
            // ---------------------------------------------------------
            Document doc = new Document();

            // ---------------------------------------------------------
            // 2️⃣ Create a DocumentBuilder to simplify node insertion.
            // ---------------------------------------------------------
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // 3️⃣ Build a plain‑text Structured Document Tag (SDT).
            // ---------------------------------------------------------
            // The SDT type PlainText creates a content control that
            // accepts only plain text. MarkupLevel.Block places it at
            // the paragraph level, which is ideal for form fields.
            StructuredDocumentTag sdt = new StructuredDocumentTag(
                doc,
                SdtType.PlainText,      // ← plain‑text control
                MarkupLevel.Block);     // ← block‑level tag

            // Give the control a meaningful title – this is the name
            // you’ll see in Word’s Content Controls pane.
            sdt.Title = "CustomerName";

            // Insert the SDT at the current cursor position.
            builder.InsertNode(sdt);

            // ---------------------------------------------------------
            // 4️⃣ Add placeholder text inside the control.
            // ---------------------------------------------------------
            // The placeholder helps end users understand what to type.
            builder.Writeln("Enter name here");

            // ---------------------------------------------------------
            // 5️⃣ Save the document to disk.
            // ---------------------------------------------------------
            string outputPath = "SDT.docx";
            doc.Save(outputPath);

            Console.WriteLine($"Word document saved to: {outputPath}");
        }
    }
}
```

### Mengapa setiap bagian penting

| Baris | Alasan |
|------|--------|
| `new Document()` | Memulai dengan kanvas **membuat dokumen Word** yang bersih. |
| `new DocumentBuilder(doc)` | Menyediakan API yang lancar untuk menyisipkan node tanpa mengelola DOM secara manual. |
| `new StructuredDocumentTag(..., SdtType.PlainText, ...)` | Ini adalah operasi inti yang **menyisipkan kontrol teks biasa** ke dalam file. |
| `sdt.Title = "CustomerName"` | Judul digunakan oleh Word untuk mengidentifikasi kontrol secara programatik dan untuk aksesibilitas. |
| `builder.InsertNode(sdt)` | Menempatkan kontrol pada lokasi yang diinginkan dalam alur dokumen. |
| `builder.Writeln("Enter name here")` | Menyediakan placeholder yang berguna; Anda dapat menggantinya dengan nilai default apa pun. |
| `doc.Save(outputPath)` | Menyimpan operasi **membuat dokumen Word** ke file `.docx` yang dapat dibuka di Microsoft Word atau penampil kompatibel lainnya. |

---

## Langkah 3: Jalankan program dan verifikasi hasilnya

Jalankan aplikasi:

```bash
dotnet run
```

Anda akan melihat output konsol:

```
Word document saved to: SDT.docx
```

Buka `SDT.docx` di Microsoft Word. Anda akan melihat kontrol konten teks biasa berjudul **CustomerName** yang berisi teks **Enter name here**. Kontrol ini berperilaku seperti kotak teks biasa tetapi dikenali oleh Word sebagai Structured Document Tag, memungkinkan otomatisasi lebih lanjut (mis., pengikatan data atau pengiriman formulir).

---

## Langkah 4: Kustomisasi opsional

### 4.1 Ubah tipe kontrol

Jika Anda memerlukan input yang lebih kaya (rich text, dropdown, checkbox), ganti `SdtType.PlainText` dengan nilai enum lain:

```csharp
// For a rich‑text control:
StructuredDocumentTag sdt = new StructuredDocumentTag(doc, SdtType.RichText, MarkupLevel.Block);
```

### 4.2 Tetapkan nilai default alih-alih teks placeholder

```csharp
sdt.PlaceholderText = "Full name";
```

### 4.3 Simpan ke format lain

Aspose.Words dapat mengekspor ke PDF, HTML, dan lainnya:

```csharp
doc.Save("SDT.pdf");   // PDF output
doc.Save("SDT.html");  // HTML output
```

### 4.4 Tambahkan kontrol di dalam dokumen yang sudah ada

Jika Anda sudah memiliki templat (`Template.docx`), muat templat tersebut alih‑alih membuat `Document` baru:

```csharp
Document doc = new Document("Template.docx");
```

Semua langkah berikutnya tetap identik, memungkinkan Anda untuk **menyisipkan kontrol teks biasa** ke dalam file Word yang sudah ada.

---

## Kesalahan umum dan tips profesional

- **Lisensi** – Aspose.Words beroperasi dalam mode percobaan dengan watermark. Terapkan lisensi yang valid sebelum merilis kode produksi untuk menghindari watermark dan membuka kinerja penuh.  
  ```csharp
  var license = new License();
  license.SetLicense("Aspose.Words.lic");
  ```
- **Kompatibilitas versi** – API yang ditampilkan berfungsi dengan Aspose.Words 23.11+. Versi lama mungkin menggunakan konstruktor yang berbeda; lihat catatan rilis jika Anda menemukan kesalahan kompilasi.  
- **Keamanan thread** – objek `Document` tidak thread‑safe. Buat instance terpisah per thread saat menghasilkan banyak dokumen secara paralel.  
- **Konvensi penamaan** – Gunakan nilai `Title` yang bermakna untuk SDT; panel kontrol konten Word menampilkan judul ini, memudahkan pemrosesan lanjutan (mis., mail‑merge).

---

## Output yang Diharapkan

| File | Deskripsi |
|------|-------------|
| `SDT.docx` | File Word yang berisi satu kontrol konten teks biasa dengan judul **CustomerName** dan teks placeholder **Enter name here**. |
| Console | Mencetak jalur penyimpanan, mengonfirmasi operasi **membuat dokumen Word** berhasil. |

Berikut adalah tangkapan layar dokumen yang dihasilkan (gambar hanya ilustrasi; kontrol sebenarnya interaktif).

![Buat dokumen Word dengan kontrol teks biasa](/images/sdt-screenshot.png "Dokumen Word yang menampilkan kontrol konten teks biasa berjudul CustomerName")

*Teks alt gambar: “Buat dokumen Word dengan kontrol teks biasa yang ditampilkan di Microsoft Word”.*

---

## Kesimpulan

Anda kini tahu cara **membuat dokumen Word** secara programatis dan **menyisipkan kontrol teks biasa** menggunakan Aspose.Words untuk .NET. Contoh lengkap ini memperlihatkan penyiapan proyek, pemanggilan API penting, serta beberapa opsi kustomisasi yang dapat Anda kembangkan untuk otomatisasi formulir dunia nyata.

---

## Langkah Selanjutnya

- Jelajahi tipe SDT lain seperti `DropdownList` atau `DatePicker` untuk membangun formulir yang lebih kaya.  
- Gabungkan pendekatan ini dengan Aspose.Pdf untuk menghasilkan laporan multi‑format yang menggunakan model data yang sama.  
- Selidiki struktur XML Word (`doc.MainDocumentPart`) jika Anda perlu memanipulasi kontrol di luar API tingkat tinggi.  

Silakan bereksperimen dengan kode, sesuaikan judul, dan integrasikan solusi ke dalam pipeline pembuatan dokumen yang lebih besar. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Buat dokumen Word kosong dan sisipkan kontrol konten teks biasa dengan Aspose.Words untuk .NET (C#)](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-a-plain-text-content/)
- [Cara menyisipkan kontrol konten teks biasa dalam dokumen Word menggunakan API Aspose.Words untuk .NET (C#)](/words/english/java/document-manipulation/how-to-insert-plain-text-content-control-in-a-word-document/)
- [Cara Menambahkan Kontrol Konten dan Membuat Dokumen Word dengan Aspose – Lengkap](/words/english/net/programming-with-sdt/how-to-add-content-control-and-create-word-document-with-asp/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}