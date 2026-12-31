---
category: general
date: 2026-12-31
description: Tanulja meg, hogyan hozhat létre egy üres Word‑dokumentumot, csoportosíthat
  alakzatokat, és rejtheti el őket Java‑val. Ez az útmutató az alakzatcsoportosítást
  és elrejtést tárgyalja az Aspose.Words‑ben.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to hide shapes
- how to group shapes
language: hu
lastmod: 2026-12-31
og_description: Hozzon létre egy üres Word dokumentumot, csoportosítsa az alakzatokat,
  és rejtse el őket Java-val. Kövesse ezt a teljes útmutatót, hogy mesterré váljon
  az alakzatkezelésben az Aspose.Words-ban.
og_image_alt: Screenshot of a Java editor showing code that creates a blank Word document
  and groups hidden shapes
og_title: Üres Word-dokumentum létrehozása és alakzatok kezelése Java-ban – lépésről‑lépésre
  útmutató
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
title: Hogyan készítsünk egy üres Word-dokumentumot, és manipuláljuk a formákat Java-val
url: /hu/java/images-shapes/how-to-create-a-blank-word-document-and-manipulate-shapes-wi/
---

# Hogyan hozzunk létre egy üres Word dokumentumot és manipuláljunk alakzatokat Java-val

Ha **üres Word dokumentumot** kell létrehoznod, amely később egyedi grafikákat tartalmaz, ez a bemutató pontosan megmutatja, hogyan. Megtanulod, hogyan csoportosíts több rajzobjektumot, hogyan rejtsd el az egész csoportot, és végül hogyan mentsd el az eredményt `.docx` fájlként – mindezt Java és Aspose.Words segítségével.

Az elsődleges cél mellett kitérünk arra is, **hogyan csoportosíts alakzatokat** és **hogyan rejtsd el az alakzatokat**, hogy ne jelenjenek meg a dokumentum megnyitásakor. A útmutató végére egy újrahasználható kódrészletet kapsz, amelyet bármely Java projektbe beilleszthetsz.

## Előfeltételek

Mielőtt elkezdenéd, győződj meg róla, hogy a következőkkel rendelkezel:

| Követelmény | Indoklás |
|-------------|----------|
| Java 17 vagy újabb | A legújabb nyelvi funkciók és jobb teljesítmény |
| Aspose.Words for Java 24.10 (vagy újabb) | Biztosítja a példában használt `Document`, `DocumentBuilder`, `GroupShape` és `Shape` API‑kat |
| Maven vagy Gradle build eszköz | Egyszerűsíti az Aspose.Words függőség hozzáadását |
| IntelliJ IDEA vagy Eclipse IDE | Könnyű fordítás és hibakeresés érdekében |

