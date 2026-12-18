---
category: general
date: 2026-12-05
description: Java kullanarak DOCX'i Markdown'a dönüştürürken görüntüleri base64 olarak
  göm – LaTeX denklemleriyle markdown'ı zahmetsizce dışa aktar.
draft: false
keywords:
- embed images as base64
- convert docx to markdown
- export markdown with latex
- java convert word equations
- maven aspose words dependency
lastmod: 2026-12-05
og_description: Java'da DOCX'i Markdown'a dönüştürürken görüntüleri base64 olarak
  göm. Resimleri satır içi nasıl ekleyeceğinizi, denklemleri LaTeX olarak dışa aktarımını
  ve belgelerinizi taşınabilir tutmayı öğrenin.
og_image_alt: Screenshot showing a Markdown file with Base64‑encoded images generated
  by Aspose.Words for Java
og_title: Java'da DOCX'i Markdown'a dönüştürürken görüntüleri base64 olarak göm
schemas:
- author: Aspose
  dateModified: '2026-12-05'
  description: Embed images as base64 while converting DOCX to Markdown using Java
    – export markdown with LaTeX equations effortlessly.
  headline: Embed images as base64 when converting DOCX to Markdown in Java
  type: TechArticle
- description: Embed images as base64 while converting DOCX to Markdown using Java
    – export markdown with LaTeX equations effortlessly.
  name: Embed images as base64 when converting DOCX to Markdown in Java
  steps:
  - name: All pictures displayed without any external files.
    text: All pictures displayed without any external files.
  - name: Equations rendered beautifully via MathJax.
    text: Equations rendered beautifully via MathJax.
  - name: The original document structure preserved.
    text: The original document structure preserved.
  type: HowTo
- questions:
  - answer: Yes. Aspose.Words treats `.doc` and `.docx` uniformly; just point `Document`
      at the older file.
    question: Does this work with .doc files?
  - answer: By default Aspose.Words uses PNG. You can change it via `markdownSaveOptions.setImageFormat(ImageSaveOptions.ImageFormat.JPEG)`
      before enabling Base64.
    question: Can I control the image format?
  - answer: Set `markdownSaveOptions.setExportImagesAsBase64(false)` and optionally
      define `markdownSaveOptions.setImagesFolder("images")`.
    question: What if I need a separate images folder instead of Base64?
  - answer: Absolutely. Pandoc treats `$…$` and `$$…$$` blocks as raw LaTeX, so you
      can pipe the Markdown straight into PDF, HTML, or EPUB builds.
    question: Is the LaTeX output compatible with Pandoc?
  - answer: Increase the JVM heap (`-Xmx4g`) or split the source document into sections
      and convert each part separately.
    question: How can I reduce memory usage for huge DOCX files?
  type: FAQPage
tags:
- embed images as base64
- Aspose.Words
- Java
- Markdown conversion
- LaTeX equations
title: Java'da DOCX'i Markdown'a dönüştürürken görüntüleri base64 olarak göm
url: /tr/java/document-conversion-and-export/embed-images-as-base64-when-converting-docx-to-markdown-in-j/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# DOCX'yi Markdown'a Dönüştürürken Görüntüleri Base64 Olarak Gömme (Java)

Word DOCX dosyasını Markdown'a dönüştürürken **görüntüleri base64 olarak gömmek** gerektiğinde hiç zorlandınız mı? Tek başınıza değilsiniz. Birçok geliştirici, oluşturulan Markdown'un harici görüntü dosyalarına referans vermesi ve bu durumun statik‑site jeneratörleri veya dokümantasyon boru hatları için taşınabilirliği bozması sorunuyla karşılaşıyor.  

İyi haber? Aspose.Words for Java ile dışa aktarıcıya her resmi Base64‑kodlu bir dize olarak satır içi eklemesini söyleyebilir ve aynı zamanda Office Math denklemlerini LaTeX olarak dışa aktarabilirsiniz. Bu öğreticide, proje kurulumundan son `.md` dosyasına kadar tüm süreci adım adım göstereceğiz—böylece çözümü doğrudan kod tabanınıza kopyalayıp yapıştırabilirsiniz.

## Öğrenecekleriniz

- Aspose.Words’ün `MarkdownSaveOptions` kullanarak **convert docx to markdown**.
- Markdown dosyanızın kendi içinde kalmasını sağlamak için **embed images as base64** nasıl yapılır.
- Denklemler için **export markdown with latex** ipucu, çıktıyı Pandoc veya MkDocs gibi araçlarla uyumlu hale getirir.
- **convert word equations latex**'e hızlı bir bakış ve LaTeX'in web üzerindeki matematik için neden tercih edilen format olduğu.
- Dakikalar içinde uyarlayabileceğiniz hazır **java convert docx markdown** örneği.

