---
category: general
date: 2026-12-01
description: Aspose.Words C# ile Word’de şekilleri nasıl gruplayacağınızı öğrenin.
  Bu adım adım kılavuz, şekil oluşturmayı, gruplamayı ve belgeyi kaydetmeyi kapsar.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: tr
lastmod: 2026-12-01
og_description: Aspose.Words C# kullanarak Word'de şekilleri nasıl gruplayacağınızı
  öğrenin. Bu öğreticiyi izleyerek dikdörtgenler, daireler oluşturun ve bunları programlı
  olarak gruplayın.
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: Aspose.Words ile Word'de Şekilleri Gruplama – Tam C# Rehberi
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  headline: How to group shapes in Word using Aspose.Words C#
  type: TechArticle
- description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  name: How to group shapes in Word using Aspose.Words C#
  steps:
  - name: 3.1 Rectangle shape
    text: '```csharp // Create a rectangle with explicit size Shape rectangle = new
      Shape(doc, ShapeType.Rectangle) { Width = 200, // points; 1 point = 1/72 inch
      Height = 100, // Optional: give it a visible border and fill color StrokeColor
      = System.Drawing.Color.Black, FillColor = System.Drawing.Color.LightGr'
  - name: 3.2 Circle (ellipse) shape
    text: '```csharp // Create an ellipse that will look like a perfect circle because
      width == height Shape circle = new Shape(doc, ShapeType.Ellipse) { Width = 100,
      Height = 100, Left = 50, // Horizontal offset relative to the rectangle StrokeColor
      = System.Drawing.Color.DarkBlue, FillColor = System.Drawing.'
  - name: What the group does
    text: '* All child shapes move together when you drag the group in Word. * Resizing
      the group proportionally scales each child. * You can still access individual
      members via `group.GetChildNodes(NodeType.Shape, true)` if you need fine‑grained
      control later.'
  - name: Expected output
    text: 'Running the program prints a confirmation line such as:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Aspose.Words C# kullanarak Word'de şekilleri nasıl gruplandırılır
url: /tr/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Words C# ile Word’de Şekilleri Nasıl Gruplandırılır?

Bir rapor, broşür veya otomatik belge için **Word’de şekilleri nasıl gruplandırılır** ihtiyacınız varsa, bu rehber hazır‑çalıştır bir çözüm sunar. Aspose.Words C# API’sını kullanarak dikdörtgen, elips veya özel çizimlerin herhangi bir kombinasyonunu oluşturabilir ve ardından bunları tek bir grup şekil içinde birleştirerek bir bütün gibi davranmasını sağlayabilirsiniz.

Şekilleri gruplandırmak, konumlandırmayı, yeniden boyutlandırmayı ve toplu biçimlendirmeyi basitleştirir—tam da Word arayüzünde birden fazla nesneyi manuel olarak seçtiğinizde beklediğiniz gibi. Aşağıdaki bölümlerde her adımı adım adım inceleyecek, her çağrının neden önemli olduğunu açıklayacak ve tam, çalıştırılabilir kodu göstereceğiz.

Ayrıca **Aspose.Words şekil gruplama** özelliğinin **C# Word şekil API** ile nasıl bütünleştiğini, **InsertGroupShape** metodunun nasıl kullanılacağını ve iç içe gruplar ya da farklı belge formatları gibi kenar durumlarını nasıl ele almanız gerektiğini göreceksiniz.

## Önkoşullar

Başlamadan önce şunların yüklü olduğundan emin olun:

* .NET 6.0 (veya daha yeni) – Aspose.Words .NET Standard 2.0+’ı destekler.
* Su işareti (watermark) almamak için geçerli bir Aspose.Words lisansı (veya ücretsiz deneme anahtarı).
* Örneği derlemek ve çalıştırmak için Visual Studio 2022 (veya herhangi bir C# IDE).
* C# sözdizimi ve Word nesne modeli hakkında temel bilgi.

`Aspose.Words` dışındaki ek NuGet paketlerine ihtiyaç yoktur.

## Adım 1: Projeyi oluşturun ve ad alanlarını içe aktarın

Yeni bir konsol projesi oluşturun ve Aspose.Words paketini ekleyin:

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

Ardından `Program.cs` dosyasını açın ve gerekli `using` yönergelerini ekleyin:

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

Bu ad alanları, **C# Word şekil API**’sını kullanarak şekil oluşturmanıza, konumlandırmanıza ve gruplandırmanıza olanak tanır.

## Adım 2: Boş bir belge ve DocumentBuilder oluşturun

`Document`, Word dosyasını temsil ederken, `DocumentBuilder` içerik eklemek için akıcı bir arayüz sağlar.

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Neden önemli*: Builder, ekleme noktasını izler; böylece eklediğiniz her şekil, imlecin o an bulunduğu konumda görünür.

## Adım 3: Tek tek şekilleri tanımlayın

### 3.1 Dikdörtgen şekli

```csharp
// Create a rectangle with explicit size
Shape rectangle = new Shape(doc, ShapeType.Rectangle)
{
    Width = 200,   // points; 1 point = 1/72 inch
    Height = 100,
    // Optional: give it a visible border and fill color
    StrokeColor = System.Drawing.Color.Black,
    FillColor = System.Drawing.Color.LightGray
};
```

### 3.2 Daire (elips) şekli

```csharp
// Create an ellipse that will look like a perfect circle because width == height
Shape circle = new Shape(doc, ShapeType.Ellipse)
{
    Width = 100,
    Height = 100,
    Left = 50,                 // Horizontal offset relative to the rectangle
    StrokeColor = System.Drawing.Color.DarkBlue,
    FillColor = System.Drawing.Color.LightBlue
};
```

*Neden önemli*: `Left` özelliği, daireyi dikdörtgenin orijinaline göre konumlandırır; bu da iki şeklin gruplandırıldığında nasıl üst üste geleceğini belirler.

## Adım 4: Şekilleri birlikte gruplandırın

Aspose.Words, `InsertGroupShape` metodunu sunar; bu metod bir `Shape` nesnesi dizisini alır ve onları içinde barındıran yeni bir üst `Shape` döndürür.

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### Grubun yaptığı şey

* Tüm alt şekiller, Word’de grubu sürüklediğinizde birlikte hareket eder.
* Grubu yeniden boyutlandırmak, her bir alt şekli orantılı olarak ölçeklendirir.
* Daha sonra ince ayar yapmanız gerekirse, `group.GetChildNodes(NodeType.Shape, true)` ile bireysel öğelere hâlâ erişebilirsiniz.

## Adım 5: Belgeyi kaydedin

Son olarak belgeyi diske yazın. İstediğiniz herhangi bir desteklenen formatı (`.docx`, `.pdf`, `.html`, vb.) seçebilirsiniz. Burada Word belgesi olarak kaydediyoruz:

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

`GroupShapeExample.docx` dosyasını Microsoft Word’de açtığınızda, bir dairenin kısmen üst üste geldiği bir dikdörtgeni, tek bir grup içinde kilitlenmiş olarak göreceksiniz.

## Tam, çalıştırılabilir örnek

Aşağıda, lisans dışında (varsa) hiçbir değişiklik yapmadan kopyalayıp yapıştırıp çalıştırabileceğiniz tam program yer almaktadır.

```csharp
using System;
using System.IO;
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize document and builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Create rectangle
        Shape rectangle = new Shape(doc, ShapeType.Rectangle)
        {
            Width = 200,
            Height = 100,
            StrokeColor = System.Drawing.Color.Black,
            FillColor = System.Drawing.Color.LightGray
        };

        // 3️⃣ Create circle (ellipse)
        Shape circle = new Shape(doc, ShapeType.Ellipse)
        {
            Width = 100,
            Height = 100,
            Left = 50,
            StrokeColor = System.Drawing.Color.DarkBlue,
            FillColor = System.Drawing.Color.LightBlue
        };

        // 4️⃣ Group them together
        Shape group = builder.InsertGroupShape(new[] { rectangle, circle });
        group.Title = "MyGroup";
        group.StrokeColor = System.Drawing.Color.DarkRed; // optional styling

        // 5️⃣ Save the file
        string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
        doc.Save(outputPath);
        Console.WriteLine($"Document saved to {outputPath}");
    }
}
```

### Beklenen çıktı

Programı çalıştırdığınızda aşağıdaki gibi bir onay satırı yazdırır:

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

Oluşturulan `.docx` dosyasını açtığınızda, grup şekilleri tam olarak tarif edildiği gibi görünür.

## Yaygın sorular ve kenar‑durum yönetimi

| Soru | Cevap |
|----------|--------|
| **İki’den fazla şekli gruplandırabilir miyim?** | Evet. `InsertGroupShape` metoduna istediğiniz sayıda `Shape` nesnesi geçebilirsiniz. |
| **İç içe gruplara ihtiyacım olursa?** | Önce bir grup oluşturun, ardından bu grubu bir şekil olarak ele alıp başka bir `InsertGroupShape` çağrısına gönderin. |
| **Grup eski Word sürümlerinde (ör. Word 2003) çalışır mı?** | Aspose.Words, grubu Office Open XML şemasıyla kaydeder; bu Word 2007+ tarafından desteklenir. Eski `.doc` dosyaları için önce belgeyi yeni formata dönüştürmeniz gerekir. |
| **Programatik olarak grubu nasıl ayırırım?** | `group.GetChildNodes(NodeType.Shape, true)` üzerinden döngü kurarak her bir çocuğu belgeye geri ekleyin, ardından grup şekli silin. |
| **Çok sayıda grup performansı etkiler mi?** | Grup oluşturma kendisi hafiftir; performans sorunları yalnızca binlerce şekil ile çalışırken ortaya çıkar; bu durumda düzeni basitleştirmeniz önerilir. |

## Sağlam şekil gruplandırma için profesyonel ipuçları

* **WrapType**’ı her alt şekil üzerinde ayarlayın; grup sonrası belirli metin kaydırma davranışına ihtiyaç duyabilirsiniz.
* **RelativeHorizontalPosition** ve **RelativeVerticalPosition** kullanarak grubun sayfa kenar boşlukları veya sütunlara göre duyarlı olmasını sağlayın.
* Gruba arka plan rengi eklemek istemiyorsanız, şeffaf bir dolgu uygulayın (`FillColor = System.Drawing.Color.Transparent`).
* **Lisansı erken ayarlayın**: `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");` satırını herhangi bir belge oluşturmadan önce çağırın; böylece değerlendirme su işaretlerinden kaçınırsınız.

## Sonuç

Bu öğreticide **Aspose.Words C# kütüphanesini** kullanarak **Word’de şekilleri nasıl gruplandırılır** öğrendiniz. Tek tek şekillerin oluşturulması, konumlandırılması, **InsertGroupShape** metodunun kullanılması ve sonucun kaydedilmesi konularını ele aldık. Sağlanan kod sayesinde karmaşık diyagramları otomatikleştirebilir, kurumsal şablonlar oluşturabilir veya ilişkili grafiklerin bir arada tutulduğu dinamik raporlar üretebilirsiniz.

Sonraki adımda **gruplandırılmış bir şekle metin ekleme**, **animasyon efektleri uygulama** veya **gruplandırılmış belgeyi PDF’ye dışa aktarma** gibi konuları keşfedebilirsiniz—hepsi aynı **Aspose.Words şekil gruplama** API’sı ile gerçekleştirilebilir.

İyi kodlamalar, ve belge otomasyon ihtiyaçlarınıza uygun farklı şekiller, renkler ve grup hiyerarşileri denemekten çekinmeyin!

## Sonraki Öğrenmeniz Gerekenler

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanan ve ilgili konuları derinlemesine ele alan tam çalışan kod örnekleri ve adım adım açıklamalar içerir.

- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Group Shapes in Word with Aspose.Words – Complete C# Guide](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}