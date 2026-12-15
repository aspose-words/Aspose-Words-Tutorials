---
category: general
date: 2026-11-28
description: Aspose.Words kullanarak Word'de pasta grafiği oluşturmayı, grafiğe lider
  çizgileri eklemeyi ve bir Word belgesindeki grafiği tamamen özelleştirmeyi öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: tr
lastmod: 2026-11-28
og_description: Aspose.Words ile Word'de hızlıca pasta grafiği oluşturun. Bu kılavuz,
  grafiğe lider çizgileri eklemeyi ve Word belgesinde sonucu özelleştirmeyi gösterir.
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: Aspose.Words ile Word'de pasta grafiği oluştur
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  headline: Create pie chart in Word with Aspose.Words
  type: TechArticle
- description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  name: Create pie chart in Word with Aspose.Words
  steps:
  - name: – Create a new blank document
    text: First, instantiate a `Document` object and a `DocumentBuilder`. The builder
      gives you a fluent API for inserting content.
  - name: – Insert the pie chart into the Word document
    text: Aspose.Words provides `InsertChart` which creates a chart of the requested
      type and size. Here we ask for a **Pie** chart that is 400 × 300 points.
  - name: – Access the chart’s data series
    text: A pie chart contains a single data series by default. You retrieve it through
      the `Series` collection, which allows you to modify slice behavior and label
      options.
  - name: – Customize the series – explode slices and add leader lines
    text: 'Now we apply three common customizations:'
  - name: – Save the document containing the chart
    text: Finally, write the document to disk. The file can be opened in Microsoft
      Word, Google Docs, or any compatible viewer.
  - name: Add data to the pie series
    text: 'By default the chart contains placeholder data. Replace it with real values:'
  - name: Change chart size dynamically
    text: 'If the document layout requires a different size, adjust the dimensions
      when you call `InsertChart`:'
  - name: Use a doughnut chart instead of a pie
    text: 'Switch the chart type and keep the same series customizations:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Chart
- Word automation
title: Aspose.Words ile Word'de pasta grafiği oluşturma
url: /tr/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Word'de pasta grafiği oluşturma – Aspose.Words ile

Eğer **Word'de pasta grafiği oluşturmanız** gerekiyorsa, bu kılavuz C# üzerinden doğrudan profesyonel görünümlü bir grafik oluşturmanın tam adımlarını gösterir. Ayrıca **grafiğe lider çizgileri ekleme** yöntemini öğrenerek etiket okunabilirliğini artıracak ve grafiği bir Word belgesine nasıl gömeceğinizi göreceksiniz.

Word dosyasında bir grafik oluşturmak genellikle çok adımlı bir süreç gibi görünse de Aspose.Words karmaşıklığı soyutlar. Bu öğreticinin sonunda **Word belgesinde grafik oluşturma** işlemini programlı bir şekilde yapabilecek, görünümünü özelleştirebilecek ve sonucu dağıtıma hazır .docx dosyası olarak kaydedebileceksiniz.

## Önkoşullar

Başlamadan önce şunların yüklü olduğundan emin olun:

* .NET 6.0 (veya daha yeni) – Aspose.Words .NET Standard 2.0 ve üzerini destekler.
* **Aspose.Words for .NET** lisanslı bir kopya (deneme sürümü deneyler için yeterlidir).
* Visual Studio 2022 veya Visual Studio Code gibi bir IDE.

`Aspose.Words` dışındaki ek NuGet paketlerine ihtiyaç yoktur.

## Word'de pasta grafiği nasıl oluşturulur

Temel iş akışı dört mantıksal adımdan oluşur: bir belge oluşturma, pasta grafiği ekleme, seriyi biçimlendirme ve dosyayı kaydetme. Her adım aşağıda açıklanmıştır.

### Adım 1 – Yeni boş bir belge oluşturma

İlk olarak bir `Document` nesnesi ve bir `DocumentBuilder` örneği oluşturun. Builder, içerik eklemek için akıcı bir API sağlar.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Neden önemli*: `Document`, grafiği tutacak kapsayıcıyı temsil ederken `DocumentBuilder`, ekleme noktasını izler. Temiz bir belgeyle başlamak, grafiğin ilk sayfada görünmesini sağlar.

### Adım 2 – Word belgesine pasta grafiği ekleme

Aspose.Words, istenen tip ve boyutta bir grafik oluşturan `InsertChart` metodunu sunar. Burada **Pie** (pasta) grafiği ve 400 × 300 puan boyutu talep ediyoruz.

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Neden önemli*: `InsertChart` otomatik olarak yeni bir paragraf ekler, grafiği içine yerleştirir ve daha fazla özelleştirme yapabileceğiniz bir `Chart` nesnesi döndürür. Grafik artık Word belgesinin çizim katmanının bir parçasıdır.

### Adım 3 – Grafiğin veri serisine erişme

Bir pasta grafiği varsayılan olarak tek bir veri serisi içerir. Bu seriyi `Series` koleksiyonu üzerinden alarak dilim davranışı ve etiket seçeneklerini değiştirebilirsiniz.

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Neden önemli*: `ChartSeries` nesnesi, dilim patlaması, donut deliği boyutu ve lider çizgileri gibi görsel özellikleri kontrol eden özellikler sunar. Bu özellikleri ayarlamak, grafiği raporlama stilinize göre özelleştirmenizi sağlar.

