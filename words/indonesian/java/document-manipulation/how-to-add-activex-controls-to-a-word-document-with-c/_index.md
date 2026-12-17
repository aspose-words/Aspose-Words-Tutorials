---
category: general
date: 2026-11-28
description: Pelajari cara menambahkan kontrol ActiveX di C#—menyisipkan kontrol ActiveX,
  menambahkan tombol perintah, dan menyimpan dokumen sebagai DOCX. Panduan langkah
  demi langkah untuk file Word interaktif.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: id
lastmod: 2026-11-28
og_description: Cara menambahkan kontrol ActiveX di C#—menyisipkan kontrol ActiveX,
  menambahkan tombol perintah, dan menyimpan dokumen sebagai DOCX. Ikuti panduan lengkap
  ini untuk file Word interaktif.
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: Cara menambahkan kontrol ActiveX ke dokumen Word dengan C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  headline: How to add ActiveX controls to a Word document with C#
  type: TechArticle
- description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  name: How to add ActiveX controls to a Word document with C#
  steps:
  - name: Why use Forms2OleControl?
    text: '* **Compatibility** – ActiveX controls are fully supported by Microsoft
      Word on Windows. * **Interactivity** – Users can click the button to run a macro,
      launch a URL, or execute a COM object. * **Portability** – The control is stored
      inside the `.docx` package, so the file remains a single, self‑co'
  - name: Expected output
    text: 'Running the program prints:'
  - name: Next steps
    text: '* Explore **add interactive button** events by linking a VBA macro. * Replace
      the command button with other ActiveX types such as **insert activex control**
      → `Forms2OleControlType.CheckBox`. * Combine ActiveX controls with **Aspose.Words**
      content controls for richer user experiences. * Review the '
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Document automation
title: Cara menambahkan kontrol ActiveX ke dokumen Word dengan C#
url: /id/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menambahkan kontrol ActiveX ke dokumen Word dengan C#

Jika Anda perlu **how to add activex** ke file Microsoft Word, panduan ini menunjukkan langkah-langkah tepatnya. Anda akan melihat cara menyisipkan kontrol ActiveX, menambahkan tombol perintah, dan akhirnya **save document as docx** tanpa meninggalkan IDE.

Menambahkan tombol interaktif ke dokumen Word adalah kebutuhan umum ketika Anda ingin pengguna memicu makro atau proses eksternal langsung dari file. Pada bagian di bawah ini kami membahas semua yang Anda perlukan—termasuk prasyarat, daftar kode lengkap, dan tip untuk menangani kasus tepi.

## Prasyarat

* .NET 6.0 atau lebih baru (contoh ini bekerja dengan .NET Core dan .NET Framework)
* Lisensi untuk **Aspose.Words for .NET** (versi percobaan gratis dapat digunakan untuk evaluasi)
* Visual Studio 2022 atau editor yang kompatibel dengan C#
* Familiaritas dasar dengan C# dan model objek Word

> **Pro tip:** Instal paket NuGet Aspose.Words dengan `dotnet add package Aspose.Words` untuk menghindari penanganan DLL manual.

## Langkah 1: Siapkan proyek dan impor namespace

Buat aplikasi konsol baru dan tambahkan direktif `using` yang diperlukan. Langkah ini menyiapkan lingkungan untuk bekerja dengan dokumen Word.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

Namespace `Aspose.Words` menyediakan kelas `Document`, `DocumentBuilder`, dan `Forms2OleControl` yang akan kami gunakan untuk **insert activex control**.

## Langkah 2: Buat dokumen Word kosong

Baris pertama yang dapat dijalankan dalam tutorial ini membuat objek dokumen baru yang kosong. Objek ini mewakili seluruh file `.docx` dalam memori.

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

Membuat `Document` baru memastikan tidak ada format tersembunyi yang mengganggu kontrol ActiveX yang akan kami tambahkan nanti.

## Langkah 3: Inisialisasi DocumentBuilder

`DocumentBuilder` adalah API fluently Aspose.Words untuk menyisipkan konten. Menginisialisasinya mengaitkan builder dengan dokumen yang baru saja kami buat.

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

Memiliki builder memungkinkan kami memposisikan kursor, menambahkan paragraf, dan yang paling penting **add interactive button** elemen.

## Langkah 4: Sisipkan tombol perintah ActiveX

Sekarang kami benar‑benar **add command button**—kontrol ActiveX yang muncul sebagai tombol yang dapat diklik di dalam Word. Metode `InsertForms2OleControl` mengembalikan objek `Forms2OleControl` yang dapat kami konfigurasikan.

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

Nilai enum `Forms2OleControlType.CommandButton` memberi tahu Aspose.Words untuk membuat tombol perintah Windows standar. Jika Anda memerlukan kontrol lain (mis., kotak centang), ganti enum tersebut sesuai.

### Mengapa menggunakan Forms2OleControl?

* **Compatibility** – Kontrol ActiveX sepenuhnya didukung oleh Microsoft Word di Windows.
* **Interactivity** – Pengguna dapat mengklik tombol untuk menjalankan makro, membuka URL, atau mengeksekusi objek COM.
* **Portability** – Kontrol disimpan di dalam paket `.docx`, sehingga file tetap menjadi satu dokumen yang mandiri.

## Langkah 5: Konfigurasikan caption tombol