Add hozzá az Aspose.Words függőséget a `pom.xml` fájlodhoz, ha Maven‑t használsz:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
</dependency>
```

Vagy a `build.gradle` fájlhoz Gradle esetén:

```gradle
implementation 'com.aspose:aspose-words:24.10'
```

## 1. lépés: Üres Word dokumentum létrehozása

Az első lépés egy üres `Document` objektum példányosítása. Ez az objektum képviseli a teljes Word fájlt, és kezdetben nincs benne tartalom.

```java
// Step 1: Create a new blank document and a builder to edit it
Document doc = new Document();                 // Empty .docx container
DocumentBuilder builder = new DocumentBuilder(doc); // Helper for inserting elements
```

*Miért fontos*: Egy üres dokumentum tiszta vászonként szolgál. A `DocumentBuilder` egyszerűsíti az alakzatok, bekezdések és egyéb csomópontok beszúrását anélkül, hogy manuálisan kellene a dokumentumfát bejárni.

## 2. lépés: Csoportos alakzat (group shape) beszúrása a további rajzobjektumok tárolására

A **csoportos alakzat** egy tárolóként működik; bármely hozzáadott alakzat együtt mozog és formázódik. Ez a **hogyan csoportosíts alakzatokat** alapja az Aspose.Words‑ben.

```java
// Step 2: Insert a group shape that will contain other drawing objects
// Width = 400 points, Height = 300 points (1 point = 1/72 inch)
GroupShape group = builder.insertGroupShape(400, 300);
```

*Miért fontos*: Az alakzatok csoportosítása akkor hasznos, ha több grafikát szeretnél egy egységként kezelni – például egy logót és a hozzá tartozó feliratot együtt mozgatni.

## 3. lépés: Téglalap alakzat hozzáadása a csoportba

Most létrehozunk egy téglalapot, beállítjuk a méreteit, és a korábban létrehozott csoporthoz csatoljuk.

```java
// Step 3: Create a rectangle shape, set its size, and add it to the group
Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
rectangle.setWidth(200);   // 200 points ≈ 2.78 inches
rectangle.setHeight(100);  // 100 points ≈ 1.39 inches
group.appendChild(rectangle); // Place rectangle inside the group
```

*Miért fontos*: A téglalap `GroupShape`‑hez való hozzáfűzése miatt örökli a csoport láthatóságát és pozicionálását. Tetszőleges számú alakzatot hozzáadhatsz – vonalakat, képeket, szövegdobozokat – ugyanazzal az `appendChild` metódussal.

## 4. lépés: Az egész csoport elrejtése, hogy ne legyen látható a dokumentum megnyitásakor

Néha olyan metaadatot vagy helyőrző grafikát kell tárolni, amely csak később legyen látható. Ez a **hogyan rejtsd el az alakzatokat** lényege.

```java
// Step 4: Hide the entire group so it is not visible when the document opens
group.setHidden(true);
```

*Miért fontos*: A `Hidden` érték `true`‑ra állítása azt jelzi, hogy a csoport a Word felhasználói felületén láthatatlan. Az alakzat adatai továbbra is a fájlban maradnak, így később programozottan is visszakapcsolhatók, ha szükséges.

## 5. lépés: Dokumentum mentése lemezre

Végül a dokumentumot a kívánt helyre mentjük. A fájl tartalmazni fogja a rejtett csoportos alakzatot.

```java
// Step 5: Save the document with the group shape
String outputPath = "output/GroupShapeExample.docx";
doc.save(outputPath);
System.out.println("Document saved to " + outputPath);
```

*Miért fontos*: A mentés véglegesíti a módosításokat. A `output` mappának léteznie kell, vagy programozottan létrehozhatod a `new File("output").mkdirs();` paranccsal.

## Teljes, futtatható példa

Mindent egy helyen összerakva, itt egy önálló Java program, amelyet közvetlenül lefordíthatsz és futtathatsz.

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

**Várható kimenet**

Amikor megnyitod a `GroupShapeExample.docx` fájlt a Microsoft Word‑ben, a dokumentum teljesen üresnek tűnik, mert a csoportos alakzat rejtett. Ha a Word „Selection Pane” („Kezdőlap → Szerkesztés → Kijelölés → Selection Pane…”) segítségével megnézed a fájlt, látsz egy „GroupShape” nevű rejtett csoportot. A szem ikon kikapcsolásával megjelenik a téglalap.

## Gyakori kérdések és szél‑eset kezelése

| Kérdés | Válasz |
|--------|--------|
| *Később vissza tudom-e nyitni a csoportot?* | Igen. A csoportot a `doc.getChildNodes(NodeType.GROUP_SHAPE, true)` segítségével lekérheted, majd meghívhatod a `setHidden(false)` metódust. |
| *Mi van, ha több alakzatot kell elhelyeznem ugyanabban a csoportban?* | Minden további alakzatot a `group.appendChild(otherShape)` hívással adhatod hozzá. Az összes gyermek örökli a csoport láthatóságát és transzformációját. |
| *A rejtett jelző befolyásolja a nyomtatást?* | A rejtett alakzatok **nem** nyomtatódnak alapértelmezés szerint, a Word viselkedését követve. |
| *Van teljesítménybeli hatása, ha sok rejtett csoport létezik?* | Minimális. A rejtett csomópontok továbbra is részei a dokumentumfának, de nem növelik jelentősen a renderelési időt. |
| *Beállíthatok-e egyéb tulajdonságokat (pl. forgatás) a csoportra?* | Természetesen. Használd a `group.setRotation(double angle)` vagy a `group.setLeft(double x)`, `group.setTop(double y)` metódusokat a teljes csoport áthelyezéséhez vagy elforgatásához. |

## Profi tippek

- **Használj beszédes neveket**: Adj értelmes nevet a csoportnak (`group.setName("LogoGroup")`), hogy később könnyebb legyen a lekérdezés.
- **Csoportos elrejtés/megjelenítés**: Ha több csoport láthatóságát kell egyszerre váltani, iterálj rajtuk, és egy lépésben állítsd be a `Hidden` értéket, így csökkentve az API‑hívások számát.
- **Könyvjelzőkkel kombinálva**: Párosítsd a rejtett csoportokat könyvjelzőkkel, hogy interaktív sablonokat hozz létre, amelyek felhasználói bemenet alapján programozottan jelennek meg.

## Következő lépések

Miután elsajátítottad a **üres Word dokumentum létrehozását**, a **alakzatok csoportosítását** és a **alakzatok elrejtését**, érdemes tovább mélyedni:

- Képek hozzáadása egy csoportos alakzathoz (`ShapeType.IMAGE`).
- Szegélyek és kitöltőszínek alkalmazása az alakzatokra a gazdagabb megjelenésért.
- A **Selection Pane** programozott használata az összes rejtett objektum listázásához.
- A létrehozott `.docx` fájl PDF‑re konvertálása a rejtett elemek megőrzésével (`doc.save("output.pdf")`).

Ezekkel a kiegészítésekkel kifinomult dokumentumsablonokat, automatizált jelentésgenerátorokat és dinamikus Word‑alapú UI komponenseket építhetsz.

---

*Megtanultad, hogyan hozz létre egy üres Word dokumentumot, csoportosíts rajzobjektumokat, rejtsd el őket, és mentsd el a fájlt Java‑val. Szabadon adaptáld a kódot saját automatizálási forgatókönyveidhez, és oszd meg az eredményeidet a kommentekben!*

## Mit érdemes még megtanulni?

A következő oktatóanyagok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljes, működő kódrészleteket és lépésről‑lépésre magyarázatot tartalmaz, hogy további API‑funkciókat saját projektjeidben is felfedezhess.

- [How to create a blank Word document and group shapes in Java](/words/english/java/images-shapes/how-to-create-a-blank-word-document-and-group-shapes-in-java/)
- [How to create and insert ellipse and rectangle shapes inside a group shape in a Word document using Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Create a Word document programmatically, add and hide a shape in Java using Aspose.Words](/words/english/java/images-shapes/create-word-document-programmatically-and-add-a-shape-in-jav/)