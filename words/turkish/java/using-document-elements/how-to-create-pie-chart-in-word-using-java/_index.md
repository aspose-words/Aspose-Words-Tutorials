---
category: general
date: 2026-12-20
description: Java kullanarak Word’de pasta grafiği nasıl oluşturulur. Aspose.Words
  ile bir pasta grafiği eklemek ve biçimlendirmek, dilim patlamasını da dahil etmek
  için bu adım‑adım rehberi izleyin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to create pie chart in word
- Aspose.Words pie chart
- Java insertChart example
- Word document chart API
- chart explosion distance
- format pie chart in Word
language: tr
lastmod: 2026-12-20
og_description: Java kullanarak Word'de pasta grafiği nasıl oluşturulur. Bu öğretici,
  Aspose.Words ile bir pasta grafiği ekleme ve biçimlendirme sürecini, dilimi patlatma
  dahil olmak üzere, adım adım gösterir.
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: Java ile Word’de Pasta Grafiği Oluşturma – Adım Adım Rehber
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  headline: How to create pie chart in Word using Java
  type: TechArticle
- description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  name: How to create pie chart in Word using Java
  steps:
  - name: Open the generated file in Word.
    text: Open the generated file in Word.
  - name: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
    text: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
  - name: Check that the first slice is visibly separated from the rest (explosion
      effect).
    text: Check that the first slice is visibly separated from the rest (explosion
      effect).
  - name: If you added a title or data labels, verify they display correctly.
    text: If you added a title or data labels, verify they display correctly.
  type: HowTo
tags:
- Aspose.Words
- Java
- Word automation
title: How to create pie chart in Word using Java
url: /tr/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Word’de Java Kullanarak Pasta Grafiği Nasıl Oluşturulur

Word’de Java kullanarak pasta grafiği oluşturmak, raporlar veya panoları programlı olarak üretirken yaygın bir gereksinimdir. Bu öğreticide **Aspose.Words for Java** ile bir Word belgesine pasta grafiği eklemeyi, biçimlendirmeyi ve dilimi patlatma (explosion) mesafesini ayarlayarak vurgulamayı öğreneceksiniz.

Kod çalıştıktan sonra manuel düzenleme gerektirmeyen, Microsoft Word ya da uyumlu bir görüntüleyicide açılmaya hazır, tamamen stilize bir pasta grafiği içeren bir `.docx` dosyası elde edeceksiniz. Kılavuz, temel Java bilgisine ve Aspose.Words’un (24.10 veya daha yeni) bir sürümünün kurulu olduğuna varsayım yapar.

## Gereksinimler

* Java 17 (veya desteklenen herhangi bir JDK)
* Aspose.Words for Java 24.10+ – `setExplosion` yöntemi bu sürümde eklendi
* Aspose.Words JAR dosyasını yönetmek için bir IDE veya yapı aracı (Maven/Gradle)
* Word dosyasının kaydedileceği çıktı dizinine yazma izni

## Adım 1: Aspose.Words for Java’yı Kurun

Projeye Aspose.Words bağımlılığını ekleyin. Maven kullanıyorsanız, `pom.xml` dosyasına aşağıdaki snippet’i ekleyin:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

Gradle için ise şunu ekleyin:

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

Kütüphane sınıf yolunda (classpath) yer aldıktan sonra gerekli sınıfları içe aktarabilirsiniz:

```java
import com.aspose.words.*;
```

> **İpucu:** Çalışma zamanında Aspose.Words JAR’ını sınıf yolunda tutun; aksi takdirde `DocumentBuilder` ve `Chart` sınıfları bulunamaz.

## Adım 2: Boş bir Word belgesi oluşturun

`Document` nesnesi tüm `.docx` paketini temsil eder. Boş bir belgeyle başlamak, ekleyeceğiniz içerik üzerinde tam kontrol sağlar.

```java
// Create a new blank document
Document document = new Document();
```

`Document` yapıcı (constructor) bir Word dosyasının bellek içi temsilini oluşturur. Bu aşamada dosya I/O gerçekleşmez, bu yüzden işlem hızlı ve güvenlidir.

## Adım 3: İçerik eklemek için bir DocumentBuilder alın

`DocumentBuilder`, metin, tablo ve grafik eklemek için birincil API’dir. Belge içinde bir imleç gibi çalışır ve belgeyi dolaşır.

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

