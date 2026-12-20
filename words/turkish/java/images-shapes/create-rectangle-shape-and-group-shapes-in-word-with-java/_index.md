---
category: general
date: 2026-12-20
description: Create rectangle shape in a Word document using Java, then group shapes
  in Word, add line shape, set fill color, and set line color.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create rectangle shape
- group shapes in word
- add line shape
- set fill color
- set line color
language: tr
lastmod: 2026-12-20
og_description: Java kullanarak bir Word belgesinde dikdörtgen şekli oluşturun, ardından
  Word'de şekilleri gruplayın, çizgi şekli ekleyin, dolgu rengini ayarlayın ve çizgi
  rengini ayarlayın.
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
title: Java ile Word'de dikdörtgen şekli oluşturun ve şekilleri gruplayın
url: /tr/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java ile Word'de dikdörtgen şekli oluşturma ve şekilleri gruplama

Java kullanarak bir Word belgesinde **create rectangle shape** oluşturmanız gerekiyorsa, bu rehber tam olarak nasıl yapılacağını gösterir. Ayrıca **group shapes in Word**, **add line shape**, **set fill color**, ve **set line color** öğreneceksiniz — hepsi tek bir çalıştırılabilir örnek içinde.

Word ile programatik olarak çalışmak genellikle birçok küçük nesneyi jonglör gibi yönetmek gibi hissettirir. Bu öğretici, belgeyi başlatmaktan son dosyayı kaydetmeye kadar her adımı size göstererek tahmin işini ortadan kaldırır. Sonunda bir `.docx` dosyanız olacak ve içinde bir dikdörtgen ve bir çizgi bulunacak, her ikisi de bir `GroupShape` içinde sarılmış olacak.

## Önkoşullar

* Java 17 (veya herhangi bir yeni JDK) yüklü.
* Aspose.Words for Java kütüphanesini projenize ekleyin (Maven Central koordinatları: `com.aspose:aspose-words:23.12`).
* Java sözdizimi ve nesne‑yönelimli programlamaya temel aşinalık.

Ek bir araç gereksinimi yoktur; kod Java destekleyen herhangi bir platformda çalışır.

## Adım 1: DocumentBuilder ile dikdörtgen şekli oluşturma

İlk görev, boş bir belge oluşturmak ve bir dikdörtgen eklemektir. Dikdörtgen daha sonra bir grup şeklinin parçası olacaktır.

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

*Bu adımın önemi:* `DocumentBuilder` nesneleri doğrudan belge akışına eklemek için yüksek seviyeli bir API sağlar. İlk olarak bir `GroupShape` oluşturarak, hem dikdörtgenin hem de çizginin aynı koordinat alanını paylaşmasını sağlarsınız, bu da sonraki konumlandırmayı öngörülebilir kılar.

## Adım 2: Word'de GroupShape kullanarak şekilleri gruplama

`GroupShape`, birden fazla alt şekli tutabilen bir tuval gibi davranır. Dikdörtgeni gruba eklemek, düzenli kalmasını sağlar ve toplu dönüşümlere (ör. her iki şekli birlikte hareket ettirme) izin verir.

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

*İpucu:* `setLeft` ve `setTop` değerlerini ayarlayarak dikdörtgeni grup içinde tam istediğiniz konuma yerleştirin.

## Adım 3: Gruba çizgi şekli ekleme

Şimdi, dikdörtgenle aynı koordinat sistemini paylaşacak bir çizgi ekliyoruz. Bu, **add line shape**'i bir grup koleksiyonuna nasıl ekleyeceğinizi gösterir.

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

*Neden bu çalışır:* Bir çizginin görsel görünümü yüksekliği değil, genişliği ve `LineFormat` özellikleriyle tanımlanır. Yüksekliği `0` olarak ayarlayarak, çizgi tamamen yatay kalır.

## Adım 4: Dikdörtgen için dolgu rengi ayarlama

Dolgu olmayan bir dikdörtgen beyaz sayfada görünmez. **set fill color** kullanarak öne çıkmasını sağlayın.

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*Pratik not:* `java.awt.Color` önceden tanımlı çok sayıda renk sunar. `new Color(r, g, b)` ile özel renkler de oluşturabilirsiniz.

## Adım 5: Çizgi için çizgi rengi ayarlama

