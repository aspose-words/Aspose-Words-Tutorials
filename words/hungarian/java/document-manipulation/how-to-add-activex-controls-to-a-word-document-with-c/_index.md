---
category: general
date: 2026-11-28
description: Tanulja meg, hogyan adjon hozzá ActiveX vezérlőket C#-ban — ActiveX vezérlő
  beszúrása, parancsgomb hozzáadása, és a dokumentum mentése DOCX formátumban. Lépésről
  lépésre útmutató interaktív Word fájlokhoz.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: hu
lastmod: 2026-11-28
og_description: Hogyan adhatunk hozzá ActiveX vezérlőket C#-ban — ActiveX vezérlő
  beszúrása, parancsgomb hozzáadása, és a dokumentum mentése DOCX formátumban. Kövesse
  ezt a teljes útmutatót az interaktív Word fájlokhoz.
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: Hogyan adhatunk hozzá ActiveX vezérlőket egy Word dokumentumhoz C#‑val
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  headline: How to add ActiveX controls to a Word document with C#
  type: TechArticle
- description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  name: How to add ActiveX controls to a Word document with C#
  steps:
  - name: Why use Forms2OleControl?
    text: '* **Compatibility** – ActiveX controls are fully supported by Microsoft
      Word on Windows. * **Interactivity** – Users can click the button to run a macro,
      launch a URL, or execute a COM object. * **Portability** – The control is stored
      inside the `.docx` package, so the file remains a single, self‑co'
  - name: Expected output
    text: 'Running the program prints:'
  - name: Next steps
    text: '* Explore **add interactive button** events by linking a VBA macro. * Replace
      the command button with other ActiveX types such as **insert activex control**
      → `Forms2OleControlType.CheckBox`. * Combine ActiveX controls with **Aspose.Words**
      content controls for richer user experiences. * Review the '
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Document automation
title: Hogyan adhatunk hozzá ActiveX vezérlőket egy Word-dokumentumhoz C#-ban
url: /hu/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan adhatunk ActiveX vezérlőket egy Word dokumentumhoz C#‑ban

Ha **hogyan adhatunk activex** elemet egy Microsoft Word fájlhoz, ez az útmutató pontos lépéseket mutat. Megtanulja, hogyan szúrjon be egy ActiveX vezérlőt, hogyan adjon hozzá egy parancsgombot, és végül **mentse a dokumentumot docx‑ként** anélkül, hogy elhagyná a fejlesztői környezetet.

Egy interaktív gomb hozzáadása egy Word dokumentumhoz gyakori igény, amikor azt szeretné, hogy a felhasználók makrókat vagy külső folyamatokat indítsanak el közvetlenül a fájlból. Az alábbi szakaszok mindent lefednek – az előfeltételektől a teljes kódlistáig, valamint tippeket a szélsőséges esetek kezeléséhez.

## Előfeltételek

Mielőtt elkezdené, győződjön meg róla, hogy rendelkezik:

* .NET 6.0 vagy újabb (a példa .NET Core‑dal és .NET Framework‑kel is működik)
* **Aspose.Words for .NET** licenccel (az ingyenes próba a kiértékeléshez elegendő)
* Visual Studio 2022‑vel vagy bármely C#‑kompatibilis szerkesztővel
* Alapvető C# és Word objektummodell ismeretekkel

> **Pro tipp:** Telepítse az Aspose.Words NuGet csomagot a `dotnet add package Aspose.Words` paranccsal, hogy elkerülje a kézi DLL‑kezelést.

## 1. lépés: Projekt beállítása és névterek importálása

Hozzon létre egy új konzolalkalmazást, és adja hozzá a szükséges `using` direktívákat. Ez a lépés előkészíti a környezetet a Word dokumentumokkal való munkához.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

Az `Aspose.Words` névtér biztosítja a `Document`, `DocumentBuilder` és `Forms2OleControl` osztályokat, amelyeket a **insert activex control** művelethez használunk.

