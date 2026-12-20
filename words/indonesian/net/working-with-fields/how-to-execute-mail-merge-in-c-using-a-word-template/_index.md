---
category: general
date: 2026-12-20
description: Execute mail merge in C# quickly – learn to load a Word template, fill
  it with data, and automate the merge in minutes.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- execute mail merge
- mail merge word document
- load word template
- fill word template
- automate word merge
language: id
lastmod: 2026-12-20
og_description: Jalankan mail merge di C# untuk memuat template Word, mengisinya dengan
  data, dan mengotomatiskan proses merge. Ikuti panduan langkah demi langkah untuk
  solusi lengkap yang dapat dijalankan.
og_image_alt: Screenshot of a C# console app performing a Word mail merge
og_title: Execute mail merge in C# – load, fill, and automate a Word template
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  headline: How to execute mail merge in C# using a Word template
  type: TechArticle
- description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  name: How to execute mail merge in C# using a Word template
  steps:
  - name: Prerequisites
    text: '| Requirement | Reason | |-------------|--------| | .NET 6.0 or later |
      Provides modern language features and long‑term support. | | Aspose.Words for
      .NET (NuGet `Aspose.Words`) | Supplies the `Document` class and mail‑merge functionality.
      | | A Word template (`template.docx`) containing merge field'
  - name: – Load the Word template
    text: '```csharp using Aspose.Words; using System.IO;'
  - name: – Create and populate a `DataTable`
    text: '```csharp using System.Data;'
  - name: – Execute the mail‑merge
    text: '```csharp // Step 3: Perform the mail merge using the prepared DataTable
      doc.MailMerge.Execute(dataTable); ```'
  - name: – Save the merged result
    text: '```csharp // Step 4: Save the merged document to a new file string outputPath
      = Path.Combine(AppContext.BaseDirectory, "merged.docx"); doc.Save(outputPath);
      ```'
  - name: – Verify the operation
    text: '```csharp Console.WriteLine($"Merged document saved to: {outputPath}");
      ```'
  type: HowTo
tags:
- C#
- Aspose.Words
- Document Automation
title: Cara menjalankan mail merge di C# menggunakan template Word
url: /id/net/working-with-fields/how-to-execute-mail-merge-in-c-using-a-word-template/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menjalankan mail merge di C# menggunakan templat Word

Jika Anda perlu **menjalankan mail merge** dalam aplikasi .NET, panduan ini menunjukkan cara **memuat templat Word**, mengisinya dengan `DataTable`, dan **mengotomatisasi word merge** dengan hanya beberapa baris kode. Baik Anda membuat surat pribadi, faktur, atau sertifikat, pola yang ditunjukkan di sini bekerja untuk **dokumen word mail merge** apa pun.

Anda akan menyelesaikan tutorial dengan program lengkap yang siap‑jalan yang membuat file `.docx` yang digabungkan dari sebuah templat. Prasyarat satu-satunya adalah .NET SDK terbaru dan perpustakaan Aspose.Words untuk .NET.

## Apa yang akan Anda pelajari

* Bagaimana cara **memuat templat word** dengan aman.  
* Bagaimana cara **mengisi templat word** dengan field menggunakan `DataTable`.  
* Bagaimana cara **menjalankan mail merge** dengan API `Document.MailMerge` bawaan.  
* Bagaimana cara **mengotomatisasi word merge** untuk pemrosesan batch atau pekerjaan terjadwal.  
* Tips untuk menangani kasus tepi seperti field yang hilang atau kumpulan data yang besar.

### Prasyarat

| Persyaratan | Alasan |
|-------------|--------|
| .NET 6.0 atau lebih baru | Menyediakan fitur bahasa modern dan dukungan jangka panjang. |
| Aspose.Words untuk .NET (NuGet `Aspose.Words`) | Menyediakan kelas `Document` dan fungsionalitas mail‑merge. |
| Templat Word (`template.docx`) yang berisi field merge seperti `«FirstName»` dan `«LastName»` | Sumber **dokumen word mail merge**. |
| Pengetahuan dasar C# | Diperlukan untuk memahami alur kode. |

> **Pro tip:** Simpan templat Anda dalam folder yang merupakan bagian dari proyek dan atur properti *Copy to Output Directory* menjadi *Copy always*; ini menjamin jalur berfungsi baik di Visual Studio maupun setelah dipublikasikan.

## Jalankan mail merge dengan Aspose.Words

Inti solusi adalah alur lima langkah yang mencerminkan potongan kode di bawah ini. Setiap langkah dijelaskan, diikuti oleh program lengkap yang dapat dijalankan.

### Langkah 1 – Muat templat Word

```csharp
using Aspose.Words;
using System.IO;

