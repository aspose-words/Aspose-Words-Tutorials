---
category: general
date: 2026-11-28
description: Tanulja meg, hogyan készítsen kördiagramot a Wordben az Aspose.Words
  segítségével, adjon hozzá vezetővonalakat a diagramhoz, és teljesen testreszabja
  a diagramot egy Word-dokumentumban.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: hu
lastmod: 2026-11-28
og_description: Készítsen gyorsan kördiagramot Wordben az Aspose.Words segítségével.
  Ez az útmutató megmutatja, hogyan adhat hozzá vezetővonalakat a diagramhoz, és testreszabhatja
  az eredményt egy Word-dokumentumban.
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: Kördiagram létrehozása Wordben az Aspose.Words segítségével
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
title: Kördiagram létrehozása Wordben az Aspose.Words segítségével
url: /hu/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Kördiagram létrehozása Word-ben az Aspose.Words segítségével

Ha **kördiagramot kell létrehozni Word-ben**, ez az útmutató pontos lépéseket mutat be egy professzionális megjelenésű diagram C#-ból történő közvetlen generálásához. Megtanulja, hogyan **adhat hozzá vezetővonalakat a diagramhoz**, ami javítja a címkék olvashatóságát, és megtekintheti, hogyan ágyazhatja be a diagramot egy Word-dokumentumba.

Diagram generálása egy Word-fájlban gyakran több lépéses folyamatnak tűnik, de az Aspose.Words elrejti a bonyolultságot. A tutorial végére képes lesz **diagramot létrehozni Word-dokumentumban** programozott módon, testre szabni a megjelenését, és a végeredményt .docx fájlként menteni, készen a terjesztésre.

## Előfeltételek

* .NET 6.0 (vagy újabb) telepítve – az Aspose.Words támogatja a .NET Standard 2.0 és újabb verziókat.
* A **Aspose.Words for .NET** licencelt példány (az ingyenes próba verzió kísérletezéshez használható).
* Egy IDE, például a Visual Studio 2022 vagy a Visual Studio Code.

A `Aspose.Words`-on kívül nincs szükség további NuGet csomagokra.

## Hogyan hozzunk létre kördiagramot Word-ben

A fő munkafolyamat négy logikai lépésből áll: dokumentum létrehozása, kördiagram beszúrása, a sorozat formázása, és a fájl mentése. Az egyes lépéseket alább részletezzük.

### 1. lépés – Új üres dokumentum létrehozása

Először példányosítson egy `Document` objektumot és egy `DocumentBuilder`‑t. A builder egy folyékony API‑t biztosít a tartalom beszúrásához.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Miért fontos*: A `Document` a tárolót jelenti, amely a diagramot fogja tartalmazni, míg a `DocumentBuilder` nyomon követi a beszúrási pontot. Egy tiszta dokumentummal kezdve biztosítható, hogy a diagram az első oldalon jelenjen meg.

### 2. lépés – Kördiagram beszúrása a Word-dokumentumba

Az Aspose.Words biztosítja az `InsertChart` metódust, amely a kért típusú és méretű diagramot hozza létre. Itt egy **Pie** (kör) diagramot kérünk, amely 400 × 300 pont méretű.

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Miért fontos*: Az `InsertChart` automatikusan hozzáad egy új bekezdést, a diagramot ebbe helyezi, és visszaad egy `Chart` objektumot, amelyet tovább testre szabhat. A diagram most már a Word-dokumentum rajz rétegének része.

### 3. lépés – A diagram adat sorozatának elérése

Egy kördiagram alapértelmezés szerint egyetlen adat sorozatot tartalmaz. Ezt a `Series` gyűjteményen keresztül érheti el, amely lehetővé teszi a szelet viselkedésének és a címke beállításainak módosítását.

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Miért fontos*: A `ChartSeries` objektum olyan tulajdonságokat tesz elérhetővé, amelyek a vizuális elemeket szabályozzák, például a szelet felrobbantását, a fánk lyuk méretét és a vezetővonalakat. Ezeknek a tulajdonságoknak a módosítása a diagramot az Ön jelentési stílusához igazítja.

