---
category: general
date: 2026-12-20
description: Jak vytvořit koláčový graf ve Wordu pomocí Javy. Postupujte podle tohoto
  krok‑za‑krokem průvodce pro vložení a formátování koláčového grafu pomocí Aspose.Words,
  včetně vystřelení výseč.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to create pie chart in word
- Aspose.Words pie chart
- Java insertChart example
- Word document chart API
- chart explosion distance
- format pie chart in Word
language: cs
lastmod: 2026-12-20
og_description: How to create pie chart in Word using Java. This tutorial walks you
  through inserting and formatting a pie chart with Aspose.Words, including exploding
  a slice.
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: Vytvořte koláčový graf ve Wordu pomocí Javy – průvodce krok za krokem
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  headline: How to create pie chart in Word using Java
  type: TechArticle
- description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  name: How to create pie chart in Word using Java
  steps:
  - name: Open the generated file in Word.
    text: Open the generated file in Word.
  - name: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
    text: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
  - name: Check that the first slice is visibly separated from the rest (explosion
      effect).
    text: Check that the first slice is visibly separated from the rest (explosion
      effect).
  - name: If you added a title or data labels, verify they display correctly.
    text: If you added a title or data labels, verify they display correctly.
  type: HowTo
tags:
- Aspose.Words
- Java
- Word automation
title: Jak vytvořit koláčový graf ve Wordu pomocí Javy
url: /cs/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak vytvořit koláčový graf ve Wordu pomocí Javy

Vytvořit koláčový graf ve Wordu pomocí Javy je častý požadavek, když programově generujete zprávy nebo dashboardy. V tomto tutoriálu se naučíte, jak vložit koláčový graf do dokumentu Word pomocí **Aspose.Words for Java**, jak jej formátovat a jak zvýraznit výsek nastavením jeho vzdálenosti výbuchu.

Výsledkem bude soubor `.docx`, který obsahuje plně stylizovaný koláčový graf, připravený k otevření v Microsoft Word nebo jakémkoli kompatibilním prohlížeči. Po spuštění kódu není potřeba žádná ruční úprava. Průvodce předpokládá, že máte základní znalosti Javy a nainstalovanou aktuální verzi Aspose.Words (24.10 nebo novější).

## Co budete potřebovat

* Java 17 (nebo jakýkoli podporovaný JDK)
* Aspose.Words for Java 24.10+ – metoda `setExplosion` byla přidána v tomto vydání
* IDE nebo nástroj pro sestavení (Maven/Gradle) pro správu Aspose.Words JAR
* Oprávnění k zápisu do výstupního adresáře, kam bude soubor Word uložen

## Krok 1: Nastavení Aspose.Words pro Javu

Add the Aspose.Words dependency to your project. If you use Maven, include the following snippet in `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

For Gradle, add:

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

After the library is on the classpath, you can import the required classes:

```java
import com.aspose.words.*;
```

> **Tip:** Uchovávejte JAR Aspose.Words na classpath během běhu; jinak nebudou nalezeny třídy `DocumentBuilder` a `Chart`.

## Krok 2: Vytvoření prázdného dokumentu Word

A `Document` object represents the entire `.docx` package. Starting with an empty document gives you full control over the content you add.

```java
// Create a new blank document
Document document = new Document();
```

The `Document` constructor creates an in‑memory representation of a Word file. No file I/O occurs at this point, so the operation is fast and safe.

## Krok 3: Získání DocumentBuilder pro přidání obsahu

`DocumentBuilder` is the primary API for inserting text, tables, and charts. It works like a cursor that walks through the document.

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

The builder is automatically positioned at the start of the first section, ready for the next insertion command.

## Krok 4: Vložení koláčového grafu s konkrétní velikostí

Aspose.Words provides the `insertChart` method, which creates a chart of the requested `ChartType`. The method returns a `Chart` object that you can further customize.

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*Proč tato velikost?* Šířka 400 pt (~5,5 in) a výška 300 pt (~4,2 in) vytvoří graf, který pohodlně zapadne na standardní stránku A4 nebo Letter bez nutnosti dalšího škálování.

## Krok 5: Zvýraznění výseku nastavením vzdálenosti výbuchu

The `Explosion` property pulls a slice away from the center of the pie, drawing the reader’s eye to that segment. This feature was introduced in Aspose.Words 24.10, so ensure you are using that version or newer.

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*Jak to funguje:* `getSeries()` vrací kolekci datových sérií; koláčový graf obvykle má jednu sérii. `setExplosion(15)` posune výsek o 15 pt ven, čímž vytvoří vizuální zvýraznění.

### Další možnosti formátování (volitelné)

You can further customize the chart by accessing its `ChartData` and `ChartTitle` objects:

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

These calls are not required for the basic "how to create pie chart in word" scenario but demonstrate the flexibility of the **Word document chart API**.

## Krok 6: Uložení dokumentu obsahujícího naformátovaný koláčový graf

Finally, write the document to disk. Choose a location that your Java process can write to.

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

When you open `PieChart.docx` in Microsoft Word, you will see a pie chart with the first slice exploded by 15 pts, a title, and data labels if you added them.

## Ověření výsledku

1. Otevřete vygenerovaný soubor ve Wordu.
2. Ověřte, že se graf zobrazuje s očekávanou velikostí (≈5,5 × 4,2 palce).
3. Zkontrolujte, že je první výsek viditelně oddělen od ostatních (efekt výbuchu).
4. Pokud jste přidali titul nebo popisky dat, ověřte, že se zobrazují správně.

If the chart is missing or the slice is not exploded, double‑check that you are using Aspose.Words 24.10+ and that the `setExplosion` call is executed after the chart is created.

## Časté problémy a jak se jim vyhnout

| Problém | Proč se to děje | Oprava |
|---------|----------------|--------|
| `NoSuchMethodError` pro `setExplosion` | Použití starší verze Aspose.Words | Aktualizujte na 24.10 nebo novější |
| Graf se zobrazuje prázdný | Nebyla přidána žádná datová série nebo je série prázdná | Naplňte sérii alespoň jedním datovým bodem před voláním `setExplosion` |
| Soubor nebyl při uložení nalezen | Výstupní adresář neexistuje nebo nemá oprávnění k zápisu | Vytvořte adresář (`new File("output").mkdirs()`) nebo vyberte zapisovatelnou cestu |
| Velikost grafu je pro stránku příliš velká | Šířka/výška přesahuje okraje stránky | Zmenšete rozměry (např. 350 × 250 pt) nebo upravte okraje stránky |

## Kompletní, spustitelný příklad



## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [How to explode pie slice in Java – Aspose.Words chart tutorial](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [How to create pie chart in Word and save docx as PDF](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [How to insert a pie chart into a Word document using Java](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}