### Adım 4 – Seriyi özelleştirme – dilimleri patlatma ve lider çizgileri ekleme

Şimdi üç yaygın özelleştirmeyi uyguluyoruz:

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Neden önemli*:  

* **Dilimi patlatma** her bölüme dikkat çeker, sunumlarda faydalıdır.  
* **DoughnutHoleSize** sadece donut grafiklerde anlam taşır, ancak bütünlük açısından burada bulunur.  
* **ShowLeaderLines** (**grafiğe lider çizgileri ekleme** adımı) etiket çizgilerini görünür kılar, uzun etiketlerin çakışmasını önler.

### Adım 5 – Grafiği içeren belgeyi kaydetme

Son olarak belgeyi diske yazın. Dosya Microsoft Word, Google Docs veya uyumlu herhangi bir görüntüleyicide açılabilir.

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

`PieChart.docx` dosyasını açtığınızda, patlatılmış dilimler ve her etiketi dilime bağlayan net lider çizgileriyle bir pasta grafiği göreceksiniz.

## Word belgesinde grafik oluşturma – alternatif senaryolar

Aşağıda **Word belgesinde grafik oluşturma** sırasında farklı iş ihtiyaçları için karşılaşabileceğiniz birkaç varyasyon yer almaktadır.

### Pasta serisine veri ekleme

Varsayılan olarak grafik yer tutucu veriler içerir. Gerçek değerlerle değiştirin:

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### Grafik boyutunu dinamik olarak değiştirme

Belge düzeni farklı bir boyut gerektiriyorsa, `InsertChart` çağrısında boyutları ayarlayın:

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### Donut grafik kullanma

Grafik tipini değiştirin ve aynı seri özelleştirmelerini koruyun:

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

Bu öğreticinin temel odak noktası **Word'de pasta grafiği oluşturma** olsa da aynı desen, Aspose.Words tarafından desteklenen diğer grafik tipleri için de geçerlidir.

## Beklenen çıktı

Tam program çalıştırıldığında `PieChart.docx` adlı bir dosya üretilir. Dosyayı açtığınızda şunlar görülür:

* Ortalanmış bir pasta grafiği içeren tek bir sayfa.
* Her dilimin %15 oranında dışa doğru patlatılmış olması.
* Her veri etiketinden dilime doğru çizilmiş lider çizgileri.
* Donut deliği yok (çünkü grafik tipi Pie).

Görsel sonuç tipik iş‑raporu standartlarıyla eşleşir ve Word içinde daha fazla kopyalanabilir, yeniden boyutlandırılabilir veya stillendirilebilir.

## Tam kaynak kodu

Aşağıda, yukarıda açıklanan tüm adımları içeren, çalıştırmaya hazır tam örnek yer almaktadır.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

class Program
{
    static void Main()
    {
        // 1️⃣ Create a new blank document and a DocumentBuilder
        Document document = new Document();
        DocumentBuilder builder = new DocumentBuilder(document);

        // 2️⃣ Insert a Pie chart with the desired size
        Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);

        // 3️⃣ Access the first series of the chart (the data series)
        ChartSeries pieSeries = pieChart.Series[0];

        // 4️⃣ Apply formatting to the series
        pieSeries.PieSliceExplosion = 15;   // explode each slice by 15 %
        pieSeries.DoughnutHoleSize = 30;    // ignored for Pie, kept for completeness
        pieSeries.ShowLeaderLines = true;   // **add leader lines to chart**

        // Optional: replace placeholder data with real values
        pieSeries.DataLabelCollection.ShowCategoryName = true;
        pieSeries.DataLabelCollection.ShowValue = true;
        pieSeries.Clear();
        pieSeries.Add(40, "Apples");
        pieSeries.Add(30, "Bananas");
        pieSeries.Add(30, "Cherries");

        // 5️⃣ Save the document containing the chart
        document.Save("PieChart.docx");
    }
}
```

> **İpucu:** Bir lisans istisnasıyla karşılaşırsanız, `Document` nesnesini oluşturmadan önce Aspose.Words lisansınızı uyguladığınızdan emin olun:

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## Sonuç

Artık Aspose.Words ile **Word'de pasta grafiği oluşturma**, **grafiğe lider çizgileri ekleme** ve sonucu bir Word belgesine gömme konularında programlı olarak bilgi sahibisiniz. Aynı yaklaşım, diğer grafik tipleri için **Word belgesinde grafik oluşturma**, veri ayarlama ve görsel özellikleri ince ayar yapma imkanı da sağlar.

Buradan sonra şunları keşfedebilirsiniz:

* Başlıklar ekleme ve

## Sonra Ne Öğrenmelisiniz?


Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanan ve yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olacak tam çalışan kod örnekleri ve adım‑adım açıklamalar içerir.

- [How to create pie chart in a Word document with Aspose.Words](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [Create pie chart Word document with Aspose.Words](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [How to add a pie chart to a Word document using Java](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}