### 4. lépés – A sorozat testreszabása – szeletek felrobbantása és vezetővonalak hozzáadása

Most három gyakori testreszabást alkalmazunk:

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Miért fontos*:  

* **Exploding slices** (szeletek felrobbantása) felhívja a figyelmet minden szegmensre, ami prezentációk során hasznos.  
* **DoughnutHoleSize** csak a fánk diagramoknál számít, de a tulajdonságot a teljesség kedvéért megtartottuk.  
* **ShowLeaderLines** (a **add leader lines to chart** lépés) láthatóvá teszi a címke vonalakat, megakadályozva a átfedést, ha a szeletcímkék hosszúak.

### 5. lépés – A diagramot tartalmazó dokumentum mentése

Végül írja a dokumentumot a lemezre. A fájl megnyitható a Microsoft Word, a Google Docs vagy bármely kompatibilis megjelenítő programban.

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

Amikor megnyitja a `PieChart.docx` fájlt, egy kördiagramot fog látni felrobbantott szeletekkel és egyértelmű vezetővonalakkal, amelyek minden címkét a megfelelő szelethez kapcsolnak.

## Diagram létrehozása Word-dokumentumban – alternatív forgatókönyvek

Az alábbiakban néhány változatot mutatunk be, amelyekkel találkozhat, amikor **diagramot hoz létre Word-dokumentumban** különböző üzleti igényekhez.

### Adatok hozzáadása a kördiagram sorozatához

Alapértelmezés szerint a diagram helykitöltő adatokat tartalmaz. Cserélje le őket valós értékekre:

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### Diagram méretének dinamikus módosítása

Ha a dokumentum elrendezése más méretet igényel, állítsa be a dimenziókat az `InsertChart` hívásakor:

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### Fánk diagram használata kördiagram helyett

Váltson diagramtípust, és tartsa meg ugyanazokat a sorozat testreszabásokat:

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

Bár a tutorial elsődleges fókusza a **kördiagram létrehozása Word-ben**, ugyanaz a minta más, az Aspose.Words által támogatott diagramtípusokra is működik.

## Várt kimenet

A teljes program futtatása egy `PieChart.docx` fájlt hoz létre. A fájl megnyitása a következőket mutatja:

* Egyetlen oldal, amely középre igazított kördiagramot tartalmaz.
* Minden szelet 15 %-kal kifelé felrobbantva.
* Vezetővonalak, amelyek minden adatcímkét a saját szeletéhez kapcsolnak.
* Nincs fánk lyuk (mivel a diagram típusa Kör).

A vizuális eredmény megfelel a tipikus üzleti jelentési szabványoknak, és a Word-ben tovább másolható, átméretezhető vagy stílusosan módosítható.

## Teljes forráskód

Az alábbiakban a teljes, azonnal futtatható példát találja, amely tartalmazza a fent leírt összes lépést.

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

> **Tippek:** Ha licenckivételt kap, győződjön meg róla, hogy a `Document` objektum létrehozása előtt alkalmazza az Aspose.Words licencet:

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## Következtetés

Most már tudja, hogyan **hozzon létre kördiagramot Word-ben** programozott módon az Aspose.Words segítségével, hogyan **adjunk hozzá vezetővonalakat a diagramhoz**, és hogyan ágyazzuk be az eredményt egy Word-dokumentumba. Ugyanaz a megközelítés lehetővé teszi, hogy **diagramot hozzon létre Word-dokumentumban** más diagramtípusokhoz, módosítsa az adatokat, és finomhangolja a vizuális tulajdonságokat.

Innen tovább felfedezhet:

* Címek hozzáadása és

## Mit érdemes még megtanulni?

Az alábbi tutorialok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljes, működő kódrészleteket tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsen elsajátítani további API‑funkciókat és alternatív megvalósítási megközelítéseket saját projektjeiben.

- [Hogyan hozzunk létre kördiagramot egy Word-dokumentumban az Aspose.Words segítségével](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [Kördiagram létrehozása Word-dokumentumban az Aspose.Words segítségével](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [Hogyan adjunk hozzá kördiagramot egy Word-dokumentumhoz Java használatával](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}