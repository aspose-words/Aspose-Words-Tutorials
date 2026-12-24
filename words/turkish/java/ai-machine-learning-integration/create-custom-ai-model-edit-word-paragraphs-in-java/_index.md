---
category: general
date: 2026-12-22
description: Java'da Aspose.Words ile özel bir AI modeli oluşturmayı, yerel bir LLM'yi
  entegre etmeyi ve Word paragraflarını metni daha resmi hâle getirmek veya paragraf
  metnini değiştirmek için düzenlemeyi öğrenin.
draft: false
keywords:
- create custom ai model
- integrate local llm
- how to edit paragraph
- how to make text formal
- rewrite word paragraph
- replace paragraph text
lastmod: 2026-12-22
og_description: Java'da Aspose.Words ile özel bir AI modeli oluşturmayı, yerel bir
  LLM'yi entegre etmeyi ve Word paragraflarını metni daha resmi hâle getirmek veya
  paragraf metnini değiştirmek için düzenlemeyi öğrenin.
og_image_alt: Diagram showing Java code editing a Word paragraph with a custom AI
  model
og_title: Java'da Word paragraflarını düzenlemek için özel AI modeli oluşturun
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
title: Java'da Word paragraflarını düzenlemek için özel AI modeli oluşturun
url: /tr/java/ai-machine-learning-integration/create-custom-ai-model-edit-word-paragraphs-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Özel AI modeli oluştur – Java'da Word paragraflarını düzenle

Bir Word dosyasındaki bir paragrafı parlatabilen **create custom AI model**'e hiç ihtiyaç duydunuz mu? Belki biraz fazla samimi gelen bir dizi sözleşmeniz var ve tek bir kod satırıyla metni daha resmi hâle getirmek istiyorsunuz. İyi haber şu ki bunu tam olarak yapabilirsiniz—harici hizmetler, ağır SDK'lar yok, sadece Aspose.Words for Java ve OpenAI‑uyumlu bir uç nokta.

Bu öğreticide, **create custom AI model**'i oluşturmak, yerel bir LLM sunucusuna bağlamak ve ardından *replace paragraph text*'i daha resmi bir sürümle değiştirmek için gereken tüm adımları göstereceğiz. Sonunda **edit paragraph with AI** yapan, bir Word paragrafını yeniden yazan ve sonucu diske kaydeden çalıştırılabilir bir Java programına sahip olacaksınız. Gereksiz şey yok, sadece kendi projenize kopyalayıp yapıştırabileceğiniz pratik bir çözüm.

> **Gereksinimler**  
> • Java 17 veya daha yeni (kod daha eski sürümlerle derlenebilir, ancak 17 en uygun sürümdür)  
> • Aspose.Words for Java 23.9 (veya en son sürüm)  
> • Çalışan bir OpenAI‑uyumlu LLM sunucusu (ör. Ollama, LocalAI) `http://localhost:8000/v1` adresinde dinliyor  
> • Kontrol ettiğiniz bir klasöre yerleştirilmiş bir giriş Word belgesi (`input.docx`)  

OpenAI'yi doğrudan çağırmak yerine *why bother building a custom model*'i merak ediyorsanız, cevap esnekliktir: uç noktayı kontrol edersiniz, kod değişikliği yapmadan modelleri değiştirebilirsiniz ve API anahtarlarını kaynak deponuzdan uzak tutarsınız. Hadi başlayalım.

## Hızlı cevaplar

- **Yerel bir LLM kullanabilir miyim?** Evet, sadece `AiModelEndpoint`'i `http://localhost:8000/v1` adresine yönlendirin.  
- **İnternet bağlantısına ihtiyacım var mı?** Hayır, yerel sunucu başlatıldıktan sonra çevrim dışı çalışır.  
- **Hangi Aspose.Words sürümü gerekiyor?** Version 23.9 veya daha yeni.  
- **Biçimlendirme korunacak mı?** Paragraf stili, yalnızca metin çalıştırmaları değiştirildiği için aynı kalır.  
- **Demo ne kadar sürer?** Modern bir dizüstü bilgisayarda tipik 200 kelimelik bir paragraf için bir dakikadan az.

## create custom AI model nedir?

`create custom AI model` Aspose.Words'ı, kendinizin barındırdığı harici bir OpenAI‑uyumlu dil modelini çağıracak şekilde yapılandırmaya denir. Bu, verileri üçüncü taraf bir bulut hizmetine göndermeden AI‑tabanlı düzenlemeler yapmanızı sağlar, gizlilik, gecikme ve model sürümlemesi üzerinde tam kontrol sunar ve entegrasyonu basit tutar.