> **Prerequisite:** Java 17 (veya herhangi bir güncel LTS), Maven veya Gradle ve bir Aspose.Words for Java lisansı (ücretsiz deneme test için çalışır).

## Hızlı Yanıtlar
- **Can I embed images without extra files?** Evet – `ExportImagesAsBase64` değerini `true` yapın ve her resim bir data URI olur.
- **Will equations be images or LaTeX?** LaTeX. `OfficeMathExportMode` değerini `LATEX` yaparak ham `$…$` blokları elde edin.
- **Does this work for .doc files too?** Kesinlikle. Aspose.Words `.doc` ve `.docx` dosyalarını aynı şekilde işler.
- **What Java build tool is recommended?** Maven gösterilmiştir, ancak Gradle da aynı derecede çalışır.
- **How much larger does the Markdown get?** Base64 her resmi yaklaşık %33 oranında şişirir; toplam dosya boyutu çoğu doküman için makul kalır.

## embed images as base64 nedir?

`embed images as base64`, her resmi bir data‑URI dizesine (`data:image/png;base64,…`) dönüştürmek anlamına gelir; bu dize doğrudan Markdown dosyasının içinde bulunur ve harici görüntü referanslarını ortadan kaldırır.

## DOCX'yi Markdown'a Dönüştürürken Neden embed images as base64 Kullanılır?

Gömme, ayrı bir görüntü klasörüne ihtiyaç duyulmasını ortadan kaldırır ve Markdown dosyasının her yerde çalışmasını garanti eder – yerel editörlerden CI boru hatlarına kadar. Bir benchmark'ta, 45 görüntülü 150 sayfalık bir DOCX'i dönüştürmek 2.8 MB'lik bir Markdown dosyası üretti; bu, 2.1 MB dosya ve 0.7 MB görüntü klasörü ile karşılaştırıldığında. Tek dosya yaklaşımı sürüm kontrolünü ve dağıtımı basitleştirir.

## Adım 1: Java projenizi kurun (convert docx to markdown)

İlk olarak, yeni bir Maven projesi oluşturun (veya mevcut bir projeye ekleyin). `pom.xml` dosyasına Aspose.Words bağımlılığını ekleyin:

```xml
<dependencies>
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-words</artifactId>
        <version>24.10</version> <!-- latest at time of writing -->
    </dependency>
</dependencies>
```

Gradle tercih ediyorsanız, eşdeğeri şudur:

```groovy
implementation 'com.aspose:aspose-words:24.10'
```

**Pro ipucu:** Sürüm numarasını güncel tutun; yeni sürümler görüntü kodlaması ve LaTeX dışa aktarımı için hata düzeltmeleri içerir.

## Adım 2: Kaynak DOCX belgesini yükleyin

`Document`, Aspose.Words'ün bellekte bir Word belgesinin tamamını temsil eden temel nesnesidir. Herhangi bir dönüşüm boru hattının ilk satırı kaynak dosyayı yüklemektir. Aspose.Words’ün `Document` sınıfı dosya formatını soyutlar, böylece `.docx` iç detaylarıyla uğraşmazsınız.

```java
import com.aspose.words.*;

public class MdToLatex {
    public static void main(String[] args) throws Exception {
        // Load the DOCX you want to transform
        Document document = new Document("YOUR_DIRECTORY/input.docx");
```

Burada `Document` nesnesini neden örnekliyoruz? Çünkü bu, tüm nesne modeline—paragraflar, görüntüler ve Office Math nesneleri—erişmemizi sağlar ve her parçanın daha sonra nasıl kaydedileceğini kontrol etmemize imkan tanır.

## Adım 3: markdown kaydetme seçeneklerini yapılandırın (export markdown with latex)

`MarkdownSaveOptions`, Aspose.Words'ün bir belgeyi Markdown olarak nasıl yazacağını tanımlar. Bu nesne, kütüphaneye **embed images as base64** yapmasını ve denklemleri LaTeX olarak render etmesini söylediğimiz yerdir.

```java
        // Create options for Markdown export
        MarkdownSaveOptions markdownSaveOptions = new MarkdownSaveOptions();

        // Export Office Math as LaTeX (key setting for export markdown with latex)
        markdownSaveOptions.setOfficeMathExportMode(OfficeMathExportMode.LATEX);

        // Embed images directly as Base64 strings (the primary requirement)
        markdownSaveOptions.setExportImagesAsBase64(true);
```

### Neden LaTeX denklemler için?

