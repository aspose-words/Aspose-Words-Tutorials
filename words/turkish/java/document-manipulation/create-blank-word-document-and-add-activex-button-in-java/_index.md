---
category: general
date: 2026-12-20
description: Aspose.Words kullanarak Java'da boş bir Word belgesi oluşturun ve bir
  ActiveX komut düğmesi eklemeyi, düğme boyutlarını ayarlamayı ve dosyayı kaydetmeyi
  öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: tr
lastmod: 2026-12-20
og_description: Aspose.Words kullanarak Java'da boş bir Word belgesi oluşturun, ardından
  bir ActiveX komut düğmesi ekleyin, boyutlarını ayarlayın ve sonucu kaydedin.
og_image_alt: Blank Word document with an inserted ActiveX command button created
  using Java
og_title: Create blank Word document and add ActiveX button in Java
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create blank Word document in Java with Aspose.Words and learn how
    to insert an ActiveX command button, set button dimensions, and save the file.
  headline: Create blank Word document and add ActiveX button in Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- ActiveX
- Word automation
title: Java'da boş bir Word belgesi oluştur ve ActiveX düğmesi ekle
url: /tr/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java’da boş Word belgesi oluşturun ve ActiveX düğmesi ekleyin

Java’da **boş bir Word belgesi oluşturmanız** gerekiyorsa, bu kılavuz Aspose.Words kullanarak nasıl yapılacağını gösterir. Ayrıca **ActiveX düğmesi nasıl eklenir**, boyutu nasıl yapılandırılır ve son dosya nasıl kaydedilir öğrenirsiniz. Adımlar, herhangi bir yeni JDK ve ücretsiz Aspose.Words for Java deneme sürümü ile çalışır.

Programlı olarak bir Word dosyası oluşturmak, manuel biçimlendirmeden sizi kurtarır ve otomatik rapor üretimini mümkün kılar. Bu öğreticinin sonunda, “Click Me” etiketiyle bir ActiveX komut düğmesi içeren bir `.docx` dosyanız olacak.

## Önkoşullar

- Java 17 veya daha yeni bir sürüm yüklü
- Bağımlılık yönetimi için Maven veya Gradle
- Aspose.Words for Java lisansı (veya değerlendirme sürümü)  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- Java programlamaya temel bilgi

> **Pro ipucu:** Örneği ilk kez çalıştırdığınızda, Aspose.Words geçici bir lisans dosyası yazar. Değerlendirme uyarılarını önlemek için dosyayı derlenmiş JAR dosyanızın yanına koyun.

## Aspose.Words ile boş Word belgesi oluşturma

İlk adım bir `Document` nesnesi örneklemektir. Boş bir `Document`, paragraf, tablo veya başka bir öğe içermeyen yepyeni bir Word dosyasını temsil eder.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder`, içerik eklemek, denetimler eklemek ve belge ağacında gezinmek için akıcı bir API sağlar. Bu aşamada dosya hâlâ bellek içindedir; diske hiçbir şey yazılmamıştır.

## Word belgesine ActiveX düğmesi nasıl eklenir

Aspose.Words, eski ActiveX denetimleriyle çalışmak için `Forms2OleControl` sınıfını sunar. Aşağıdaki çağrı bir **CommandButton** denetimi oluşturur ve imleci ekleme noktasına yerleştirir.

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

`insertForms2OleControl` yöntemi, belge kaydedilmeden önce yapılandırabileceğiniz bir tutamaç döndürür. Bu, Java kullanarak bir Word dosyasına **activex düğmesi nasıl eklenir** sorusunun özüdür.

## Düğme boyutları nasıl ayarlanır

Çok küçük veya hizalanmamış bir düğme profesyonel olmayan bir izlenim verir. Genişliğini, yüksekliğini ve koordinatlarını denetimin özellikleri aracılığıyla ayarlayabilirsiniz.

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

Bu dört satır, **düğme boyutları nasıl ayarlanır** sorusuna güvenilir bir yanıt verir. Değerler nokta cinsinden ifade edilir (1 pt = 1/72 inç) ve Word’ün iç ölçüm sistemine uygundur.

## Düğme başlığını ayarlama

Düğme üzerinde görünen metin `Caption` özelliğiyle kontrol edilir. Açık bir etiket ayarlamak kullanılabilirliği artırır.

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

`"Click Me"` ifadesini, uygulamanıza uygun herhangi bir dizeyle, örneğin `"Submit"` veya `"Generate Report"` ile değiştirebilirsiniz.

## Word dosyasını kaydedin ve doğrulayın

Son olarak, belgeyi diske kalıcı olarak kaydedin. Dosya, boş sayfayı ve yeni eklenen ActiveX düğmesini içerecek.

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

Programı çalıştırdıktan sonra, `output/CommandButton.docx` dosyasını Microsoft Word’de açın. Belirttiğiniz koordinatlarda konumlandırılmış bir düğme içeren tek bir sayfa görmelisiniz. Word’de düğmeye tıklamak, varsayılan ActiveX davranışını tetikler (genellikle bir makro eklemediğiniz sürece hiçbir işlem yapmaz).

### Beklenen çıktı

- `output` klasöründe bulunan `CommandButton.docx` adlı bir dosya.
- Belge bir boş sayfa içerir.
- Bir ActiveX **CommandButton**, (100 pt, 150 pt) konumunda, 120 pt × 30 pt boyutunda ve “Click Me” başlığıyla görüntülenir.

## Tam, çalıştırılabilir örnek

Aşağıda, IDE’nize kopyalayabileceğiniz tam kaynak dosyası bulunmaktadır. Gerekli tüm importlar dahil edilmiştir ve kod, yukarıda açıklanan adım‑adım yapıyı izler.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // 1. Create a new blank document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2. Insert an ActiveX CommandButton control
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);

        // 3. Set button dimensions and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin

        // 4. Define the button caption
        commandBtn.setCaption("Click Me");

        // 5. Save the document
        doc.save("output/CommandButton.docx");
    }
}
```

