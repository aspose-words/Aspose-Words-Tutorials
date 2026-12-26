---
category: general
date: 2026-12-20
description: Buat bentuk persegi panjang dalam dokumen Word menggunakan Java, kemudian
  grupkan bentuk-bentuk di Word, tambahkan bentuk garis, atur warna isi, dan atur
  warna garis.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create rectangle shape
- group shapes in word
- add line shape
- set fill color
- set line color
language: id
lastmod: 2026-12-20
og_description: Buat bentuk persegi panjang dalam dokumen Word menggunakan Java, kemudian
  grupkan bentuk-bentuk di Word, tambahkan bentuk garis, atur warna isi, dan atur
  warna garis.
og_image_alt: Screenshot of a Word document containing a grouped rectangle and line
  shape created with Java
og_title: Create rectangle shape and group shapes in Word with Java
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create rectangle shape in a Word document using Java, then group shapes
    in Word, add line shape, set fill color, and set line color.
  headline: Create rectangle shape and group shapes in Word with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Buat bentuk persegi panjang dan grupkan bentuk di Word dengan Java
url: /id/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Membuat bentuk persegi panjang dan mengelompokkan bentuk di Word dengan Java

Jika Anda perlu **membuat bentuk persegi panjang** dalam dokumen Word menggunakan Java, panduan ini menunjukkan cara melakukannya secara tepat. Anda juga akan belajar **mengelompokkan bentuk di Word**, **menambahkan bentuk garis**, **mengatur warna isi**, dan **mengatur warna garis**—semua dalam satu contoh yang dapat dijalankan.

Bekerja dengan Word secara programatik sering terasa seperti mengelola banyak objek kecil. Tutorial ini menghilangkan dugaan dengan memandu Anda melalui setiap langkah, mulai dari inisialisasi dokumen hingga menyimpan file akhir. Pada akhir tutorial Anda akan memiliki file `.docx` yang berisi sebuah persegi panjang dan sebuah garis, keduanya berada dalam sebuah `GroupShape`.

## Prasyarat

Sebelum memulai, pastikan Anda memiliki:

* Java 17 (atau JDK terbaru apa pun) terpasang.
* Perpustakaan Aspose.Words for Java ditambahkan ke proyek Anda (koordinat Maven Central: `com.aspose:aspose-words:23.12`).
* Familiaritas dasar dengan sintaks Java dan pemrograman berorientasi objek.

Tidak ada alat tambahan yang diperlukan; kode ini dapat dijalankan di platform apa pun yang mendukung Java.

## Langkah 1: Membuat bentuk persegi panjang dengan DocumentBuilder

Tugas pertama adalah membuat dokumen kosong dan menyisipkan sebuah persegi panjang. Persegi panjang ini nantinya akan menjadi bagian dari sebuah bentuk yang dikelompokkan.

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Initialize a new empty document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Insert a rectangle shape (300 × 200 points) as a container
        // This container will later hold the rectangle and the line.
        GroupShape group = builder.insertGroupShape(300, 200);
```

*Mengapa langkah ini penting:* `DocumentBuilder` menyediakan API tingkat tinggi untuk menyisipkan objek langsung ke alur dokumen. Dengan membuat `GroupShape` terlebih dahulu, Anda memastikan baik persegi panjang maupun garis berada dalam ruang koordinat yang sama, sehingga penempatan selanjutnya menjadi dapat diprediksi.

## Langkah 2: Mengelompokkan bentuk di Word menggunakan GroupShape

`GroupShape` berfungsi seperti kanvas yang dapat menampung beberapa bentuk anak. Menambahkan persegi panjang ke dalam grup menjaga keteraturannya dan memungkinkan transformasi kolektif (misalnya, memindahkan kedua bentuk sekaligus).

```java
        // Create a rectangle shape
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);          // Width in points
        rectangle.setHeight(80);          // Height in points
        rectangle.setLeft(10);            // X‑offset inside the group
        rectangle.setTop(10);             // Y‑offset inside the group

        // Add the rectangle to the group
        group.appendChild(rectangle);
```

*Tip:* Sesuaikan `setLeft` dan `setTop` untuk memposisikan persegi panjang tepat di tempat yang Anda inginkan di dalam grup.

## Langkah 3: Menambahkan bentuk garis ke grup

Sekarang kita menyisipkan sebuah garis yang akan berbagi sistem koordinat yang sama dengan persegi panjang. Ini menunjukkan cara **menambahkan bentuk garis** ke dalam koleksi yang dikelompokkan.

```java
        // Create a line shape
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);               // Length of the line
        line.setHeight(0);                // Height is zero for a straight line
        line.setLeft(120);                // Position it to the right of the rectangle
        line.setTop(40);                  // Align vertically with the rectangle

        // Add the line to the same group
        group.appendChild(line);
