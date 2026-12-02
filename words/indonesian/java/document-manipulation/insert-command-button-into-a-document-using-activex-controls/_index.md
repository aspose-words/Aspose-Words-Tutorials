---
category: general
date: 2026-12-01
description: Masukkan tombol perintah ke dalam dokumen dengan ActiveX. Pelajari cara
  menambahkan tombol interaktif, mengatur teks tombol, dan menambahkan kontrol ActiveX
  dalam beberapa langkah.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: id
lastmod: 2026-12-01
og_description: Masukkan tombol perintah menggunakan kontrol ActiveX. Panduan ini
  menunjukkan cara menambahkan tombol interaktif, mengatur teks tombol, dan menambahkan
  kontrol ActiveX dengan cepat.
og_image_alt: Diagram of a document with an inserted command button
og_title: Menyisipkan tombol perintah dengan ActiveX – panduan langkah demi langkah
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Insert command button into a document with ActiveX. Learn how to add
    interactive button, set button text, and add activex control in a few steps.
  headline: Insert command button into a document using ActiveX controls
  type: TechArticle
tags:
- ActiveX
- OLE
- UI controls
- document automation
title: Menyisipkan tombol perintah ke dalam dokumen menggunakan kontrol ActiveX
url: /id/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Sisipkan tombol perintah ke dalam dokumen menggunakan kontrol ActiveX

Jika Anda perlu **insert command button** ke dalam dokumen, tutorial ini menunjukkan proses lengkapnya. Anda akan melihat cara menambahkan tombol interaktif, mengatur caption-nya, dan menyematkan kontrol ActiveX hanya dengan beberapa baris kode.

Banyak pengembang bertanya-tanya **how to add button** objek ke tata letak bergaya Word tanpa membuka UI lengkap. Pada akhir panduan ini Anda akan memiliki potongan kode yang dapat digunakan kembali yang bekerja dengan library builder yang mendukung OLE, dan Anda akan memahami jebakan dalam pengaturan ukuran, posisi, dan penanganan caption.

## Prasyarat

* Proyek .NET yang menargetkan .NET 6 atau lebih baru (kode juga berfungsi pada .NET Framework 4.8).  
* Referensi ke library pembuatan dokumen yang mengekspos `builder.insertForms2OleControl`.  
* Familiaritas dasar dengan konsep C# dan OLE/ActiveX.

Tidak ada paket NuGet tambahan yang diperlukan selain library builder itu sendiri.

## Sisipkan tombol perintah dengan document builder

Langkah pertama adalah memanggil metode `insertForms2OleControl` milik builder. Metode ini membuat kontrol OLE tipe **CommandButton** dan mengembalikan instance `Forms2OleControl` yang dapat Anda konfigurasi lebih lanjut.

```csharp
using System;
using MyDocBuilder;   // Replace with the actual namespace of your builder library

class Program
{
    static void Main()
    {
        // Create a new document builder (adjust the constructor to your library)
        var builder = new DocumentBuilder();

        // Insert a CommandButton OLE control into the document.
        // Parameters: progId, width (pt), height (pt), left (pt), top (pt)
        Forms2OleControl commandButton = builder.InsertForms2OleControl(
            progId: "CommandButton",   // ProgID of the ActiveX control
            width: 150,                // Width in points
            height: 50,                // Height in points
            left: 200,                 // Left position in points
            top: 100);                 // Top position in points

        // The control is now part of the document; you can manipulate it further.
        Console.WriteLine("Command button inserted successfully.");
    }
}
```

**Mengapa ini berhasil:**  
`InsertForms2OleControl` mendaftarkan kontrol sebagai objek OLE, yang diperlakukan oleh dokumen host seperti elemen tertanam lainnya. Metode ini mengembalikan wrapper yang kuat tipe (`Forms2OleControl`) yang menampilkan properti seperti `Caption`, `Enabled`, dan kaitan event.

## Tambahkan tombol interaktif ke tata letak

Setelah kontrol ada di dalam dokumen, Anda mungkin ingin membuatnya terlihat berbeda secara visual atau menambahkan perilaku UI tambahan. Builder biasanya menyediakan metode untuk mengatur properti langsung pada objek yang dikembalikan.

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**Pro tip:** Saat Anda berencana mendistribusikan dokumen ke pengguna yang mungkin memiliki pengaturan DPI layar yang berbeda, lebih pilih satuan poin (seperti yang ditunjukkan) daripada nilai piksel. Ini memastikan tombol berskala dengan benar di semua perangkat.

