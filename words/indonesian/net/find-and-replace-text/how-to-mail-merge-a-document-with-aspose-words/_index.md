---
category: general
date: 2026-11-28
description: Cara melakukan mail merge dokumen dengan Aspose.Words, membuat file dokumen
  hasil gabungan dengan cepat, mengganti placeholder, dan memisahkan bagian‑bagian
  docx.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to mail merge
- create merged document
- how to use aspose
- how to split docx
- aspose words mail merge
language: id
lastmod: 2026-11-28
og_description: Cara melakukan mail merge dokumen dengan Aspose.Words, membuat dokumen
  gabungan, mengganti placeholder, dan memecah file docx secara efisien.
og_image_alt: Screenshot of Aspose.Words mail merge workflow in Visual Studio
og_title: Cara melakukan mail merge dokumen dengan Aspose.Words
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to mail merge a document with Aspose.Words and create merged document
    files quickly, replace placeholders, and split docx sections.
  headline: How to mail merge a document with Aspose.Words
  type: TechArticle
- description: How to mail merge a document with Aspose.Words and create merged document
    files quickly, replace placeholders, and split docx sections.
  name: How to mail merge a document with Aspose.Words
  steps:
  - name: – Prepare the data source
    text: '```csharp // An anonymous type array represents the data rows. // Each
      property name must match a merge field in the template. var people = new[] {
      new { Name = "John", Age = 30 }, new { Name = "Anna", Age = 28 } }; ```'
  - name: – Execute the mail merge
    text: '```csharp using Aspose.Words.LowCode;'
  - name: – Define placeholder mappings
    text: '```csharp var placeholderMap = new Dictionary<string, string> { { "{{Company}}",
      "Acme Corp" }, { "{{LogoUrl}}", "https://example.com/logo.png" } }; ```'
  - name: – Run the replacer
    text: '```csharp var replacer = new Replacer();'
  - name: – Call the splitter
    text: '```csharp var splitter = new Splitter();'
  type: HowTo
tags:
- Aspose.Words
- mail merge
- document automation
title: Cara melakukan mail merge dokumen dengan Aspose.Words
url: /id/net/find-and-replace-text/how-to-mail-merge-a-document-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara melakukan mail merge dokumen dengan Aspose.Words

Jika Anda perlu **how to mail merge** data ke dalam template Word, panduan ini menunjukkan solusi end‑to‑end lengkap. Anda akan belajar cara membuat file dokumen yang digabung, mengganti placeholder secara massal, dan memecah DOCX besar berdasarkan heading—semua dengan Aspose.Words LowCode API.

Tutorial ini mencakup tiga tugas dunia nyata:

1. Mail merge array objek sederhana ke dalam template.  
2. Lakukan penggantian placeholder massal pada file yang digabung.  
3. Pecah DOCX besar menjadi file terpisah berdasarkan level heading.  

Tidak diperlukan alat eksternal; prasyarat satu-satunya adalah lingkungan pengembangan .NET (Visual Studio 2022 atau lebih baru) dan lisensi Aspose.Words untuk .NET.

![Aspose.Words mail merge workflow in Visual Studio](image.png)

---

## Cara melakukan mail merge dokumen dengan Aspose.Words

Mail merging menyisipkan baris data ke dalam field merge yang telah ditentukan di dalam template Word. Kelas LowCode `MailMerger` mengabstraksi penanganan OpenXML tingkat rendah, sehingga Anda dapat fokus pada data.

### Langkah 1 – Siapkan sumber data

```csharp
// An anonymous type array represents the data rows.
// Each property name must match a merge field in the template.
var people = new[]
{
    new { Name = "John", Age = 30 },
    new { Name = "Anna", Age = 28 }
};
```

> **Mengapa ini penting:** Nama properti (`Name`, `Age`) langsung dipetakan ke field merge seperti `{{Name}}` dan `{{Age}}` di `Template.docx`. Jika sebuah field tidak ada, Aspose.Words membiarkan placeholder tidak tersentuh, yang membantu Anda menemukan ketidaksesuaian lebih awal.

### Langkah 2 – Jalankan mail merge

```csharp
using Aspose.Words.LowCode;

// Create the merger instance.
var mailMerger = new MailMerger();

// Perform the merge.
//   1️⃣ Input template path
//   2️⃣ Data source (people array)
//   3️⃣ Output path for the merged document
mailMerger.Execute(
    "YOUR_DIRECTORY/Template.docx",
    people,
    "YOUR_DIRECTORY/Result.docx");
```

> **Hasil:** `Result.docx` kini berisi halaman terpisah untuk setiap orang, dengan field merge diganti oleh nilai yang sesuai.

#### Tips profesional
Jika template Anda berisi bagian yang berulang (mis., baris tabel), letakkan field merge di dalam **repeatable content control**. Aspose.Words secara otomatis memperluas kontrol untuk setiap baris data.

---

## Cara membuat dokumen yang digabung dengan penggantian placeholder massal

Setelah mail merge, Anda mungkin perlu menyisipkan nilai perusahaan secara keseluruhan (URL logo, nama perusahaan, dll.) yang tidak termasuk dalam sumber data. Kelas `Replacer` menangani penggantian placeholder massal secara efisien.

### Langkah 3 – Definisikan pemetaan placeholder

```csharp
var placeholderMap = new Dictionary<string, string>
{
    { "{{Company}}", "Acme Corp" },
    { "{{LogoUrl}}", "https://example.com/logo.png" }
};
```