## 2. lépés: Üres Word dokumentum létrehozása

Az útmutató első tényleges sora egy új, üres dokumentumobjektumot hoz létre. Ez az objektum a teljes `.docx` fájlt reprezentálja a memóriában.

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

Egy friss `Document` létrehozása biztosítja, hogy semmilyen rejtett formázás ne zavarja a később hozzáadott ActiveX vezérlőt.

## 3. lépés: DocumentBuilder inicializálása

A `DocumentBuilder` az Aspose.Words folyékony API‑ja a tartalom beszúrásához. Inicializálása összekapcsolja a builder‑t a most létrehozott dokumentummal.

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

A builder segítségével pozicionálhatja a kurzort, bekezdéseket adhat hozzá, és ami a legfontosabb, **add interactive button** elemeket szúrhat be.

## 4. lépés: ActiveX parancsgomb beszúrása

Most ténylegesen **add command button**‑t szúrunk be – a ActiveX vezérlőt, amely kattintható gombként jelenik meg a Wordben. Az `InsertForms2OleControl` metódus egy `Forms2OleControl` objektumot ad vissza, amelyet konfigurálhatunk.

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

A `Forms2OleControlType.CommandButton` enum érték azt mondja az Aspose.Words‑nek, hogy egy szabványos Windows parancsgombot hozzon létre. Ha más vezérlőre van szüksége (például jelölőnégyzet), cserélje ki az enum‑ot ennek megfelelően.

### Miért használjuk a Forms2OleControl‑t?

* **Kompatibilitás** – Az ActiveX vezérlők teljes mértékben támogatottak a Microsoft Wordben Windows alatt.
* **Interaktivitás** – A felhasználók a gombra kattintva futtathatnak makrót, indíthatnak URL‑t vagy végrehajthatnak egy COM objektumot.
* **Hordozhatóság** – A vezérlő a `.docx` csomagban tárolódik, így a fájl egyetlen, önálló dokumentum marad.

## 5. lépés: A gomb feliratának beállítása

Egy szöveg nélküli gomb zavaró. A `SetCaption` metódus határozza meg a címkét, amelyet a végfelhasználó lát.

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

Egyéb tulajdonságokat is módosíthat, például méretet, betűtípust vagy makrónevet. Egy gyors bemutatóhoz a „Click Me” felirat elegendő.

## 6. lépés: Dokumentum mentése DOCX fájlként

Végül **save document as docx**. A `Save` metódus a memóriában lévő reprezentációt lemezre írja, beágyazva az ActiveX vezérlőt a fájlba.

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

A `ActiveXExample.docx` fájl most egy interaktív gombot tartalmaz, amely a Microsoft Wordben (csak Windows) működik. A fájl megnyitása Wordben egy kattintható **add interactive button**‑t jelenít meg.

> **Megjegyzés:** Ha a generált fájlt macOS‑en vagy az Office Online‑on nyitja meg, az ActiveX vezérlő le lesz tiltva, mivel ezek a platformok nem támogatják az ActiveX‑et.

## Teljes, futtatható példa