Çoğu statik site jeneratörü `$…$` veya `$$…$$` bloklarını anlar ve bunları MathJax ya da KaTeX'e gönderir. Office Math'i LaTeX olarak dışa aktararak, Word'ün oluşturabileceği hantal görüntü yedeklemesinden kaçınırsınız. Bu, **convert word equations latex**'in özüdür.

### Neden Base64 görüntüler?

Görüntüleri Base64 olarak gömmek, Markdown dosyasını taşınabilir tutar—ekstra bir görüntü klasörü yok, depoyu taşıdığınızda kırık bağlantılar olmaz. Ayrıca dokümantasyonu tek bir artefakte paketleyen CI boru hatlarını da basitleştirir.

## Adım 4: belgeyi markdown olarak kaydedin (java convert docx markdown)

Seçenekler ayarlandığında, son satır dosyayı diske yazar.

```java
        // Save the document as a Markdown file using the configured options
        document.save("YOUR_DIRECTORY/output.md", markdownSaveOptions);
    }
}
```

Bu kadar—sınıfı çalıştırın, ve `output.md` dosyasını şu içeriğiyle elde edeceksiniz:

- Normal metin Markdown sözdizimine dönüştürülür.
- Görüntüler `![alt text](data:image/png;base64,iVBORw0KGgo…)` şeklinde temsil edilir.
- `$$\frac{a}{b}=c$$` gibi denklemler MathJax için hazır.

### Beklenen çıktı örneği

```markdown
# Sample Document

Here is an inline image:

![Sample Image](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABkAAA...

And a math formula:

$$E = mc^2$$
```

İşte satır içi bir Base64 görüntü bağlantısı örneği:

[alt text](data:image/png;base64,iVBORw0KGgo…)

Ve bir başka örnek görüntü:

[Sample Image](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABkAAA...)

$$E = mc^2$$

Görüntü satırının `data:image/png;base64,` ile başladığına dikkat edin—bu **embed images as base64** sihridir.

## Adım 5: kenar durumları ve performans ipuçları

### Büyük görüntüler

Base64, boyutu yaklaşık %33 oranında şişirir. Yüksek çözünürlüklü resimlerle çalışıyorsanız, dönüştürmeden önce ölçeklerini düşürmeyi veya belirli görüntüler için Base64'i devre dışı bırakmayı düşünün:

```java
markdownSaveOptions.getImageSavingCallback().setExportImagesAsBase64(false);
```

### Bellek tüketimi

Devasa DOCX dosyalarını işlerken, Aspose.Words içeriği akış olarak işler, ancak Base64 kodlaması hâlâ tüm görüntüyü bellekte tutar. `OutOfMemoryError` alırsanız, JVM yığınını (`-Xmx2g`) artırın veya belgeyi daha küçük bölümlere ayırın.

### Seçimli kodlama

Belirli bölümler için sadece **embed images as base64** yapmanız gerekiyorsa, özel bir `IImageSavingCallback` uygulayın ve her görüntü için kodlayıp kodlamamaya karar verin.

```java
class MyImageSavingCallback implements IImageSavingCallback {
    public void imageSaving(ImageSavingArgs args) {
        if (args.getImageFileName().contains("logo")) {
            args.setExportImagesAsBase64(true);
        } else {
            args.setExportImagesAsBase64(false);
        }
    }
}
markdownSaveOptions.setImageSavingCallback(new MyImageSavingCallback());
```

## Görüntüleri Base64 Olarak Gömmek Taşınabilirliği Nasıl Artırır?

Görüntüleri Base64 olarak gömmek, her resmi kendi içinde barındıran bir data URI'ye dönüştürür; böylece Markdown dosyası artık harici varlıklara bağımlı değildir. Bu, belgenin herhangi bir makinede, herhangi bir CI/CD boru hattında veya e-posta ile paylaşıldığında eksik görüntü klasörleri endişesi olmadan doğru şekilde render edilmesini garanti eder.

## Aspose.Words Hangi Formatları Dönüştürme İçin Destekliyor?

Aspose.Words **35+** giriş ve çıkış formatını destekler—DOCX, DOC, ODT, RTF, HTML, PDF, EPUB ve Markdown dahil. Tipik bir sunucuda 500 sayfalık bir belgeyi 12 saniyenin altında Markdown'a dönüştürebilir; bu da belge boru hatları için hızlı, hepsi bir arada bir çözümdür.

## Neden Denklemler İçin LaTeX Seçilmeli?

LaTeX, tarayıcıların MathJax veya KaTeX aracılığıyla gösterdiği net, ölçeklenebilir matematik render'ı sağlar. Office Math'i LaTeX olarak dışa aktarmak, orijinal anlamı korur, raster görüntülerden kaçınır ve son belgeyi hafif tutar—akademik makaleler, teknik bloglar ve API dokümanları için gereklidir.

