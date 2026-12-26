---
category: general
date: 2026-12-22
description: Pelajari cara membuat model AI khusus di Java dengan Aspose.Words, mengintegrasikan
  LLM lokal, dan mengedit paragraf Word untuk membuat teks lebih formal atau mengganti
  teks paragraf.
draft: false
keywords:
- create custom ai model
- integrate local llm
- how to edit paragraph
- how to make text formal
- rewrite word paragraph
- replace paragraph text
lastmod: 2026-12-22
og_description: Pelajari cara membuat model AI khusus di Java dengan Aspose.Words,
  mengintegrasikan LLM lokal, dan mengedit paragraf Word untuk membuat teks lebih
  formal atau mengganti teks paragraf.
og_image_alt: Diagram showing Java code editing a Word paragraph with a custom AI
  model
og_title: Buat model AI khusus untuk mengedit paragraf Word di Java
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to create a custom AI model in Java with Aspose.Words, integrate
    a local LLM, and edit Word paragraphs to make text more formal or replace paragraph
    text.
  headline: Create custom AI model to edit Word paragraphs in Java
  type: TechArticle
- questions:
  - answer: Yes, just point `AiModelEndpoint` at `http://localhost:8000/v1`.
    question: Can I use a local LLM?
  - answer: No, a local server works offline after it’s started.
    question: Do I need an internet connection?
  - answer: Version 23.9 or newer.
    question: Which Aspose.Words version is required?
  - answer: The paragraph style stays intact because we replace only the text runs.
    question: Will formatting be preserved?
  - answer: Under a minute for a typical 200‑word paragraph on a modern laptop.
    question: How long does the demo take?
  type: FAQPage
tags:
- custom AI model
- Aspose.Words
- Java AI integration
- Word paragraph editing
title: Buat model AI khusus untuk mengedit paragraf Word di Java
url: /id/java/ai-machine-learning-integration/create-custom-ai-model-edit-word-paragraphs-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Buat model AI khusus – edit paragraf Word dengan Java

Pernah membutuhkan **create custom AI model** yang dapat memperhalus sebuah paragraf di dalam file Word? Mungkin Anda memiliki sekumpulan kontrak yang terdengar terlalu santai, dan Anda ingin membuat teks menjadi lebih formal dengan satu baris kode. Kabar baiknya, Anda bisa melakukannya—tanpa layanan eksternal, tanpa SDK berat, hanya Aspose.Words untuk Java dan endpoint yang kompatibel dengan OpenAI.

Dalam tutorial ini kita akan melewati setiap langkah yang diperlukan untuk **create custom AI model**, menghubungkannya ke server LLM lokal, dan kemudian menggunakannya untuk *mengganti teks paragraf* dengan versi yang lebih formal. Pada akhir tutorial Anda akan memiliki program Java yang dapat **edit paragraph with AI**, menulis ulang paragraf Word, dan menyimpan hasilnya kembali ke disk. Tanpa basa‑basi, hanya solusi praktis yang dapat Anda salin‑tempel ke proyek Anda sendiri.

> **Apa yang Anda perlukan**  
> • Java 17 atau lebih baru (kode dapat dikompilasi dengan versi lebih lama, tetapi 17 adalah pilihan yang tepat)  
> • Aspose.Words untuk Java 23.9 (atau rilis terbaru)  
> • Server LLM yang kompatibel dengan OpenAI yang sedang berjalan (misalnya, Ollama, LocalAI) yang mendengarkan pada `http://localhost:8000/v1`  
> • Dokumen Word input (`input.docx`) yang ditempatkan di folder yang Anda kontrol  

Jika Anda bertanya‑tanya *mengapa harus membangun model khusus* alih‑alih memanggil OpenAI secara langsung, jawabannya adalah fleksibilitas: Anda mengontrol endpoint, dapat mengganti model tanpa mengubah kode, dan menjaga kunci API tetap di luar repositori sumber Anda. Mari kita mulai.

## Jawaban cepat
- **Bisakah saya menggunakan LLM lokal?** Ya, cukup arahkan `AiModelEndpoint` ke `http://localhost:8000/v1`.  
- **Apakah saya memerlukan koneksi internet?** Tidak, server lokal dapat bekerja offline setelah dijalankan.  
- **Versi Aspose.Words mana yang diperlukan?** Versi 23.9 atau lebih baru.  
- **Apakah format akan tetap terjaga?** Gaya paragraf tetap utuh karena kita hanya mengganti run teks.  
- **Berapa lama demo ini berlangsung?** Di bawah satu menit untuk paragraf sekitar 200 kata pada laptop modern.