## Word paragraflarını düzenlemek için yerel bir LLM neden kullanılmalı?

Yerel bir LLM kullanmak, veri gizliliği, gecikme ve model sürümlemesi üzerinde tam kontrol sağlar. Aspose.Words, OpenAI sohbet şemasına uyan herhangi bir uç nokta ile iletişim kurabilir, böylece sadece bir URL ve API anahtarını değiştirerek Ollama'dan Azure OpenAI'ye geçiş yapabilirsiniz.

## create custom AI model – kurulum ve yapılandırma

İlk olarak Aspose.Words'a LLM'imizin nerede olduğunu söylememiz gerekiyor. `AiModelEndpoint` sınıfı URL ve isteğe bağlı API anahtarını tutar. Yerel bir sunucu kullandığımız için anahtar boş bir dize olabilir, ancak parametre gereklidir.

**Direct answer:** Yerel sunucu URL'si ve boş bir API anahtarı ile bir `AiModelEndpoint` tanımlayın; bu nesne Aspose.Words'a tüm AI isteklerini nereye göndereceğini söyler.

`AiModelEndpoint` AI hizmeti için uç nokta adresini ve kimlik doğrulama tokenını saklayan basit bir kapsayıcıdır.  
```java
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required
```

> **Pro tip:** Eğer bir kez barındırılan bir modele (ör. Azure OpenAI) geçerseniz, sadece URL ve anahtarı değiştirin—başka kod değişikliği gerekmez.

## Word belgesini yükle

Şimdi kaynak dosyayı belleğe alıyoruz. `Document` `.docx`, `.doc`, `.rtf` ve birçok diğer formatı okuyabilir, ancak bu örnek için `.docx` kullanıyoruz.

**Direct answer:** `input.docx` yoluyla bir `Document` nesnesi örnekleyin; Aspose.Words dosyayı manipüle edilebilir bir nesne modeline yükler.

`Document`, Aspose.Words'un bellekte tek bir Word dosyasını temsil eden üst düzey nesnesidir.  
```java
        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");
```

`YOUR_DIRECTORY`'nin gerçek bir klasöre işaret ettiğinden emin olun; aksi takdirde `FileNotFoundException` alırsınız. Gerçek bir uygulamada yolu komut satırı argümanı olarak geçirebilir veya bir yapılandırma dosyasından okuyabilirsiniz.

## Özel AI modelini başlat

`CUSTOM` tipinde bir `AiModel` oluşturur ve ona daha önce tanımladığımız uç noktayı veririz. Bu, Aspose.Words'un tüm AI çağrılarını kendi sunucumuz üzerinden yönlendirmesini sağlar.

**Direct answer:** `AiModelType.CUSTOM` ve önceden oluşturulmuş `AiModelEndpoint` ile bir `AiModel` oluşturun; Aspose.Words bu modeli her `editText` çağrısında kullanacaktır.

`AiModel`, model tipini, uç noktayı ve isteğe bağlı model adını kapsar, böylece Aspose.Words LLM için doğru JSON yükünü oluşturabilir.  
```java
        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);
```

`AiModel`, Aspose.Words'un dil hizmetiyle iletişim kurarken kullandığı AI model yapılandırmasını temsil eder.

## İlk paragrafı al ve yeniden yaz

İşte **make text more formal**'i gerçekten yaptığımız yer. İlk paragrafı alır, ham metnini bir istemle modele gönderir ve düzenlenmiş sürümü alırız.

**Direct answer:** İlk paragrafın metni üzerinde `editText`'i “Make it more formal” istemiyle çağırın; yöntem LLM'den revize edilmiş dizeyi döndürür.

`editText`, yapılandırılmış uç noktaya `{ "model": "...", "messages": [{ "role":"user", "content":"<text>\nMake it more formal"}] }` gibi bir JSON yükü gönderir ve modelin yanıtını döndürür.  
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

`editText`, paragraf metnini AI modeline gönderir ve revize edilmiş içeriği düz bir dize olarak döndürür.

> **Why this works:** LLM, orijinal paragrafı ve talimatı görür, ardından revize edilmiş metinle yanıt verir.

## Orijinal paragraf içeriğini değiştir

Şimdi Word nesne modelinde **replace paragraph text** gerçekleştiriyoruz. Mevcut tüm çalıştırmaları (metnin düşük seviyeli parçaları) temizliyor ve AI‑tarafından üretilen dizeyi içeren yeni bir `Run` ekliyoruz.

