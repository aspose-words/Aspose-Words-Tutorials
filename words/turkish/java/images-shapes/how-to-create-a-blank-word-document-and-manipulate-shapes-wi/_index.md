---
category: general
date: 2026-12-31
description: Java kullanarak boş bir Word belgesi oluşturmayı, şekilleri gruplamayı
  ve gizlemeyi öğrenin. Bu kılavuz, Aspose.Words'ta şekil gruplama ve gizlemeyi kapsar.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to hide shapes
- how to group shapes
language: tr
lastmod: 2026-12-31
og_description: Boş bir Word belgesi oluşturun, şekilleri gruplayın ve Java ile gizleyin.
  Aspose.Words'ta şekil işleme konusunda uzmanlaşmak için bu kapsamlı öğreticiyi izleyin.
og_image_alt: Screenshot of a Java editor showing code that creates a blank Word document
  and groups hidden shapes
og_title: Boş bir Word belgesi oluşturun ve Java’da şekilleri yönetin – adım adım
  rehber
schemas:
- author: Aspose
  dateModified: '2026-12-31'
  description: Learn how to create a blank Word document, group shapes, and hide them
    using Java. This guide covers shape grouping and hiding in Aspose.Words.
  headline: How to create a blank Word document and manipulate shapes with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Java ile boş bir Word belgesi oluşturma ve şekilleri manipüle etme
url: /tr/java/images-shapes/how-to-create-a-blank-word-document-and-manipulate-shapes-wi/
---

# Boş bir Word belgesi oluşturma ve şekilleri Java ile manipüle etme

Eğer daha sonra özel grafikler içerecek **boş bir Word belgesi oluşturmanız** gerekiyorsa, bu öğretici tam olarak nasıl yapılacağını gösterir. Birkaç çizim nesnesini nasıl gruplayacağınızı, tüm grubu nasıl gizleyeceğinizi ve sonunda sonucu bir `.docx` dosyası olarak nasıl kaydedeceğinizi göreceksiniz—hepsi Java ve Aspose.Words ile.

Ana hedefin yanı sıra, **şekilleri nasıl gruplayacağınızı** ve **şekilleri nasıl gizleyeceğinizi** ele alacağız, böylece belge açıldığında görünmezler. Bu rehberin sonunda, herhangi bir Java projesine ekleyebileceğiniz yeniden kullanılabilir bir kod parçacığına sahip olacaksınız.

## Önkoşullar

| Gereksinim | Sebep |
|-------------|--------|
| Java 17 veya daha yeni | En yeni dil özellikleri ve daha iyi performans |
| Aspose.Words for Java 24.10 (or newer) | Örnekte kullanılan `Document`, `DocumentBuilder`, `GroupShape` ve `Shape` API'lerini sağlar |
| Maven veya Gradle yapı aracı | Aspose.Words bağımlılığını eklemeyi basitleştirir |
| IntelliJ IDEA veya Eclipse gibi bir IDE | Kolay derleme ve hata ayıklama için |

