---
category: general
date: 2026-11-28
description: Tanulja meg, hogyan szúrjon be ActiveX parancsgombot egy Word dokumentumba
  C#-ban. Adjon hozzá parancsgombot, állítsa be a gomb feliratát, és generáljon interaktív
  gombot az Aspose.Words segítségével.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: hu
lastmod: 2026-11-28
og_description: Hogyan szúrjunk be ActiveX parancsgombot egy Word dokumentumba C#-ban.
  Kövesse a lépésről‑lépésre útmutatót a gomb hozzáadásához, feliratának beállításához
  és egy interaktív gomb létrehozásához.
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: ActiveX gomb beillesztése Word dokumentumba (C#) – teljes útmutató
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  headline: How to insert ActiveX button in a Word document (C#)
  type: TechArticle
- description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  name: How to insert ActiveX button in a Word document (C#)
  steps:
  - name: 'Create a new console project:'
    text: 'Create a new console project:'
  - name: 'Add the Aspose.Words package:'
    text: 'Add the Aspose.Words package:'
  - name: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
    text: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
  - name: Open the saved file in Microsoft Word.
    text: Open the saved file in Microsoft Word.
  - name: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
    text: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
  - name: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
    text: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Word automation
title: Hogyan szúrjunk be ActiveX gombot egy Word dokumentumba (C#)
url: /hu/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan szúrjunk be ActiveX gombot egy Word dokumentumba (C#)

Ha tudni szeretnéd, **hogyan szúrj be ActiveX** vezérlőket egy Word fájlba, ez az útmutató bemutatja a pontos lépéseket az Aspose.Words for .NET használatával. **Parancsgombot fogsz hozzáadni**, **beállítani a gomb feliratát**, és **interaktív gombot generálni**, amely a dokumentum megnyitásakor működik.

Interaktív gomb létrehozása egy Word dokumentumban hasznos űrlapokhoz, sablonokhoz vagy bármilyen olyan helyzetben, ahol a végfelhasználóknak makrót vagy külső műveletet kell indítaniuk. A következő szakaszok részletesen végigvezetnek a projekt beállításától a végső *.docx* fájl teszteléséig.

## Előfeltételek

- .NET 6.0 SDK vagy újabb telepítve  
- Visual Studio 2022 (vagy bármely C#-ot támogató IDE)  
- Aktív Aspose.Words for .NET licenc (az ingyenes próba verzió értékelésre használható)  
- Alapvető ismeretek a C# és a Word dokumentumok fogalmairól  

Nem szükséges további NuGet csomag a **Aspose.Words**-en kívül.

## 1. lépés: Aspose.Words beállítása a projektben

1. Hozz létre egy új konzolos projektet:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. Add the Aspose.Words csomagot:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. Nyisd meg a generált `Program.cs` fájlt; egyszerűség kedvéért ide fogod írni az összes kódot.

> **Pro tipp:** Ha van fizetett licenced, hívd a `License license = new License(); license.SetLicense("Aspose.Words.lic");`-t a `Main` elején, hogy elkerüld a kiértékelési vízjeleket.

## 2. lépés: Új üres dokumentum létrehozása

Az **ActiveX beszúrásának** első része, hogy legyen egy `Document` objektum, amivel dolgozhatsz.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;          // for RectangleF

// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder provides a convenient API for editing the document
DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` pozícionálja a kurzort, szöveget, képeket szúr be, és számunkra legfontosabb, ActiveX vezérlőket.

## 3. lépés: Parancsgomb hozzáadása (az „add command button” lépés)

ActiveX vezérlőket a `InsertForms2OleControl` metódussal szúrjuk be. Itt egy **parancsgombot** helyezünk el egy adott helyen az oldalon.

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

Az `OleControlType.CommandButton` enum érték azt mondja az Aspose.Words-nek, hogy hozzon létre egy gombot, amely kattintási eseményeket tud kiváltani, amikor a dokumentumot Wordben nyitják meg.

## 4. lépés: Gomb felirat beállítása (az „set button caption” lépés)

Egy címke nélküli gomb zavaró. Használd a `Caption` tulajdonságot a felhasználók által látható szöveg meghatározásához.

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

Egyéb vizuális tulajdonságokat is módosíthatsz, mint például a `ForeColor`, `BackColor` vagy a `Font`. Ezek a tulajdonságok a `Forms2OleControl` osztály részei, és úgy viselkednek, mint a standard WinForms vezérlők.

## 5. lépés: A gombot tartalmazó dokumentum mentése

Miután a gomb be van állítva, mentsd a dokumentumot lemezre.

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

Amikor megnyitod a `CommandButton.docx`-et a Microsoft Wordben, egy **Click Me!** feliratú kattintható gombot látsz. Ha a makróbiztonság engedélyezi, a gomb megnyomása kiváltja az alapértelmezett Action-t (amelyet később VBA makróhoz köthetsz).

## 6. lépés: Interaktív gomb generálása – az eredmény tesztelése

1. Nyisd meg a mentett fájlt a Microsoft Wordben.  
2. Ha a **Design Mode** ki van kapcsolva, egy normál gombot látsz, amelyre kattinthatsz.  
3. Válts **Design Mode**-ra (Developer → Design Mode), hogy szerkeszd a tulajdonságait vagy makrót rendelj hozzá.

> **Miért működik:** Az ActiveX vezérlő OLE objektumként van tárolva a *.docx* csomagban. A Word értelmezi az OLE adatot, és futásidőben megjeleníti a vezérlőt, így egy élő, interaktív UI elemet kapsz.

## Gyakori buktatók az ActiveX beszúrásának megtanulásakor

| Tünet | Ok | Megoldás |
|-------|----|----------|
| A gomb nem jelenik meg a Wordben | A téglalap koordinátái kívül esnek az oldal margóin | Használd a `builder.PageSetup`-ot az oldal méreteinek lekérdezéséhez, és tartsd a téglalapot azok belsejében |
| A felirat üres | `Caption` tulajdonság a dokumentum mentése után lett beállítva | Mindig állítsd be a `Caption`-t **a** `doc.Save` hívása **előtt** |
| Biztonsági figyelmeztetés megnyitáskor | Word makró/ActiveX biztonsági beállítások | Tájékoztasd a felhasználókat, hogy engedélyezzék az ActiveX vezérlőket a dokumentum helyéhez, vagy digitálisan írják alá a dokumentumot |
| A vezérlő torzultnak tűnik | Helytelen szélesség/magasság arány | Állítsd be a `RectangleF` értékeket, hogy megfelelő képarányt tarts meg (pl. 120 × 30 pont). |

## Teljes forráskód – Word dokumentum gomb létrehozása egy fájlban

Az alábbiakban a teljes, futtatható program látható, amely bemutatja, hogyan **szúrj be ActiveX**-t, **adj hozzá parancsgombot**, **állítsd be a gomb feliratát**, és **generálj interaktív gombot**. Mentsd `Program.cs` néven, és futtasd a `dotnet run` parancsot.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;   // Provides RectangleF

namespace WordActiveXDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // ---------------------------------------------------------
            // Step 1: Initialize the document and builder
            // ---------------------------------------------------------
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // Step 2: Define where the button will be placed
            // ---------------------------------------------------------
            RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

            // ---------------------------------------------------------
            // Step 3: Insert the ActiveX CommandButton control
            // ---------------------------------------------------------
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                OleControlType.CommandButton,
                buttonRect);

            // ---------------------------------------------------------
            // Step 4: Set the button's visible properties
            // ---------------------------------------------------------
            commandButton.Caption = "Click Me!";
            commandButton.Name = "myCmdBtn";

            // ---------------------------------------------------------
            // Step 5: Save the document to disk
            // ---------------------------------------------------------
            string outputPath = @"C:\Temp\CommandButton.docx";
            doc.Save(outputPath);

            System.Console.WriteLine($"Document saved to {outputPath}");
        }
    }
}
```

**Várható kimenet:** A program futtatása után a konzol kiírja a fájl útvonalát, és a generált `CommandButton.docx` megnyitása egy **Click Me!** feliratú gombot mutat, amely 100 pt-re van a bal és felső oldalélről.

## A megoldás bővítése – következő lépések

Most, hogy tudod, **hogyan szúrj be ActiveX**-t, és van egy működő **Word dokumentum gomb létrehozása** példád, felfedezheted:

- **VBA makró hozzárendelése** a gombhoz (`commandButton.OnClick = "MyMacro"` a Word makró szerkesztőjén keresztül)  
- **Más ActiveX vezérlők hozzáadása**, mint a `CheckBox`, `ComboBox` vagy `TextBox` (változtasd az `OleControlType` enumot)  
- **A gomb stílusának testreszabása**

## Mit érdemes legközelebb megtanulni?

A következő oktatóanyagok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljes, működő kódrészleteket tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsenek elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket a saját projektjeidben.

- [How to add ActiveX button in a Word document with Aspose.Words](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [Create Word Document with ActiveX Button – C# Guide](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}