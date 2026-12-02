---
category: general
date: 2026-12-01
description: Tanulja meg, hogyan használja az egyéni Word‑alakzatokat C#‑ban a téglalap
  alakzat beszúrásához, több alakzat csoportosításához és a Word‑alakzat elrejtéséhez
  egy Word‑dokumentumban.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: hu
lastmod: 2026-12-01
og_description: A C#-ban elérhető egyéni alakzatok a Wordben lehetővé teszik, hogy
  néhány kódsorral téglalap alakzatot illessz be, több alakzatot csoportosíts, és
  elrejtsd a Word alakzatot.
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: Egyéni alakzatok a Wordben C#-ban – alakzatok beszúrása, csoportosítása
  és elrejtése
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
title: Hogyan dolgozzunk egyéni alakzatokkal a Wordben C#-ban
url: /hu/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan dolgozzunk egyéni alakzatokkal a Wordben C#‑ban

Ha .docx fájlban kell egyéni alakzatokkal dolgozni a Wordben, ez az útmutató bemutatja a teljes folyamatot. Megtanulja, hogyan szúrjon be téglalap alakzatot, csoportosítson több alakzatot, és hogyan rejtsen el egy Word alakzatot az Aspose.Words for .NET használatával.

Az alakzatok létrehozása és kezelése a Word‑dokumentumokban gyakran külön UI‑feladatnak tűnik, de a programozott vezérlés ismételhető, automatizált eredményeket ad. Ez a bemutató mindent lefed, amire szüksége van, a projekt beállításától egy teljesen futtatható példáig.

## Prerequisites

* .NET 6.0 SDK vagy újabb telepítve  
* Visual Studio 2022 (vagy bármely .NET-et támogató IDE)  
* Aspose.Words for .NET licenc (az ingyenes próba verzió teszteléshez megfelelő)  

A `Aspose.Words` NuGet csomagra is hivatkoznia kell:

```bash
dotnet add package Aspose.Words
```

## Create custom shapes in Word with C#

Az első lépés egy új `Document` objektum és egy `DocumentBuilder` létrehozása. A builder olyan metódusokat biztosít, amelyekkel alakzatokat helyezhet el a dokumentum bármely pontján.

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

A `Document` osztály a teljes .docx fájlt képviseli, míg a `DocumentBuilder` egy kurzorhoz hasonlóan működik, amely lehetővé teszi bekezdések, táblázatok és alakzatok hozzáadását.

## Insert a rectangle shape

A **insert rectangle shape** bemutatásához hívja meg az `InsertShape`‑t a `ShapeType.Rectangle`‑el. A metódus megköveteli az alakzat típusát és a szélesség/magasság értékét pontban (1 pt = 1/72 inch).

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

A téglalap most már az aktuális oldalon él. Később áthelyezheti a `Left` és `Top` tulajdonságok módosításával, ha szükséges.

## Insert an ellipse shape (optional)

A téglalap gyakori társát egy ellipszis képezi. Az ellipszis hozzáadása ugyanazzal a mintával történik.

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

Mindkét alakzat önálló objektum, amelyet külön‑külön manipulálhat.

## Group multiple shapes

Amikor több alakzatot szeretne egy egységként kezelni, **how to group shapes** a `GroupShape` létrehozásával. A csoport egy tárolóként működik; a csoporton végzett bármely átalakítás minden gyermek alakzatra hat.

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

Ezen a ponton a téglalap és az ellipszis **group multiple shapes** együtt. A csoportot forgathatja, átméretezheti vagy áthelyezheti egészként.

## Hide a Word shape

Néha szükség van arra, hogy egy alakzat létezzen a dokumentum struktúrájában, de láthatatlan maradjon az olvasó számára. A `Hidden` tulajdonság valósítja meg a **hide word shape** funkciót.

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

Amikor a `Hidden` értéke `true`, az alakzat nem jelenik meg a megjelenített dokumentumban, de továbbra is benne marad az XML‑ben. Ez hasznos metaadatok vagy helyőrzők tárolására, amelyeket később programozottan felfedhet.

## Save the document containing the grouped shapes

Végül írja a dokumentumot a lemezre. A fájl tartalmazni fogja a rejtett csoportot, amelyet ellenőrizhet a dokumentum Microsoft Word‑ben való megnyitásával és a „Show hidden text” (Fájl → Opciók → Megjelenítés) kapcsoló átkapcsolásával.

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

A program futtatása létrehozza a `GroupedShapes.docx` fájlt a kimeneti mappában. A fájl megnyitása nem mutat látható alakzatokat, mivel a csoport rejtett, de az XML még mindig hivatkozik a téglalapra és az ellipszisre.