Add the Aspose.Words dependency to your `pom.xml` if you use Maven:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
</dependency>
```

Veya Gradle için `build.gradle` dosyasına:

```gradle
implementation 'com.aspose:aspose-words:24.10'
```

## Adım 1: Boş bir Word belgesi oluşturma

İlk adım, boş bir `Document` nesnesi oluşturmaktır. Bu nesne, tüm Word dosyasını temsil eder ve başlangıçta içeriği yoktur.

```java
// Step 1: Create a new blank document and a builder to edit it
Document doc = new Document();                 // Empty .docx container
DocumentBuilder builder = new DocumentBuilder(doc); // Helper for inserting elements
```

*Neden önemli*: Boş bir belge size temiz bir tuval sağlar. `DocumentBuilder`, şekil, paragraf ve diğer düğümleri belge ağacında manuel gezinmeye gerek kalmadan eklemeyi basitleştirir.

## Adım 2: Diğer çizim nesnelerini tutmak için bir grup şekil ekleme

**Grup şekli**, bir konteyner gibi davranır; ona eklediğiniz her şekil birlikte hareket eder ve biçimlendirilir. Bu, Aspose.Words'ta **şekilleri nasıl gruplayacağınızın** temelidir.

```java
// Step 2: Insert a group shape that will contain other drawing objects
// Width = 400 points, Height = 300 points (1 point = 1/72 inch)
GroupShape group = builder.insertGroupShape(400, 300);
```

*Neden önemli*: Şekilleri gruplamak, birkaç grafiği tek bir birim olarak ele almanız gerektiğinde faydalıdır—örneğin, bir logoyu ve alt yazısını birlikte taşımak.

## Adım 3: Grubun içine bir dikdörtgen şekli ekleme

Şimdi bir dikdörtgen oluşturuyor, boyutlarını ayarlıyor ve daha önce oluşturulan gruba ekliyoruz.

```java
// Step 3: Create a rectangle shape, set its size, and add it to the group
Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
rectangle.setWidth(200);   // 200 points ≈ 2.78 inches
rectangle.setHeight(100);  // 100 points ≈ 1.39 inches
group.appendChild(rectangle); // Place rectangle inside the group
```

*Neden önemli*: Dikdörtgeni `GroupShape`'e ekleyerek, grubun görünürlüğünü ve konumlandırmasını miras alır. Aynı `appendChild` yöntemiyle ihtiyacınız kadar şekil ekleyebilirsiniz—çizgiler, resimler, metin kutuları.

## Adım 4: Tüm grubu gizleyerek belgenin açıldığında görünmemesini sağlama

Bazen, daha sonraki bir adıma kadar görünmez kalması gereken meta verileri veya yer tutucu grafikleri depolamanız gerekir. Bu, **şekilleri nasıl gizleyeceğinizin** özüdür.

```java
// Step 4: Hide the entire group so it is not visible when the document opens
group.setHidden(true);
```

*Neden önemli*: `Hidden` özelliğini `true` olarak ayarlamak, grubu Word arayüzünde görünmez olarak işaretler. Şekil verileri dosyada kalır ve gerektiğinde programatik olarak görünür hâle getirilebilir.

## Adım 5: Belgeyi diske kaydetme

Son olarak, belgeyi istediğiniz bir konuma kaydedin. Dosya gizli grup şeklini içerecek.

```java
// Step 5: Save the document with the group shape
String outputPath = "output/GroupShapeExample.docx";
doc.save(outputPath);
System.out.println("Document saved to " + outputPath);
```

*Neden önemli*: Kaydetmek tüm değişiklikleri sonlandırır. `output` klasörü mevcut olmalı veya programatik olarak `new File("output").mkdirs();` ile oluşturulabilir.

## Tam, çalıştırılabilir örnek

Her şeyi bir araya getirerek, doğrudan derleyip çalıştırabileceğiniz bağımsız bir Java programı burada.

```java
import com.aspose.words.*;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class GroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Ensure output directory exists
        Path outDir = Path.of("output");
        if (!Files.exists(outDir)) {
            Files.createDirectory(outDir);
        }

        // 1️⃣ Create a blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Insert a group shape (400x300 points)
        GroupShape group = builder.insertGroupShape(400, 300);

        // 3️⃣ Create a rectangle (200x100 points) and add it to the group
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(200);
        rectangle.setHeight(100);
        group.appendChild(rectangle);

        // 4️⃣ Hide the whole group
        group.setHidden(true);

        // 5️⃣ Save the file
        String outputFile = outDir.resolve("GroupShapeExample.docx").toString();
        doc.save(outputFile);
        System.out.println("Document successfully created at: " + outputFile);
    }
}
```

**Beklenen çıktı**

`GroupShapeExample.docx` dosyasını Microsoft Word'de açtığınızda, grup şekli gizli olduğu için belge tamamen boş görünür. Dosyayı Word'un “Selection Pane” (Seçim Bölmesi) (`Home → Editing → Select → Selection Pane…`) ile incelerseniz, “GroupShape” adlı gizli bir grup göreceksiniz. Göz simgesinin işaretini kaldırmak dikdörtgeni ortaya çıkarır.

## Yaygın sorular ve uç‑durum yönetimi

| Soru | Cevap |
|----------|--------|
| *Grubu daha sonra görünür hâle getirebilir miyim?* | Evet. Grubu `doc.getChildNodes(NodeType.GROUP_SHAPE, true)` ile alın ve `setHidden(false)` çağırın. |
| *Aynı grup içinde birden fazla şekle ihtiyacım olursa?* | Her ek şekil için `group.appendChild(otherShape)` çağırın. Tüm alt öğeler grubun görünürlüğünü ve dönüşümünü paylaşır. |
| *Gizli bayrak baskıyı etkiler mi?* | Gizli şekiller varsayılan olarak **baskı yapılmaz**, Word davranışıyla eşleşir. |
| *Birçok gizli grup mevcut olduğunda performans etkisi var mı?* | Minimum. Gizli düğümler hâlâ belge ağacının bir parçasıdır, ancak render süresini belirgin şekilde artırmaz. |
| *Grup üzerinde başka özellikler (ör. döndürme) ayarlayabilir miyim?* | Kesinlikle. Tüm grubu yeniden konumlandırmak veya döndürmek için `group.setRotation(double angle)` veya `group.setLeft(double x)`, `group.setTop(double y)` kullanın. |

## Profesyonel ipuçları

- **Açıklayıcı isimler kullanın**: Gruba (`group.setName("LogoGroup")`) anlamlı bir isim atayın, böylece sonradan erişim daha kolay olur.
- **Toplu gizle/göster**: Birkaç grup için görünürlüğü değiştirmek gerekiyorsa, döngüyle geçip `Hidden` özelliğini tek seferde ayarlayarak API çağrılarını azaltın.
- **Yer imleriyle birleştirin**: Gizli grupları yer imleriyle eşleştirerek, kullanıcı girdisine göre programatik olarak ortaya çıkarılabilecek etkileşimli şablonlar oluşturun.

## Sonraki adımlar

Artık **boş bir Word belgesi oluşturma**, **şekilleri gruplama** ve **şekilleri gizleme** konularında uzmanlaştığınıza göre, şunları keşfedebilirsiniz:

- Bir grup şekle resim ekleme (`ShapeType.IMAGE`).
- Şekillere kenarlık ve dolgu renkleri uygulayarak daha zengin görseller elde etme.
- **Selection Pane**'i programatik olarak kullanarak tüm gizli nesneleri listeleme.
- Ortaya çıkan `.docx` dosyasını gizli öğeleri koruyarak PDF'ye dönüştürme (`doc.save("output.pdf")` kullanın).

Bu genişletmeler, karmaşık belge şablonları, otomatik rapor oluşturucular ve dinamik Word tabanlı UI bileşenleri oluşturmanızı sağlar.

---

*Boş bir Word belgesi oluşturmayı, çizim nesnelerini gruplamayı, gizlemeyi ve dosyayı Java ile kaydetmeyi öğrendiniz. Kodu kendi otomasyon senaryolarınıza uyarlamaktan çekinmeyin ve sonuçlarınızı yorumlarda paylaşın!*

## Sonraki Öğrenmeniz Gerekenler

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanan yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olmak için adım adım açıklamalar içeren tam çalışan kod örnekleri sunar.

- [How to create a blank Word document and group shapes in Java](/words/english/java/images-shapes/how-to-create-a-blank-word-document-and-group-shapes-in-java/)
- [How to create and insert ellipse and rectangle shapes inside a group shape in a Word document using Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Create a Word document programmatically, add and hide a shape in Java using Aspose.Words](/words/english/java/images-shapes/create-word-document-programmatically-and-add-a-shape-in-jav/)