Tombol tanpa teks membingungkan. Metode `SetCaption` menentukan label yang dilihat pengguna akhir.

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

Anda juga dapat menyesuaikan properti lain seperti ukuran, font, atau nama makro. Untuk demo cepat, caption “Click Me” sudah cukup.

## Langkah 6: Simpan dokumen sebagai file DOCX

Akhirnya, kami **save document as docx**. Metode `Save` menulis representasi dalam memori ke disk, menyematkan kontrol ActiveX di dalam file.

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

File `ActiveXExample.docx` kini berisi tombol interaktif yang berfungsi di Microsoft Word (hanya Windows). Membuka file di Word akan menampilkan **add interactive button** yang dapat diklik.

> **Catatan:** Jika Anda membuka file yang dihasilkan di macOS atau di Office Online, kontrol ActiveX akan muncul dalam keadaan non‑aktif karena platform tersebut tidak mendukung ActiveX.

## Contoh lengkap yang dapat dijalankan

Menggabungkan semua bagian, berikut adalah program lengkap yang dapat Anda salin, tempel, dan jalankan:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ActiveXDemo
{
    class Program
    {
        static void Main()
        {
            // 1. Create a new empty document
            Document document = new Document();

            // 2. Initialise a DocumentBuilder for the document
            DocumentBuilder builder = new DocumentBuilder(document);

            // 3. Insert a CommandButton ActiveX control
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                Forms2OleControlType.CommandButton);

            // 4. Set the button caption
            commandButton.SetCaption("Click Me");

            // 5. Save the document as DOCX
            document.Save("ActiveXExample.docx", SaveFormat.Docx);

            Console.WriteLine("Document created successfully: ActiveXExample.docx");
        }
    }
}
```

### Output yang diharapkan

Menjalankan program akan mencetak:

```
Document created successfully: ActiveXExample.docx
```

Saat Anda membuka `ActiveXExample.docx` di Microsoft Word (Windows), Anda akan melihat tombol berlabel **Click Me**. Mengkliknya tidak melakukan apa‑apa secara default karena tidak ada makro yang terpasang, tetapi kontrol tersebut berfungsi penuh dan dapat dihubungkan ke makro VBA nanti.

## Variasi umum dan kasus tepi

| Skenario | Cara menanganinya |
|----------|-------------------|
| **Tambahkan makro ke tombol** | Setelah menyisipkan kontrol, gunakan model objek Word (`Microsoft.Office.Interop.Word`) untuk menetapkan nama makro melalui `commandButton.MacroName = "MyMacro"` (memerlukan COM interop). |
| **Ubah ukuran tombol** | Panggil `commandButton.SetSize(width, height)` dimana lebar dan tinggi diukur dalam poin. |
| **Sisipkan tipe ActiveX lain** | Ganti `Forms2OleControlType.CommandButton` dengan `Forms2OleControlType.CheckBox`, `ComboBox`, dll. |
| **Target platform non‑Windows** | ActiveX hanya untuk Windows; pertimbangkan menggunakan kontrol konten (`InsertContentControl`) untuk interaktivitas lintas platform. |
| **Beberapa tombol dalam satu dokumen** | Ulangi langkah 3‑5 untuk setiap tombol, memindahkan kursor builder sesuai kebutuhan (`builder.Writeln();`). |

## Tips pro untuk implementasi yang kuat

* **Dispose objects** – Bungkus `Document` dan `DocumentBuilder` dalam pernyataan `using` jika Anda bekerja dalam aplikasi yang lebih besar untuk segera membebaskan sumber daya yang tidak dikelola.
* **Version compatibility** – Aspose.Words 24.10+ sepenuhnya mendukung penyisipan ActiveX. Versi lama mungkin memerlukan panggilan API yang berbeda.
* **Testing** – Selalu uji DOCX yang dihasilkan pada versi Word target karena pengaturan keamanan dapat memblokir kontrol ActiveX secara default.
* **Security** – Jika Anda mendistribusikan dokumen secara eksternal, tanda tangani makro (jika ada) dan beri tahu pengguna bahwa file tersebut berisi komponen ActiveX.

## Kesimpulan

Anda sekarang tahu **how to add activex** kontrol ke dokumen Word menggunakan C#. Tutorial ini mencakup pembuatan dokumen, **insert activex control**, **add command button**, menyesuaikan caption tombol, dan **save document as docx**. Dengan kode lengkap yang dapat dijalankan, Anda dapat mulai membangun file Word interaktif untuk alat internal, laporan, atau formulir entri data.

### Langkah selanjutnya

* Jelajahi peristiwa **add interactive button** dengan menautkan makro VBA.
* Ganti tombol perintah dengan tipe ActiveX lain seperti **insert activex control** → `Forms2OleControlType.CheckBox`.
* Gabungkan kontrol ActiveX dengan kontrol konten **Aspose.Words** untuk pengalaman pengguna yang lebih kaya.
* Tinjau dokumentasi Aspose.Words pada [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) untuk kustomisasi yang lebih mendalam.

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik terkait erat yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Cara menambahkan kontrol ActiveX word di Word dengan C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [Cara menambahkan tombol perintah secara programatis dalam dokumen Word](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [Buat dokumen Word secara programatis dan tambahkan tombol ActiveX](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}