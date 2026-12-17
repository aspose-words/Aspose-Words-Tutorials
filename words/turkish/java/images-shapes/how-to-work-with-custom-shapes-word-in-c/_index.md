---
category: general
date: 2026-12-01
description: C#'ta Word'te özel şekilleri kullanarak dikdörtgen şekli eklemeyi, birden
  fazla şekli gruplamayı ve bir Word belgesinde şekli gizlemeyi öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: tr
lastmod: 2026-12-01
og_description: C#'ta Custom Shapes Word, birkaç satır kodla dikdörtgen şekli eklemenizi,
  birden fazla şekli gruplamanızı ve kelime şeklinin gizlenmesini sağlar.
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: C# ile Word'te Özel Şekiller – Şekilleri Ekle, Grupla ve Gizle
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  headline: How to work with custom shapes word in C#
  type: TechArticle
- description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  name: How to work with custom shapes word in C#
  steps:
  - name: Adding more than two shapes
    text: You can append any number of shapes to a `GroupShape`. Just call `groupShape.AppendChild`
      for each new shape. Keep in mind that each child must be created with the same
      `DocumentBuilder` instance; otherwise, you’ll receive an `ArgumentException`.
  - name: Changing visibility after saving
    text: If you need to reveal a hidden shape later, load the document, locate the
      group, and set `Hidden = false`.
  - name: Positioning shapes relative to text
    text: By default, inserted shapes are anchored to the paragraph where the builder
      is positioned. To anchor them to a specific page or margin, adjust the `RelativeHorizontalPosition`
      and `RelativeVerticalPosition` properties.
  - name: Compatibility with older Word versions
    text: Aspose.Words writes the modern Open XML format, which Word 2007 and later
      can read. If you need to support Word 2003, save the document as `.doc` instead
      of `.docx`. The shape APIs remain the same.
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: C#'ta Word'te özel şekillerle nasıl çalışılır
url: /tr/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C#'ta özel şekillerle Word nasıl çalışılır

Bir .docx dosyasında özel şekillerle çalışmanız gerekiyorsa, bu kılavuz size tam süreci gösterir. Aspose.Words for .NET kullanarak dikdörtgen şekli eklemeyi, birden fazla şekli gruplamayı ve Word şekli gizlemeyi öğreneceksiniz.

Word belgelerinde şekil oluşturma ve yönetme genellikle ayrı bir UI görevi gibi hissettirse de, programatik kontrol tekrarlanabilir, otomatik sonuçlar verir. Bu öğreticide proje kurulumundan tamamen çalıştırılabilir bir örneğe kadar ihtiyacınız olan her şey yer alıyor.

## Önkoşullar

Başlamadan önce şunların yüklü olduğundan emin olun:

* .NET 6.0 SDK veya daha yeni bir sürüm  
* Visual Studio 2022 (veya .NET'i destekleyen herhangi bir IDE)  
* Aspose.Words for .NET lisansı (ücretsiz deneme sürümü test için yeterlidir)  

Ayrıca `Aspose.Words` NuGet paketine bir referans eklemeniz gerekir:

```bash
dotnet add package Aspose.Words
```

## C# ile Word'de özel şekiller oluşturma

İlk adım yeni bir `Document` nesnesi ve bir `DocumentBuilder` oluşturmaktır. Builder, şekilleri belge içinde istediğiniz yere yerleştirmenizi sağlayan yöntemler sunar.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // Step 1: Create a new document and a DocumentBuilder to edit it.
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`Document` sınıfı tüm .docx dosyasını temsil ederken, `DocumentBuilder` bir imleç gibi çalışır ve paragraf, tablo ve şekil eklemenize izin verir.

## Dikdörtgen şekli ekleme

**Dikdörtgen şekli ekleme**yi göstermek için `InsertShape` metodunu `ShapeType.Rectangle` ile çağırın. Metod, şekil tipini ve genişlik/yüksekliğini puan cinsinden alır (1 pt = 1/72 inç).

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

Dikdörtgen artık geçerli sayfada yer alıyor. Gerekirse `Left` ve `Top` özelliklerini ayarlayarak daha sonra hareket ettirebilirsiniz.

## Elips şekli ekleme (isteğe bağlı)

Dikdörtgene sıkça eşlik eden bir şekil elipstir. Elips eklemek aynı desenle yapılır.

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

Her iki şekil de bağımsız nesnelerdir ve ayrı ayrı manipüle edilebilir.

## Birden fazla şekli gruplama

Birden fazla şekli tek bir birim gibi ele almak istediğinizde, **şekilleri gruplama** için bir `GroupShape` oluşturursunuz. Grup, bir kapsayıcı gibi davranır; gruba uygulanan her dönüşüm tüm alt şekilleri etkiler.

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

Bu noktada dikdörtgen ve elips **birden fazla şekli gruplama** ile bir araya getirilir. Grubu bütün olarak döndürebilir, yeniden boyutlandırabilir veya taşıyabilirsiniz.

## Word şekli gizleme

Bazen bir şeklin belge yapısında bulunması ama okuyucuya görünmemesi gerekir. `Hidden` özelliği **Word şekli gizleme**yi sağlar.

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

`Hidden` `true` olduğunda şekil render edilmiş belgede görünmez, ancak XML içinde kalır. Bu, daha sonra programatik olarak ortaya çıkaracağınız meta veriler veya yer tutucular için faydalıdır.

## Gruplanmış şekilleri içeren belgeyi kaydetme

Son olarak belgeyi diske yazın. Dosya, gizli grup içerecek ve bunu Microsoft Word'de “Gizli metni göster” seçeneğini (Dosya → Seçenekler → Görünüm) açarak doğrulayabilirsiniz.

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

Programı çalıştırdığınızda çıktı klasöründe `GroupedShapes.docx` oluşturulur. Dosyayı açtığınızda grup gizli olduğu için görünür şekil yoktur, ancak XML hâlâ dikdörtgen ve elipsi referans alır.

![Özel şekiller Word örneği](https://example.com/images/custom-shapes-word.png "Özel şekiller Word örneği")

*Ekran görüntüsü, gizli grup (yalnızca gizli metin etkinleştirildiğinde görünür) gösterir.*

## Yaygın varyasyonlar ve kenar durumları

### İki'den fazla şekil ekleme

Bir `GroupShape` içine istediğiniz sayıda şekil ekleyebilirsiniz. Her yeni şekil için `groupShape.AppendChild` metodunu çağırın. Her alt şeklin aynı `DocumentBuilder` örneğiyle oluşturulmuş olması gerektiğini unutmayın; aksi takdirde `ArgumentException` alırsınız.

### Kaydetmeden sonra görünürlüğü değiştirme

Daha sonra gizli bir şekli ortaya çıkarmak isterseniz, belgeyi yükleyin, grubu bulun ve `Hidden = false` olarak ayarlayın.

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### Şekilleri metne göre konumlandırma

Varsayılan olarak eklenen şekiller, builder'ın konumlandığı paragraf üzerine sabitlenir. Belirli bir sayfa veya kenar boşluğuna sabitlemek için `RelativeHorizontalPosition` ve `RelativeVerticalPosition` özelliklerini ayarlayın.

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### Daha eski Word sürümleriyle uyumluluk

Aspose.Words modern Open XML formatını yazar; Word 2007 ve sonrası bu formatı okuyabilir. Word 2003 desteği gerekiyorsa belgeyi `.docx` yerine `.doc` olarak kaydedin. Şekil API'leri aynı kalır.

## Pratik ipuçları

* **Pro ipucu:** Şeklin metnin üzerinde süzülmesini ve yerleşimi etkilememesini istiyorsanız `Shape.WrapType = WrapType.None` ayarlayın.  
* **Dikkat:** Aynı şekil örneğini zaten içinde bulunan bir gruba eklemeye çalışmak `InvalidOperationException` fırlatır. Her eklemeden önce yeni bir şekil oluşturun.  
* **Performans notu:** Çok sayıda şekli gruplamak dosya boyutunu artırabilir, çünkü her şeklin geometrisi ayrı ayrı depolanır. Görsel bir birleşim yeterli ise tek bir karmaşık yol içeren şekil çizmeyi düşünün.

## Tam kaynak kodu

Aşağıda tamamen çalıştırılabilir program yer alıyor. Yeni bir konsol projesine kopyalayın, NuGet paketini geri yükleyin ve çalıştırın.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace CustomShapesWordDemo
{
    class Program
    {
        static void Main()
        {
            // Create a new document and a DocumentBuilder.
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // Insert a rectangle shape (100 pt × 50 pt).
            Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            rectangleShape.FillColor = System.Drawing.Color.LightBlue;
            rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;

            // Insert an ellipse shape (80 pt × 80 pt).
            Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
            ellipseShape.FillColor = System.Drawing.Color.LightCoral;
            ellipseShape.StrokeColor = System.Drawing.Color.Maroon;

            // Create a group shape and add both shapes to it.
            GroupShape groupShape = builder.InsertGroupShape();
            groupShape.AppendChild(rectangleShape);
            groupShape.AppendChild(ellipseShape);
            groupShape.Left = 100;
            groupShape.Top = 150;

            // Hide the entire group.
            groupShape.Hidden = true;

            // Save the document.
            doc.Save("GroupedShapes.docx");

            Console.WriteLine("Document created successfully.");
        }
    }
}
```

Programı çalıştırdığınızda `GroupedShapes.docx` üretilir. Word'de dosyayı açtığınızda gizli metin gösterilmediği sürece hiçbir şekil görünmez; bu da **Word şekli gizleme**nin beklendiği gibi çalıştığını kanıtlar.

## Sonuç

Artık C#'ta **özel şekillerle Word** kullanarak dikdörtgen şekli ekleyebilir, **birden fazla şekli gruplama** yapabilir ve gerektiğinde **Word şekli gizleme**yi uygulayabilirsiniz. Tam örnek, dinamik diyagramlar, daha sonraki veri için yer tutucular veya etkileşimli şablonlar gibi daha karmaşık belge‑oluşturma senaryolarına uyarlayabileceğiniz pratik bir iş akışı gösterir.

**Sonraki adımlar**

* `ShapeType.Polygon` veya `ShapeType.Line` gibi diğer şekil tiplerini keşfedin.  
* Gruplanmış şekilleri içerik kontrolleriyle birleştirerek yeniden kullanılabilir şablonlar oluşturun.  
* Şekil özelliklerini koruyarak belgeyi PDF'ye dışa aktarmayı öğrenin.

Kodu denemekten, boyutları ayarlamaktan veya şekillerin içine metin eklemekten çekinmeyin. Özel şekillerle Word otomasyonu, yalnızca düz metnin ötesine geçen sofistike çözümler sunar. Kodlamanın tadını çıkarın!


## Sonraki Öğrenmeniz Gerekenler


Aşağıdaki öğreticiler, bu kılavuzda gösterilen tekniklere dayanan ve yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olacak tam çalışan kod örnekleri ve adım‑adım açıklamalar içerir.

- [Aspose.Words DocumentBuilder kullanarak C#'ta şekil ekleme ve birden fazla şekli gruplama](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [C#'ta dikdörtgen şekli oluşturma ve birden fazla şekli gruplama](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [C# ve Aspose.Words kullanarak Word'de şekilleri gruplama](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}