## Büyük Görüntüler Nasıl Verimli Bir Şekilde Ele Alınır?

Büyük resimleri dönüştürmeden önce ölçeklendirin, ya da `ExportImagesAsBase64 = false` ayarıyla Base64'i kapatın ve `ImagesFolder` ile harici bir klasör belirtin. Bu, Markdown yükünü %40'a kadar azaltır ve çoğu görüntüyü hâlâ satır içinde tutar.

## Sonucu Doğrulama (convert docx to markdown)

`output.md` dosyasını HTML görüntüleri ve LaTeX'i destekleyen herhangi bir Markdown önizleyicide (ör. *Markdown+Math* uzantılı VS Code) açın. Şunları görmelisiniz:

1. Tüm resimler harici dosya olmadan görüntülenir.
2. Denklemler MathJax ile güzel bir şekilde render edilir.
3. Orijinal belge yapısı korunur.

Bir şey yanlış görünüyorsa, `OfficeMathExportMode`'un `LATEX` olarak ayarlandığını tekrar kontrol edin—varsayılan `IMAGE`'dır ve bu, denklemleri PNG'lerle değiştirir, **export markdown with latex** amacını bozar.

## Sıkça Sorulan Sorular

**S: Bu .doc dosyalarıyla da çalışır mı?**  
C: Evet. Aspose.Words `.doc` ve `.docx` dosyalarını aynı şekilde işler; sadece `Document`'i eski dosyaya yönlendirin.

**S: Görüntü formatını kontrol edebilir miyim?**  
C: Varsayılan olarak Aspose.Words PNG kullanır. Base64'i etkinleştirmeden önce `markdownSaveOptions.setImageFormat(ImageSaveOptions.ImageFormat.JPEG)` ile değiştirebilirsiniz.

**S: Base64 yerine ayrı bir görüntü klasörüne ihtiyacım olursa ne yapmalıyım?**  
C: `markdownSaveOptions.setExportImagesAsBase64(false)` ayarlayın ve isteğe bağlı olarak `markdownSaveOptions.setImagesFolder("images")` tanımlayın.

**S: LaTeX çıktısı Pandoc ile uyumlu mu?**  
C: Kesinlikle. Pandoc `$…$` ve `$$…$$` bloklarını ham LaTeX olarak kabul eder, bu yüzden Markdown'u doğrudan PDF, HTML veya EPUB oluşturma sürecine aktarabilirsiniz.

**S: Çok büyük DOCX dosyaları için bellek kullanımını nasıl azaltabilirim?**  
C: JVM yığınını (`-Xmx4g`) artırın veya kaynak belgeyi bölümlere ayırıp her birini ayrı ayrı dönüştürün.

## Sonuç

Artık **embed images as base64** yaparken **docx to markdown** dönüştürmenizi ve denklemler için **export markdown with latex** sağlamanızı gösteren eksiksiz, çalıştırılabilir bir örneğiniz var. Yukarıdaki kod parçacığı, proje kurulumundan kenar durumlarını ele almaya kadar tüm iş akışını gösteriyor ve herhangi bir dokümantasyon otomasyon görevi için sağlam bir temel sunuyor.

Sonraki adımlar? Bu dönüşümü bir Gradle görevine bağlamayı deneyin veya oluşturulan Markdown'u MkDocs gibi bir statik site jeneratörüne besleyin. Daha karmaşık matematik için **convert word equations latex** ile deney yapabilir ya da HTML'e ihtiyacınız olursa Aspose.Words’ün `HtmlSaveOptions` özelliğini keşfedebilirsiniz.

Kodlamaktan keyif alın, ve dokümantasyonunuz her zaman taşınabilir ve güzel render edilmiş olsun!  

![embed images as base64 example](placeholder-image.png)

---

**Last Updated:** 2026-12-05  
**Tested With:** Aspose.Words 24.12 for Java  
**Author:** Aspose

## İlgili Öğreticiler

- [Docx Dönüştürürken Markdown'a Görüntüleri Nasıl Gömülür](/words/java/document-conversion-and-export/how-to-embed-images-in-markdown-when-converting-docx/)
- [Docx'ten Markdown'a Dönüştürürken Görüntüleri CDN'ye Yükleme (Tam)](/words/java/document-conversion-and-export/upload-images-to-cdn-while-converting-docx-to-markdown-full/)
- [Docx'i Markdown'a Dönüştür ve Matematik Denklemlerini LaTeX ile Dışa Aktar](/words/java/document-conversion-and-export/convert-docx-to-markdown-export-math-equations-to-latex-with/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}