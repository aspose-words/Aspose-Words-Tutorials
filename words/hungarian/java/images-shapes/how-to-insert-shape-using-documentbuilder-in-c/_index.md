---
category: general
date: 2026-11-28
description: Alakzat beszúrása a DocumentBuilder segítségével C#-ban, csoportosított
  alakzatok létrehozása egy DOCX fájlban. Kövesse ezt a lépésről‑lépésre Aspose.Words
  útmutatót teljes kóddal.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: hu
lastmod: 2026-11-28
og_description: Alakzat beszúrása DocumentBuilderrel C#-ban, csoportosított téglalap
  alakzatok létrehozása DOCX fájlban. Ismerd meg a teljes kódot, hogy miért fontos
  minden lépés, és hogyan lehet bővíteni.
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: Alakzat beszúrása a DocumentBuilder segítségével C#-ban – teljes útmutató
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
title: Hogyan szúrjunk be alakzatot a DocumentBuilder használatával C#-ban
url: /hu/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan szúrjunk be alakzatot a DocumentBuilder segítségével C#-ban

Ha **alakzatot szeretne beszúrni a DocumentBuilder segítségével** egy .docx fájlba, ez a tutorial pontosan megmutatja, hogyan teheti meg az Aspose.Words for .NET használatával. Akár szerződéseket, jelentéseket vagy egyedi diagramokat generál, megtanul egy csoport alakzatot létrehozni, egy téglalapot hozzáadni, és az eredményt menteni – mindezt néhány tömör C# sorban.

Az alakzatok kezelése egyszerűvé válik, ha megérti a **DocumentBuilder**, **GroupShape** és az egyedi **Rectangle shape** objektumok közötti kapcsolatot. A útmutató végére egy újrahasználható kódrészlettel, a hívások okainak ismeretével és a minta más alakzat típusokra való alkalmazására felkészült lesz.

## Előfeltételek

* .NET 6.0 (vagy újabb) telepítve.  
* Érvényes Aspose.Words for .NET licenc vagy ideiglenes értékelő licenc.  
* Alapvető ismeretek C#-ban és a Visual Studio-ban (vagy bármely kedvelt IDE-ben).

A `Aspose.Words`-on kívül nincs szükség további NuGet csomagokra.

## A tutorial tartalma

* Üres `Document` és `DocumentBuilder` létrehozása.  
* **Csoport alakzat** (group shape) beszúrása, amely tárolóként működik.  
* **Téglalap alakzat** (rectangle shape) hozzáadása a tárolóhoz.  
* Dokumentum mentése lemezre.  
* A minta kiterjesztése más alakzat típusokra.

Megtekintheti a teljes, futtatható programot, valamint egy rövid megbeszélést az egyes lépések céljáról.

## 1. lépés: A projekt beállítása és a névterek importálása

Hozzon létre egy új konzolos projektet, és adja hozzá az Aspose.Words hivatkozást:

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

`Program.cs`-ben importálja a szükséges névtereket:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

Ezek a névterek hozzáférést biztosítanak a `Document`, `DocumentBuilder` és a **C# alakzat beszúrásához** szükséges alakzat‑kapcsolódó osztályokhoz.

## 2. lépés: A dokumentum és a DocumentBuilder inicializálása

Az első dolog, amit megtesz, ha **alakzatot szeretne beszúrni a DocumentBuilder segítségével**, egy üres `Document` létrehozása és egy `DocumentBuilder` csatolása hozzá. A builder folyékony (fluent) metódusokat biztosít a tartalom, köztük az alakzatok hozzáadásához.

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Miért fontos*: A `Document` a teljes Word fájlt reprezentálja a memóriában. A `DocumentBuilder` az elsődleges API a dokumentum feltöltéséhez. Builder nélkül nem hívhatja meg az `InsertShape` vagy `InsertGroupShape` metódusokat.

## 3. lépés: Csoport alakzat beszúrása tárolóként

A **group shape** több rajzobjektumot csoportosít, így azok együtt mozognak és méreteződnek. Ez hasznos összetett diagramokhoz vagy amikor több alakzatot egy egységként szeretne kezelni.

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

Az `InsertGroupShape` egy `GroupShape` objektumot ad vissza, amely az aktuális kurzorpozícióban helyezkedik el. Később módosíthatja a méretét, pozícióját vagy forgását.

## 4. lépés: Téglalap alakzat beszúrása és a csoporthoz adása

Most egy **téglalap alakzatot** adunk hozzá – ez az egyik leggyakoribb alakzat típus. A `ShapeType.RECTANGLE` helyett bármely más `ShapeType`-ot (pl. `ELLIPSE`, `POLYLINE`) használhat, hogy különböző grafikákat hozzon létre.

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*Miért használjuk az `AppendChild`-ot*: A téglalap a dokumentum fő történetében jön létre, de azt szeretnénk, hogy a csoporthoz tartozzon. Az `AppendChild` a téglalapot a csoport belső gyűjteményébe helyezi, biztosítva, hogy örökölje a csoport transzformációit.