**Direct answer:** Paragraftan tüm mevcut `Run` nesnelerini kaldırın, ardından AI‑tarafından üretilen metni içeren yeni bir `Run` ekleyin, paragrafın stilini koruyarak.

`Run`, aynı biçimlendirmeye sahip karakterlerin ardışık bir çalıştırmasını temsil eder. Mevcut `Paragraph` içinde yeni bir `Run` oluşturarak, metni değiştirirken orijinal stili korursunuz.  
```java
        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));
```

`Run`, bir paragraf içinde tek tip biçimlendirmeye sahip bir metin segmentidir.

`firstParagraph.setText()`'i çağırmamaya dikkat edin—bu yöntem tüm biçimlendirmeyi kaldırır. `Run` kullanmak, gerçek karakterleri değiştirirken paragrafın stilini (başlık, madde işareti vb.) korur.

## Düzenlenmiş belgeyi kaydet

Son olarak, değiştirilmiş belgeyi diske geri yazıyoruz. Orijinal dosyanın üzerine yazabilir veya burada yaptığımız gibi yeni bir kopya oluşturabilirsiniz.

**Direct answer:** Değişiklikleri yazmak için `document.save("output.docx")` çağırın; Aspose.Words tüm format dönüşümlerini otomatik olarak yönetir.

`Document.save`, dosya uzantısından çıktı formatını belirler, bu yüzden “output.docx” vermek bir Word dosyası yazar.  
```java
        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

`Document.save`, bellek içindeki belgeyi belirtilen formatta bir dosyaya yazar.

`output.docx`'yi açtığınızda ilk paragrafın artık çok daha resmi bir şekilde duyulduğunu görmelisiniz. LLM talimatı tam olarak takip etmediyse, istemi ayarlayabilir veya farklı bir model sürümünü deneyebilirsiniz.

## Tam çalışan örnek

Aşağıda tam program yer alıyor—`LlmDemo.java` içine kopyalayın, yolları ayarlayın ve `javac` + `java` ile çalıştırın.

**Direct answer:** Tam örnek, uç nokta yapılandırması, belge yükleme, AI modeli başlatma, metin düzenleme ve kaydetmeyi tek bir `main` yöntemi içinde birleştirir.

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

**Expected output:** `output.docx`'yi açın ve orijinal paragrafın dönüştüğünü göreceksiniz. Örneğin, “We’ll get the thing done soon.” gibi samimi bir cümle “We shall complete the task promptly.” hâline gelebilir. Tam ifadeler kullandığınız modele bağlıdır.

## Yaygın sorular ve uç durumlar

### Belgem birden fazla bölüm içeriyorsa ne olur?

Yukarıdaki kod yalnızca *ilk* bölümün *ilk* paragrafına dokunur. Dosyanın tamamında **edit paragraph with AI** yapmak için `document.getSections()` üzerinden döngü oluşturup ardından her `section.getBody().getParagraphs()`'ı dolaşın. Boş paragrafları atlamayı unutmayın, aksi takdirde LLM boş bir dize alır ve hiçbir şey döndürmez.

### Token limitlerini aşan büyük paragrafları nasıl yönetirim?

Çoğu LLM girişini yaklaşık 4 000 token ile sınırlar. Bir paragraf olağandışı uzun ise, `editText`'i çağırmadan önce daha küçük parçalara bölün. Aynı `AiModel` örneğini yeniden kullanabilirsiniz; sadece yerel sunucunuzdaki oran limitlerine dikkat edin. Bölme, her isteğin modelin token penceresi içinde kalmasını ve kesme hatalarından kaçınmasını sağlar.

### “summarize” veya “translate to French” gibi farklı bir talimat kullanabilir miyim?

Kesinlikle. `editText`'in ikinci argümanı serbest biçimlidir. Özet için `"Summarize in one sentence"` geçirebilirsiniz. Çeviri için `"Translate to French, keep the tone formal"` aynı şekilde çalışır. Bu esneklik, kodu değiştirmeden birçok senaryo için **replace paragraph text** yapmanıza olanak tanır.

### LLM sunucum HTTPS ve kendinden imzalı bir sertifika gerektiriyorsa ne olur?

`AiModelEndpoint`, `https://` ile başlayan bir URL kabul eder. Sertifika güvenilir değilse, Java'nın SSL bağlamını güvenilir hâle getirecek şekilde yapılandırmanız veya sunucuyu geçerli bir sertifika ile çalıştırmanız gerekir. Bu kurulum bu öğreticinin kapsamı dışında, ancak Java SSL kılavuzlarında iyi belgelenmiştir.

## Üretim‑hazır entegrasyon için ipuçları

