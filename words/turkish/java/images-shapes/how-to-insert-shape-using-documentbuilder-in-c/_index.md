---
category: general
date: 2026-11-28
description: C#'ta DocumentBuilder kullanarak şekil ekleyin ve bir DOCX dosyasında
  gruplanmış şekiller oluşturun. Tam kodlu bu adım adım Aspose.Words rehberini izleyin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: tr
lastmod: 2026-11-28
og_description: C#'ta DocumentBuilder kullanarak bir DOCX dosyasında gruplandırılmış
  dikdörtgen şekilleri oluşturmak için şekil ekleyin. Tam kodu, her adımın neden önemli
  olduğunu ve nasıl genişletebileceğinizi öğrenin.
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: C#'ta DocumentBuilder Kullanarak Şekil Ekleme – Tam Kılavuz
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  headline: How to insert shape using DocumentBuilder in C#
  type: TechArticle
- description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  name: How to insert shape using DocumentBuilder in C#
  steps:
  - name: Expected output
    text: 'Running the program creates `GroupShape.docx`. Opening the file shows:'
  - name: Adding more shapes
    text: 'You can append additional shapes (e.g., `ShapeType.Ellipse`) to the same
      `GroupShape`:'
  - name: Changing group positioning
    text: 'After adding all child shapes, you might want to move the entire group:'
  - name: Using other shape types
    text: Aspose.Words supports many `ShapeType` values, such as `ShapeType.Line`,
      `ShapeType.Arrow`, `ShapeType.Picture`. Replace `ShapeType.Rectangle` with any
      other enum member to get different visuals.
  type: HowTo
tags:
- Aspose.Words
- C#
- DocumentBuilder
- Shapes
title: C#'ta DocumentBuilder kullanarak şekil nasıl eklenir
url: /tr/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C#'ta DocumentBuilder Kullanarak Şekil Ekleme

Eğer bir .docx dosyasına **DocumentBuilder kullanarak şekil eklemeniz** gerekiyorsa, bu öğretici Aspose.Words for .NET ile bunu tam olarak nasıl yapacağınızı gösterir. Sözleşmeler, raporlar veya özel diyagramlar oluşturuyor olun, bir grup şekil oluşturmayı, bir dikdörtgen eklemeyi ve sonucu kaydetmeyi birkaç özlü C# satırıyla öğreneceksiniz.

**DocumentBuilder**, **GroupShape** ve bireysel **Rectangle shape** nesneleri arasındaki ilişkiyi anladığınızda şekillerle çalışmak çok daha basit hale gelir. Bu rehberin sonunda yeniden kullanılabilir bir kod parçacığına sahip olacak, her çağrının neden gerekli olduğunu anlayacak ve bu deseni diğer şekil türleri için uyarlamaya hazır olacaksınız.

## Ön Koşullar

Başlamadan önce şunların yüklü olduğundan emin olun:

* .NET 6.0 (veya daha yeni bir sürüm).
* Geçerli bir Aspose.Words for .NET lisansı ya da geçici bir değerlendirme lisansı.
* C# ve Visual Studio (ya da tercih ettiğiniz herhangi bir IDE) hakkında temel bilgi.

`Aspose.Words` dışındaki ek NuGet paketlerine ihtiyaç yoktur.

## Öğreticinin Kapsamı

* Boş bir `Document` ve bir `DocumentBuilder` oluşturma.
* **Grup şekli** (group shape) ekleyerek bir kapsayıcı oluşturma.
* Kapsayıcıya bir **dikdörtgen şekli** (rectangle shape) ekleme.
* Belgeyi diske kaydetme.
* Deseni diğer şekil türlerine genişletme.

Tam çalışabilir programı ve her adımın amacına dair kısa bir tartışmayı göreceksiniz.

## Adım 1: Projeyi Oluşturun ve Ad Alanlarını İçe Aktarın

Yeni bir konsol projesi oluşturun ve Aspose.Words referansını ekleyin:

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

`Program.cs` içinde gerekli ad alanlarını içe aktarın:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

Bu ad alanları, **C# şekil ekleme** için gereken `Document`, `DocumentBuilder` ve şekil‑ile ilgili sınıflara erişim sağlar.

## Adım 2: Belgeyi ve DocumentBuilder'ı Başlatın

**DocumentBuilder kullanarak şekil eklemek** istediğinizde ilk yaptığınız şey, boş bir `Document` oluşturup ona bir `DocumentBuilder` bağlamaktır. Builder, şekiller dahil içerik eklemek için akıcı (fluent) metodlar sunar.

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Neden önemli*: `Document`, bellek içindeki tüm Word dosyasını temsil eder. `DocumentBuilder` ise bu belgeyi doldurmak için birincil API'dir. Builder olmadan `InsertShape` ya da `InsertGroupShape` çağrılamaz.

## Adım 3: Kapsayıcı Olarak Bir Grup Şekli Ekleyin