> **Mengapa menggunakan kamus:** Ini memberikan waktu pencarian O(1) untuk setiap placeholder, membuat proses penggantian menjadi linear terhadap ukuran dokumen.

### Langkah 4 – Jalankan replacer

```csharp
var replacer = new Replacer();

replacer.Replace(
    "YOUR_DIRECTORY/Result.docx",   // source document (the merged file)
    placeholderMap,                // map of placeholders → values
    "YOUR_DIRECTORY/Replaced.docx" // output document with replacements
);
```

> **Hasil:** `Replaced.docx` berisi nama perusahaan dan URL logo pada setiap kemunculan `{{Company}}` dan `{{LogoUrl}}`.

#### Kesalahan umum
Placeholder harus **tepat** seperti yang muncul di dokumen, termasuk kurung kurawal dan sensitivitas huruf. Kunci yang tidak cocok secara diam-diam membiarkan placeholder tidak berubah.

---

## Cara memecah file docx berdasarkan heading menggunakan Aspose.Words

Kontrak atau laporan besar sering diatur dengan gaya heading (Heading 1, Heading 2, …). Memecah dokumen semacam itu menjadi bagian-bagian terpisah menyederhanakan proses selanjutnya.

### Langkah 5 – Panggil splitter

```csharp
var splitter = new Splitter();

splitter.SplitByHeading(
    "YOUR_DIRECTORY/LargeDocument.docx", // document to split
    "YOUR_DIRECTORY/OutputFolder");      // folder where each split file is saved
```

> **Apa yang terjadi:** API memindai file sumber untuk paragraf heading. Untuk setiap heading, ia membuat DOCX baru yang dimulai dengan heading tersebut dan menyertakan semua konten berikutnya hingga heading berikutnya pada level yang sama.

#### Penanganan kasus tepi
* **Heading bersarang:** Jika Anda memiliki Heading 2 di bawah Heading 1, splitter membuat file terpisah untuk setiap Heading 2 sambil mempertahankan hierarki di dalam masing‑masing file.
* **Bagian kosong:** Splitter melewatkan heading yang tidak memiliki konten setelahnya, mencegah file berukuran nol byte.

---

## Cara menggunakan Aspose.Words LowCode API dalam proyek nyata

Berikut adalah aplikasi konsol minimal, **runnable** yang menggabungkan tiga langkah tersebut. Salin kode ke dalam proyek konsol .NET 6 baru, ganti `YOUR_DIRECTORY` dengan path absolut atau relatif, dan jalankan.

```csharp
using System;
using System.Collections.Generic;
using Aspose.Words.LowCode;

namespace AsposeMailMergeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Mail merge
            var people = new[]
            {
                new { Name = "John", Age = 30 },
                new { Name = "Anna", Age = 28 }
            };

            var mailMerger = new MailMerger();
            mailMerger.Execute(
                "Docs/Template.docx",
                people,
                "Docs/Result.docx");

            // 2️⃣ Bulk placeholder replacement
            var placeholderMap = new Dictionary<string, string>
            {
                { "{{Company}}", "Acme Corp" },
                { "{{LogoUrl}}", "https://example.com/logo.png" }
            };

            var replacer = new Replacer();
            replacer.Replace(
                "Docs/Result.docx",
                placeholderMap,
                "Docs/Replaced.docx");

            // 3️⃣ Split large document by heading
            var splitter = new Splitter();
            splitter.SplitByHeading(
                "Docs/LargeDocument.docx",
                "Docs/SplitOutput");

            Console.WriteLine("All operations completed successfully.");
        }
    }
}
```

**Expected output**

```
All operations completed successfully.
```

Konsol mengonfirmasi bahwa tiga operasi selesai tanpa pengecualian. Buka folder `Docs` untuk memverifikasi:

* `Result.docx` – hanya data yang digabung.  
* `Replaced.docx` – data yang digabung + placeholder perusahaan.  
* `SplitOutput\*.docx` – satu file per heading dari `LargeDocument.docx`.

---

## Kesimpulan

Anda kini tahu **how to mail merge** data dengan Aspose.Words, **create merged document** file, mengganti placeholder massal, dan **how to split docx** file berdasarkan heading. LowCode API menghilangkan boilerplate OpenXML sambil menjaga kode tetap dapat dibaca dan dipelihara.

**Langkah selanjutnya**

* Jelajahi **how to use aspose** untuk fitur lanjutan seperti field kondisional, penyisipan gambar, atau konversi PDF.  
* Gabungkan splitter dengan layanan latar belakang untuk memproses kontrak masuk secara otomatis.  
* Bereksperimen dengan sumber data khusus (mis., `DataTable` atau JSON) untuk memperluas skenario **create merged document**.

Silakan sesuaikan contoh ini dengan template, model data, dan struktur folder Anda sendiri. Selamat mengotomatisasi!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik terkait erat yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber daya menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Cara mengganti placeholder dalam file docx dengan Aspose.Words](/words/english/net/find-and-replace-text/how-to-replace-placeholders-in-docx-files-with-aspose-words/)
- [Cara Mail Merge dan Mengonversi DOCX ke PDF dalam C# – Panduan Lengkap Aspose](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [Cara Menggabungkan Beberapa File DOCX Menggunakan Aspose.Words untuk Java](/words/english/java/document-merging/using-document-merging/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}