Az összes részt egyesítve, itt egy komplett program, amelyet másolhat, beilleszthet és futtathat:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ActiveXDemo
{
    class Program
    {
        static void Main()
        {
            // 1. Create a new empty document
            Document document = new Document();

            // 2. Initialise a DocumentBuilder for the document
            DocumentBuilder builder = new DocumentBuilder(document);

            // 3. Insert a CommandButton ActiveX control
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                Forms2OleControlType.CommandButton);

            // 4. Set the button caption
            commandButton.SetCaption("Click Me");

            // 5. Save the document as DOCX
            document.Save("ActiveXExample.docx", SaveFormat.Docx);

            Console.WriteLine("Document created successfully: ActiveXExample.docx");
        }
    }
}
```

### Várható kimenet

A program futtatása a következőt írja ki:

```
Document created successfully: ActiveXExample.docx
```

Amikor a `ActiveXExample.docx` fájlt megnyitja a Microsoft Wordben (Windows), egy **Click Me** feliratú gombot lát. Alapértelmezés szerint a kattintás nem csinál semmit, mivel nincs makró hozzárendelve, de a vezérlő teljesen működőképes, és később VBA makróhoz csatlakoztatható.

## Gyakori változatok és szélsőséges esetek

| Szenárió | Hogyan kezeljük |
|----------|-----------------|
| **Makró hozzáadása a gombhoz** | A vezérlő beszúrása után használja a Word objektummodellt (`Microsoft.Office.Interop.Word`) a makró név hozzárendeléséhez: `commandButton.MacroName = "MyMacro"` (COM interop szükséges). |
| **Gombméret módosítása** | Hívja a `commandButton.SetSize(width, height)` metódust, ahol a szélesség és magasság pontban van megadva. |
| **Más ActiveX típusok beszúrása** | Cserélje a `Forms2OleControlType.CommandButton` értéket például `Forms2OleControlType.CheckBox`, `ComboBox` stb. |
| **Nem‑Windows platformok célzása** | Az ActiveX csak Windows‑ra érhető el; fontolja meg a tartalomvezérlők (`InsertContentControl`) használatát a keresztplatformos interaktivitáshoz. |
| **Több gomb egy dokumentumban** | Ismételje meg a 3‑5. lépéseket minden gombhoz, a builder kurzorát szükség szerint mozgassa (`builder.Writeln();`). |

## Pro tippek egy robusztus megvalósításhoz

* **Objektumok felszabadítása** – Csomagolja a `Document` és `DocumentBuilder` objektumokat `using` blokkokba, ha nagyobb alkalmazáson belül dolgozik, hogy a nem kezelt erőforrások gyorsan felszabaduljanak.
* **Verziókompatibilitás** – Az Aspose.Words 24.10+ teljes mértékben támogatja az ActiveX beszúrást. Régebbi verziók más API‑hívást igényelhetnek.
* **Tesztelés** – Mindig tesztelje a generált DOCX‑et a cél Word verzióval, mivel a biztonsági beállítások alapértelmezés szerint blokkolhatják az ActiveX vezérlőket.
* **Biztonság** – Ha a dokumentumot külső felhasználóknak osztja meg, írja alá a makrót (ha van) és tájékoztassa a felhasználókat, hogy a fájl ActiveX komponenseket tartalmaz.

## Következtetés

Most már tudja, **hogyan adhatunk activex** vezérlőket egy Word dokumentumhoz C#‑ban. Az útmutató bemutatta a dokumentum létrehozását, **insert activex control**, **add command button**, a gomb felirat testreszabását, és a **save document as docx** lépéseket. A teljes, futtatható kóddal elkezdhet interaktív Word fájlokat építeni belső eszközökhöz, jelentésekhez vagy adatbeviteli űrlapokhoz.

### Következő lépések

* Fedezze fel a **add interactive button** eseményeket egy VBA makróval összekapcsolva.
* Cserélje le a parancsgombot más ActiveX típusokra, például **insert activex control** → `Forms2OleControlType.CheckBox`.
* Kombinálja az ActiveX vezérlőket **Aspose.Words** tartalomvezérlőkkel a gazdagabb felhasználói élményért.
* Tekintse át az Aspose.Words dokumentációt a [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) oldalon a mélyebb testreszabásért.

Nyugodtan kísérletezzen a kóddal, igazítsa saját munkafolyamatához, és ossza meg eredményeit a megjegyzésekben!

## Mit érdemes még megtanulni?

Az alábbi oktatóanyagok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás komplett, működő kódrészleteket és lépésről‑lépésre magyarázatokat tartalmaz, hogy további API‑funkciókat saját projektjeiben is elsajátíthassa és alternatív megvalósítási módokat felfedezhesse.

- [How to add an ActiveX control word in Word with C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [How to add a command button programmatically in a Word document](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [Create word document programmatically and add ActiveX button](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}