## Sık sorulan sorular ve uç durumlar

| Soru | Cevap |
|----------|--------|
| **Düğme tüm Word sürümlerinde çalışır mı?** | CommandButton, Windows üzerindeki masaüstü Word sürümleri tarafından desteklenen eski bir ActiveX denetimidir. macOS için Word’te veya Word Online’da görünmez. |
| **Bir tıklama işleyici makrosunu programlı olarak ekleyebilir miyim?** | Aspose.Words VBA kodu gömme yapmaz. Makroyu belge oluşturulduktan sonra manuel olarak ya da Word nesne modeli aracılığıyla eklemeniz gerekir. |
| **Farklı bir denetim türüne ihtiyacım olursa ne yapmalıyım?** | `Forms2OleControlType.COMMAND_BUTTON` ifadesini, `CHECK_BOX` veya `OPTION_BUTTON` gibi başka bir enum değeriyle değiştirin. |
| **Düğmenin yazı tipini veya rengini nasıl değiştiririm?** | `Forms2OleControl` nesnesi üzerinde `setFontName`, `setFontSize` ve `setForeColor` metodlarını kullanın. |
| **Düğmeyi mevcut bir belgeye eklemenin bir yolu var mı?** | Mevcut dosyayı `new Document("Existing.docx")` ile yükleyin ve ardından aynı ekleme adımlarını izleyin. |

## Sonraki adımlar

- **create word document java** tekniklerini keşfedin; tablo, resim ve biçimlendirilmiş metin eklemek için.  
- Düğmeyi bir VBA makrosu ile birleştirerek kullanıcı tıkladığında özel eylemler gerçekleştirin.  
- ActiveX denetimleri içeren kişiselleştirilmiş mektuplar oluşturmak için Aspose.Words’un posta birleştirme özelliğini kullanın.  
- Çapraz platform çözümleri için, web için Word’da desteklenen Content Controls (`StructuredDocumentTag`) kullanmayı düşünün; bu, ActiveX yerine tercih edilebilir.

---

Bu öğreticiyi izleyerek artık Java kullanarak **boş bir Word belgesi oluşturmayı**, **ActiveX komut düğmesi eklemeyi** ve **düğme boyutlarını ayarlamayı** biliyorsunuz. Yaklaşım, herhangi bir yeni JDK ile çalışır ve Word dosyaları üzerinde tam programatik kontrol sağlar; raporlar, formlar ve etkileşimli şablonlar için otomatik belge üretimini mümkün kılar.

## Sonraki Öğrenmeniz Gerekenler

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanarak yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olmak için adım adım açıklamalar içeren tam çalışan kod örnekleri sunar.

- [Boş bir Word belgesi oluşturun ve ActiveX düğmesi ekleyin (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [Java kullanarak bir Word belgesine komut düğmesi nasıl eklenir](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [Aspose.Words for Java ile boş Word belgesi nasıl oluşturulur](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}