// Step 1: Load the template document that contains merge fields
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

*Mengapa ini penting*: Memuat templat membuat objek `Document` dalam memori yang mewakili **dokumen word mail merge**. Jika file tidak ditemukan, Aspose.Words melempar `FileNotFoundException`, sehingga penggunaan `Path.Combine` dengan `AppContext.BaseDirectory` memastikan jalur yang dapat diandalkan.

### Langkah 2 – Buat dan isi `DataTable`

```csharp
using System.Data;

// Step 2: Build a DataTable that matches the merge fields
DataTable dataTable = new DataTable();
dataTable.Columns.Add("FirstName");
dataTable.Columns.Add("LastName");

// Add rows – each row becomes one merged document instance
dataTable.Rows.Add("John", "Doe");
dataTable.Rows.Add("Jane", "Smith");
```

*Mengapa ini penting*: `DataTable` berfungsi sebagai sumber data untuk operasi **mengisi templat word**. Nama kolom harus persis cocok dengan nama field merge di templat; jika tidak, field tersebut tetap tidak berubah dalam output.

### Langkah 3 – Jalankan mail‑merge

```csharp
// Step 3: Perform the mail merge using the prepared DataTable
doc.MailMerge.Execute(dataTable);
```

Saat Anda **menjalankan mail merge**, Aspose.Words mengiterasi setiap `DataRow`, mengganti field merge yang sesuai, dan menulis hasilnya kembali ke `doc`. Metode ini melempar `ArgumentException` jika ada nama kolom yang tidak ada di templat, membantu Anda menangkap ketidaksesuaian lebih awal.

### Langkah 4 – Simpan hasil yang digabungkan

```csharp
// Step 4: Save the merged document to a new file
string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
doc.Save(outputPath);
```

Menyimpan dokumen menulis output **mengotomatisasi word merge** ke disk. File yang dihasilkan berisi satu dokumen kontinu dengan semua baris digabungkan secara berurutan. Jika Anda memerlukan file terpisah per baris, Anda dapat melakukan loop pada baris-baris dan mengkloning templat untuk setiap iterasi (lihat bagian “Skenario lanjutan” di bawah).

### Langkah 5 – Verifikasi operasi

```csharp
Console.WriteLine($"Merged document saved to: {outputPath}");
```

Pesan konsol mengonfirmasi bahwa merge berhasil dan memberi tahu Anda di mana menemukan file tersebut.

## Memuat templat Word – praktik terbaik

* **Absolute vs. relative paths** – Gunakan `Path.Combine(AppContext.BaseDirectory, "template.docx")` untuk deployment yang dapat diandalkan.  
* **Encoding** – Templat harus berupa `.docx` Open XML yang valid. File biner `.doc` juga didukung tetapi mungkin memerlukan konversi.  
* **Read‑only protection** – Jika templat bersifat read‑only, Aspose.Words tetap dapat memuatnya, tetapi pastikan jalur output mengarah ke lokasi yang dapat ditulisi.

```csharp
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

## Isi templat Word dengan data dinamis

Selain `DataTable` sederhana, Anda dapat menyediakan koleksi objek CLR biasa. Aspose.Words memetakan nama properti ke field merge secara otomatis.

```csharp
public class Person
{
    public string FirstName { get; set; }
    public string LastName  { get; set; }
}

// Example usage
var people = new List<Person>
{
    new Person { FirstName = "Alice", LastName = "Brown" },
    new Person { FirstName = "Bob",   LastName = "White" }
};