Bir **grup şekli**, birden çok çizim nesnesini bir arada tutar, böylece birlikte hareket eder ve ölçeklenir. Bu, birleşik diyagramlar oluşturmak ya da birkaç şekli tek bir birim gibi ele almak istediğinizde kullanışlıdır.

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape`, mevcut imleç konumunda bir `GroupShape` nesnesi döndürür. Daha sonra boyutunu, konumunu veya dönüşünü ayarlayabilirsiniz.

## Adım 4: Bir Dikdörtgen Şekli Ekleyin ve Gruba Ekleyin

Şimdi en yaygın şekil türlerinden biri olan bir **dikdörtgen şekli** ekleyelim. `ShapeType.RECTANGLE` yerine `ELLIPSE`, `POLYLINE` gibi başka bir `ShapeType` kullanarak farklı grafikler oluşturabilirsiniz.

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*`AppendChild` neden kullanılır?*: Dikdörtgen belge ana hikayesinde oluşturulur, ancak grup içinde yer almasını istiyoruz. `AppendChild`, dikdörtgeni grup içi koleksiyona taşır ve grup dönüşümlerini miras almasını sağlar.

Ayrıca doldurma rengi, kenar stili veya dikdörtgen içine metin de ayarlayabilirsiniz:

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

Bu isteğe bağlı ayarlar, şeklin görünümünü nasıl özelleştirebileceğinizi gösterir.

## Adım 5: Belgeyi Kaydedin

Son olarak belgeyi diske kalıcı olarak yazın. `Save` metodu, tüm gruplanmış şekilleri içeren DOCX dosyasını otomatik olarak yazar.

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

Oluşturulan dosyayı Microsoft Word'de açtığınızda, “Demo” etiketiyle ışık‑mavi bir dikdörtgen içeren tek bir grup nesnesi göreceksiniz.

## Tam, Çalıştırılabilir Örnek

Aşağıda, yukarıdaki tüm adımları ve birkaç yardımcı yorumu içeren tam program yer alıyor. Kopyalayıp yapıştırarak çalıştırabilirsiniz.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ShapeDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Create a new blank document and a DocumentBuilder
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // 2️⃣ Insert a group shape that will serve as a container
            GroupShape groupShape = builder.InsertGroupShape();

            // 3️⃣ Insert a rectangle shape (100 pt wide, 50 pt tall)
            Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            // Optional styling
            rectangle.FillColor = System.Drawing.Color.LightBlue;
            rectangle.Line.Color = System.Drawing.Color.DarkBlue;
            rectangle.TextPath.Text = "Demo";
            rectangle.TextPath.FontFamily = "Arial";

            // 4️⃣ Add the rectangle to the group so it moves with the container
            groupShape.AppendChild(rectangle);

            // 5️⃣ Save the document to the output folder
            string outputPath = "GroupShape.docx";
            doc.Save(outputPath);
            Console.WriteLine($"Document saved as {outputPath}");
        }
    }
}
```

### Beklenen Çıktı

Program çalıştırıldığında `GroupShape.docx` oluşturulur. Dosyayı açtığınızda şunlar görülür:

* Tek bir **grup şekli** içinde bir **dikdörtgen şekli**.
* Dikdörtgen 100 pt × 50 pt, açık mavi doldurma, koyu‑mavi kenar ve “Demo” metni ile.
* Grup bütün olarak seçilip yeniden boyutlandırılabilir veya döndürülebilir; bu işlem dikdörtgene eşit şekilde uygulanır.

## Deseni Genişletme

### Daha Fazla Şekil Eklemek

Aynı `GroupShape` içine ek şekiller (ör. `ShapeType.Ellipse`) ekleyebilirsiniz:

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### Grup Konumlandırmasını Değiştirmek

Tüm alt şekilleri ekledikten sonra tüm grubu taşımak isteyebilirsiniz:

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### Diğer Şekil Türlerini Kullanmak

Aspose.Words, `ShapeType.Line`, `ShapeType.Arrow`, `ShapeType.Picture` gibi birçok `ShapeType` değerini destekler. Görseli değiştirmek için `ShapeType.Rectangle` yerine istediğiniz enum üyesini kullanın.

## Yaygın Hatalar ve Profesyonel İpuçları

| Sorun | Neden oluşur | Çözüm |
|-------|--------------|------|
| Şekiller yanlış sayfada görünüyor | Builder'ın imleci grup eklenmeden önce hareket ettirilmiş | `builder.MoveToDocumentEnd()` çağırın veya `InsertGroupShape` öncesinde `builder.CurrentParagraph` ayarlayın. |
| Grup şekli şekli içermiyor | `InsertShape` grup sonrası çağrıldı ancak `AppendChild` unutuldu | Şekli gruba eklemek için her zaman `groupShape.AppendChild(shape)` kullanın. |
| Kaydedilen dosya bozuk | Lisans eksikliği değerlendirme filigranının dosyayı kırpması | Geçerli bir lisans uygulayın (`License license = new License(); license.SetLicense("Aspose.Words.lic");`). |

## Sonuç

Artık **DocumentBuilder kullanarak şekil ekleme** konusunda, C# ile bir Word belgesinde gruplanmış grafikler oluşturmayı biliyorsunuz. Tam çözüm bir `GroupShape`, bir `Rectangle shape` ekler, görünümünü özelleştirir ve dosyayı kaydeder. Bundan sonra diğer şekil türlerini, birden çok grubu veya dinamik konumlandırmayı deneyerek belge‑oluşturma ihtiyaçlarınıza göre uyarlayabilirsiniz.

---

*Sonraki adımlar*: **grup şekli** dönüşümlerini (döndürme, ölçekleme) keşfedin, grupların içine **resimler** yerleştirin veya birkaç şekli birleştirerek akış‑şeması tarzı diyagramlar oluşturun. Tüm bunlar, burada gösterilen **Aspose.Words DocumentBuilder** temelleri üzerine inşa edilir.

## Sonraki Öğrenmeniz Gerekenler

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanarak ilgili konuları kapsar. Her kaynak, adım‑adım açıklamalar ve tam çalışan kod örnekleri içerir; böylece API özelliklerini daha iyi kavrayabilir ve projelerinizde alternatif uygulama yaklaşımları keşfedebilirsiniz.

- [Aspose.Words DocumentBuilder ile C#'ta şekil ekleme ve birden çok şekli gruplama](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Aspose.Words for .NET ile Word Belgesine Grup Şekli Oluşturma](/words/english/net/working-with-shapes/add-group-shape/)
- [Aspose.Words for .NET ile DocumentBuilder Kullanarak İçerik Ekleme](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}