![Custom shapes word example](https://example.com/images/custom-shapes-word.png "Custom shapes word example")

*Az ábra a rejtett csoportot mutatja (csak akkor látható, ha a rejtett szöveg megjelenítése be van kapcsolva).*

## Common variations and edge cases

### Adding more than two shapes

Tetszőleges számú alakzatot hozzáadhat egy `GroupShape`‑hez. Egyszerűen hívja meg a `groupShape.AppendChild`‑t minden új alakzatnál. Ne feledje, hogy minden gyermeknek ugyanazzal a `DocumentBuilder` példánnyal kell létrehozódnia; ellenkező esetben `ArgumentException`‑t kap.

### Changing visibility after saving

Ha később fel kell fednie egy rejtett alakzatot, töltse be a dokumentumot, keresse meg a csoportot, és állítsa be a `Hidden = false` értéket.

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### Positioning shapes relative to text

Alapértelmezés szerint a beszúrt alakzatok a bekezdéshez vannak rögzítve, ahol a builder áll. Ahhoz, hogy egy adott oldalra vagy margóra rögzítse őket, állítsa be a `RelativeHorizontalPosition` és `RelativeVerticalPosition` tulajdonságokat.

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### Compatibility with older Word versions

Az Aspose.Words a modern Open XML formátumot írja, amelyet a Word 2007 és újabb verziók képesek olvasni. Ha a Word 2003‑at kell támogatnia, mentse a dokumentumot `.doc` formátumban a `.docx` helyett. Az alakzat‑API‑k változatlanok maradnak.

## Practical tips

* **Pro tip:** Állítsa be a `Shape.WrapType = WrapType.None` értéket, ha azt szeretné, hogy az alakzat a szöveg felett lebegjen, anélkül, hogy a layoutot befolyásolná.  
* **Watch out for:** Ha egy alakzatot egy már ugyanazzal az instance‑szal rendelkező csoportba próbál hozzáadni, `InvalidOperationException`‑t dob. Mindig hozzon létre egy új alakzatot a hozzáfűzés előtt.  
* **Performance note:** Sok alakzat csoportosítása növelheti a fájlméretet, mivel minden alakzat geometriája külön tárolódik. Ha csak egy vizuális kompozícióra van szüksége, fontolja meg egyetlen, összetett útvonalú alakzat rajzolását a csoport helyett.

## Full source listing

Az alábbiakban a teljes, azonnal futtatható program található. Másolja be egy új konzolprojektbe, állítsa vissza a NuGet csomagot, és futtassa.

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

A program futtatása létrehozza a `GroupedShapes.docx` fájlt. A fájl Word‑ben való megnyitása nem mutat látható alakzatokat, hacsak a rejtett szöveg nincs megjelenítve, ami megerősíti, hogy a **hide word shape** a várt módon működött.

## Conclusion

Most már tudja, hogyan használja a **custom shapes word**‑t C#‑ban téglalap alakzat beszúrásához, **group multiple shapes**‑t, és **hide word shape**‑t, ha szükséges. A teljes példa egy gyakorlati munkafolyamatot mutat be, amelyet bonyolultabb dokumentum‑generálási forgatókönyvekre is adaptálhat, például dinamikus diagramokra, későbbi adatok helyőrzőire vagy interaktív sablonokra.

**Next steps**

* Fedezzen fel más alakzat‑típusokat, például `ShapeType.Polygon` vagy `ShapeType.Line`.  
* Kombinálja a csoportosított alakzatokat tartalomvezérlőkkel, hogy újrahasználható sablonokat hozzon létre.  
* Tanulja meg, hogyan exportálja a dokumentumot PDF‑be, miközben megőrzi az alakzat‑tulajdonságokat.

Nyugodtan kísérletezzen a kóddal, módosítsa a méreteket, vagy adjon szöveget az alakzatokba. A custom shapes word elsajátítása megnyitja az utat a kifinomult Word‑automatizálás felé, amely túlmutat az egyszerű szövegen. Boldog kódolást!

## What Should You Learn Next?

A következő oktatóanyagok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljes, működő kódrészletet tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsen elsajátítani további API‑funkciókat és alternatív megvalósítási megközelítéseket saját projektjeiben.

- [Hogyan szúrjon be alakzatot és csoportosítson több alakzatot az Aspose.Words DocumentBuilder segítségével C#‑ban](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Téglalap alakzat létrehozása és több alakzat csoportosítása C#‑ban](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [Hogyan csoportosítsunk alakzatokat a Wordben C# és Aspose.Words használatával](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}