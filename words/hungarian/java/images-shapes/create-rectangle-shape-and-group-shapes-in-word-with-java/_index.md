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
language: hu
lastmod: 2026-12-20
og_description: Hozzon létre téglalap alakzatot egy Word-dokumentumban Java-val, majd
  csoportosítsa az alakzatokat Wordben, adjon hozzá vonal alakzatot, állítsa be a
  kitöltőszínt és a vonalszínt.
og_image_alt: Screenshot of a Word document containing a grouped rectangle and line
  shape created with Java
og_title: Téglalap alakzat létrehozása és alakzatok csoportosítása Wordben Java-val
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
title: Create rectangle shape and group shapes in Word with Java
url: /hu/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Téglalap alakzat létrehozása és alakzatok csoportosítása Wordben Java-val

Ha Java-val szeretne **create rectangle shape**-t létrehozni egy Word dokumentumban, ez az útmutató pontosan megmutatja, hogyan. Emellett megtanulja, hogyan **group shapes in Word**, **add line shape**, **set fill color**, és **set line color**—mindegyik egyetlen, futtatható példában.

A Word programozott kezelése gyakran olyan, mintha sok apró objektummal kellene birkózni. Ez az útmutató megszünteti a találgatást, végigvezet minden lépésen, a dokumentum inicializálásától a végső fájl mentéséig. A végére egy `.docx` fájl lesz, amely egy téglalapot és egy vonalat tartalmaz, mindkettő egy `GroupShape`-ben van.

## Előfeltételek

* Java 17 (vagy bármely friss JDK) telepítve.
* Az Aspose.Words for Java könyvtár hozzáadva a projekthez (Maven Central koordináták: `com.aspose:aspose-words:23.12`).
* Alapvető ismeretek a Java szintaxisról és az objektum‑orientált programozásról.

Nem szükséges további eszköz; a kód bármely Java-t támogató platformon fut.

## 1. lépés: Téglalap alakzat létrehozása a DocumentBuilder-rel

Az első feladat egy üres dokumentum létrehozása és egy téglalap beszúrása. A téglalap később a csoportosított alakzat részévé válik.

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

*Miért fontos ez a lépés:* `DocumentBuilder` egy magas szintű API-t biztosít az objektumok közvetlen beszúrásához a dokumentum áramlásába. Ha először egy `GroupShape`-t hozunk létre, biztosítjuk, hogy a téglalap és a vonal is ugyanabban a koordináta térben legyen, így a későbbi pozicionálás kiszámítható.

## 2. lépés: Alakzatok csoportosítása Wordben egy GroupShape használatával

A `GroupShape` egy vászonként működik, amely több gyermek alakzatot is tartalmazhat. A téglalap csoporthoz adása rendezetten tartja, és lehetővé teszi a közös transzformációkat (pl. a két alakzat együttes mozgatását).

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

*Tipp:* Állítsa be a `setLeft` és `setTop` értékeket, hogy a téglalapot pontosan a kívánt helyre helyezze a csoporton belül.

## 3. lépés: Vonal alakzat hozzáadása a csoporthoz

Most egy vonalat szúrunk be, amely ugyanazt a koordináta rendszert használja, mint a téglalap. Ez bemutatja, hogyan **add line shape**-t adhatunk egy csoportosított gyűjteményhez.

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

*Miért működik ez:* A vonal vizuális megjelenését a szélesség és a `LineFormat` tulajdonságok határozzák meg, nem a magasság. Ha a magasságot `0`‑ra állítjuk, a vonal tökéletesen vízszintes marad.

## 4. lépés: Kitöltőszín beállítása a téglalaphoz

Egy kitöltés nélküli téglalap láthatatlan a fehér oldalon. Használja a **set fill color**-t, hogy kiemelkedjen.

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*Gyakorlati megjegyzés:* A `java.awt.Color` számos előre definiált színt kínál. Egyedi színeket is létrehozhat a `new Color(r, g, b)` segítségével.

## 5. lépés: Vonal szín beállítása a vonalhoz