Document doc = new Document(templatePath);
doc.MailMerge.Execute(people);
doc.Save(Path.Combine(AppContext.BaseDirectory, "merged_people.docx"));
```

Pendekatan ini terasa lebih alami ketika data Anda berasal dari ORM seperti Entity Framework.

## Mengotomatisasi word merge untuk pekerjaan batch

Saat Anda perlu menghasilkan ribuan surat pribadi setiap malam, bungkus logika merge dalam layanan latar belakang atau Azure Function terjadwal. Poin penting:

* **Reuse the template** – Muat sekali, lalu kloning untuk setiap iterasi guna menghindari I/O berulang.  
* **Stream the output** – Gunakan `MemoryStream` untuk menghindari I/O disk ketika hasil dikirim langsung ke email atau penyimpanan cloud.  
* **Handle missing fields** – Atur `doc.MailMerge.UseNonMergeFields = true` untuk membiarkan field yang tidak dikenal tidak berubah, atau log mereka untuk perbaikan nanti.

```csharp
foreach (var person in people)
{
    // Clone the original template to keep it pristine
    Document clone = (Document)doc.Clone();

    // Execute the merge for a single record
    clone.MailMerge.Execute(new[] { person });

    // Write to a memory stream instead of a file
    using var stream = new MemoryStream();
    clone.Save(stream, SaveFormat.Docx);
    // Send `stream` to an email service or upload to Azure Blob Storage
}
```

## Contoh lengkap yang dapat dijalankan

Salin kode di bawah ini ke dalam proyek konsol `.NET 6` baru, tambahkan paket NuGet `Aspose.Words`, dan letakkan file `template.docx` di root proyek.

```csharp
using System;
using System.Data;
using System.IO;
using Aspose.Words;

namespace MailMergeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // Step 1: Load the Word template that contains merge fields
            // -----------------------------------------------------------------
            string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
            Document doc = new Document(templatePath);

            // -----------------------------------------------------------------
            // Step 2: Build the data source (DataTable) for the merge fields
            // -----------------------------------------------------------------
            DataTable dataTable = new DataTable();
            dataTable.Columns.Add("FirstName");
            dataTable.Columns.Add("LastName");
            dataTable.Rows.Add("John", "Doe");
            dataTable.Rows.Add("Jane", "Smith");

            // -----------------------------------------------------------------
            // Step 3: Execute the mail‑merge – this is where we *execute mail merge*
            // -----------------------------------------------------------------
            doc.MailMerge.Execute(dataTable);

            // -----------------------------------------------------------------
            // Step 4: Save the merged document – the result of the *automate word merge* step
            // -----------------------------------------------------------------
            string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
            doc.Save(outputPath);

            // -----------------------------------------------------------------
            // Step 5: Verify the operation
            // -----------------------------------------------------------------
            Console.WriteLine($"Merged document saved to: {outputPath}");
        }
    }
}
```

**Output yang diharapkan**

```
Merged document saved to: C:\YourProject\bin\Debug\net6.0\merged.docx
```

Buka `merged.docx` – Anda akan melihat dua surat, satu untuk **John Doe** dan satu lagi untuk **Jane Smith**, masing‑masing dengan field merge yang telah diganti sesuai.

## Pertanyaan umum dan penanganan kasus tepi

| Pertanyaan | Jawaban |
|----------|--------|
| *Bagaimana jika field merge tidak ada di templat?* | `doc.MailMerge.Execute` melempar `ArgumentException`. Validasi nama kolom terlebih dahulu, atau atur `doc.MailMerge.UseNonMergeFields = true` untuk mengabaikan field yang hilang. |
| *Bisakah saya menggabungkan gambar atau konten kaya?* | Ya. Implementasikan `doc.MailMerge.FieldMergingCallback` dan panggil `DocumentBuilder.InsertImage` di dalam callback. |
| *Bagaimana cara menghasilkan file terpisah per baris?* | Lakukan loop melalui `DataTable.Rows`, kloning `Document` asli untuk setiap baris, jalankan merge untuk baris tunggal tersebut, dan panggil `Save` dengan nama file unik. |
| *Apakah merge aman untuk thread?* | Kelas `Document` **tidak** thread‑safe. Buat instance `Document` terpisah per thread atau lindungi merge dengan lock. |

## Kesimpulan

Anda sekarang tahu cara **menjalankan mail merge** di C# dengan memuat templat Word, mengisinya dengan data, dan **mengotomatisasi word merge** untuk skenario dokumen tunggal maupun batch. Dari sini Anda dapat bereksperimen dengan callback khusus untuk gambar, men‑stream output ke layanan cloud, atau mengintegrasikan logika ke dalam pekerja latar belakang untuk pembuatan dokumen berskala besar. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik terkait erat yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber daya menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Cara Mail Merge dan Mengonversi DOCX ke PDF di C# – Panduan Lengkap Aspose](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [Pindah ke Merge Field di Dokumen Word](/words/english/net/add-content-using-documentbuilder/move-to-merge-field/)
- [Sisipkan Dokumen pada Mail Merge](/words/english/net/clone-and-combine-documents/insert-document-at-mail-merge/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}