## Apa itu create custom AI model?
`create custom AI model` mengacu pada konfigurasi Aspose.Words untuk memanggil model bahasa eksternal yang kompatibel dengan OpenAI dan Anda host sendiri. Ini memungkinkan Anda melakukan penyuntingan berbasis AI tanpa mengirim data ke layanan cloud pihak ketiga, memberi Anda kontrol penuh atas privasi, latensi, dan versi model sambil menjaga integrasi tetap sederhana.

## Mengapa menggunakan LLM lokal untuk mengedit paragraf Word?
Menggunakan LLM lokal memberi Anda kontrol penuh atas privasi data, latensi, dan versi model. Aspose.Words dapat berkomunikasi dengan endpoint apa pun yang mengikuti skema chat OpenAI, sehingga Anda dapat beralih dari Ollama ke Azure OpenAI hanya dengan mengubah satu URL dan kunci API.

## Create custom AI model – penyiapan dan konfigurasi

Pertama kita harus memberi tahu Aspose.Words di mana LLM kami berada. Kelas `AiModelEndpoint` menyimpan URL dan kunci API opsional. Karena kita menggunakan server lokal, kuncinya dapat berupa string kosong, tetapi parameternya tetap diperlukan.

**Jawaban langsung:** Definisikan sebuah `AiModelEndpoint` dengan URL server lokal dan kunci API kosong; objek ini memberi tahu Aspose.Words ke mana mengirim semua permintaan AI.

`AiModelEndpoint` adalah kontainer sederhana yang menyimpan alamat endpoint dan token autentikasi untuk layanan AI.  
```java
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required
```

> **Pro tip:** Jika Anda beralih ke model yang di‑host (misalnya, Azure OpenAI), cukup ubah URL dan kunci—tidak ada perubahan kode lain yang diperlukan.

## Muat dokumen Word

Sekarang kita membawa file sumber ke memori. `Document` dapat membaca `.docx`, `.doc`, `.rtf`, dan banyak format lainnya, tetapi untuk contoh ini kita tetap pada `.docx`.

**Jawaban langsung:** Buat objek `Document` dengan path ke `input.docx`; Aspose.Words akan memuat file ke dalam model objek yang dapat dimanipulasi.

`Document` adalah objek tingkat atas Aspose.Words yang mewakili satu file Word dalam memori.  
```java
        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");
```

Pastikan `YOUR_DIRECTORY` mengarah ke folder yang nyata; jika tidak Anda akan mendapat `FileNotFoundException`. Pada aplikasi dunia nyata Anda mungkin melewatkan path sebagai argumen baris perintah atau membacanya dari file konfigurasi.

## Inisialisasi model AI khusus

Kita membuat sebuah `AiModel` bertipe `CUSTOM` dan memberikannya endpoint yang telah didefinisikan sebelumnya. Ini memberi tahu Aspose.Words untuk merutekan semua panggilan AI melalui server kami sendiri.

**Jawaban langsung:** Bangun sebuah `AiModel` dengan `AiModelType.CUSTOM` dan `AiModelEndpoint` yang telah dibuat; Aspose.Words akan menggunakan model ini untuk setiap pemanggilan `editText`.

`AiModel` mengenkapsulasi tipe model, endpoint, dan nama model opsional, memungkinkan Aspose.Words menghasilkan payload JSON yang tepat untuk LLM.  
```java
        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);
```

`AiModel` mewakili konfigurasi model AI yang digunakan Aspose.Words saat berkomunikasi dengan layanan bahasa.

## Ambil dan tulis ulang paragraf pertama

Di sinilah kita **menjadikan teks lebih formal**. Kita mengambil paragraf pertama, mengirim teks mentahnya ke model dengan prompt, dan menerima versi yang telah diedit.

**Jawaban langsung:** Panggil `editText` pada teks paragraf pertama dengan prompt “Make it more formal”; metode ini mengembalikan string hasil revisi dari LLM.

`editText` mengirim payload JSON seperti `{ "model": "...", "messages": [{ "role":"user", "content":"<text>\nMake it more formal"}] }` ke endpoint yang dikonfigurasi dan mengembalikan balasan model.  
```java
        // Step 4: Retrieve the first paragraph and ask the model to rewrite it
        Paragraph firstParagraph = document.getFirstSection()
                                            .getBody()
                                            .getParagraphs()
                                            .get(0);
        String rewrittenText = llmModel.editText(
                firstParagraph.getText(),
                "Make it more formal");
```

`editText` mengirim teks paragraf ke model AI dan mengembalikan konten yang telah direvisi sebagai string biasa.

> **Mengapa ini berhasil:** LLM melihat paragraf asli dan instruksi, lalu membalas dengan teks yang telah direvisi.