## Atur teks tombol (caption)

Salah satu kebutuhan paling umum adalah **set button text** agar pengguna mengetahui apa yang dilakukan kontrol. Properti `Caption` mengatur label yang terlihat pada CommandButton.

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

Jika Anda kemudian perlu mengubah caption berdasarkan kondisi runtime, cukup tetapkan string baru ke `Caption`. Perubahan tersebut disimpan dalam aliran OLE, sehingga dokumen menampilkan teks baru saat dibuka berikutnya.

## Tambahkan kontrol ActiveX – pertimbangan akhir

Saat Anda **add activex control** objek, ingat hal-hal berikut:

| Pertimbangan                | Rekomendasi                                            |
|------------------------------|--------------------------------------------------------|
| Pengaturan keamanan          | Pastikan aplikasi host mempercayai kontrol ActiveX.    |
| Kompatibilitas               | Uji pada versi Office terendah yang ingin Anda dukung. |
| Penanganan event             | Sebagian besar builder memungkinkan Anda mengikat event VBA atau .NET setelah penyisipan. |
| Serialisasi                  | Simpan dokumen setelah setiap modifikasi untuk menghindari kehilangan data. |

Berikut adalah versi ringkas yang menggabungkan semua langkah ke dalam satu metode yang dapat Anda gunakan kembali di seluruh proyek:

```csharp
public static Forms2OleControl InsertCommandButton(
    DocumentBuilder builder,
    double left = 200,
    double top = 100,
    double width = 150,
    double height = 50,
    string caption = "Click Me")
{
    // Insert the ActiveX CommandButton
    var btn = builder.InsertForms2OleControl(
        progId: "CommandButton",
        width: width,
        height: height,
        left: left,
        top: top);

    // Configure basic properties
    btn.Enabled = true;
    btn.Caption = caption;
    btn.ToolTip = $"Button at ({left},{top})";

    return btn;
}
```

**How to add button** menggunakan helper:

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

Menjalankan program akan membuat dokumen yang berisi CommandButton yang berfungsi penuh dan siap untuk interaksi pengguna.

## Output yang diharapkan

Saat Anda membuka dokumen yang dihasilkan di host yang kompatibel (misalnya, Microsoft Word), Anda akan melihat:

* Sebuah tombol persegi panjang yang diposisikan 200 pt dari tepi kiri dan 100 pt dari tepi atas.  
* Ukuran tombol adalah 150 pt × 50 pt.  
* Labelnya menampilkan **Click Me** (atau caption apa pun yang Anda berikan).  

Mengklik tombol akan memicu aksi defaultnya (biasanya placeholder macro) kecuali Anda menambahkan kode event khusus.

## Kesalahan umum dan cara menghindarinya

| Gejala                              | Penyebab                              | Solusi |
|--------------------------------------|---------------------------------------|--------|
| Tombol muncul sebagai kotak kosong   | Aplikasi host memblokir ActiveX       | Sesuaikan pengaturan keamanan atau tanda tangani kontrol. |
| Caption tidak muncul                | Properti salah (`Text` vs `Caption`)  | Gunakan `Caption` untuk kontrol CommandButton. |
| Tombol tidak sejajar                | Mencampur unit piksel dan poin        | Gunakan poin; builder mengharapkan poin. |

## Langkah selanjutnya

* **Add interactive button** aksi dengan menautkan kontrol ke macro VBA atau handler event .NET.  
* Jelajahi kontrol ActiveX lainnya (misalnya, `CheckBox`, `ComboBox`) menggunakan pola `InsertForms2OleControl` yang sama.  
* Jika Anda perlu **add interactive button** di beberapa halaman, enkapsulasi logika penyisipan dalam kelas utilitas seperti yang ditunjukkan di atas.

### Kesimpulan

Anda sekarang tahu cara **insert command button** ke dalam dokumen, menambahkan fitur **add interactive button**, **set button text**, dan dengan benar **add activex control** menggunakan potongan kode C# yang sederhana. Bereksperimenlah dengan ukuran, caption, dan pengikatan event yang berbeda untuk menyesuaikan tombol dengan alur kerja aplikasi Anda.

Selamat coding, dan silakan bagikan variasi Anda di komentar!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Cara Menyisipkan Tombol ActiveX di Word – Mengatur Caption Tombol](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [Cara mengatur posisi tombol dalam dokumen Word dengan Java](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [Buat dokumen Word kosong dan tambahkan tombol ActiveX (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}