Benzer şekilde, bir çizginin görünür olması için bir çizgi rengine (stroke) ihtiyacı vardır. Bu adım **set line color**'ı gösterir.

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*İpucu:* `LineFormat` sadece rengi değil, aynı zamanda kesik stilini, kalınlığı ve uç kapaklarını da kontrol eder. Daha zengin görseller için `setWeight`, `setDashStyle` vb. özellikleri keşfetmekten çekinmeyin.

## Adım 6: Gruplandırılmış şekillerle belgeyi kaydetme

Son olarak, belgeyi diske yazın. Oluşan dosya, dikdörtgen ve çizgiyi içerir; her ikisi de tek bir grup içinde yer alır.

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**Beklenen sonuç:** Microsoft Word'de `GroupShapeDemo.docx` dosyasını açtığınızda, açık gri bir dikdörtgen ve mavi bir yatay çizgi görülür; ikisi de tek bir grup nesnesi olarak seçilebilir. Bunları birlikte taşıyabilir, yeniden boyutlandırabilir veya döndürebilirsiniz; bu, programatik olarak karmaşık diyagramlar oluşturmak için idealdir.

## Tam, çalıştırılabilir örnek

Aşağıda eksiksiz bir program yer almaktadır; hiçbir bölüm atlanmamıştır. `InsertGroupShapeDemo.java` dosyasına kopyalayın, Aspose.Words bağımlılığını ekleyin ve çalıştırın.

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

Programı şu şekilde çalıştırın:

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

Oluşturulan `GroupShapeDemo.docx` geçerli dizinde bulunacaktır.

## Yaygın sorular ve uç durumlar

| Soru | Cevap |
|----------|--------|
| **İki'den fazla şekil ekleyebilir miyim?** | Evet. Her ek şekil için `group.appendChild(yourShape)` çağırın. |
| **Döndürülmüş bir grup ihtiyacım olursa ne yapmalıyım?** | Grubu oluşturduktan sonra, tüm koleksiyonu döndürmek için `group.setRotationAngle(angleInDegrees)` kullanın. |
| **Grup boyutu için bir limit var mı?** | Grup boyutu, `insertGroupShape(width, height)` ile gönderdiğiniz boyutlarla tanımlanır. Şekilleriniz mevcut sınırların dışına çıkarsa bu değerleri artırın. |
| **Dikdörtgenin kenarlığını nasıl değiştiririm?** | Kenarlık rengini ve kalınlığını ayarlamak için `rectangle.getLineFormat().setColor(Color.BLACK)` ve `rectangle.getLineFormat().setWeight(1.0)` kullanın. |
| **Hangi Aspose.Words sürümü gereklidir?** | Kod, Aspose.Words for Java 23.12 ve üzeri sürümlerle çalışır; daha eski sürümlerde farklı metod imzaları olabilir. |

## Sonuç

Java ile bir Word belgesinde **create rectangle shape** oluşturmayı, **group shapes in Word**, **add line shape**, **set fill color** ve **set line color** öğrettik. Bu uçtan uca örnek, programatik olarak daha zengin Word belgeleri oluşturmanız için sağlam bir temel sağlar.

Sonra, aşağıdakileri keşfetmeyi düşünün:

* **Şekillere metin uygulama** (`Shape.setText`).
* **Daha fazla görsel çeşitlilik için `ShapeType.OVAL` veya `ShapeType.PICTURE` kullanma**.
* **Belgeyi PDF olarak dışa aktarma** (`doc.save("output.pdf", SaveFormat.PDF)`).

Farklı renkler, boyutlar ve grup dönüşümleriyle denemeler yapmaktan çekinmeyin; böylece kendi raporlama veya diyagram‑oluşturma ihtiyaçlarınıza uyarlayabilirsiniz. Kodlamanın tadını çıkarın!

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanan ve yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olmak için adım adım açıklamalar içeren tam çalışan kod örnekleri sunar.

- [Java'da dikdörtgen şekli ekleme ve şekilleri gruplama](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [Aspose.Words kullanarak bir Word belgesinde grup şekli içinde elips ve dikdörtgen şekilleri oluşturma ve ekleme](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Java ile Word belgesi oluşturma – şekli gizleme ve dolgu rengi ayarlama](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}