## Ganti konten paragraf asli

Sekarang kita **replace paragraph text** di dalam model objek Word. Kita mengosongkan semua run yang ada (potongan teks tingkat rendah) dan menyisipkan `Run` baru yang berisi string yang dihasilkan AI.

**Jawaban langsung:** Hapus semua objek `Run` yang ada dari paragraf, lalu tambahkan `Run` baru yang berisi teks yang dihasilkan AI, sambil mempertahankan gaya paragraf.

`Run` mewakili rangkaian karakter berformat seragam. Dengan membuat `Run` baru di dalam `Paragraph` yang sudah ada, Anda mempertahankan gaya asli sambil menukar teks.  
```java
        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));
```

`Run` adalah segmen teks dengan format seragam dalam sebuah paragraf.

Hati‑hati jangan memanggil `firstParagraph.setText()`—metode itu akan menghilangkan semua format. Menggunakan `Run` mempertahankan gaya paragraf (heading, bullet, dll.) sambil menukar karakter sebenarnya.

## Simpan dokumen yang telah diedit

Akhirnya, kita menulis dokumen yang telah dimodifikasi kembali ke disk. Anda dapat menimpa file asli atau, seperti yang kami lakukan di sini, membuat salinan baru.

**Jawaban langsung:** Panggil `document.save("output.docx")` untuk menulis perubahan; Aspose.Words menangani semua konversi format secara otomatis.

`Document.save` menentukan format output dari ekstensi file, sehingga memberikan “output.docx” menulis file Word.  
```java
        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

`Document.save` menulis dokumen dalam memori ke file dengan format yang ditentukan.

Saat Anda membuka `output.docx` Anda akan melihat paragraf pertama kini terdengar jauh lebih formal. Jika LLM tidak mengikuti instruksi dengan sempurna, Anda dapat menyesuaikan prompt atau mencoba versi model yang berbeda.

## Contoh lengkap yang dapat dijalankan

Berikut adalah program lengkap—salin ke `LlmDemo.java`, sesuaikan path, dan jalankan dengan `javac` + `java`.

**Jawaban langsung:** Contoh lengkap menggabungkan konfigurasi endpoint, pemuatan dokumen, inisialisasi model AI, penyuntingan teks, dan penyimpanan—semua dalam satu metode `main`.

```java
import com.aspose.words.*;
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required

        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");

        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);

        // Step 4: Retrieve the first paragraph and ask the model to rewrite it
        Paragraph firstParagraph = document.getFirstSection()
                                            .getBody()
                                            .getParagraphs()
                                            .get(0);
        String rewrittenText = llmModel.editText(
                firstParagraph.getText(),
                "Make it more formal");

        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));

        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

**Output yang diharapkan:** Buka `output.docx` dan Anda akan melihat paragraf asli telah diubah. Misalnya, kalimat santai seperti “We’ll get the thing done soon.” dapat menjadi “We shall complete the task promptly.” Pilihan kata tepat tergantung pada model yang Anda gunakan.

## Pertanyaan umum & kasus tepi

### Bagaimana jika dokumen saya memiliki beberapa bagian?

Kode di atas hanya menyentuh *paragraf pertama* dari *bagian pertama*. Untuk **edit paragraph with AI** di seluruh file, lakukan loop melalui `document.getSections()` dan kemudian setiap `section.getBody().getParagraphs()`. Ingat untuk melewatkan paragraf kosong, karena LLM akan menerima string kosong dan tidak mengembalikan apa‑apa.

### Bagaimana menangani paragraf besar yang melebihi batas token?

Sebagian besar LLM membatasi input sekitar 4 000 token. Jika sebuah paragraf sangat panjang, bagi menjadi potongan yang lebih kecil sebelum memanggil `editText`. Anda dapat menggunakan kembali instance `AiModel` yang sama; cukup perhatikan batas laju pada server lokal Anda. Membagi memastikan setiap permintaan tetap dalam jendela token model dan menghindari kesalahan pemotongan.

### Bisakah saya menggunakan instruksi lain, seperti “summarize” atau “translate to French”?

Tentu saja. Argumen kedua `editText` bersifat bebas. Untuk ringkasan Anda dapat mengirim `"Summarize in one sentence"`. Untuk terjemahan, `"Translate to French, keep the tone formal"` bekerja dengan baik. Fleksibilitas ini memungkinkan Anda **replace paragraph text** untuk banyak skenario tanpa mengubah kode.

### Bagaimana jika server LLM saya memerlukan HTTPS dengan sertifikat self‑signed?

