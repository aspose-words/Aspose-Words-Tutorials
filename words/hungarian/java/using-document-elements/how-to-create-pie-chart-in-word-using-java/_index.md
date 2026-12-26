---
category: general
date: 2026-12-20
description: Hogyan készítsünk kördiagramot Wordben Java használatával. Kövesse ezt
  a lépésről‑lépésre útmutatót a kördiagram beszúrásához és formázásához az Aspose.Words
  segítségével, beleértve a szelet kibontását.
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
language: hu
lastmod: 2026-12-20
og_description: Hogyan készítsünk kördiagramot a Wordben Java-val. Ez az útmutató
  végigvezet a kördiagram beszúrásán és formázásán az Aspose.Words segítségével, beleértve
  egy szelet kiemelését.
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: Kördiagram készítése Wordben Java-val – lépésről‑lépésre útmutató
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
title: How to create pie chart in Word using Java
url: /hu/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan készítsünk kördiagramot Word-ben Java-val

A kördiagram Word-be való létrehozása Java-val gyakori igény, amikor programozottan generál jelentéseket vagy irányítópultokat. Ebben az útmutatóban megtanulja, hogyan illesszen be egy kördiagramot egy Word dokumentumba a **Aspose.Words for Java** segítségével, hogyan formázza, és hogyan emelje ki egy szeletet az explóziós távolság beállításával.

A végeredmény egy `.docx` fájl lesz, amely teljesen formázott kördiagramot tartalmaz, és készen áll a megnyitásra a Microsoft Wordben vagy bármely kompatibilis megjelenítőben. A kód futtatása után nincs szükség kézi szerkesztésre. Az útmutató feltételezi, hogy alapvető Java ismeretekkel rendelkezik, és telepítve van egy naprakész Aspose.Words verzió (24.10 vagy újabb).

## Amire szüksége lesz

* Java 17 (vagy bármely támogatott JDK)
* Aspose.Words for Java 24.10+ – a `setExplosion` metódus ebben a kiadásban került bevezetésre
* IDE vagy build eszköz (Maven/Gradle) az Aspose.Words JAR kezeléséhez
* Írási jogosultság a kimeneti könyvtárban, ahová a Word fájlt menteni fogja

## 1. lépés: Aspose.Words for Java beállítása

Adja hozzá az Aspose.Words függőséget a projektjéhez. Ha Maven-t használ, illessze be a következő kódrészletet a `pom.xml`‑be:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

Gradle esetén adja hozzá:

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

Miután a könyvtár a classpath‑on van, importálhatja a szükséges osztályokat:

```java
import com.aspose.words.*;
```

> **Pro tipp:** Tartsa az Aspose.Words JAR‑t a classpath‑on futásidőben; különben a `DocumentBuilder` és a `Chart` osztályok nem lesznek elérhetők.

## 2. lépés: Üres Word dokumentum létrehozása

A `Document` objektum a teljes `.docx` csomagot képviseli. Egy üres dokumentummal kezdve teljes kontrollt kap a hozzáadott tartalom felett.

```java
// Create a new blank document
Document document = new Document();
```

A `Document` konstruktor egy memóriában lévő Word fájl reprezentációt hoz létre. Ebben a pontban nem történik fájl‑I/O, így a művelet gyors és biztonságos.

## 3. lépés: DocumentBuilder beszerzése a tartalom hozzáadásához

A `DocumentBuilder` az elsődleges API a szöveg, táblázatok és diagramok beszúrásához. Olyan kurzorként működik, amely végigjárja a dokumentumot.

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

A builder automatikusan az első szakasz elejére pozicionálódik, készen állva a következő beszúrási parancsra.

## 4. lépés: Kördiagram beszúrása meghatározott mérettel

Az Aspose.Words a `insertChart` metódust biztosítja, amely a kért `ChartType` alapján hoz létre diagramot. A metódus egy `Chart` objektumot ad vissza, amelyet tovább testreszabhat.

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*Miért ez a méret?* A 400 pt (≈5,5 hüvelyk) szélesség és 300 pt (≈4,2 hüvelyk) magasság olyan diagramot eredményez, amely kényelmesen elfér egy szabványos A4 vagy Letter oldalon anélkül, hogy további méretezésre lenne szükség.