Builder otomatik olarak ilk bölümün başlangıcına konumlanır ve bir sonraki ekleme komutuna hazırdır.

## Adım 4: Belirli bir boyutta pasta grafiği ekleyin

Aspose.Words, istenen `ChartType` ile bir grafik oluşturan `insertChart` yöntemini sağlar. Bu yöntem, daha fazla özelleştirme yapabileceğiniz bir `Chart` nesnesi döndürür.

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*Bu boyut neden?* 400 pt (~5.5 in) genişlik ve 300 pt (~4.2 in) yükseklik, standart A4 veya Letter sayfasına ek bir ölçekleme gerektirmeden rahatça sığan bir grafik üretir.

## Adım 5: Dilimi patlatma (explosion) mesafesini ayarlayarak vurgulayın

`Explosion` özelliği, bir dilimi pasta merkezinden uzaklaştırarak okuyucunun gözünü o bölüme çeker. Bu özellik Aspose.Words 24.10’da tanıtıldı; bu sürüm ya da daha yenisini kullandığınızdan emin olun.

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*Nasıl çalışır:* `getSeries()` bir veri serisi koleksiyonu döndürür; bir pasta grafiğinde genellikle tek bir seri bulunur. `setExplosion(15)` dilimi 15 pt dışarı kaydırarak görsel bir vurgu oluşturur.

### Ek biçimlendirme seçenekleri (isteğe bağlı)

Grafiğin `ChartData` ve `ChartTitle` nesnelerine erişerek daha fazla özelleştirme yapabilirsiniz:

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

Bu çağrılar, “Word’de pasta grafiği nasıl oluşturulur” senaryosu için zorunlu değildir ancak **Word belge grafiği API**’sinin esnekliğini gösterir.

## Adım 6: Biçimlendirilmiş pasta grafiğini içeren belgeyi kaydedin

Son olarak belgeyi diske yazın. Java sürecinizin yazabileceği bir konum seçin.

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

`PieChart.docx` dosyasını Microsoft Word’de açtığınızda, ilk dilimin 15 pt patlatılmış, bir başlık ve eklediyseniz veri etiketleri içeren bir pasta grafiği göreceksiniz.

## Sonucu Doğrulayın

1. Oluşturulan dosyayı Word’de açın.  
2. Grafiğin beklenen boyutta (≈5.5 × 4.2 inç) göründüğünden emin olun.  
3. İlk dilimin diğerlerinden ayrılmış (patlatma etkisi) olduğunu kontrol edin.  
4. Bir başlık veya veri etiketi eklediyseniz, doğru görüntülendiğini doğrulayın.

Grafik eksikse ya da dilim patlatılmamışsa, Aspose.Words 24.10+ kullandığınızdan ve `setExplosion` çağrısının grafik oluşturulduktan sonra çalıştırıldığından emin olun.

## Yaygın hatalar ve önleme yolları

| Sorun | Neden oluşur | Çözüm |
|-------|--------------|------|
| `setExplosion` için `NoSuchMethodError` | Daha eski bir Aspose.Words sürümü kullanılıyor | 24.10 veya daha yeni bir sürüme yükseltin |
| Grafik boş görünüyor | Veri serisi eklenmemiş veya seri boş | `setExplosion` çağrısından önce en az bir veri noktası ekleyin |
| Kaydetme sırasında dosya bulunamadı | Çıktı dizini yok ya da yazma izni yok | Dizin oluşturun (`new File("output").mkdirs()`) veya yazılabilir bir yol seçin |
| Grafik sayfaya çok büyük | Genişlik/yükseklik sayfa kenar boşluklarını aşıyor | Boyutları küçültün (ör. 350 × 250 pt) veya sayfa kenar boşluklarını ayarlayın |

## Tam, çalıştırılabilir örnek



## Sonraki Öğrenmeniz Gerekenler

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanan yakın konuları kapsar. Her kaynak, adım adım açıklamalarla birlikte tam çalışan kod örnekleri sunar; böylece ek API özelliklerini ustalaşabilir ve projelerinizde alternatif uygulama yaklaşımlarını keşfedebilirsiniz.

- [How to explode pie slice in Java – Aspose.Words chart tutorial](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [How to create pie chart in Word and save docx as PDF](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [How to insert a pie chart into a Word document using Java](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}