`AiModelEndpoint` menerima URL dengan `https://`. Jika sertifikat tidak dipercaya, Anda harus mengonfigurasi konteks SSL Java untuk mempercayainya, atau menjalankan server dengan sertifikat yang valid. Pengaturan itu berada di luar lingkup tutorial ini tetapi sudah didokumentasikan dengan baik dalam panduan SSL Java.

## Tips untuk integrasi siap produksi

| Tips | Mengapa penting |
|------|-----------------|
| **Cache endpoint** | Membuat ulang `AiModelEndpoint` pada setiap permintaan menambah beban. |
| **Batch edits** | Jika Anda memiliki banyak paragraf, kirimkan dalam satu permintaan (misalnya, array JSON) untuk mengurangi latensi. |
| **Validasi output LLM** | Selalu periksa string yang dikembalikan untuk nilai null atau kosong sebelum disisipkan. |
| **Log prompt dan respons** | Membantu debugging dan kepatuhan ketika Anda menulis ulang teks hukum. |
| **Fallback yang elegan** | Jika LLM mati, kembali ke paragraf asli atau lakukan penyuntingan heuristik sederhana. |

## Pertanyaan yang sering diajukan

**T: Bisakah saya menggunakan pendekatan ini dengan LLM berbasis cloud seperti Azure OpenAI?**  
J: Ya. Ganti URL endpoint dengan endpoint Azure OpenAI dan berikan kunci API Azure pada `AiModelEndpoint`. Sisanya—termasuk inisialisasi model, pemanggilan `editText`, dan penanganan dokumen—tetap tidak berubah, sehingga Anda dapat beralih antara layanan lokal dan cloud dengan usaha minimal.

**T: Apakah lisensi komersial diperlukan untuk Aspose.Words?**  
J: Lisensi Aspose.Words yang valid diperlukan untuk deployment produksi; tanpa lisensi Anda akan melihat watermark evaluasi dan fungsionalitas terbatas. Untuk pengembangan dan pengujian Anda dapat menggunakan lisensi evaluasi gratis, yang memberikan akses penuh ke fitur untuk periode terbatas.

**T: Bagaimana kinerja skala dengan dokumen besar?**  
J: Karena kami mengedit satu paragraf pada satu waktu dan hanya memuat dokumen sekali, penggunaan memori tetap rendah bahkan untuk file 500 halaman. Faktor dominan adalah latensi setiap permintaan LLM, sehingga pemrosesan batch atau menggunakan model lokal yang lebih cepat dapat meningkatkan throughput secara signifikan.

**T: Bagaimana jika LLM mengembalikan markup atau HTML?**  
J: Metode `editText` mengembalikan teks biasa. Jika model Anda dikonfigurasi untuk menghasilkan HTML, Anda harus menghapus tag (misalnya dengan Jsoup) sebelum menyisipkan string ke dalam `Run`. Ini memastikan dokumen Word tetap bersih dan bebas markup yang tidak diinginkan.

**T: Bisakah saya menargetkan format file lain seperti PDF?**  
J: Ya. Aspose.Words dapat memuat PDF sebagai dokumen, tetapi penyuntingan teks PDF secara langsung terbatas; mengonversi ke DOCX terlebih dahulu memberikan hasil terbaik. Setelah penyuntingan, Anda dapat menyimpan kembali ke PDF menggunakan `document.save("output.pdf")`.

## Kesimpulan

Kami telah menunjukkan cara **create custom AI model** dengan Aspose.Words, menghubungkannya ke endpoint yang kompatibel dengan OpenAI, dan kemudian **edit paragraph with AI** untuk **make text more formal**. Dengan mengikuti enam langkah—menentukan endpoint, memuat dokumen, menginisialisasi model, mengambil dan menulis ulang paragraf, mengganti konten asli, dan menyimpan file—Anda kini memiliki pola yang dapat digunakan kembali untuk pemrosesan Word berbasis AI di Java. Perluas pola ini ke pemrosesan batch, terjemahan multibahasa, atau tinjauan kontrak otomatis, dan Anda akan membuka otomatisasi dokumen yang kuat tanpa pernah meninggalkan basis kode Java Anda.

---

**Last Updated:** 2026-12-22  
**Tested With:** Aspose.Words for Java 23.9  
**Author:** Aspose

## Tutorial Terkait

- [Create Word Document Java With Custom Llm Grammar Check](/words/java/ai-machine-learning-integration/create-word-document-java-with-custom-llm-grammar-check/)
- [Integrate AI with Aspose.Words for Java API to Automate DOCX and PDF Document Processing – AI & ML](/words/java/ai-machine-learning-integration/)
- [Java Aspose Words Text Processing](/words/java/ai-machine-learning-integration/java-aspose-words-text-processing/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}