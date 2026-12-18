---
category: general
date: 2026-12-01
description: Tanulja meg, hogyan csoportosíthatja az alakzatokat a Wordben az Aspose.Words
  C# segítségével. Ez a lépésről‑lépésre útmutató lefedi az alakzatok létrehozását,
  csoportosítását és a dokumentum mentését.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: hu
lastmod: 2026-12-01
og_description: Hogyan csoportosítsunk alakzatokat a Wordben az Aspose.Words C# használatával.
  Kövesse ezt az útmutatót, hogy programozottan hozzon létre téglalapokat, köröket,
  és csoportosítsa őket.
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: Hogyan csoportosítsuk a formákat a Wordben az Aspose.Words segítségével
  – teljes C# útmutató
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
title: Hogyan csoportosítsuk az alakzatokat a Wordben az Aspose.Words C# használatával
url: /hu/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan csoportosítsunk alakzatokat a Wordben az Aspose.Words C# használatával

Ha **hogyan csoportosítsunk alakzatokat a Wordben** egy jelentés, szórólap vagy automatizált dokumentum számára, ez az útmutató egy azonnal futtatható megoldást nyújt. Az Aspose.Words C# API segítségével bármilyen kombinációt létrehozhatunk téglalapokból, ellipszisekből vagy egyedi rajzokból, majd ezeket egyetlen csoport alakzatba foglalhatjuk, amely egységként viselkedik.

Az alakzatok csoportosítása egyszerűsíti a pozicionálást, átméretezést és a közös formázás alkalmazását – pontosan úgy, ahogy a Word felhasználói felületén több objektumot választunk ki manuálisan. A következő szakaszokban lépésről lépésre végigvezetünk, elmagyarázzuk, miért fontos minden hívás, és bemutatjuk a teljes, futtatható kódot.

Meg fogja látni, hogyan integrálódik az **Aspose.Words alakzatcsoportosítás** funkció a **C# Word shape API**-val, hogyan használja az **InsertGroupShape** metódust, és mire kell figyelni olyan szélhelyzeteknél, mint a beágyazott csoportok vagy a különböző dokumentumformátumok.

## Előfeltételek

Mielőtt elkezdené, győződjön meg róla, hogy rendelkezik:

* .NET 6.0 (vagy újabb) telepítve – az Aspose.Words támogatja a .NET Standard 2.0+ verziókat.
* Érvényes Aspose.Words licenccel (vagy egy ingyenes értékelő kulccsal), hogy elkerülje a vízjeleket.
* Visual Studio 2022‑vel (vagy bármely C# IDE‑vel) a minta felépítéséhez és futtatásához.
* Alapvető C# szintaxis és a Word objektummodell ismeretével.

Nem szükséges további NuGet csomag a `Aspose.Words`‑en kívül.

## 1. lépés: A projekt beállítása és a névterek importálása

Hozzon létre egy új konzolos projektet, és adja hozzá az Aspose.Words csomagot:

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

Ezután nyissa meg a `Program.cs`‑t, és adja hozzá a szükséges `using` direktívákat:

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

Ezek a névterek teszik elérhetővé a **C# Word shape API**‑t, amely lehetővé teszi az alakzatok építését, pozicionálását és csoportosítását.

## 2. lépés: Üres dokumentum és DocumentBuilder létrehozása

A `Document` a Word fájlt képviseli, míg a `DocumentBuilder` egy folyékony interfészt biztosít a tartalom beszúrásához.

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Miért fontos*: A builder nyomon követi a beszúrási pontot, így minden hozzáadott alakzat ott jelenik meg, ahol a kurzor éppen áll.

## 3. lépés: Az egyedi alakzatok definiálása

### 3.1 Téglalap alakzat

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

### 3.2 Kör (ellipszis) alakzat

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

*Miért fontos*: A `Left` beállítása a kör pozícióját a téglalap eredetéhez viszonyítva határozza meg, ami meghatározza, hogyan fedik egymást a két alakzat a csoportosítás után.

## 4. lépés: Az alakzatok csoportosítása

Az Aspose.Words biztosítja az `InsertGroupShape` metódust, amely egy `Shape` objektumok tömbjét fogadja, és egy új szülő `Shape`‑t ad vissza, amely tartalmazza őket.

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### Mit csinál a csoport

* Az összes gyermek alakzat együtt mozog, amikor a csoportot a Wordben húzza.
* A csoport átméretezése arányosan méretezi át minden gyermeket.
* Később is elérheti az egyes elemeket a `group.GetChildNodes(NodeType.Shape, true)` segítségével, ha finomabb vezérlésre van szükség.

## 5. lépés: A dokumentum mentése

Végül írja a dokumentumot a lemezre. Bármely támogatott formátumot választhat (`.docx`, `.pdf`, `.html`, stb.). Itt Word dokumentumként mentünk:

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

Amikor megnyitja a `GroupShapeExample.docx`‑et a Microsoft Wordben, egy téglalapot fog látni, amelynek részben átfedő körrel, mindkettő egyetlen csoportba zárva.

## Teljes, futtatható példa

Az alábbiakban a teljes program látható, amelyet másolhat, beilleszthet és módosítás nélkül futtathat (kivéve a licencet, ha van).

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

### Várható kimenet

A program futtatása egy megerősítő sort ír ki, például:

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

A generált `.docx` megnyitása a leírt módon csoportosított alakzatokat mutatja.

## Gyakori kérdések és szélhelyzetek kezelése

| Kérdés | Válasz |
|----------|--------|
| **Csoportosíthatok-e több mint két alakzatot?** | Igen. Bármennyi `Shape` objektumot átadhat az `InsertGroupShape`‑nek. |
| **Mi van, ha beágyazott csoportokra van szükség?** | Hozzon létre egy csoportot, majd kezelje azt alakzatként, és adja át egy másik `InsertGroupShape` hívásnak. |
| **Működik-e a csoport a régebbi Word verziókban (pl. Word 2003)?** | Az Aspose.Words a csoportot az Office Open XML séma szerint menti, amely a Word 2007+ verziókban támogatott. Örökölt `.doc` fájlok esetén előbb konvertálja a dokumentumot az újabb formátumba. |
| **Hogyan lehet programból felbontani a csoportot?** | Iteráljon a `group.GetChildNodes(NodeType.Shape, true)` elemein, szúrja be minden gyereket vissza a dokumentumba, majd távolítsa el a csoport alakzatot. |
| **Van-e teljesítménybeli hatása a sok csoportnak?** | Maga a csoportosítás olcsó; a teljesítményproblémák csak akkor merülnek fel, ha több ezer alakzatról van szó, ekkor érdemes egyszerűsíteni a layoutot. |

## Profi tippek a robusztus alakzatcsoportosításhoz

* **Állítsa be a `WrapType`‑ot** minden gyermek alakzaton, ha a csoportosítás után speciális szövegkörülötte viselkedést igényel.
* **Használja a `RelativeHorizontalPosition`‑t** és a `RelativeVerticalPosition`‑t, hogy a csoport reagáljon az oldal margóira vagy oszlopaira.
* **Alkalmazzon átlátszó kitöltést** (`FillColor = System.Drawing.Color.Transparent`) a csoportra, ha nem szeretne háttérszínt, amely befolyásolná az alatta lévő tartalmat.
* **Licencelés korán**: Hívja meg a `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");`‑t a dokumentum létrehozása előtt, hogy elkerülje az értékelő vízjeleket.

## Következtetés

Ebben a tutorialban megtanulta, **hogyan csoportosítsunk alakzatokat a Wordben** az Aspose.Words C# könyvtár segítségével. Áttekintettük az egyedi alakzatok létrehozását, pozicionálását, az **InsertGroupShape** metódus használatát, valamint a mentést. A megadott kóddal most automatizálhat bonyolult diagramok létrehozását, márkás sablonok generálását vagy dinamikus jelentéseket, amelyek a kapcsolódó grafikákat egy egységként tartják.

Ezután fedezze fel a kapcsolódó témákat, például **szöveg hozzáadása egy csoportosított alakzathoz**, **animációs hatások alkalmazása**, vagy **a csoportosított dokumentum exportálása PDF‑be** – mindez megvalósítható ugyanazzal a **Aspose.Words shape grouping** API‑val.

Boldog kódolást, és nyugodtan kísérletezzen különböző alakzatokkal, színekkel és csoporthierarchiákkal, hogy megfeleljen a dokumentumautomatizálási igényeinek!

## Mit érdemes még megtanulni?

A következő tutorialok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás tartalmaz teljes, működő kódrészleteket lépésről‑lépésre magyarázatokkal, hogy segítsen elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket saját projektjeiben.

- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Group Shapes in Word with Aspose.Words – Complete C# Guide](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}