Hasonlóan, a vonalnak is szüksége van egy körvonal színre a láthatósághoz. Ez a lépés bemutatja a **set line color**-t.

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*Tipp:* A `LineFormat` nem csak a színt, hanem a vonaltípus, vastagság és a végződések beállítását is szabályozza. Nyugodtan fedezze fel a `setWeight`, `setDashStyle` stb. lehetőségeket a gazdagabb megjelenésért.

## 6. lépés: Dokumentum mentése a csoportosított alakzatokkal

Végül írja a dokumentumot a lemezre. A kapott fájl tartalmazza a téglalapot és a vonalat, mindkettő egyetlen csoportban.

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**Várt eredmény:** A `GroupShapeDemo.docx` megnyitása a Microsoft Wordben egy világosszürke téglalapot és egy kék vízszintes vonalat mutat, mindkettő egyetlen csoportosított objektumként kiválasztható. Együtt mozgathatja, átméretezheti vagy elforgathatja őket, ami ideális a komplex diagramok programozott létrehozásához.

## Teljes, futtatható példa

Az alábbiakban a teljes program látható, minden részlet megtartva. Másolja be egy `InsertGroupShapeDemo.java` fájlba, adja hozzá az Aspose.Words függőséget, és futtassa.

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

Futtassa a programot a következővel:

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

Az előállított `GroupShapeDemo.docx` a jelenlegi könyvtárban lesz elérhető.

## Gyakori kérdések és speciális esetek

| Question | Answer |
|----------|--------|
| **Can I add more than two shapes?** | **Hozzáadhatok több mint két alakzatot?** Igen. Hívja meg a `group.appendChild(yourShape)`-t minden további alakzatnál. |
| **What if I need a rotated group?** | **Mi van, ha elforgatott csoportot kell létrehozni?** A csoport létrehozása után használja a `group.setRotationAngle(angleInDegrees)`-t a teljes gyűjtemény elforgatásához. |
| **Is there a limit to the group size?** | **Van korlát a csoport méretére?** A csoport mérete a `insertGroupShape(width, height)`-nek átadott dimenziók által van meghatározva. Növelje ezeket az értékeket, ha az alakzatok túlnyúlnak a jelenlegi határokon. |
| **How do I change the rectangle’s border?** | **Hogyan változtathatom meg a téglalap szegélyét?** Használja a `rectangle.getLineFormat().setColor(Color.BLACK)` és a `rectangle.getLineFormat().setWeight(1.0)`-t a szegély színének és vastagságának beállításához. |
| **What version of Aspose.Words is required?** | **Milyen Aspose.Words verzió szükséges?** A kód az Aspose.Words for Java 23.12 és újabb verziókkal működik; a korábbi verziók eltérő metódus aláírásokkal rendelkezhetnek. |

## Következtetés

Megtanulta, hogyan **create rectangle shape**-t hozhat létre egy Word dokumentumban Java-val, hogyan **group shapes in Word**, hogyan **add line shape**, hogyan **set fill color**, és hogyan **set line color**. Ez az átfogó példa szilárd alapot nyújt a gazdagabb Word dokumentumok programozott létrehozásához.

Ezután fontolja meg a következőket:

* **Applying text to shapes** (`Shape.setText`).
* **Using `ShapeType.OVAL` or `ShapeType.PICTURE`** for more visual variety.
* **Exporting the document to PDF** (`doc.save("output.pdf", SaveFormat.PDF)`).

Nyugodtan kísérletezzen különböző színekkel, méretekkel és csoporttranszformációkkal, hogy megfeleljen saját jelentés- vagy diagramkészítési igényeinek. Boldog kódolást!

## Mit érdemes legközelebb megtanulni?

Az alábbi oktatóanyagok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljes, működő kódrészleteket tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsen elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket a saját projektjeiben.

- [Téglalap alakzat hozzáadása és alakzatok csoportosítása Java-ban](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [Hogyan hozhatunk létre és szúrhatunk be ellipszis és téglalap alakzatokat egy csoportos alakzatba egy Word dokumentumban az Aspose.Words használatával](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Word dokumentum létrehozása Java-val – alakzat elrejtése és kitöltőszín beállítása](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}