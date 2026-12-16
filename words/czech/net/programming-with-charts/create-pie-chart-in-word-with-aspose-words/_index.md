---
category: general
date: 2026-11-28
description: Naučte se, jak vytvořit koláčový graf ve Wordu pomocí Aspose.Words, přidat
  k grafu vodící čáry a plně přizpůsobit graf v dokumentu Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: cs
lastmod: 2026-11-28
og_description: Vytvořte rychle koláčový graf ve Wordu pomocí Aspose.Words. Tento
  průvodce vám ukáže, jak přidat vodící čáry do grafu a přizpůsobit výsledek v dokumentu
  Word.
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: Vytvořte koláčový graf ve Wordu s Aspose.Words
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
title: Vytvořte koláčový graf ve Wordu s Aspose.Words
url: /cs/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Vytvoření koláčového grafu ve Wordu s Aspose.Words

Pokud potřebujete **create pie chart in Word**, tento průvodce vám ukáže přesné kroky k vygenerování profesionálně vypadajícího grafu přímo z C#. Také se naučíte, jak **add leader lines to chart**, což zlepšuje čitelnost popisků, a uvidíte, jak vložit graf do dokumentu Word.

Generování grafu v souboru Word se často zdá být vícestupňovým procesem, ale Aspose.Words abstrahuje složitost. Na konci tohoto tutoriálu budete schopni **create chart in Word document** programově, přizpůsobit jeho vzhled a uložit výsledek jako soubor .docx připravený k distribuci.

## Požadavky

* .NET 6.0 (nebo novější) nainstalováno – Aspose.Words podporuje .NET Standard 2.0 a vyšší.
* Licencovaná kopie **Aspose.Words for .NET** (zdarma zkušební verze funguje pro experimentování).
* IDE, například Visual Studio 2022 nebo Visual Studio Code.

Žádné další NuGet balíčky nejsou vyžadovány kromě `Aspose.Words`.

## Jak vytvořit koláčový graf ve Wordu

Základní pracovní postup se skládá ze čtyř logických kroků: vytvořit dokument, vložit koláčový graf, naformátovat sérii a uložit soubor. Každý krok je vysvětlen níže.

### Krok 1 – Vytvořit nový prázdný dokument

Nejprve vytvořte objekt `Document` a `DocumentBuilder`. Builder vám poskytuje plynulé API pro vkládání obsahu.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Proč je to důležité*: `Document` představuje kontejner, který bude obsahovat graf, zatímco `DocumentBuilder` sleduje místo vkládání. Začátek s čistým dokumentem zajišťuje, že se graf objeví na první stránce.

### Krok 2 – Vložit koláčový graf do dokumentu Word

Aspose.Words poskytuje `InsertChart`, který vytvoří graf požadovaného typu a velikosti. Zde požadujeme **Pie** graf o rozměrech 400 × 300 bodů.

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Proč je to důležité*: `InsertChart` automaticky přidá nový odstavec, vloží graf do něj a vrátí objekt `Chart`, který můžete dále přizpůsobovat. Graf je nyní součástí kreslicí vrstvy dokumentu Word.

### Krok 3 – Přístup k datové sérii grafu

Koláčový graf obsahuje ve výchozím nastavení jednu datovou sérii. Získáte ji pomocí kolekce `Series`, která vám umožní upravit chování výsečů a možnosti popisků.

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Proč je to důležité*: Objekt `ChartSeries` odhaluje vlastnosti, které řídí vizuální aspekty, jako je výbuch výsečů, velikost díry u donut grafu a čáry ukazatele. Úprava těchto vlastností přizpůsobí graf vašemu stylu reportování.

### Krok 4 – Přizpůsobení série – rozšířit výseče a přidat čáry ukazatele

Nyní aplikujeme tři běžné úpravy:

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Proč je to důležité*:  

* **Exploding slices** přitahuje pozornost k jednotlivým segmentům, což je užitečné při prezentacích.  
* **DoughnutHoleSize** má význam jen u donut grafů, ale vlastnost je zachována pro úplnost.  
* **ShowLeaderLines** (krok **add leader lines to chart**) zpřehledňuje čáry popisků, zabraňuje překrývání při dlouhých popiscích výsečů.

### Krok 5 – Uložit dokument obsahující graf

Nakonec zapište dokument na disk. Soubor lze otevřít v Microsoft Word, Google Docs nebo v libovolném kompatibilním prohlížeči.

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

Když otevřete `PieChart.docx`, uvidíte koláčový graf s rozšířenými výsečemi a jasnými čarami ukazatele spojujícími každý popisek s jeho výsečí.

## Vytvoření grafu v dokumentu Word – alternativní scénáře

Níže jsou uvedeny některé varianty, se kterými se můžete setkat při **create chart in Word document** pro různé obchodní potřeby.

### Přidání dat do koláčové série

Ve výchozím nastavení graf obsahuje zástupná data. Nahraďte je skutečnými hodnotami:

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### Dynamická změna velikosti grafu

Pokud rozvržení dokumentu vyžaduje jinou velikost, upravte rozměry při volání `InsertChart`:

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### Použít donut graf místo koláčového

Přepněte typ grafu a zachovejte stejné úpravy série:

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

I když je hlavním zaměřením tohoto tutoriálu **create pie chart in Word**, stejný vzor funguje i pro jiné typy grafů podporované Aspose.Words.

## Očekávaný výstup

Spuštěním kompletního programu se vytvoří soubor `PieChart.docx`. Otevřením souboru se zobrazí:

* Jedna stránka obsahující centrovaný koláčový graf.
* Každá výseč je rozšířena ven o 15 %.
* Čáry ukazatele jsou nakresleny od každého popisku dat k jeho výseči.
* Žádná díra u donut grafu (protože typ grafu je Pie).

Vizuelní výsledek odpovídá typickým standardům obchodních reportů a může být v rámci Wordu dále kopírován, měněn velikost nebo stylizován.

## Kompletní zdrojový kód

Níže je kompletní, připravený ke spuštění příklad, který zahrnuje všechny výše popsané kroky.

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

> **Tip:** Pokud narazíte na výjimku licence, ujistěte se, že jste použili licenci Aspose.Words před vytvořením objektu `Document`:

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## Závěr

Nyní víte, jak programově **create pie chart in Word** pomocí Aspose.Words, jak **add leader lines to chart**, a jak vložit výsledek do dokumentu Word. Stejný přístup vám umožní **create chart in Word document** pro jiné typy grafů, upravit data a doladit vizuální vlastnosti.

Odtud můžete zkoumat:

* Přidání titulků a

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Jak vytvořit koláčový graf v dokumentu Word pomocí Aspose.Words](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [Vytvořit koláčový graf v dokumentu Word pomocí Aspose.Words](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [Jak přidat koláčový graf do dokumentu Word pomocí Javy](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}