Beállíthatja a kitöltő színt, vonalstílust vagy szöveget a téglalapon belül is:

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

Ezek az opcionális beállítások bemutatják, hogyan testreszabhatja az alakzat megjelenését.

## 5. lépés: Dokumentum mentése

Végül mentse a dokumentumot a lemezre. A `Save` metódus automatikusan kiírja a DOCX fájlt, beleértve az összes csoportosított alakzatot.

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

Amikor megnyitja a generált fájlt a Microsoft Wordben, egyetlen csoportosított objektumot fog látni, amely egy világoskék téglalapot tartalmaz „Demo” felirattal.

## Teljes, futtatható példa

Az alábbiakban a teljes program látható, amelyet másolhat, beilleszthet és futtathat. Tartalmazza a fenti összes lépést, valamint néhány hasznos megjegyzést.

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

### Várt kimenet

A program futtatása létrehozza a `GroupShape.docx` fájlt. A fájl megnyitása a következőt mutatja:

* Egyetlen **csoport alakzat** (group shape), amely egy **téglalap alakzatot** (rectangle shape) tartalmaz.  
* A téglalap 100 pt × 50 pt méretű, világoskék kitöltéssel, sötétkék kerettel és a „Demo” szöveggel.  
* A csoport egészét ki lehet választani, átméretezni vagy elforgatni, ami egységesen hat a téglalapra.

## A minta kiterjesztése

### További alakzatok hozzáadása

További alakzatokat (pl. `ShapeType.Ellipse`) is hozzáfűzhet ugyanahhoz a `GroupShape`-hez:

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### A csoport pozicionálásának módosítása

Az összes gyermek alakzat hozzáadása után előfordulhat, hogy az egész csoportot el szeretné mozdítani:

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### Más alakzat típusok használata

Az Aspose.Words számos `ShapeType` értéket támogat, például `ShapeType.Line`, `ShapeType.Arrow`, `ShapeType.Picture`. Cserélje a `ShapeType.Rectangle`-t bármely más enum tagra, hogy különböző megjelenítést kapjon.

## Gyakori buktatók és profi tippek

| Probléma | Miért fordul elő | Megoldás |
|----------|------------------|----------|
| Az alakzatok a rossz oldalon jelennek meg | A builder kurzora a csoport beszúrása előtt el lett mozdítva | Hívja meg a `builder.MoveToDocumentEnd()`-et vagy állítsa be a `builder.CurrentParagraph`-t az `InsertGroupShape` előtt. |
| A csoport nem tartalmazza az alakzatot | Az `InsertShape`-t a csoport után hívta, de elfelejtette az `AppendChild`-ot | Mindig használja a `groupShape.AppendChild(shape)`-t az alakzat csoporthoz való csatolásához. |
| A mentett fájl sérült | Hiányzó licenc miatt az értékelő vízjelek levágják a fájlt | Alkalmazzon érvényes licencet (`License license = new License(); license.SetLicense("Aspose.Words.lic");`). |

## Következtetés

Most már tudja, hogyan **alakzatot szúrjon be a DocumentBuilder segítségével**, hogy csoportos grafikákat építsen egy Word dokumentumban C#-ban. A teljes megoldás létrehozza a `GroupShape`-t, hozzáad egy `Rectangle shape`-t, testreszabja a megjelenését, és elmenti a fájlt. Innen tovább kísérletezhet más alakzat típusokkal, több csoporttal vagy dinamikus pozicionálással, hogy megfeleljen a dokumentum‑generálási igényeinek.

---

*Következő lépések*: Fedezze fel a **csoport alakzat** (group shape) transzformációkat (forgatás, méretezés), ágyazzon **képeket** a csoportokba, vagy generáljon folyamatábra‑stílusú diagramokat több alakzat kombinálásával. Mindezek az itt bemutatott **Aspose.Words DocumentBuilder** alapokra épülnek.

## Mit érdemes még megtanulni?

Az alábbi tutorialok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás tartalmaz teljes, működő kódrészleteket lépésről‑lépésre magyarázatokkal, hogy segítsen elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket saját projektjeiben.

- [Hogyan szúrjunk be alakzatot és csoportosítsunk több alakzatot az Aspose.Words DocumentBuilder segítségével C#-ban](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Csoport alakzat létrehozása Word dokumentumban az Aspose.Words for .NET használatával](/words/english/net/working-with-shapes/add-group-shape/)
- [Tartalom beszúrása DocumentBuilder segítségével az Aspose.Words for .NET-ben](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}