```

*Mengapa ini berhasil:* Penampilan visual sebuah garis didefinisikan oleh lebar dan properti `LineFormat`, bukan oleh tinggi. Dengan mengatur tinggi menjadi `0`, garis tetap horizontal sempurna.

## Langkah 4: Mengatur warna isi untuk persegi panjang

Persegi panjang tanpa isi tidak terlihat di atas halaman putih. Gunakan **set fill color** untuk membuatnya menonjol.

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*Catatan praktis:* `java.awt.Color` menyediakan beragam warna bawaan. Anda juga dapat membuat warna khusus dengan `new Color(r, g, b)`.

## Langkah 5: Mengatur warna garis untuk garis

Demikian pula, sebuah garis memerlukan warna stroke agar terlihat. Langkah ini memperlihatkan **set line color**.

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*Tip:* `LineFormat` mengontrol tidak hanya warna tetapi juga gaya dash, ketebalan, dan ujung cap. Jangan ragu menjelajahi `setWeight`, `setDashStyle`, dll., untuk visual yang lebih kaya.

## Langkah 6: Menyimpan dokumen dengan bentuk yang dikelompokkan

Akhirnya, tulis dokumen ke disk. File yang dihasilkan berisi persegi panjang dan garis, keduanya berada dalam satu grup.

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**Hasil yang diharapkan:** Membuka `GroupShapeDemo.docx` di Microsoft Word menampilkan persegi panjang abu‑abu muda dan garis horizontal biru, keduanya dapat dipilih sebagai satu objek yang dikelompokkan. Anda dapat memindahkan, mengubah ukuran, atau memutar keduanya bersama-sama, yang ideal untuk membuat diagram kompleks secara programatik.

## Contoh lengkap yang dapat dijalankan

Berikut adalah program lengkap tanpa bagian yang dihilangkan. Salin ke file `InsertGroupShapeDemo.java`, tambahkan dependensi Aspose.Words, dan jalankan.

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Step 2: Insert a GroupShape that will act as a container
        GroupShape group = builder.insertGroupShape(300, 200);

        // Step 3: Create a rectangle, configure its size, position and fill
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);
        rectangle.setHeight(80);
        rectangle.setLeft(10);
        rectangle.setTop(10);
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
        group.appendChild(rectangle);

        // Step 4: Create a line, set its dimensions, position and color
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);
        line.setHeight(0);
        line.setLeft(120);
        line.setTop(40);
        line.getLineFormat().setColor(java.awt.Color.BLUE);
        group.appendChild(line);

        // Step 5: Save the document
        doc.save("GroupShapeDemo.docx");
    }
}
```

Jalankan program dengan:

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

File `GroupShapeDemo.docx` yang dihasilkan akan berada di direktori saat ini.

## Pertanyaan umum dan kasus tepi

| Pertanyaan | Jawaban |
|----------|--------|
| **Apakah saya dapat menambahkan lebih dari dua bentuk?** | Ya. Panggil `group.appendChild(yourShape)` untuk setiap bentuk tambahan. |
| **Bagaimana jika saya membutuhkan grup yang diputar?** | Setelah membuat grup, gunakan `group.setRotationAngle(angleInDegrees)` untuk memutar seluruh koleksi. |
| **Apakah ada batas ukuran grup?** | Ukuran grup ditentukan oleh dimensi yang Anda berikan ke `insertGroupShape(width, height)`. Tingkatkan nilai tersebut jika bentuk Anda melampaui batas saat ini. |
| **Bagaimana cara mengubah border persegi panjang?** | Gunakan `rectangle.getLineFormat().setColor(Color.BLACK)` dan `rectangle.getLineFormat().setWeight(1.0)` untuk mengatur warna dan ketebalan border. |
| **Versi Aspose.Words apa yang diperlukan?** | Kode ini bekerja dengan Aspose.Words for Java 23.12 ke atas; versi sebelumnya mungkin memiliki tanda tangan metode yang berbeda. |

## Kesimpulan

Anda telah mempelajari cara **membuat bentuk persegi panjang** dalam dokumen Word dengan Java, **mengelompokkan bentuk di Word**, **menambahkan bentuk garis**, **mengatur warna isi**, dan **mengatur warna garis**. Contoh end‑to‑end ini memberikan fondasi yang kuat untuk membangun dokumen Word yang lebih kaya secara programatik.

Selanjutnya, pertimbangkan untuk mengeksplorasi:

* **Menerapkan teks pada bentuk** (`Shape.setText`).
* **Menggunakan `ShapeType.OVAL` atau `ShapeType.PICTURE`** untuk variasi visual yang lebih banyak.
* **Mengekspor dokumen ke PDF** (`doc.save("output.pdf", SaveFormat.PDF)`).

Silakan bereksperimen dengan warna, ukuran, dan transformasi grup yang berbeda untuk memenuhi kebutuhan pelaporan atau pembuatan diagram Anda sendiri. Selamat coding!


## Apa yang Harus Anda Pelajari Selanjutnya?


Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber daya menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Add rectangle shape and group shapes in Java](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [How to create and insert ellipse and rectangle shapes inside a group shape in a Word document using Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Create word document java – hide shape and set fill color](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}