| İpucu | Neden önemli |
|-----|----------------|
| **Uç noktayı önbellekle** | Her istekte `AiModelEndpoint` yeniden oluşturmak ek yük getirir. |
| **Toplu düzenlemeler** | Birçok paragrafınız varsa, gecikmeyi azaltmak için tek bir istek (ör. JSON dizisi) içinde gönderin. |
| **LLM çıktısını doğrula** | Eklemeden önce dönen dizeyi her zaman null veya boş değerler için kontrol edin. |
| **İstemleri ve yanıtları kaydet** | Hukuki metinleri yeniden yazarken hata ayıklama ve uyumluluk için faydalıdır. |
| **Nazik geri dönüş** | LLM çalışmazsa, orijinal paragrafa ya da basit bir sezgisel yeniden yazmaya geri dönün. |

## Sıkça sorulan sorular

**Q: Azure OpenAI gibi bulut‑tabanlı bir LLM ile bu yaklaşımı kullanabilir miyim?**  
Evet. Uç nokta URL'sini Azure OpenAI uç noktasıyla değiştirin ve Azure API anahtarını `AiModelEndpoint` içinde sağlayın. Model başlatma, `editText` çağrıları ve belge işleme dahil kodun geri kalanı değişmez, böylece yerel ve bulut hizmetleri arasında minimal çabayla geçiş yapabilirsiniz.

**Q: Aspose.Words için ticari bir lisans gerekli mi?**  
Üretim dağıtımları için geçerli bir Aspose.Words lisansı gereklidir; olmadan değerlendirme filigranları ve sınırlı işlevsellik görürsünüz. Geliştirme ve test için ücretsiz değerlendirme lisansını kullanabilirsiniz; bu, sınırlı bir süre tam özellik erişimi sağlar.

**Q: Büyük belgelerde performans nasıl ölçeklenir?**  
Her seferinde bir paragraf düzenlediğimiz ve belgeyi yalnızca bir kez yüklediğimiz için, 500 sayfalık dosyalarda bile bellek kullanımı düşük kalır. Baskın faktör, her LLM isteğinin gecikmesidir; bu yüzden toplu işleme veya daha hızlı bir yerel model kullanmak toplam verimliliği önemli ölçüde artırabilir.

**Q: LLM işaretleme veya HTML döndürürse ne olur?**  
`editText` yöntemi düz metin döndürür. Modeliniz HTML çıkışı verecek şekilde yapılandırılmışsa, dizeyi `Run` içine eklemeden önce etiketleri (ör. Jsoup ile) temizlemeniz gerekir. Bu, Word belgesinin temiz ve istenmeyen işaretlemeden uzak kalmasını sağlar.

**Q: PDF gibi diğer dosya formatlarını hedef alabilir miyim?**  
Evet. Aspose.Words PDF'yi belge olarak yükleyebilir, ancak PDF metnini doğrudan düzenlemek sınırlıdır; önce DOCX'e dönüştürmek en iyi sonucu verir. Düzenledikten sonra belgeyi `document.save("output.pdf")` ile PDF olarak kaydedebilirsiniz.

## Sonuç

Aspose.Words ile **create custom AI model**'i nasıl oluşturacağınızı, OpenAI‑uyumlu bir uç noktaya bağlayacağınızı ve ardından **edit paragraph with AI** kullanarak **make text more formal** yapacağınızı gösterdik. Altı adımı izleyerek—uç noktayı tanımlama, belgeyi yükleme, modeli başlatma, paragrafı alıp yeniden yazma, orijinal içeriği değiştirme ve dosyayı kaydetme—Java'da AI‑tabanlı Word işleme için yeniden kullanılabilir bir desen elde ettiniz. Bu deseni toplu işleme, çok‑dilli çeviri veya otomatik sözleşme incelemesi gibi durumlara genişletin ve Java kod tabanınızdan çıkmadan güçlü belge otomasyonu elde edin.

---

**Son Güncelleme:** 2026-12-22  
**Test Edilen:** Aspose.Words for Java 23.9  
**Yazar:** Aspose

## İlgili Öğreticiler

- [Özel LLM Dilbilgisi Kontrolü ile Java'da Word Belgesi Oluştur](/words/java/ai-machine-learning-integration/create-word-document-java-with-custom-llm-grammar-check/)
- [AI'yi Aspose.Words for Java API ile Entegre Ederek DOCX ve PDF Belge İşlemlerini Otomatikleştirme – AI & ML](/words/java/ai-machine-learning-integration/)
- [Java Aspose Words Metin İşleme](/words/java/ai-machine-learning-integration/java-aspose-words-text-processing/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}