## 5. lépés: Szelet kiemelése az explóziós távolság beállításával

Az `Explosion` tulajdonság egy szeletet eltol a kör középpontjától, így a figyelmet arra a részre irányítja. Ez a funkció az Aspose.Words 24.10‑ben került bevezetésre, ezért győződjön meg róla, hogy ezt a verziót vagy újabbat használ.

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*Hogyan működik:* A `getSeries()` egy adat sorozat gyűjteményt ad vissza; egy kördiagram általában egyetlen sorozattal rendelkezik. A `setExplosion(15)` a szeletet 15 pt‑vel tolja ki, vizuális kiemelést teremtve.

### További formázási lehetőségek (opcionális)

A diagramot tovább testreszabhatja a `ChartData` és `ChartTitle` objektumok elérésével:

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

Ezek a hívások nem kötelezőek az alap „hogyan készítsünk kördiagramot Word‑ben” forgatókönyvhöz, de bemutatják a **Word dokumentum diagram API** rugalmasságát.

## 6. lépés: A formázott kördiagramot tartalmazó dokumentum mentése

Végül írja a dokumentumot a lemezre. Válasszon egy olyan helyet, ahová a Java folyamat írni tud.

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

Amikor megnyitja a `PieChart.docx` fájlt a Microsoft Wordben, egy kördiagramot fog látni, amelynek az első szelete 15 pt‑vel ki van robbantva, van címe, és ha hozzáadta, adatcímkékkel is rendelkezik.

## Az eredmény ellenőrzése

1. Nyissa meg a generált fájlt Wordben.  
2. Ellenőrizze, hogy a diagram a várt mérettel jelenik meg (≈5,5 × 4,2 hüvelyk).  
3. Győződjön meg arról, hogy az első szelet láthatóan el van választva a többitől (explóziós hatás).  
4. Ha címet vagy adatcímkéket adott hozzá, ellenőrizze, hogy helyesen jelennek‑e meg.

Ha a diagram hiányzik vagy a szelet nincs kirobbanva, ellenőrizze, hogy az Aspose.Words 24.10+ verziót használja, és hogy a `setExplosion` hívás a diagram létrehozása után kerül végrehajtásra.

## Gyakori hibák és elkerülésük módjai

| Probléma | Miért fordul elő | Megoldás |
|----------|------------------|----------|
| `NoSuchMethodError` a `setExplosion`‑nél | Régebbi Aspose.Words verzió használata | Frissítsen 24.10‑re vagy újabbra |
| A diagram üres | Nincs adat sorozat hozzáadva, vagy a sorozat üres | Töltse fel a sorozatot legalább egy adatponttal a `setExplosion` hívása előtt |
| Fájl nem található mentéskor | A kimeneti könyvtár nem létezik vagy nincs írási jogosultság | Hozza létre a könyvtárat (`new File("output").mkdirs()`) vagy válasszon írható útvonalat |
| A diagram mérete túl nagy az oldalhoz képest | Szélesség/magasság meghaladja az oldal margóit | Csökkentse a méreteket (pl. 350 × 250 pt) vagy állítsa be az oldal margókat |

## Teljes, futtatható példa

```java
import com.aspose.words.*;

public class PieChartFormattingDemo {
    public static void main(String[] args) throws Exception {
        // 1. lépés: Új üres dokumentum létrehozása
        Document document = new Document();

        // 2. lépés: DocumentBuilder beszerzése a tartalom hozzáadásához
        DocumentBuilder builder = new DocumentBuilder(document);

        // 3. lépés: Kördiagram beszúrása
```


## Mit érdemes még megtanulni?

Az alábbi útmutatók szorosan kapcsolódó témákat fednek le, amelyek a jelen cikkben bemutatott technikákra épülnek. Minden forrás teljes, működő kódrészleteket tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsenek elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket saját projektjeiben.

- [How to explode pie slice in Java – Aspose.Words chart tutorial](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [How to create pie chart in Word and save docx as PDF](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [How to insert a pie chart into a Word document using Java](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}